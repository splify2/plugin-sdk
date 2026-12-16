# @splify2/plugin-api

Типы TypeScript и плагин Vite для [прежней панели](https://github.com/splify2/splify2). Пакет версии 1.0.0 соответствует `host-api` 1.0.0. Совместимость со SteerUI не подтверждена.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugin-sdk/issues) · [Поддержать проект](https://pay.cloudtips.ru/p/fb925110)

## Локальная сборка

В каталоге `packages/plugin-api` выполните

```sh
npm ci
npm run build
npm test
```

В манифесте плагина укажите `"compat": {"host-api": "^1.0"}`. [Контракт host API](https://github.com/splify2/plugin-sdk/blob/main/docs/host-api.md) · [Подключение пакета](https://github.com/splify2/plugin-sdk/blob/main/docs/guide.md).

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugin-sdk/issues) укажите версии Node.js, npm и пакета, приложите текст ошибки.

[CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Донаты в криптовалюте](https://github.com/splify2/plugin-sdk#поддержать-проект)

## Модуль плагина

```ts
import type { PluginModule } from '@splify2/plugin-api'

const plugin: PluginModule = {
  activate(host) {
    const { h } = host.preact
    host.slots.pluginSettings({
      summary: () => ({ text: host.i18n.t('summary.on'), tone: 'ok' }),
      render: ctx => h('div', null, host.i18n.t('title')),
    })
  },
}
export default plugin
```

`host` приходит в `activate`: `rpc` (методы плагина), `core` (живые данные, спека, события), `slots`, `ui`
(компоненты панели), `i18n`, `themes`, `nav`, `prefs`. Регистрации снимаются сами при отключении плагина.

## Сборка на vite

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { splify2Plugin } from '@splify2/plugin-api/vite'

export default defineConfig({ plugins: [splify2Plugin()] })
```

`splify2Plugin()` собирает один ES-модуль `index.js` (и `style.css`, если он есть) в каталог из `S2P_UI_OUT`
(его задаёт `s2p build`), а `preact`, `preact/hooks`, `preact/jsx-runtime`, `react`, `react-dom` подменяет
прокладкой на `globalThis.__splify2_host.preact`. Своя копия preact сломала бы хуки панели.
`s2p lint` отвергает модуль, который тянет preact отдельным `import`.

Для JSX в `tsconfig.json`: `"jsx": "react-jsx", "jsxImportSource": "preact"`.

## Что в пакете

| Файл | Что |
|---|---|
| `index.d.ts` | типы host API: `PluginModule`, `Host`, слоты, компоненты, `Live`, `SpecV2` |
| `index.js` | `HOST_API_VERSION` |
| `vite.js`, `vite.d.ts` | `splify2Plugin()` и исходники прокладок `shims` |

## Лицензия

[MIT](LICENSE).
