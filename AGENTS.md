# 仓库贡献指南

## 项目概览

`moxiao-theme` 是一个纯声明式的 VS Code 颜色主题扩展，没有 `src/` 或 `extension.ts` 运行时代码。
发布者 ID 为 `Moxiao`，扩展显示名为 `Moxiao One Dark Themes`，扩展 ID 保持为 `Moxiao.moxiao-theme`。

配色移植自个人 IntelliJ IDEA 配色方案（`One Dark Vivid Italic`）：保留近黑背景
（编辑器 `#121212`、状态栏/标题栏 `#020202`）和高饱和语法色（青柠注释、青绿字符串、品红关键字、
热粉实例字段），并启用语义高亮（`semanticHighlighting: true`）。

## 目录结构

```
package.json                                扩展清单（contributes.themes、publisher、version、package 脚本）
themes/moxiao-color-theme.json              暗色主题定义（Moxiao One Dark Themes）
themes/moxiao-fresh-light-color-theme.json  清新亮色主题定义（Moxiao Fresh Light）
images/icon.png                             扩展图标（400x400 PNG，自定义 M 字母图标）
images/screenshots/                         README 截图（Java / Go / Rust），被 .vscodeignore 排除出 VSIX
.github/workflows/package-vsix.yml          打包、GitHub Release 与 Marketplace 发布流水线
.vscodeignore                               控制哪些文件进入 VSIX
README.md                                   安装、构建与使用说明
dist/                                       本地/CI 打包输出（已忽略，不要提交）
node_modules/                               依赖（已忽略）
```

`.vscodeignore` 已排除 `.git/**`、`.github/**`、`node_modules/**`、`dist/**`、`package-lock.json`、
`AGENTS.md`、README 截图和 `*.vsix`，打包结果只包含清单、主题、图标、README、LICENSE 和 contributors.md。
README 中的截图通过 GitHub raw 链接展示，因此截图必须提交并推送到仓库。

## 构建与验证

使用 Node.js 24，本地先 `npm ci`。

- `npm run package`：执行 `vsce package --no-dependencies --out dist/`，产出
  `dist/moxiao-theme-<version>.vsix`。
- 当前仓库没有单元测试、类型检查或 lint 脚本。修改后至少验证：
  1. `themes/` 下的所有主题文件都是合法 JSON；
  2. `npm run package` 成功；
  3. 生成的 VSIX 中 `extension.vsixmanifest` 的 `Publisher="Moxiao"` 与版本号正确。
- 本地生成的 `dist/`、`*.vsix` 已被 `.gitignore` 忽略，不要提交。

## 主题与资源约定

- 只编辑 `themes/` 下的源文件，不要改 VSIX 内的文件。
- 暗色主题（`themes/moxiao-color-theme.json`）保持近黑背景和高饱和配色风格；清新亮色主题
  （`themes/moxiao-fresh-light-color-theme.json`）保持浅薄荷白底与高可读性的多彩清新风格；
  新增或修改 token 颜色前先对照现有 `semanticTokenColors`，避免与语言级覆盖冲突。
- 属性变化影响用户可见效果时同步更新 `README.md` 的亮点说明（Highlights）。
- `images/icon.png` 必须与商店现有图标明显区分（通用的 React 原子图标曾因与已有图标过于相似被
  Marketplace 拒绝，报错为 “icon is too similar to an existing icon”）；保持不小于 128x128 的 PNG，
  当前为 400x400。
- `package.json` 的 `publisher` 必须是 `Moxiao`；扩展 ID 由 publisher 和 name 决定，修改会导致变成新扩展。
- 扩展显示名与主题选择器名称均为 `Moxiao One Dark Themes`（`displayName` 与 `contributes.themes[0].label`），
  保持 `name` 为 `moxiao-theme` 以维持现有扩展 ID `Moxiao.moxiao-theme`。

## 提交与发布规范

- Git 提交使用 Conventional Commits 前缀（`feat:`、`fix:`、`ci:`、`docs:` 等），祈使句描述行为变化。
- 升级版本时同时修改 `package.json` 的 `version` 和 `package-lock.json` 中的两处版本
  （顶层 `version` 与 `packages[""].version`）。
- 发布标签必须与 `package.json` 版本一致：`vX.Y.Z`。推送到 `master` 或发起 PR 只运行构建并上传
  构建产物；只有标签推送才会运行发布任务：
  1. `package`：执行 `npm ci` 和 `npm run package`，上传名为 `moxiao-theme-vsix` 的构建产物；
  2. `marketplace`：使用 `permissions: id-token: write` 权限，下载 VSIX 后执行
     `npx --yes @vscode/vsce@4.1.1 publish --packagePath dist/*.vsix --oidc`；
  3. `release`：使用 `permissions: contents: write` 权限，创建或更新 GitHub Release 并上传或覆盖 VSIX。
- 标准发布流程：升级版本 → 提交 → `git tag vX.Y.Z` → `git push origin master` 与
  `git push origin vX.Y.Z` → 用 `gh run watch <run-id>` 等待成功 → 检查 Release 资产和
  Marketplace 页面 `https://marketplace.visualstudio.com/items?itemName=Moxiao.moxiao-theme`。

### 发布注意点

- **不要配置 `VSCE_PAT` 或其他发布 Secret**：本仓库使用 Marketplace Trusted Publishing（GitHub OIDC），
  `vsce publish` 必须保留 `--oidc`，不要改回 PAT 认证。
- **Trusted Publishing 策略**（Marketplace 发布者页）：提供方（Provider）选 `GitHub Actions`、
  仓库所有者（Repository owner）填 `HarryJLS`、仓库（Repository）填 `moxiao-idetheme`、
  工作流（Workflow）填 `package-vsix.yml`、环境（Environment）留空。
  若修改工作流文件名、仓库名或新增环境，必须同步更新该策略，否则 OIDC 换取凭证会失败。
- **工作流权限**：`marketplace` 任务必须保留 `id-token: write`；`release` 任务必须保留
  `contents: write`。发布任务不需要检出源码，直接发布下载的 VSIX。
- **图标校验**：Marketplace 会拒绝与现有扩展过于相似的图标；更换图标后需通过发布流水线验证。
- **版本冲突**：Marketplace 不接受同一版本重复发布。修复打包/工作流问题时，若该版本尚未成功上架，
  可以更新标签重新触发；一旦已成功发布，必须提升版本后再打新标签。
- **发布验证**：在 Actions 运行日志中确认出现 `Publishing 'Moxiao.moxiao-theme vX.Y.Z'` 且任务成功完成，
  再用 Marketplace 扩展查询接口或扩展页面确认版本可见（页面更新可能有延迟）。
- **本地打包验证**：修改发布配置后至少运行 `npm run package`，确认 VSIX manifest 为
  `Publisher="Moxiao"` 且版本与标签一致。
