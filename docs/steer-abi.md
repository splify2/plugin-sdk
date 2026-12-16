# steer-abi v1: `.so` плагина в процессе `steerd`

Версия **1.0**. Тег совместимости — `compat.steer-abi`. Заголовок — [`include/steer/plugin.h`](../include/steer/plugin.h).

Используйте `.so`, когда обработчики вида должны исполняться внутри демона. Для отдельного процесса см. [steer-api](steer-api.md). Ошибка библиотеки может остановить `steerd`.

## Загрузчик

В Steer 2.7.2 загрузчик входит в `steerd`. [Реализация](https://github.com/splify2/steer/blob/main/src/daemon/plugso.c) и [контракт загрузчика](https://github.com/splify2/steer/blob/main/src/daemon/plugso.h) определяют проверки перед `dlopen` и обработку сбоев. В статических сборках загрузка `.so` недоступна.

Плагин получает таблицу `struct steer_host_v1` в `init`. При линковке не добавляйте `libsteer*` в `DT_NEEDED`. Такую зависимость отвергают и `s2p lint`, и загрузчик. Для обновления библиотеки на musl перезапустите `steerd`.

### Экспорт плагина

Ровно один символ:

```c
const struct steer_plugin_v1 *steer_plugin_v1_entry(uint16_t host_major, uint16_t host_minor);
```

Всё остальное — скрыто: `-fvisibility=hidden` и файл версий `{ global: steer_plugin_v1_entry; local: *; }`.
Иначе символы плагина (или библиотек, которые он вкомпилировал) встали бы в одном адресном пространстве
с libsteer и `libsteer-wolfssl` и перехватывали бы их вызовы; musl версий символов не различает.

### Загрузка

1. Ядро сверяет `compat.steer-abi` манифеста со своим ABI (менеджер — ещё при установке).
2. Загрузчик проверяет ELF и зависимости `DT_NEEDED` до вызова `dlopen`.
3. `dlopen(<plugin>/<so.path>, RTLD_NOW | RTLD_LOCAL)`; `dlsym("steer_plugin_v1_entry")`; вызов с
   `STEER_ABI_MAJOR`, `STEER_ABI_MINOR` ядра.
4. Проверки ответа: `abi_major` равен ядерному, `abi_minor` не больше ядерного, `fingerprint` равен
   `STEER_ABI_FINGERPRINT` ядра (разрядность указателя, 64-битный `time_t`, порядок байт), `id` и
   `version` совпадают с манифестом. Не так — `.so` не используется, плагин `failed`: «warpbox.so
   собран для steer-abi 2.0, у ядра 1.3».
5. `init(host, &host_v1, why, n)` на цикле демона. Не 0 — плагин `failed` с причиной `why`.
6. Виды из `kinds` — в реестр (имена обязаны совпасть с `steer.kinds[].name` манифеста).

## Структуры

Полностью — в заголовке; здесь смысл.

### `struct steer_plugin_v1` — регистрация плагина

| Поле | Что |
|---|---|
| `size`, `abi_major`, `abi_minor`, `fingerprint` | с чем собран плагин |
| `id`, `version` | как в манифесте |
| `init`, `fini` | подъём на цикле демона; `fini` — только при остановке `steerd` |
| `kinds` | виды плагина, `NULL` в конце |
| `pre_apply` | хук pre-apply ([steer-api.md](steer-api.md), 3.4) вызовом функции |
| `on_event` | события сокета строкой JSON |
| `ctl` | свои команды сокета (`commands[].ctl` с `"prog": "so"`) |

### `struct steer_kind_v1` — вид

Соответствует `struct kind_ops` ядра (`steer/src/kinds/kind.h:131-210`) без внутренних типов:

| Поле | Как в ядре |
|---|---|
| `name`, `caps` | `kind_ops.name`, `caps` (`kind.h:132-133`); биты — те же номера, что `enum kind_cap` (`kind.h:40-67`) |
| `check` | `parse` + `check` (`kind.h:162-169`): ключи уже прошли схему манифеста |
| `emit` | `emit` (`kind.h:183`): правила — через `host->nft_rule(слот, текст)` |
| `health`, `revive` | `health`, `revive` (`kind.h:188-194`); имена для `revive` — заранее `host->resolve` |
| `apply_all`, `down_all` | `awg_apply_all`, `awg_down_all` — их сейчас зовёт `apply.c` напрямую (PLUGINS.md 7.2) |
| `status` | `status` (`kind.h:203`): не фрагмент с запятой, а JSON-объект, ядро кладёт его в `outputs.<имя>.plugin` |
| `expand` | хук разворота ([steer-api.md](steer-api.md), 3.3) |

### `struct steer_host_v1` — ядро для плагина

| Группа | Функции | Зачем |
|---|---|---|
| версии | `core_version`, `api_version` | журнал, решения о поведении |
| журнал | `log`, `vlog` | строки с приставкой `steer[<id>]` |
| память | `alloc`, `free` | ответы, которые освобождает ядро |
| спека | `out_by_name`, `out_count`, `out_at`, `out_name`, `out_kind`, `out_keys_json`, `out_conf_json`, `out_device`, `out_mark`, `out_table`, `out_owner` | только чтение; указатели живут до конца вызова |
| цикл | `watch_fd`, `unwatch_fd`, `timer`, `timer_cancel` | свои дескрипторы и таймеры на цикле демона (`steer/src/daemon/loop.c` однопоточный); свои потоки плагин может держать, но в ядро из них не звать |
| сеть | `sock_mark`, `resolve`, `http` | метка сокета по выходу (`out_underlay_mark`), разрешение имён рабочим потоком ядра (`steer/src/daemon/gaiw.c`), HTTPS ядра |
| nft | `nft_rule` | правило в цепочку слота `plugin_<id>_<слот>`; только из `emit` |
| события | `emit` | событие подписчикам сокета |
| ресурсы | `resource` | выданные метки, очереди, порты, таблицы ([steer-api.md](steer-api.md), 6) |
| status | `set_status` | поля выхода в `status` |
| сторож | `wake_watch`, `member_verdict` | внеочередной проход; приговор члену (как событие `member`) |
| каталоги | `plugin_dir`, `conf_dir`, `state_dir` | |

## Общие библиотеки протоколов

В [индексе Steer](https://splify2.github.io/plugins/index.json) `net1` имеет тип `library`. Библиотека `libs2p-net.so.1` содержит стек TUN, транспорты и код протоколов TLS и QUIC. В версии 2.7.2 плагины `vless`, `hysteria2`, `proxy`, `xsteer` и `warpbox` требуют `"net1": "^1.18.0"` в `requires.plugins`. Для поиска библиотеки используется `DT_RUNPATH=$ORIGIN/../../net1/lib`.

Общие библиотеки wolfSSL и ngtcp2 поставляет `steer-core`. [Манифест net1 1.18.0](https://github.com/splify2/steer/blob/main/plugins/net1/plugin.json) требует `"steer-crypto": "^2.3"`. На роутере версию показывает поле `crypto` команды `steer version --json`. Совместимость с `steer-crypto` проверяется отдельно от ABI плагина.

### Что ядро даёт протоколу

Протокол — программа ([steer-api.md](steer-api.md)): ядро даёт не функции, а **данные и действия вокруг
процесса**:

| Нужно протоколу | Как даёт ядро |
|---|---|
| своя настройка и место в сети | файл `{conf}`: ключи, имя устройства, метка, таблица, IPv6, подложка (steer-api.md, 1.4) |
| сокеты к узлу не через свой же туннель | `sock_mark` и `sock_mark_required` в `{conf}`; помощник ставит `SO_MARK` сам (как `transport_set_sock_mark` сейчас) |
| TUN | помощник открывает `/dev/net/tun` сам (он root; `requires.kernel: ["/dev/net/tun"]`). На платформе без `/dev/net/tun` ядро передаёт готовый дескриптор в `STEER_TUN_FD` (зарезервировано в API 1.0; телефон — [open.md](open.md), О-13) |
| маршрут в устройство | событие `up` с `dev`: ядро привязывает маршрут выхода (`route_up`, `supd.c:244`) |
| перехват TCP | правило ядра по `tcp-redir` и порт `tcp_port` в `{conf}` |
| здоровье, перезапуск, журнал | супервизор, evline, stderr |
| TLS, QUIC, стек | `net1` |

`.so`-плагину то же самое приходит функциями `host_v1` (`sock_mark`, `resolve`, `http`, цикл событий).

## Совместимость

- **minor добавляет, major ломает.** Новое поле — только в конец структуры, с ростом `abi_minor`.
  Каждая сторона читает поле другой стороны, только если `size` его покрывает (`STEER_HAS`). Ядро ABI
  `1.y` загружает плагин `1.x` при `x ≤ y`.
- Смысл существующей функции в пределах major не меняется; функцию, которую надо изменить, заменяет
  новая в конце (`…_2`), старая остаётся.
- Удаление поля или несовместимое изменение типа, порядка и смысла требует новой major-версии.
- `steer-abi` и `steer-api` растут независимо: `.so` описывает свой манифест тем же `plugin.json` и
  подстановками. Плагин с `so` объявляет `steer-abi`; ось `steer-api` ему нужна, только если у него есть и
  программы, подкоманды, службы, хуки или файлы nft (`s2p lint` сверяет).
- `s2p lint` проверяет совместимость указанной лицензии `.so` с GPL-3.0.

## Поведение при падении

Загрузчик отмечает ID плагина и время входа в его функцию. При фатальном сигнале или превышении лимита 5 секунд запись о сбое попадает в `<state>/plugin/so.crash`. После трёх падений за 10 минут демон перестаёт загружать библиотеку. Проверьте `plugins_so` в `steer status`. После устранения причины включите плагин командой `steer plugin enable <id>`.

## Сборка

`s2p build` (SDK) по шагу `cc` из `s2p.json` проекта вызывает `s2p cc --kind so`, и тот собирает `.so`
через Zig под архитектуры, перечисленные в `plugin.json`, с
`-fPIC -fvisibility=hidden -Wl,--version-script=<экспорт> -Wl,-z,defs -Wl,-soname,<имя файла>`; файл версий
`{ global: steer_plugin_v1_entry; local: *; }` SDK пишет сам. Загрузчик из `interp_of` (`arches.sh:22-32`)
ставится у программ, а не у `.so`. Проверка готового `.so` — `s2p lint`: машина и разрядность ELF под
архитектуру архива, ровно один экспорт `steer_plugin_v1_entry`, нет `DT_NEEDED` на `libsteer*`, нет
неразрешённых символов `steer_*`.

Доступные цели показывает `s2p arches`. [Стенд SDK](../tests/run.sh) проверяет ELF, экспорт и повторяемость сборки. [Пример проекта](../templates/so).
