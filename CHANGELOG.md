# Change Log

<!--

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

All notable changes to this extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

-->

<!--

## [Unreleased]

### Added

### Changed

### Removed

### Internal

-->

## 3.0.3-alpha.3

### Internal

- Upgrade the pinned pnpm version from 12.16.1 to 12.29.0.
- Refresh locked development dependencies, including `@types/node`, `@types/vscode`, `eslint` and `typescript-eslint`.
- Sync the `package-comment.jsonc` manifest mirror with `package.json`, adding the `changelog` script and the current pnpm version.

## 3.0.3-alpha.2

### Internal

- Upgrade the pinned pnpm version from 12.11.2 to 12.16.1.
- Refresh locked development dependencies, including `@types/vscode`, `eslint` and `typescript-eslint`.

## 3.0.3-alpha.1

### Internal

- Restore the Full Changelog compare link in GitHub release notes, which the changelog-based notes file had dropped.
- Release prerelease versions from a tag: the GitHub release is marked as a prerelease, and Marketplace publishing is skipped because it rejects semver prereleases.

## 3.0.2

### Internal

- Switch the Open VSX publish step to Trusted Publishing with short-lived OIDC tokens, dropping the long-lived `OVSX_PAT` secret; extension updates now reach the Open VSX registry again.
- Pin LF line endings for all text files through `.gitattributes`.
- Update the LICENSE copyright holder to `zhang-brook`.

## 3.0.1

### Fixed

- Fix the broken logo image on the published README pages, caused by the logo file rename.

### Internal

- Replace the two source logos with a single compressed 1024x1024 icon, cutting the packaged image size from 128KB to 13KB.
- Allow selecting the marketplace publish targets when running the publish workflow manually.
- Bump GitHub Actions to their latest major versions.

## 3.0.0

### Added

- Add 13 more display languages: Czech, German, Spanish, French, Hungarian, Italian, Japanese, Korean, Polish, Portuguese (Brazil), Russian, Turkish and Traditional Chinese. The extension now ships 15 localized languages.
- Add localized README files for all supported languages.

### Changed

- **[BREAKING!!!]** Remove `variable-conversion.disablePathFormat`, use the `variable-conversion.enabledPathFormats` enable switches instead.
- **[BREAKING!!!]** Remove deprecated `variable-conversion.disableFormat`, use `variable-conversion.enabledFormats` instead.

<!--
Entries from 3.0.0 onwards are written in English only; the bilingual entries
below 3.0.0 are kept as they were published.
-->

## 2.4.0

### Added

- Add English and Simplified Chinese localization for the extension manifest, Quick Pick menus, status bar, editor messages and configuration dialog. (新增英文与简体中文界面本地化，覆盖扩展清单、快速选择菜单、状态栏、编辑器提示与配置详情弹窗)

### Changed

- Search keywords in the Quick Pick now follow the VS Code display language. (快速选择中的搜索关键词现在跟随 VS Code 显示语言)

### Internal

- Add scripts to export and validate localization strings. (新增国际化文案抽取与一致性校验脚本)

## 2.3.3

This release does not include functional changes (本次变更不包含功能性改动)

### Internal

- Update repository URLs to `zhang-brook`. (仓库地址更新为 `zhang-brook`)
- Support publishing to Visual Studio Marketplace and Open VSX Registry with one command. (支持通过一条命令同时发布至 Visual Studio Marketplace 与 Open VSX Registry)
- Update plugin framework dependencies to the latest version. (更新插件框架依赖至最新版本)

## 2.3.2

This release does not include functional changes (本次变更不包含功能性改动)

### Internal

- Align extension version numbers across different marketplaces. (对齐不同扩展市场间的版本号)

## 2.3.1

This release does not include functional changes (本次变更不包含功能性改动)

### Added

- Extension is now also published to the Open VSX Registry. (扩展同步发布至 Open VSX Registry)

## 2.3.0

### Changed

- Add support for displaying friendly Chinese descriptions in the keyboard shortcuts settings page. (在键盘快捷键设置页中支持显示友好中文描述文字)

### Internal

- Update plugin framework dependencies to the latest version. (更新插件框架依赖至最新版本)

## 2.2.1

### Fixed

- Fix error when pressing shortcut key after customizing it. (修复自定义快捷键后按快捷键报错问题)

## 2.2.0

### Added

- Add new configuration `variable-conversion.formatOrder` to customize the display order of variable naming conventions. (新增 `variable-conversion.formatOrder` 配置项，用于自定义变量命名方式的显示顺序)
- Add new command `variable-conversion.showConvertCaseDetailDialog` to display current format configuration. (新增 `variable-conversion.showConvertCaseDetailDialog` 命令，用于显示当前配置的格式信息)
- Add clickable link for the configuration description. (在配置项描述中添加了点击跳转超链接)
- Add shortcut key `Ctrl + Alt + \` to trigger format order info display dialog. (新增快捷键 `Ctrl + Alt + \` 用于触发显示格式顺序弹窗)
- Support displaying duplicate and invalid items in format information dialog. (支持在信息弹窗中显示配置的重复项和无效项)
- Add buttons in format information dialog for quick navigation to corresponding settings. (在格式弹窗中添加按钮，支持快捷跳转至设置页对应配置项)

### Improved

- Improve cyclic conversion to follow user-configured formatOrder. (改进了循环转换功能，使其遵循用户配置的formatOrder顺序)

## 2.1.0

### Changed

- **[BREAKING!!!]** Deprecate `variable-conversion.disableFormat`, please use `variable-conversion.enabledFormats` instead. (移除 `variable-conversion.disableFormat` 配置项，请使用 `variable-conversion.enabledFormats`)
- Support enabling only partial target conversion formats. (支持仅开启部分目标转换格式)

## 2.0.1

### Internal

- Add `.editorconfig` file. (添加 `.editorconfig` 文件)
- Upgrade plugin dependency versions. (升级插件依赖版本)
- Modify eslint configuration. (调整 eslint 配置)

## 2.0.0

### Added

- New: Support path conversions via shortcut keys `Ctrl + Alt + /` and `Ctrl + Shift + Alt + /` (also supports multi-selection conversion). (支持通过 `Ctrl + Alt + /`, `Ctrl + Shift + Alt + /` 快捷键进行路径转换 (同时支持多选区转换))
- New: Support following path conversion type: QuickPick menu conversion, context menu conversion, status bar button conversion, shortcut key conversion. (支持以下路径转换方式：QuickPick 菜单转换、右键菜单转换、状态栏按钮转换、快捷键转换)

### Changed

- Do not display the editor context menu `Variable Conversion` option when text is not selected. (当未选中文本时，不显示右键菜单 `变量转换` 选项)

### Improvement

- Adjust the project code directory structure. (项目代码目录结构调整)

## 1.1.0

### Added

- Support configuring which formats are disabled through the VSCode settings page. It will apply to QuickPick menu conversions, context menu conversions, and shortcut key cyclic conversions. (支持通过 VSCode 设置页配置哪些格式是禁用的。配置后将同时对 QuickPick 菜单转换、右键菜单转换、快捷键循环转换生效)

## 1.0.11

### Improvement

- Imperfect support: When a sub window is activated, clicking on the status bar of the main window can correctly bring up the QuickPick menu. (不完美支持：当子窗口激活时，点击主窗口状态栏能够正确弹出快速拾取菜单)

## 1.0.10

### Added

- Add 4 new conversion types: Dot Case, Dot Camel Case, Dot Pascal Case, Dot Upper Case (新增 4 种转换类型: 点分隔 + 全小写/小驼峰/大驼峰/全大写)

## 1.0.8

### Added

- New: Supports multi-selection conversion (支持多选区转换)
- New: Supports scrolling variable conversion via shortcut keys `Ctrl + Alt + [` and `Ctrl + Alt + ]` (also supports multi-selection conversion). (支持通过 `Ctrl + Alt + [`, `Ctrl + Alt + ]` 快捷键进行变量循环转换 (同时支持多选区转换))

## 1.0.7

### Added

- Add 4 new conversion types: space case, space camel case, space pascal case, space upper case (新增 4 种转换类型: 空格分隔 + 小驼峰/大驼峰/全小写/全大写)

### Changed

- Optimize QuickPick conversion value display (优化 QuickPick 转换值展示)
- Fixed typo: keyword of KEBAB_PASCAL_CASE, KEBAB_UPPER_CASE (修正 KEBAB_PASCAL_CASE, KEBAB_UPPER_CASE 关键词错误)

## 1.0.6

### Added

- Add a status bar button to trigger variable conversion (添加状态栏按钮，支持通过状态栏按钮触发变量转换)

## 1.0.5

### Fixed

- Fix bug: The infobox showed `editor is undefined` when the current active TAB was not an editor

## 1.0.4

### Added

- Add shortcut key `Shift + Alt + T` to show vscode QuickPick window (添加快捷键 Shift + Alt + T 来显示 vscode QuickPick 弹窗)
- Write `README.md` (完善 README 文档)

## 1.0.3

### Added

- Add extension logo (添加插件 logo)

### Fixed

- Fixed an issue where the editor context menu was not displayed correctly. (修复右键菜单未能正确展示的问题)

## 1.0.0

### Added

- Adds an editor context menu with submenu
- Implement conversion to Camel Case, Pascal Case, Snake Case(Snake Camel, Snake Pascal, Snake Upper), Kebab Case(Kebab Camel, Kebab Pascal, Kebab Upper), Lower Case, Upper Case
- Add test cases
- Initial release
