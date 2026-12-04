# @jobber-space/i18n

## 0.0.7

### Patch Changes

- 3861ba2: `i18n-messages` (and `withI18n` of `@jobber-space/i18n-next`) writes one more file into an app's catalog, `.i18n/catalogs/index.mjs`: every locale's catalog under its code, `{ de, fr }`, the JSON imported with its type. Nothing else it writes changes; an app's `.i18n/` is not in git, so a project has nothing to commit.
- 0e23483: The compiler of texts is a module too, `@jobber-space/i18n/compiler`: `compileMessages({ root, workspace })`, `watchMessages(…)` and `describeOwner(root)`, what `i18n-messages` runs, for a script or a bundler's config. `i18n-messages` writes the same files as before; with `--watch` it also watches the texts of the workspace's packages an app joins into its catalog, not only the app's own.
  
  A project of one package whose `pnpm-workspace.yaml` lists no packages (only pnpm's settings, such as `overrides`) is that package, as without the file: it had no owner of texts, and `i18n-messages` failed with "owns no texts and joins none".
- f87da76: What `i18n-messages` writes changes for a package that owns texts, depends on `@jobber-space/i18n-next` and not on `@jobber-space/i18n`, and takes its locales from no package that stands for the engine: its `src/generated/values.ts` adds the keys to `@jobber-space/i18n-next` (`declare module '@jobber-space/i18n-next'`), which re-exports the engine, where it named `@jobber-space/i18n`, which didn't resolve there. An app in that case gets the same change. Every other package writes what it did.
- eb6f866: `watchMessages` (and `i18n-messages --watch`, `withI18n` under `next dev`) starts watching the texts before its first compile: a text saved while that compile ran was not compiled until the next change. What it writes is the same.

## 0.0.6

### Patch Changes

- 88d36b0: Types are imported and exported apart from values. `@jobber-space/oxlint-plugin` gets `jobber-space/separate-type-exports` (in `recommended`): `export type { ButtonProps }` beside `export { Button }`, never `export { Button, type ButtonProps }`. `@jobber-space/config`'s base now holds the imports the same way, for every project (`import/consistent-type-specifier-style`, `typescript/consistent-type-imports` with separate type imports), as the kit did on its own. A project on these versions runs `oxlint --fix` once: both rules fix themselves, except an export with a comment among its names, which is split by hand. The kit's packages split their own exports; what they export is unchanged.

## 0.0.5

### Patch Changes

- 862028c: Dependencies updated: `@ui-sdk/core` and `@ui-sdk/react` 0.1.0-beta.24 and `lucide-react` 1.87.0 (components and editor), `@babel/parser` 8.1.5 (i18n). lucide-react stays an exact version: an app on another one gets a second copy of the icons it uses.

## 0.0.4

### Patch Changes

- 2a56cf2: The settings in package.json are one object, `"i18n"`: `i18nMessages` is now `messages` of it, `i18nCatalog` is `catalog`, the list `i18nLocales` is `locales`, and `"i18nLocales": true` is `"generateLocales": true`. The former names, an unknown setting and a value that doesn't fit fail `i18n-messages`, which says what to write instead. Every package.json that names them has to change with the update; what is generated stays the same, but for the first line of `src/generated/locales.ts`.

## 0.0.3

### Patch Changes

- 8a35703: The package's page on npm leads to its own README.

## 0.0.2

### Patch Changes

- c4c3011: The languages may be named once for a workspace, `"i18nLocales"` in its root's package.json; a package asks for them as code with `"i18nLocales": true`. `src/generated/locales.ts` has `isLocale` too. A package that depends on the engine itself gets its keys' types under the engine's name, even where another package stands for the engine. Nothing to change in a project that names the languages as before.

## 0.0.1

### Patch Changes

- fd06529: `@jobber-space/i18n`, a new package: the compiler `i18n-messages`, the translators (`/translator`, `/mail-translator`, `/page-translator`), `m()` and the code helpers, `/formatter` and the Turbopack `/loader`. The languages are the project's (`"i18nLocales"`).
