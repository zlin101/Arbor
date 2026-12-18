# Vendor Notice — pstack

此目录是从上游整体搬运（vendored）的插件，未做内容修改。迁入 Arbor
仅为方便本人（zlin101）在自己的 marketplace 里统一安装与更新。

## 来源

- 上游仓库：https://github.com/cursor/plugins （Cursor 官方插件 monorepo，
  `cursor/plugins`，`/add-plugin pstack` 即从此仓库安装）
- 子目录：`pstack/`
- 版本：0.15.51（上游根 `plugin.json` / `.cursor-plugin/plugin.json`）
- 搬迁基准 commit：`6ddd43568b1b1629fa4a51a7e834324e8fae88eb`（2026-12-17）
- 作者：Lauren Tan（poteto）
- 上游声明主页：https://github.com/cursor/plugins/tree/main/pstack
- 作者个人仓库（开发/同步副本）：https://github.com/poteto/plugins

## 许可

MIT License — Copyright (c) 2026 Lauren Tan
完整许可文本见本目录 `LICENSE`（上游原文件，逐字保留）。

## 修改范围

- 未修改上游任何内容（skills / agents / docs / assets / automations 均逐字保留）。
- 仅删除了上游 `.gitignore`（对 vendored 副本无意义）。
- 本 VENDOR_NOTICE.md 为 Arbor 侧新增的来源说明。

## 更新方式

```bash
cd /tmp
git clone --depth 1 --filter=blob:none --sparse https://github.com/cursor/plugins.git cursor-plugins-pstack
cd cursor-plugins-pstack && git sparse-checkout set pstack
rm -rf /home/liam/git/Arbor/plugins/pstack && cp -r pstack /home/liam/git/Arbor/plugins/
find /home/liam/git/Arbor/plugins/pstack -name '.git*' -type f -delete
# 更新本文件中的版本号与搬迁基准 commit
```
