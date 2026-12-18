# Moxiao One Dark Themes

A vivid dark theme for Visual Studio Code — near-black backgrounds with high-saturation syntax colors.

主打一个花里胡哨，支持各种语言。

Ported from a personal IntelliJ IDEA color scheme (`One Dark Vivid Italic`), so the same code reads
the same way in both editors. Backgrounds keep the near-black "Darker" palette rather than One Dark's
lighter `#282c34`.

## Highlights

* **Near-black chrome** — editor `#121212`, status and title bar `#020202`
* **Vivid syntax** — lime comments, turquoise strings, magenta keywords, hot-pink instance fields
* **Semantic highlighting** — parameters, locals, instance fields and static fields each get their own
  color, matching how IntelliJ distinguishes them
* **Language-aware overrides** — Java keywords and strings follow the source scheme's per-language
  rules; Go comments use green italics
* **Themed terminal** — all 16 ANSI colors, plus git decorations and bracket-pair colors

## Screenshots

**Java**

![Moxiao One Dark Themes in Java](images/screenshots/java.png)

**Go**

![Moxiao One Dark Themes in Go](images/screenshots/go.png)

**Rust**

![Moxiao One Dark Themes in Rust](images/screenshots/rust.png)

## Installation

Install **Moxiao One Dark Themes** from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Moxiao.moxiao-theme)
or search for `Moxiao One Dark Themes` in the Extensions view.

You can also download the `.vsix` from the [Releases](https://github.com/HarryJLS/moxiao-idetheme/releases) page.
Tagged builds are published there directly; any other build is available as the
`moxiao-theme-vsix` artifact of a **Package VSIX** run under the **Actions** tab.
Then run **Extensions: Install from VSIX...** from the command palette and select that file.

For local development, you can also use the folder directly:

Copy or symlink this folder into your VS Code extensions directory, then reload the window:

```
~/.vscode/extensions/moxiao-theme      # macOS / Linux
%USERPROFILE%\.vscode\extensions\moxiao-theme   # Windows
```

Then pick **Moxiao One Dark Themes** from `Preferences: Color Theme` (`ctrl/command + k`, `ctrl/command + t`).

Semantic highlighting is enabled by the theme itself; no settings change is needed.

## Build

With Node.js 24 installed, run:

```sh
npm ci
npm run package
```

The VSIX is written to `dist/`. GitHub Actions runs the same build on pushes,
pull requests, and manual dispatches, and keeps the downloadable artifact for 30 days.

Pushing a tag builds the VSIX, publishes it as a GitHub Release, and publishes it to the
Visual Studio Marketplace via GitHub Actions OIDC trusted publishing:

```sh
git tag v2.0.1
git push origin v2.0.1
```

## Requirements

* Visual Studio Code (http://code.visualstudio.com/)

## Credits

Derived from [One Dark Pro Monokai Darker](https://github.com/eserozvataf/vscode-one-dark-pro-monokai-darker)
by Eser Ozvataf, which supplied the original "Darker" background palette. Syntax colors were replaced
with those from the IntelliJ scheme described above.

## License

MIT — see the [LICENSE](LICENSE) file. Copyright for the original work remains with Eser Ozvataf;
see [contributors.md](contributors.md).
