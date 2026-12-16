# Тема

Тема прежней панели задаёт значения переменных `--sp-*` и `--an-*` в `themes/dusk.json`.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugin-sdk/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Шаблон использует `host-api` 1.0 прежней панели. Совместимость со SteerUI не подтверждена. Ключ создайте один раз вне каталога плагина.

```sh
s2p keygen -o ../example-theme-dev
s2p lint .
s2p build . --key ../example-theme-dev.sec
```

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugin-sdk/issues) приложите вывод `s2p version` и текст ошибки сборки.

[CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Донаты в криптовалюте](https://github.com/splify2/plugin-sdk#поддержать-проект)

## Проверка архива

```sh
s2p verify dist/example-theme-0.1.0-all.s2p --pub ../example-theme-dev.pub
```

## Файлы плагина

`--sp-bleed`, `--sp-inset-l` и `--sp-inset-r` задаёт панель. [Темы и host API](https://github.com/splify2/plugin-sdk/blob/main/docs/host-api.md).

[Руководство по разработке](https://github.com/splify2/plugin-sdk/blob/main/docs/guide.md) · [Формат манифеста](https://github.com/splify2/plugin-sdk/blob/main/docs/manifest.md)

## Лицензия

В `plugin.json` шаблона указана `MIT`.
