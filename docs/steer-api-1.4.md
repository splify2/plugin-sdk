# steer-api 1.4 — что добавлено к 1.3

Параметры платформы `steer.platform`. Если плагин использует эти возможности, укажите `"steer-api": "^1.4"` в `compat`. Проверьте поле `api` команды `steer version --json` на целевом роутере. [Основной контракт](steer-api.md).

[`box-connector`](../examples/box-connector/plugin.json) здесь служит примером манифеста. В [индексе плагинов Steer](https://splify2.github.io/plugins/index.json) такого пакета нет.

## Настройки платформы: `steer.platform`

```json
"steer": {
  "platform": { "mark_field": "0x000000ff", "rule_pref": 100, "mark_restore": true, "router_self": true }
}
```

| Ключ | Тип | Что | Переменная ядра |
|---|---|---|---|
| `mark_field` | строка | поле метки steer: биты подряд, не больше 16 | `STEER_MARK_FIELD` |
| `rule_pref` | число 1–32765 | приоритет `ip rule` выходов steer | `STEER_RULE_PREF` |
| `mark_restore` | да/нет | вернуть решение steer пакету, чью метку чужая цепочка переписала целиком (`prerouting_restore`, dstnat + 10) | `STEER_MARK_RESTORE` |
| `router_self` | да/нет | трафик самого роутера к адресам из списков — по тем же правилам, что LAN | `STEER_ROUTER_SELF` |

Как ведёт менеджер (steer `src/pluginmgr/pminst.c`, «steer.platform»; `src/platform/platform.c`, `plat_setting`):

- **Файл.** При установке, обновлении, снятии, включении и выключении плагина менеджер собирает ключи всех
  **включённых** плагинов в `/etc/steer/plugins/platform.env` строками `ПЕРЕМЕННАЯ=значение`. Никто не просит —
  файла нет.
- **Кто читает.** Каждый процесс ядра — `steerd`, `steer apply`, `status`, `check`: одно поле метки у всех.
  Переменная окружения сильнее файла (стенды, ручной запуск).
- **Смена.** Поле метки процесс ядра берёт при старте, поэтому смена файла поднимает службу ядра заново
  (`/etc/init.d/steer restart`).
- **Два плагина.** Разные значения одного ключа — действует плагин, стоявший раньше; второй ставится с
  предупреждением, которое называет обоих и оба значения.
- **API ниже 1.4** поле не знает, поэтому плагин с `steer.platform` пишет `compat.steer-api: "^1.4"`
  (`s2p lint` отказывает при диапазоне, в который входит 1.3).

Образец — [`examples/box-connector`](../examples/box-connector/plugin.json).
