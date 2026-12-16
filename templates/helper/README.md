# Программа для Steer

Программа на C обслуживает выход `example`. Демон `steerd` запускает отдельный процесс для каждого выхода.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugin-sdk/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Для C нужен Zig 0.13. Архитектуру выберите из `arch` в `plugin.json`. Ключ создайте один раз вне каталога плагина.

```sh
s2p keygen -o ../example-helper-dev
s2p lint .
s2p build . --arch x86_64 --key ../example-helper-dev.sec
```

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugin-sdk/issues) приложите вывод `s2p version` и текст ошибки сборки.

[CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Донаты в криптовалюте](https://github.com/splify2/plugin-sdk#поддержать-проект)

## Проверка архива

```sh
s2p verify dist/example-helper-0.1.0-x86_64.s2p --pub ../example-helper-dev.pub
```

## Файлы плагина

`src/main.c` отправляет события `evline`. Файл `kinds/example.schema.json` задаёт поля выхода. В `s2p.json` описаны параметры компиляции.

[Руководство по разработке](https://github.com/splify2/plugin-sdk/blob/main/docs/guide.md) · [Формат манифеста](https://github.com/splify2/plugin-sdk/blob/main/docs/manifest.md)

## Лицензия

В `plugin.json` шаблона указана `MIT`.
