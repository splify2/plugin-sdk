# Перевод

Перевод прежней панели. В `i18n/host/de.json` хранится словарь строк с ключами вида `раздел.имя` и подстановками `{0}`, `{1}`.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugin-sdk/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Шаблон использует `host-api` 1.0 прежней панели. Совместимость со SteerUI не подтверждена. Ключ создайте один раз вне каталога плагина.

```sh
s2p keygen -o ../lang-de-dev
s2p lint .
s2p build . --key ../lang-de-dev.sec
```

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugin-sdk/issues) приложите вывод `s2p version` и текст ошибки сборки.

[CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Донаты в криптовалюте](https://github.com/splify2/plugin-sdk#поддержать-проект)

## Проверка архива

```sh
s2p verify dist/lang-de-26.11.0-all.s2p --pub ../lang-de-dev.pub
```

## Файлы плагина

Для другого языка создайте проект через `s2p new lang ../lang-fr --name Français`. Версию словаря хоста задаёт поле `host` в `i18n.host`.

[Руководство по разработке](https://github.com/splify2/plugin-sdk/blob/main/docs/guide.md) · [Формат манифеста](https://github.com/splify2/plugin-sdk/blob/main/docs/manifest.md)

## Лицензия

В `plugin.json` шаблона указана `MIT`.
