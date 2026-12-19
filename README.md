# Moxiao One Dark Themes

A dual-mode Visual Studio Code theme pack pairing a **high-saturation near-black dark theme** with a
**fresh, graceful celadon-porcelain light theme**.

主打一个花里胡哨，支持各种语言——内置近黑高饱和暗色 **Moxiao One Dark Themes** 与清新典雅亮色 **Moxiao Fresh Light**，日夜随心切换。

## Themes Included

| Theme | Mode | Canvas & Chrome | Visual Style |
| :--- | :--- | :--- | :--- |
| **Moxiao One Dark Themes** | Dark (`vs-dark`) | Editor `#121212` · Status/Title `#020202` | Ported from IntelliJ IDEA `One Dark Vivid Italic`; near-black backgrounds with vivid neon syntax |
| **Moxiao Fresh Light** | Light (`vs`) | Editor `#f9fbfa` · Sidebar `#f1f6f4` · Status `#e2ede9` | Celadon-porcelain paper with botanical watercolor inks and prominent cinnabar-coral parameters |

## Color Highlights

| Semantic Role | Moxiao One Dark Themes | Moxiao Fresh Light |
| :--- | :--- | :--- |
| **Parameters (入参)** | `#fff200` Vivid Yellow | `#d13b1d` Cinnabar Coral (**bold** on declaration) |
| **Keywords** | `#f63ef6` Magenta (*italic*) | `#7b4bb7` Wisteria Violet (*italic*) |
| **Strings** | `#22ecc6` Turquoise | `#1d7a6f` Eucalyptus Teal |
| **Comments** | `#7fef08` Lime (*italic*) | `#527c5b` Sage Moss (*italic*) |
| **Functions / Methods** | `#298ee3` / `#268de0` Azure Blue | `#1a6ca3` / `#2b64bd` Lake Cerulean |
| **Classes / Structs** | `#f33210` Vermilion | `#b53858` Burgundy Rose |
| **Types / Interfaces** | `#e5b562` / `#e5c07b` Gold | `#1a768f` Sea Teal / `#547a28` Olive Jade |
| **Local Variables** | `#56fdaa` Mint Green | `#256e5c` Pine Jade |
| **Instance Properties** | `#fc09a3` Hot Pink | `#b53a6e` Camellia Rose |
| **Built-in Constants** | `#d19a66` Warm Amber | `#be5008` Persimmon Amber |
| **Numbers** | `#d0a8f8` Lavender | `#684cc2` Amethyst Indigo |

## Features

* **Two distinct moods, one consistent semantic system** — switch seamlessly between ultra-dark `#121212` chrome at night and airy celadon-porcelain `#f9fbfa` during the day
* **Focus on key information** — in **Moxiao Fresh Light**, soothing watercolor tones reduce eye fatigue while function parameters (`#d13b1d`, bold on declaration) and key constants (`#be5008`) stand out immediately; all syntax colors meet WCAG AA contrast (≥ 4.5:1)
* **Full semantic highlighting** — enabled out of the box (`semanticHighlighting: true`), distinguishing parameters, locals, instance fields, static fields, globals, interfaces, enums, and static methods
* **Language-aware tuning** — tailored rules for Java, Go, Rust, JS/TS, HTML/CSS, JSON/YAML, SQL, and Markdown (including IntelliJ-faithful Java/Go rules and italic comments)
* **Complete workbench theming** — all 16 terminal ANSI colors, git file/gutter decorations, diff highlights, and 6-level rainbow bracket-pair colors

## Screenshots

### Moxiao One Dark Themes

**Java**

![Moxiao One Dark Themes in Java](images/screenshots/java.png)

**Go**

![Moxiao One Dark Themes in Go](images/screenshots/go.png)

**Rust**

![Moxiao One Dark Themes in Rust](images/screenshots/rust.png)

## Installation

### From Visual Studio Marketplace

1. Open **Extensions** in VS Code (`Cmd/Ctrl + Shift + X`).
2. Search for **Moxiao One Dark Themes** or install directly from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Moxiao.moxiao-theme).
3. Open `Preferences: Color Theme` (`Cmd/Ctrl + K`, `Cmd/Ctrl + T`) and choose:
   * **Moxiao One Dark Themes** (Dark)
   * **Moxiao Fresh Light** (Light)

Semantic highlighting is enabled by the themes themselves — no extra `settings.json` configuration is needed.

### From `.vsix` Package

Download the latest `.vsix` from the [Releases](https://github.com/HarryJLS/moxiao-idetheme/releases)
page (or the `moxiao-theme-vsix` build artifact under the **Actions** tab), then run
**Extensions: Install from VSIX...** from the Command Palette.

### Local Development

Copy or symlink this repository into your VS Code extensions folder and reload the window:

```sh
~/.vscode/extensions/moxiao-theme             # macOS / Linux
%USERPROFILE%\.vscode\extensions\moxiao-theme # Windows
```

## Build & Release

With Node.js 24 installed:

```sh
npm ci
npm run package
```

The packaged `.vsix` is written to `dist/`. Pushing a version tag builds the VSIX, publishes a
GitHub Release, and publishes to the Visual Studio Marketplace via GitHub Actions OIDC trusted
publishing:

```sh
git tag v2.1.0
git push origin master
git push origin v2.1.0
```

## Requirements

* Visual Studio Code (https://code.visualstudio.com/)

## Credits

Dark background chrome derived from
[One Dark Pro Monokai Darker](https://github.com/eserozvataf/vscode-one-dark-pro-monokai-darker) by
Eser Ozvataf. Dark syntax colors are ported from a personal IntelliJ IDEA `One Dark Vivid Italic`
color scheme; the fresh light palette draws inspiration from botanical/pastel light themes such as
Catppuccin Latte, Everforest Light, and Rosé Pine Dawn.

## License

MIT — see [LICENSE](LICENSE). Copyright for the original work remains with Eser Ozvataf; see
[contributors.md](contributors.md).
