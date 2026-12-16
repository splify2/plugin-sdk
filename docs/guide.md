# Как написать плагин Steer

## 1. Выбор шаблона

| Шаблон | Когда использовать | Что собирается |
|---|---|---|
| `helper` | Вид выхода, служба или подкоманда `steer` | Программа на C, отдельный процесс |
| `so` | Для вызова `emit` или `health` внутри `steerd` | Библиотека с [ABI v1](steer-abi.md) |
| `ui` | Карточка плагина в прежней панели | Модуль Vite и CSS |
| `theme` | Цвета прежней панели | JSON с переменными темы |
| `lang` | Перевод прежней панели | Словарь строк |

Начните с `helper`. Процесс плагина запускает и перезапускает `steerd`. Ошибка в `.so` может остановить сам демон.
Шаблоны `ui`, `theme` и `lang` используют [host API](host-api.md) прежней панели. Их совместимость со SteerUI не подтверждена.

## 2. Установка SDK

Для `s2p` нужен Go 1.21 или новее. Для C нужен Zig 0.13 в `PATH` или `S2P_ZIG`. Если локального Zig нет, `s2p` проверяет Docker-образ `steer-builder:wolfssl`. Имя образа можно изменить в `S2P_BUILDER_IMAGE`.

```sh
git clone https://github.com/splify2/plugin-sdk
cd plugin-sdk
sh build.sh
export SDK="$PWD"
export PATH="$SDK/bin:$PATH"
s2p version
s2p arches
cd ..
```

## 3. Заготовка, ключ, сборка

Рядом с каталогом `plugin-sdk` создайте проект и отдельную пару ключей. Имя каталога плагина задаёт `id`. Для другого ID используйте `--id`.

```sh
s2p new helper ./myplug
s2p lint ./myplug
s2p keygen -o dev
cd myplug
s2p build . --arch x86_64 --key ../dev.sec
s2p verify dist/myplug-0.1.0-x86_64.s2p --pub ../dev.pub
```

Создавайте ключ один раз. Повторный `keygen` с тем же именем заменяет файлы. Храните `dev.sec` вне плагина и Git. Файл `dev.pub` нужен для проверки подписи.

Команда `build` читает [манифест](manifest.md), выполняет шаги `s2p.json`, проверяет результат и формирует [архив](s2p.md) с `MANIFEST` и `MANIFEST.sig`. Без `--arch` она собирает все архитектуры из `plugin.json`.

Проверьте состав командой `tar -tzf dist/myplug-0.1.0-x86_64.s2p`. Правила `.gitignore` сборщик не применяет. Стандартные исключения заданы в [project.go](../cmd/s2p/project.go) и включают `src/`, `ui-src/`, `dist/`, `node_modules/`, `README.md` и `s2p.json`. Дополнительные пути задайте через `exclude`. Из файла с правом исполнения получается `0755`, из остальных `0644`.

Для проверки на собственном роутере соберите тестовую копию отдельно от подписанных архивов.

```sh
s2p build . --arch x86_64 --unsigned -o ../local
```

Скопируйте архив из `../local` в `/tmp` на роутере нужной архитектуры. Выполните `steer plugin install --file /tmp/myplug-0.1.0-x86_64.s2p --unsigned` и `steer plugin status myplug`. Для публикации используйте только подписанные архивы из `dist`.

### `s2p.json`

Файл SDK, в архив не попадает:

```json
{
  "cc": [
    { "kind": "helper", "out": "bin/myplug", "src": ["src/main.c"], "evline": true,
      "requires": ["net1"], "link": ["vendor/libs2p-net.so.1"],
      "defs": ["PLUGIN_ID=\"{id}\"", "PLUGIN_VERSION=\"{version}\""] }
  ],
  "ui": { "dir": ".", "cmd": ["npm", "run", "build"], "out": "ui" },
  "exclude": ["docs"]
}
```

`cc[].kind` — `helper` (статическая программа musl) или `so`; `evline` добавляет библиотеку событий SDK;
`requires` и `link` — для зависимости от плагина-библиотеки (раздел 5); `{id}` и `{version}` в `defs`
подставляются из `plugin.json`, чтобы версия не жила в двух местах. `ui.cmd` получает каталог результата в
`S2P_UI_OUT`; всё, что он туда положит, ляжет в архив под `ui.out`.

## 4. Минимальный манифест

```json
{
  "schema": 1,
  "id": "myplug",
  "version": "0.1.0",
  "name": "Мой плагин",
  "license": "MIT",
  "compat": { "steer-api": "^1.0" },
  "arch": ["x86_64", "aarch64_cortex-a53"],
  "steer": { "commands": [ { "name": "myplug-hello", "prog": "bin/myplug" } ] }
}
```

- **`compat`** — только оси, которые вы используете: `steer-api` (программы, хуки, подкоманды, nft),
  `steer-abi` (`.so`), `host-api` (интерфейс, темы, переводы). Диапазон в синтаксисе npm; minor
  добавляет, major ломает. Ядро или панель с меньшей версией плагин не поставит и назовёт числа.
- **`arch`** — `"all"` (нет машинного кода) или список пакетных архитектур OpenWrt; `s2p arches` выводит 12 целей. В шаблонах `helper` и `so` их 11. Для `arm_cortex-a7` добавьте это имя в `arch` до сборки. Один `.s2p` — одна архитектура.
- **`permissions`** — что плагин делает; права сверяет `s2p lint`: файлы nft требуют `nft`, `pre_apply` и
  `expand` — `spec.transform`, `steer.so` — `so`, `requires.system` — `system-packages`, каждый путь `keep` —
  `fs:<путь>`. У официального и стороннего репозитория права одинаковы: подпись — доверие автору, а не
  песочница.
- **Имена глобальны**: `id`, виды, подкоманды и службы занимают одно пространство на роутере. Подкоманды
  ядра (`apply`, `status`, `plugin` …) заняты.
- **Версии осей.** SDK 1.6.0 говорит `steer-api` 1.5, `steer-abi` 1.0, `host-api` 1.0, `splify2-api` 1.3
  (`s2p` держит их в одном месте, строки — в `tests/compat/matrix.json`). Пишите самую раннюю ось, которой
  хватает: `^1.0`, а если нужно новое — его версию (`steer.links` — `^1.3`, `splify2.luci.interface` — `splify2-api ^1.1`).
- **Тексты для человека** — состояние и действие, без технических пояснений. Переводы — `i18n/<язык>.json`,
  ключи `plugin.name`, `plugin.description`, `command.<имя>.help`, `kind.<имя>.label`.

## 5. Программа-помощник

Шаблон `helper`. Ядро запускает программу по `steer.kinds[].helper` на каждый выход вида (или по
`steer.services[]` один раз на роутер), со словами из `argv` манифеста и подстановками `{out}`, `{conf}`,
`{mark}`, `{queue0}` и другими ([steer-api.md](steer-api.md), раздел 1.3).

Правила:

1. **Первым событием — `hello`** с `api`, версией плагина и id; иначе ядро погасит процесс.
2. Дальше — `up` (выход готов; `watch: 1` — помощник сам судит о здоровье) и `down` с причиной для
   человека. События — по одной строке JSON в дескриптор `STEER_EVENT_FD` (3); для этого `libs2p-evline`
   (`include/s2p/evline.h`, ключ `evline` в `s2p.json`).
3. Всё, что нужно знать о выходе, лежит в файле `{conf}` (ключи вида, устройство, метка, таблица, метка
   сокетов). Спеку помощник не читает.
4. Код `0` — удача, `2` — отказ, причина — последняя непустая строка stderr; stderr идёт в журнал ядра.
5. На `SIGTERM` выйти; при гибели `steerd` приходит `SIGTERM` по `PR_SET_PDEATHSIG`.

Схема ключей вида (`kinds/<вид>.schema.json`) — подмножество JSON Schema ([manifest.md](manifest.md), «Ключи
вида»); `x-secret: true` прячет значение из `status` и журнала, `x-path` разворачивает путь.

**Библиотеки.** Стек туннелей и TLS живут в плагине-библиотеке `net1`, одной на роутер. Программа, которая
её использует, пишет `"requires": {"plugins": {"net1": "^1.18.0"}}` и собирается с `requires: ["net1"]` и
`link: ["…/libs2p-net.so.1"]` в `s2p.json`: загрузчик musl и `RUNPATH $ORIGIN/../../net1/lib` ставит
`s2p cc`. `s2p lint` проверяет связку `libs2p-<имя>.so.<N>` ↔ плагин `<имя><N>` и `RUNPATH`.

## 6. `.so` в `steerd`

Шаблон `so`. Подключайте `steer/plugin.h` (он вшит в `s2p`) и экспортируйте ровно один символ
`steer_plugin_v1_entry`; всё нужное от ядра приходит таблицей `steer_host_v1` в `init`. Следствия:

- с `libsteer*` не связываться (`s2p lint` отвергает `DT_NEEDED`);
- функции не блокируют: сеть и имена — через `host->http`, `host->resolve`, дескрипторы — через цикл
  демона;
- падение `.so` роняет `steerd`: три падения за десять минут — плагин отключён;
- обновление `.so` — только перезапуском службы `steer` (musl не выгружает библиотеки);
- лицензия совместима с GPL-3.0 ядра; закрытому плагину — только программа;
- манифест: `steer.so.path`, `compat.steer-abi`, право `so`, `license`.

`s2p cc --kind so` собирает с `-fPIC -fvisibility=hidden -Wl,-z,defs`, файлом версий и SONAME по имени
файла. Проверка: `file` показывает разделяемую библиотеку нужной архитектуры, `readelf --dyn-syms` — один
экспорт.

## 7. Интерфейс прежней панели

Команды выполняются из каталога, где лежат `plugin-sdk` и `myplug`. Сначала соберите локальный пакет `@splify2/plugin-api`. Понадобятся Node.js и npm.

```sh
(cd "$SDK/packages/plugin-api" && npm ci && npm run build)
s2p new ui ./myui
cd myui
npm install -D "$SDK/packages/plugin-api"
npm run check
s2p build . --key ../dev.sec
```

Панель вызывает `activate(host)` из `ui/index.js`. Для карточки используйте `host.slots.pluginSettings`. Файл `vite.config.ts` в шаблоне подключает плагин Vite.

`vite.config.ts`

```ts
import { defineConfig } from 'vite'
import { splify2Plugin } from '@splify2/plugin-api/vite'
export default defineConfig({ plugins: [splify2Plugin()] })
```

- **Один preact на всех**: `splify2Plugin()` подменяет `preact`, `preact/hooks`, `preact/jsx-runtime`,
  `react`, `react-dom` прокладкой на `globalThis.__splify2_host.preact`. `s2p lint` не пропускает модуль с
  отдельным `import` из `preact`.
- **Манифест**: `ui.entry` и `ui.css` (`ui/index.js`, `ui/style.css`), `compat.host-api`. Стили панели живут
  в shadow root: CSS плагина — только через `ui.css` или `host.styles`; цвета — переменные темы.
- **rpc**: методы объявляются в `rpc.methods` (`access: read|write`), обработчик — программа или скрипт:
  `<prog> <метод>`, параметры — JSON в stdin, ответ — JSON в stdout, код 0. Вызов — `host.rpc.call`.
- **Строки**: `host.i18n.t('ключ')` из `i18n/<язык>.json`; нет в языке человека — `ru`, нет и там — ключ.

`s2p build` запускает `ui.cmd` один раз и кладёт результат в каждый архив.

## 8. Тема и перевод

**Тема** (`theme`): `type: theme`, `arch: all`, файл `themes/<имя>.json` — `{"name", "light", "dark"?}` из
переменных `--sp-*` и `--an-*`. Кода нет; `--sp-bleed`, `--sp-inset-l`, `--sp-inset-r` ставит панель.

**Перевод** (`lang`): `type: language`, `id` — `lang-<код>`, словарь панели — `i18n/host/<код>.json`
(плоский объект «`раздел.имя` → строка», подстановки `{0}`); `i18n.host.<код>.host` — каким версиям словаря
панели он подходит. `s2p new lang ./lang-fr --name Français` переименует файлы и подставит код.

## 9. Что проверяет `s2p lint`

| Что | Примеры отказов |
|---|---|
| схема `plugin.json` | нет `compat`, неизвестное значение, `..` в пути |
| файлы | программа из манифеста не найдена или не исполняемая; пропавший словарь, тема, схема ключей |
| права | nft, `spec.transform`, `so`, `keep` без нужного права |
| совместимость | диапазон не разбирается; вид без оси `steer-api`; `.so` без `steer-abi`; ui без `host-api` |
| подстановки | неизвестная `{…}`; `{queue1}` при `resources.queues: 1` |
| nft | на верхнем уровне не `set`, `map`, `chain <слот>`; неизвестный слот |
| типы | `library` без `libs` и id без major; `theme` с кодом; `language` без `i18n.host` |
| тексты | предупреждение о технических словах в словарях (JSON, stderr, socket, 0x…) |
| машинный код | ELF не той архитектуры; не тот загрузчик; машинный код при `arch: all`; `DT_NEEDED libsteer*`; `libs2p-*` без зависимости или `RUNPATH`; лишний экспорт `.so`; лицензия `.so` несовместима с GPL |
| интерфейс | отдельный `import` preact; нет `activate` (предупреждение) |
| граница API | в программах плагина — пути, файлы, переменные и функции каркаса вместо служб хоста ([splify2-api.md](splify2-api.md), раздел 9): предупреждение, с `--official` — отказ |

`s2p lint` понимает каталог проекта, готовый `.s2p` и одиночный `plugin.json` (только схема). `--strict` —
предупреждения тоже отказ; `--official` — плагин официального репозитория: обращение к внутренностям каркаса
(граница API) тоже отказ.

## 10. Подпись, ключи, выпуск

`s2p` использует Ed25519 в формате usign. Ключи `.sec` хранятся без пароля. Номер ключа содержит 16 знаков hex. Для смены ключа добавьте вторую подпись через `s2p sign` с `--add` или передайте два параметра `--key` при сборке.

Из каталога `myplug` соберите [индекс](index.md). В примере архив и индекс подписаны одним ключом. Замените адрес зеркала на свой.

```sh
s2p index dist -o ../repo --repo mine --name "Мои плагины" --mirror https://example.org/plugins/ --pub ../dev.pub --key ../dev.sec --expires 30d
s2p verify ../repo/index.json --pub ../dev.pub --base ../repo
```

Проверка с `--base` сверяет размеры и SHA-256 всех указанных файлов. На HTTPS-сервер загрузите только содержимое `../repo/`. Переподпишите индекс до `expires`.

Для подключения каталога скопируйте `dev.pub` в `/tmp/dev.pub` на роутере. Подставьте URL каталога и номер ключа из вывода `s2p keygen` вместо `KEY_ID`. Менеджер добавит `index.json` и `index.json.sig` к URL сам.

```sh
steer plugin repo add https://example.org/plugins/ KEY_ID --key-file /tmp/dev.pub
steer plugin repo list
```

## 11. Тест совместимости

На Linux x86_64 вернитесь в каталог `myplug`. Распакуйте архив из `dist` и запустите тест совместимости.

```sh
mkdir ../unpacked
tar -xzf dist/myplug-0.1.0-x86_64.s2p -C ../unpacked
sh "$SDK/tests/compat/run.sh" --steer ../unpacked
```

Заглушка `tests/compat/steer-2.1` проверяет `steer-api` до 1.5, в том числе первое событие `hello`. В [Steer 2.7.2](https://github.com/splify2/steer/blob/main/src/cli/cli.h) поле `api` равно 1.7. Для проверки новых функций используйте соответствующую версию ядра.

Для прежней панели выполните из корня SDK `sh tests/compat/run.sh examples/splify2-hooks 1.3`. Версии заглушек перечислены в [матрице](../tests/compat/matrix.json).

## 12. Стенд

Из корня SDK выполните `go test ./...` и `sh tests/run.sh`. Стенд проверяет манифесты, сборку, подписи и индекс. `NO_UI=1` пропускает тесты с npm. Для C по умолчанию выбраны `x86_64`, `aarch64_cortex-a53`, `arm_cortex-a9` и `mipsel_24kc`.

В SDK 1.6.0 проверка `s2p cc --arch all` в `tests/run.sh` ожидает 11 файлов. Список `s2p arches` уже содержит 12 целей, включая `arm_cortex-a7`.

## Частые отказы

| Сообщение | Причина |
|---|---|
| `нужен --key … (или --unsigned)` | `build` без ключа |
| `такого ключа среди доверенных нет` | `verify` без `--pub` ключа, которым подписан архив |
| `…не сходится — файл изменён или подпись испорчена` | `MANIFEST.sig` не от этого `MANIFEST` |
| `zig не найден, а образа … нет` | нет компилятора для C: поставьте zig 0.13 или соберите образ steer-builder |
| `DT_NEEDED libsteer…` | `.so` связан с библиотекой ядра: берите всё из таблицы `host_v1` |
| `путь …: содержит ..` | в архиве путь выводит из каталога плагина |
| `файла … нет в плагине` | путь в манифесте не существует (и `s2p.json` его не создаёт) |
