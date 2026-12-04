# @jobber-space/i18n-next

## 0.0.3

### Patch Changes

- e3647fd: `defineLocales({ localePrefix: 'as-needed' })`: the default locale's addresses have no prefix, as next-intl's `as-needed` (`/orders` and `/ro/orders`). The proxy rewrites such an address to the folder of the default locale when that is the locale it finds (the cookie, then `Accept-Language`), and redirects the default locale's prefix (`/en/orders`) to the address without it, with its cookie. `Link`, `redirect`, the router and `localizedPath` write the default locale's addresses without the prefix; `splitLocale` gives its `prefix` as `''`, and now the `locale` too. `localePrefix` is `always` by default: nothing changes for an app that doesn't set it.
- f87da76: `@jobber-space/i18n-next` re-exports the engine (`export * from '@jobber-space/i18n'`) and gives its command, `i18n-messages`: a package that owns texts and depends on `@jobber-space/i18n-next` alone compiles them and type-checks its keys without listing `@jobber-space/i18n` too, and takes `m`, `codeKey` and the rest from `@jobber-space/i18n-next`.
- 3861ba2: `createNavigation<AppRoutes>()` takes Next's generated routes as they are: the hrefs leave out `/[locale]` and a catch-all `[...rest]` themselves, so an app's `src/i18n/navigation.ts` no longer writes its own `WithoutLocale` type; pages under another folder name it, `createNavigation<AppRoutes, 'lang'>()`. `Href`, `LinkHref` and the new `Pathname` and `StaticPathname` are functions of the same routes (routes already without their locale still work, but a catch-all `[...x]` is now left out of them). `localPath(value, { except })` checks a sign-in's `?next=`: one leading `/`, on this origin once resolved, not `/api` or `/_next`, no locale and no `[`; every href, and so `redirect`, takes what it gives.
- e203c58: The package no longer ships its type tests (`src/*.check.ts` and their `dist/*.check.js`): nothing imported them, and an app's code doesn't change.
- 0e23483: `withI18n(config)` of `@jobber-space/i18n-next/plugin`, for the app's `next.config.ts`: it compiles the app's texts as `next build`, `next typegen` and `next dev` load the config (and again on every change in `next dev`), and adds the aliases to `src/i18n/locales.ts` and `src/i18n/request.ts`, the loader over the app's catalog and the installed packages whose texts it shows to `transpilePackages`. An app that takes it drops `i18n-messages` from its scripts, the two aliases and `@jobber-space/i18n/loader` from its config (a config that still names the loader fails: it would run twice).
- 3861ba2: `@jobber-space/i18n-next/registry` re-exports the engine's registry, and `withI18n` names this package to the loader (`packages`): a package that depends on `@jobber-space/i18n-next` and not on `@jobber-space/i18n` gets its texts, where its keys used to show as they are.
- 3861ba2: `defineRequestConfig` needs only the zones: `locale` defaults to the root param of the app's pages, read through `next/root-params` by a module `withI18n` writes when it finds the folder (`app/[locale]`, or another name with `withI18n`'s `localeParam`; an app without the folder gives its own `locale` and builds as before), `actionLocale` to the locale the proxy puts on the request (`x-locale`), and `translator` to `translatorFor` over the app's catalog, which `withI18n` now aliases as `@jobber-space/i18n-next/catalogs` (the app's `.i18n/catalogs/index.mjs`). An app's `src/i18n/request.ts` can drop the three and its `translator.ts`; one that gives them keeps working as before.
- Updated dependencies [3861ba2]
- Updated dependencies [0e23483]
- Updated dependencies [f87da76]
- Updated dependencies [eb6f866]
  - @jobber-space/i18n@0.0.7

## 0.0.2

### Patch Changes

- 88d36b0: Types are imported and exported apart from values. `@jobber-space/oxlint-plugin` gets `jobber-space/separate-type-exports` (in `recommended`): `export type { ButtonProps }` beside `export { Button }`, never `export { Button, type ButtonProps }`. `@jobber-space/config`'s base now holds the imports the same way, for every project (`import/consistent-type-specifier-style`, `typescript/consistent-type-imports` with separate type imports), as the kit did on its own. A project on these versions runs `oxlint --fix` once: both rules fix themselves, except an export with a comment among its names, which is split by hand. The kit's packages split their own exports; what they export is unchanged.
- Updated dependencies [88d36b0]
  - @jobber-space/i18n@0.0.6

## 0.0.1

### Patch Changes

- ebfbca1: A new package: `@jobber-space/i18n` in a Next.js app. The locale in every address and the proxy that answers for it, `LocaleProvider` and the hooks of client components (with a `react-server` build for shared components), the translator, formatter and time zones of server code, typed links and redirects, a language's name. The app gives its languages (`defineLocales`) and its request config (`defineRequestConfig`) by two aliases of its `next.config.ts`.
- Updated dependencies [862028c]
  - @jobber-space/i18n@0.0.5
