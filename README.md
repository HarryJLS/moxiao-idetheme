# Moxiao Theme

A vivid dark theme for Visual Studio Code — near-black backgrounds with high-saturation syntax colors.

Ported from a personal IntelliJ IDEA color scheme (`One Dark Vivid Italic`), so the same code reads
the same way in both editors. Backgrounds keep the near-black "Darker" palette rather than One Dark's
lighter `#282c34`.

## Highlights

* **Near-black chrome** — editor `#121212`, status and title bar `#020202`
* **Vivid syntax** — lime comments, turquoise strings, magenta keywords, hot-pink instance fields
* **Semantic highlighting** — parameters, locals, instance fields and static fields each get their own
  color, matching how IntelliJ distinguishes them
* **Language-aware overrides** — Java keywords and strings, and Go comments, follow the source scheme's
  per-language rules instead of the generic defaults
* **Themed terminal** — all 16 ANSI colors, plus git decorations and bracket-pair colors

## Installation

Download the VSIX from a successful **Package VSIX** run under the repository's **Actions** tab:
open the run, download the `moxiao-theme-vsix` artifact, and extract the `.vsix` file.
In VS Code, run **Extensions: Install from VSIX...** from the command palette and select that file.

For local development, you can also use the folder directly:

Copy or symlink this folder into your VS Code extensions directory, then reload the window:

```
~/.vscode/extensions/moxiao-theme      # macOS / Linux
%USERPROFILE%\.vscode\extensions\moxiao-theme   # Windows
```

Then pick **Moxiao Theme** from `Preferences: Color Theme` (`ctrl/command + k`, `ctrl/command + t`).

Semantic highlighting is enabled by the theme itself; no settings change is needed.

## Build

With Node.js 24 installed, run:

```sh
npm ci
npm run package
```

The VSIX is written to `dist/`. GitHub Actions runs the same build on pushes,
pull requests, and manual dispatches, and keeps the downloadable artifact for 30 days.

## Requirements

* Visual Studio Code (http://code.visualstudio.com/)

## Credits

Derived from [One Dark Pro Monokai Darker](https://github.com/eserozvataf/vscode-one-dark-pro-monokai-darker)
by Eser Ozvataf, which supplied the original "Darker" background palette. Syntax colors were replaced
with those from the IntelliJ scheme described above.

## License

MIT — see the [LICENSE](LICENSE) file. Copyright for the original work remains with Eser Ozvataf;
see [contributors.md](contributors.md).
