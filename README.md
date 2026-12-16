# SDK плагинов Steer

Утилита `s2p` проверяет манифесты, собирает и подписывает плагины Steer, создаёт индекс репозитория. Для сборки самой утилиты нужен Go 1.21 или новее.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugin-sdk/issues) · [CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Криптовалюта](#поддержать-проект)

## Быстрый старт

Создайте плагин из шаблона `helper`. Для проверки манифеста достаточно Go. Для сборки C установите Zig 0.13 в `PATH` или задайте путь к нему в `S2P_ZIG`.

```sh
git clone https://github.com/splify2/plugin-sdk
cd plugin-sdk
sh build.sh
export PATH="$PWD/bin:$PATH"
cd ..
s2p new helper ./myplug
s2p lint ./myplug
```

Соберите и проверьте архив для `x86_64`. Ключ создайте один раз **вне каталога плагина**. Файлы внутри `myplug` могут попасть в архив.

```sh
s2p keygen -o dev
cd myplug
s2p build . --arch x86_64 --key ../dev.sec
s2p verify dist/myplug-0.1.0-x86_64.s2p --pub ../dev.pub
```

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugin-sdk/issues) укажите вывод `s2p version`, шаблон, команду и текст ошибки. Приложите минимальный `plugin.json`.

## Поддержать проект

[CloudTips](https://pay.cloudtips.ru/p/fb925110)

<details>
<summary>Донаты в криптовалюте</summary>

**Bitcoin (BTC)**

`bc1q0d2j8zgrfnr33j83y9hza3mk0py8xtpzg5wxxv`

<img src="docs/img/donate-btc.png" width="144" alt="QR для Bitcoin (BTC)">

**TON и USDT в сети TON**

`UQA_zsyjS1uVC4r0aGfCiY6skZvMsqeeUb7K425eq42KYVai`

<img src="docs/img/donate-ton.png" width="144" alt="QR для TON и USDT в сети TON">

В кошельке выберите Toncoin (TON) или USDT. Отправляйте USDT только в сети TON. Ethereum и Tron для этого адреса не подходят.

**Только ETH в сети Ethereum**

`0xD6dc71Eba770A4527a94FBa9D369cf6f2B2CFB15`

<img src="docs/img/donate-eth.png" width="144" alt="QR для ETH в сети Ethereum">

</details>

## Выбор шаблона

- `helper` запускает отдельную программу под управлением `steerd`. Для библиотеки внутри процесса демона есть `s2p new so ./myso`. Вместо локального Zig можно использовать Docker с образом `steer-builder:wolfssl`.
- `ui`, `lang` и `theme` относятся к интерфейсу прежней панели. Контракты `splify2-api` и `host-api` не подтверждают совместимость со SteerUI.
- На роутере выполните `steer version --json`. Сопоставьте `api` и `abi` с требованиями `compat`. У Steer 2.7.2 это 1.7 и 1.0. SDK 1.6.0 описывает `steer-api` до [1.5](docs/steer-api-1.5.md).

## Установка на тестовый роутер

Для локальной проверки без публикации соберите `s2p build . --arch x86_64 --unsigned -o ../local`. Замените `x86_64` на архитектуру из `s2p arches` и `plugin.json`, соответствующую `DISTRIB_ARCH` роутера. Скопируйте файл из `../local` в `/tmp`. На роутере с `steer-core` выполните

```sh
steer plugin install --file /tmp/myplug-0.1.0-x86_64.s2p --unsigned
steer plugin status myplug
```

Используйте `--unsigned` только для своей тестовой сборки. Для распространения [подпишите архив и индекс](docs/guide.md#10-подпись-ключи-выпуск).

## Документация

- [От шаблона до релиза](docs/guide.md) · [Манифест](docs/manifest.md) · [Формат .s2p](docs/s2p.md) · [Индекс](docs/index.md)
- [API ядра](docs/steer-api.md) · [ABI](docs/steer-abi.md) · [Коды ошибок](docs/steer-errors.md) · [Конфигурация Steer](https://github.com/splify2/steer/blob/main/docs/spec-v2.md)
- [API прежней панели](docs/splify2-api.md) · [Host API](docs/host-api.md) · [Типы TypeScript](packages/plugin-api)
- [Схема манифеста](schema/plugin.schema.json) · [Схема индекса](schema/index.schema.json) · [Шаблоны](templates) · [Примеры](examples)

## Для разработчиков

`go test ./...` проверяет Go-код. [tests/run.sh](tests/run.sh) проверяет сборку архивов, подписи и индекс. `NO_UI=1 sh tests/run.sh` пропускает сборку UI. [Открытые вопросы](docs/open.md) и [черновик контракта](docs/provider-v1-draft.md) описывают работу над SDK.

## Лицензия

[MIT](LICENSE).
