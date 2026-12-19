# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

**Solarized Chandrian** is a color theme that mixes the
[Chandrian theme](https://github.com/narenranjit/chandrian-theme)'s semantic rules with the
[Solarized](https://ethanschoonover.com/solarized/) palette. Colors are nudged to about 4.5–5:1
contrast so they meet WCAG AA. There are three variants with matching hues: **Black**, **Dark**
(blue) and **Light** (tan).

A single Node build script renders one set of color sources into themes for four targets:

| Target   | Output                     | Distributed via                       |
| -------- | -------------------------- | ------------------------------------- |
| VS Code  | `dist/code/*.json`         | VS Code Marketplace (`vsce`)          |
| JetBrains IDEA | `dist/idea/**`       | JetBrains Marketplace (plugin JAR built in IDEA) |
| Zed      | `dist/zed/*`               | Zed extension                         |
| iTerm2   | `dist/iterm2/*.itermcolors`| Committed files                       |

## Commands

```sh
npm install
npm run compile          # build every target into dist/ (node src/build/compile-themes.mjs)
npm run code-test-install # compile, package the .vsix and install it into VS Code
npm run zed-test-install  # compile and copy the Zed theme to ~/.config/zed/themes/
npm run zed-validate      # compile and validate the Zed output against its schema (needs ajv-cli)
npm run code-package      # vsce package
npm run code-publish      # vsce package && vsce publish
```

There are **no tests** (jest is listed in devDependencies but unused). To check a change, run
`npm run compile`, look over the diff in the committed `dist/` files, and run `npm run zed-validate`
when the Zed output changes. Prettier runs through ESLint (`.eslintrc.cjs`, ES2022 modules).

## How the build works

The entry point is `src/build/compile-themes.mjs`, which calls `Compiler` in
`src/build/utils/compile.mjs`:

1. **Palette**: `src/solarized-palette.jsonc` holds the raw hex values: Solarized bases
   (`base-4` … `base+4`) plus `dark*`, `bright*` and `bright*OnBlue` versions of each accent, tuned
   for contrast on each background.
2. **Color schemes**: `src/color-schemes/solarized-{black,dark,light}.jsonc` give each variant a
   `name` and `type` (`dark`/`light`), and map semantic slots (`text*`, `background*`, `yellow`,
   `blue`, …) to palette keys using `{{paletteKey}}` placeholders.
3. **`loadColors(scheme)`** fills in those placeholders, then adds two layers:
   - `addColoredBackgroundsToScheme`: `<color>Background` (20% of the accent mixed into
     `backgroundMostIntense`), `selectionBackground` (violet at 15%) and `injectionBackground`
     (green at 5%).
   - `addSymbolColorsToScheme`: the **semantic layer** shared by all editors (`function` → blue,
     `keyword` → yellow, `string` → green, `type` → violet, `key` → cyan, `constant` → magenta, and so
     on). Change this mapping to retune a concept in every target at once.
4. **Per-target templates** are filled with the resulting color dictionary:
   - **VS Code** (`src/templates-code/`): every `.json`/`.jsonc` file in `editor-colors/` is merged
     into `colors`, and every file in `token-colors/` is concatenated into `tokenColors`. These use
     `{{key}}` placeholders (`json-templates`).
   - **Zed** (`src/templates-zed/`): `theme.json` becomes each variant's `style`, and all three
     variants go into one `dist/zed/themes/solarized-chandrian.json` (Zed only loads themes from `themes/`). `extension.toml` gets `{version}`.
     `reference/schema.json` is the Zed theme schema, used only for validation. Zed allows alpha
     suffixes such as `"{{red}}22"`.
   - **IDEA** (`src/templates-idea/`): `solarized-chandrian.theme.json` (UI, `{{key}}`) and
     `editor/solarized-chandrian.xml` (editor scheme, single-brace `{key}` through `string-template`,
     with hex values given **without** the `#`). The XML also takes named **injections** from
     `src/build/utils/injection.mjs` (`XMLInjector.getInjectionXMLTemplates()`), such as `{function}`,
     `{comment}` or `{level_0}`, which expand to whole `<option>` blocks (foreground, font type,
     effect). Aliases are defined at the bottom of that method. `META-INF/plugin.xml` gets
     `{version}`.
   - **iTerm2** (`src/templates-iterm2/`): a plist template whose ANSI and UI slots are filled by
     `XMLInjector.iterm2Injections()`, which turns hex into sRGB float components.

The version in `package.json` is the single source of truth: it is injected into the Zed
`extension.toml` and the IDEA `plugin.xml`.

## Layout

```
src/
  solarized-palette.jsonc       raw hex palette
  color-schemes/                one file per variant (black, dark, light)
  build/compile-themes.mjs      entry point
  build/utils/compile.mjs       Compiler: templating, color mixing, semantic mapping
  build/utils/injection.mjs     IDEA XML option snippets and iTerm2 plist snippets
  build/utils/paths.mjs         every input and output path
  templates-code/               VS Code workbench colors and TextMate token scopes
  templates-idea/               IDEA UI theme, editor scheme XML, plugin metadata
  templates-zed/                Zed theme, extension.toml, schema reference
  templates-iterm2/             iTerm2 plist template
dist/                           build output (see below)
doc_assets/                     README screenshots
example-code/                   local sample files for eyeballing highlighting (gitignored except EXAMPLES.md)
out/                            IDEA build output (gitignored)
solarized-chandrian-theme.iml   IDEA plugin module
```

### What is committed in `dist/`

- **Gitignored** (regenerated): `dist/code/*.json`, `dist/idea/*.json`, `dist/idea/editor/*.xml`.
  The VS Code `.vsix` is built from these at package time (`package.json` → `contributes.themes`).
- **Committed**: `dist/zed/themes/solarized-chandrian.json`, `dist/zed/extension.toml`, `dist/zed/LICENSE` (symlink to the root MIT `LICENSE`; Zed requires a license at the extension root),
  `dist/iterm2/*.itermcolors`, `dist/idea/META-INF/*`. After changing colors or templates, run
  `npm run compile` and commit these updated files with the source change.

Do not edit anything in `dist/` by hand. Change `src/` and recompile.

## Conventions

- **Pick the right layer for a change.** To change what a concept looks like everywhere, edit
  `addSymbolColorsToScheme` or the color scheme files. For one editor, edit that target's template.
  For a raw hue or contrast fix, edit `solarized-palette.jsonc` (its comments record contrast ratios
  against the target backgrounds; keep them accurate).
- Keep the three variants consistent: the same semantic slot keeps the same hue in every variant,
  and only lightness changes. When adding a slot to one color scheme file, add it to all three.
- Templates refer only to keys that exist in the final color dictionary (scheme slots, generated
  backgrounds, semantic names, and `themeName` for IDEA). A missing key renders as empty or broken
  output without an error, so check the compiled files.
- Indentation: tabs in `package.json`, 2 spaces in the build JS, 4 spaces in `token-colors.jsonc`.
  Match the file you are editing.
- **Releases**: bump `version` in `package.json` (semver), add a line to `CHANGELOG.md` under its
  `x.y.x` heading, recompile and commit. Commit messages usually start with the version, e.g.
  `2.7.3 improve idea info textbox contrast`.
- Built `.vsix`/`.jar` files sit in the repo root but are gitignored. Never commit them.

## Gotchas

- `writeOutputFile` uses async `fs.writeFile` with no-op callbacks, so write errors are silent and
  "Build complete." prints before the writes finish.
- `mixColors` does not zero-pad hex channels, so a channel below `0x10` yields a 5-character color.
  Keep that in mind when changing mix ratios or very dark backgrounds.
- `outputFileName` replaces only the first space in a scheme name.
- `CONTRIBUTING.md` says `npm run publish`, but the script is called `code-publish`.
- After installing a new IDEA build, the editor color scheme may need **Settings → Editor → Color
  Scheme → Restore Defaults** before changes show up.

## References

- VS Code theme colors: https://code.visualstudio.com/api/references/theme-color
- VS Code color theme guide: https://code.visualstudio.com/api/extension-guides/color-theme
- IntelliJ theme metadata: https://github.com/JetBrains/intellij-community/blob/master/platform/platform-resources/src/themes/metadata/IntelliJPlatform.themeMetadata.json
- Zed theme schema: `src/templates-zed/reference/schema.json`
