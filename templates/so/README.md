# Библиотека для steerd

Библиотека реализует вид выхода внутри процесса `steerd` по `steer-abi` v1. Сбой в её коде может остановить демон.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugin-sdk/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Быстрый старт

Для C нужен Zig 0.13. Архитектуру выберите из `arch` в `plugin.json`. Ключ создайте один раз вне каталога плагина.

```sh
s2p keygen -o ../example-so-dev
s2p lint .
s2p build . --arch aarch64_cortex-a53 --key ../example-so-dev.sec
```

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugin-sdk/issues) приложите вывод `s2p version` и текст ошибки сборки.

[CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Донаты в криптовалюте](https://github.com/splify2/plugin-sdk#поддержать-проект)

## Проверка архива

```sh
s2p verify dist/example-so-0.1.0-aarch64_cortex-a53.s2p --pub ../example-so-dev.pub
```

## Файлы плагина

`s2p lint` проверяет архитектуру ELF, единственный экспорт `steer_plugin_v1_entry` и отсутствие `DT_NEEDED` на `libsteer*`. [Контракт ABI](https://github.com/splify2/plugin-sdk/blob/main/docs/steer-abi.md).

[Руководство по разработке](https://github.com/splify2/plugin-sdk/blob/main/docs/guide.md) · [Формат манифеста](https://github.com/splify2/plugin-sdk/blob/main/docs/manifest.md)

## Лицензия

В `plugin.json` шаблона указана `GPL-3.0-or-later`.
