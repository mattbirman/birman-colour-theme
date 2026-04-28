# Birman

A VS Code color theme.

## Develop

1. Open this folder in VS Code.
2. Press `F5` to launch the Extension Development Host with the theme loaded.
3. In the new window, run **Preferences: Color Theme** → **Birman Colour Theme**.
4. Edit `themes/birman-colour-theme.json` — changes apply live.

## Install locally

Symlink (or copy) into your VS Code extensions folder:

```sh
ln -s "$PWD" ~/.vscode/extensions/birman-colour-theme-0.0.1
```

Then reload VS Code and select **Birman Colour Theme** from **Preferences: Color Theme**.

## Package as `.vsix`

```sh
npx @vscode/vsce package
```

## Theme JSON shape

- `colors` — workbench UI colors. See https://code.visualstudio.com/api/references/theme-color
- `tokenColors` — TextMate-style syntax highlighting (array of `{ scope, settings }`).
- `semanticTokenColors` — semantic highlighting overrides (object keyed by token type/modifier).
