# Интерфейс на @splify2/plugin-api

Карточка для вкладки «Плагины» прежней панели. Модуль вызывает `rpc/hello` через `host.rpc.call` и регистрируется в `host.slots.pluginSettings`.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugin-sdk/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Шаблон использует `host-api` 1.0 прежней панели. Совместимость со SteerUI не подтверждена.

Для локальной сборки укажите абсолютный путь к клону SDK в `SDK`. Установите Node.js и npm.

```sh
(cd "$SDK/packages/plugin-api" && npm ci && npm run build)
npm install -D "$SDK/packages/plugin-api"
npm run check
```

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugin-sdk/issues) приложите вывод `s2p version` и текст ошибки сборки.

[CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Донаты в криптовалюте](https://github.com/splify2/plugin-sdk#поддержать-проект)

## Сборка

Создайте ключ один раз вне каталога плагина.

```sh
s2p keygen -o ../example-ui-dev
s2p lint .
s2p build . --key ../example-ui-dev.sec
s2p verify dist/example-ui-0.1.0-all.s2p --pub ../example-ui-dev.pub
```

## Файлы плагина

Исходники лежат в `ui-src/`, переводы в `i18n/`. При сборке `s2p` передаёт Vite каталог результата в `S2P_UI_OUT`. Интерфейс использует общий с панелью Preact.

[Руководство по разработке](https://github.com/splify2/plugin-sdk/blob/main/docs/guide.md) · [Формат манифеста](https://github.com/splify2/plugin-sdk/blob/main/docs/manifest.md)

## Лицензия

В `plugin.json` шаблона указана `MIT`.
