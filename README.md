# dsh-archived-manager-dsh03（发布产物与自更新通道仓）

> **This is an artifact-only release channel, not the source repository.**
> 本仓库仅用于存放 `dsh-archived-manager` 的 **GitHub Release 安装包（`.tgz` 附件）**，供插件内置的「检查更新」与失败回滚流程读取（这些更新器在代码中固定请求本仓的 `/releases/latest` 和 Release tarball 附件）。

## 请不要这样使用本仓库

- **不要通过 git / `github:` 源码方式从本仓安装**（例如 `github:chen1pengvincent/dsh-archived-manager-dsh03#v1.0.0`）。本仓的 tag 指向的是仅含本 README 的占位提交，**不包含源码和 `package.json`**。
- 本仓的源码、文档、问题反馈与版本历史请一律前往主仓：

  **主仓（源码与文档）**：https://github.com/chen1pengvincent/dsh-archived-manager

## 正确的安装方式

- **推荐：从 npm 安装（支持 DSH 0.3.x 与 0.4.x，可在 DSH 插件详情页一键更新）**

  在 DSH **插件（Plugins）→ 添加插件** 输入 `dsh-archived-manager@1.0.0`（或 `dsh-archived-manager`），或执行：

  ```bash
  dsh plugin --profile accept add dsh-archived-manager@1.0.0
  ```

- **手动安装 tarball（备选）**：在本仓右侧 **Releases** 页面找到对应版本的 Release，复制其中 **`dsh-archived-manager-<版本>.tgz` 附件** 的下载链接使用（不要使用 Source code 或 tag 源码包）。
- **DSH < 0.3.0-rc.1 旧内核**：请前往主仓的 [v0.4.5 保留版](https://github.com/chen1pengvincent/dsh-archived-manager/releases/tag/v0.4.5)。

## English summary

This repository hosts **release `.tgz` assets only** for `dsh-archived-manager`'s built-in updater and rollback flow. Tags here point to placeholder commits containing only this README — **do not install via git / `github:` specs from this repository**. Source code, documentation, and issues live at https://github.com/chen1pengvincent/dsh-archived-manager . Recommended install: npm package `dsh-archived-manager` (`dsh plugin --profile <name> add dsh-archived-manager@1.0.0`), which also enables one-click updates on DSH's Plugins page.
