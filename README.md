# dsh-archived-manager-dsh03（发布产物与自更新通道仓）

> **This is an artifact-only release channel, not the source repository.**
> 本仓库仅用于存放 `dsh-archived-manager` 的 **GitHub Release 安装包（`.tgz` 附件）**，供插件内置的「检查更新」与失败回滚流程读取（这些更新器在代码中固定请求本仓的 `/releases/latest` 和 Release tarball 附件）。

## 请不要这样使用本仓库

- **不要通过 git / `github:` 源码方式从本仓安装**（例如 `github:chen1pengvincent/dsh-archived-manager-dsh03#v1.0.0`）。本仓的 tag 指向的是仅含本 README 的占位提交，**不包含源码和 `package.json`**。
- 本仓的源码、文档、问题反馈与版本历史请一律前往主仓：

  **主仓（源码与文档）**：https://github.com/chen1pengvincent/dsh-archived-manager

## 正确的安装方式

- **推荐（适合 DSH 0.3.x 与 0.4.x）：先在本仓最新 Release 使用固定 tarball，npm 同步更新后可直接在 DSH 插件详情页一键更新**

  当前最新版是 **1.0.3**：本仓 v1.0.3 Release 附件 `dsh-archived-manager-1.0.3.tgz` 已可用。npm 上的 `dsh-archived-manager@1.0.3` 由维护者另行发布；若 npm 尚未显示 1.0.3，请直接使用本仓 Release 的固定 tarball，或执行：

  ```bash
  dsh plugin --profile <profile> add https://github.com/chen1pengvincent/dsh-archived-manager-dsh03/releases/download/v1.0.3/dsh-archived-manager-1.0.3.tgz
  ```

  命令中的 `<profile>` 请替换为实际的 profile 名（例如 `desktop`）。

  npm 1.0.3 发布后，在 DSH **插件（Plugins）→ 添加插件** 输入 `dsh-archived-manager@1.0.3`，或执行 `dsh plugin --profile <profile> add dsh-archived-manager@1.0.3`。之后新版本可在 DSH 插件详情页直接点「更新」。

- **手动安装 tarball**：在本仓右侧 **Releases** 页面找到对应版本的 Release，复制其中 **`dsh-archived-manager-<版本>.tgz` 附件** 的下载链接使用（不要使用 Source code 或 tag 源码包）。**当前最新 Release 固定为 v1.0.3**，供插件内置「检查更新」读取。
- **DSH < 0.3.0-rc.1 旧内核**：请前往主仓的 [v0.4.5 保留版](https://github.com/chen1pengvincent/dsh-archived-manager/releases/tag/v0.4.5)。

## English summary

This repository hosts **release `.tgz` assets only** for `dsh-archived-manager`'s built-in updater and rollback flow. Tags here point to placeholder commits containing only this README — **do not install via git / `github:` specs from this repository**. Source code, documentation, and issues live at https://github.com/chen1pengvincent/dsh-archived-manager . The latest release here is **v1.0.3** (for DSH 0.3.0-rc.1 through 0.4.x); its pinned tarball is `dsh-archived-manager-1.0.3.tgz`. Install it from this repository's Release asset while the npm package is catching up; once `dsh-archived-manager@1.0.3` is on npm, installing from npm also enables one-click updates on DSH's Plugins page. Users on DSH < 0.3.0-rc.1 should stay on the main repository's v0.4.5 release.
