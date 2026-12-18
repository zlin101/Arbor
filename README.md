# Arbor

个人 Agent Plugin Marketplace — 一个仓库，同时发布到 OpenAI Codex、Claude Code 与 Pi。

## Plugins

- **dual-review-loop** — 双审收敛循环：两个独立、fresh-context、只读 reviewer（correctness / structure）并行审查同一冻结 scope；主 Agent 归并 findings、做根因修复、跑项目验证，再让两个全新 reviewer 重审完整 scope，直到满足收敛条件或有界停止。
- **pstack** — 逐字搬运（vendored）自 Cursor 官方插件仓库 [`cursor/plugins`](https://github.com/cursor/plugins) 的 `pstack` v0.15.51（作者 Lauren Tan / poteto，MIT）。严谨的 agent 工作流：`poteto-mode` 路由 + 15 个 playbooks、23 条工程原则、how/why/architect/arena/interrogate 等技能。未做任何修改；来源与更新方式见 [`plugins/pstack/VENDOR_NOTICE.md`](plugins/pstack/VENDOR_NOTICE.md)。迁入仅为本人在自己的 marketplace 里安装使用。
- **reconciliation** — 独立验收（recon）：Builder 按契约移交（任务引用、精确 scope、可复现证据、副作用边界），独立 Verifier 复核真实产物后签发 PASS / FAIL / BLOCKED；改代码的人不给自己签 PASS。与 dual-review-loop 互补：代码变更先过 review 门禁，recon 做最终验收。

## Install (Codex)

```bash
codex plugin marketplace add zlin101/Arbor          # HTTPS 凭据可用的机器
codex plugin marketplace add git@github.com:zlin101/Arbor.git  # SSH-only 机器
codex plugin add dual-review-loop@arbor
codex plugin add pstack@arbor
codex plugin add reconciliation@arbor
```

## Install (Claude Code)

```bash
claude plugin marketplace add zlin101/Arbor
claude plugin install dual-review-loop@arbor
claude plugin install pstack@arbor
claude plugin install reconciliation@arbor
```

## Install (Pi)

```bash
pi install git:github.com/zlin101/Arbor
```

Pi 按根目录 `package.json` 的 `pi.skills` 声明加载 `plugins/dual-review-loop/skills/` 下的三个 skill（`dual-review-loop` / `dual-review-correctness` / `dual-review-structure`）、`plugins/pstack/skills/` 下的全部 skill 与 `plugins/reconciliation/skills/` 下的 skill，个人级安装、任意项目可用。

- 验证：`pi list` 应出现 `git:github.com/zlin101/Arbor`；会话内 `/skill:dual-review-loop` 可显式触发
- pstack：60 个 skill 已装，其中 `setup-pstack` 会自动出现在提示词里；其余 59 个上游标了 `disable-model-invocation: true`（Cursor 习音），pi 不自动列出但用 `/skill:poteto-mode`、`/skill:why`、`/skill:how` 等显式触发完全可用（保留上游原文不改，避免改动逐字副本）
- reviewer 子代理并行审查依赖 pi-subagents，建议一并安装：`pi install npm:pi-subagents`
- 更新：`pi update --extensions`（如需钉住版本，先打 git tag 再 `pi install git:github.com/zlin101/Arbor@<tag>`）
- 移除：`pi remove git:github.com/zlin101/Arbor`
- 仅当前项目生效：`pi install -l git:github.com/zlin101/Arbor`（写入项目 `.pi/settings.json`，授予项目信任后加载）

## Layout

- `.agents/plugins/marketplace.json` — Codex repo marketplace
- `.claude-plugin/marketplace.json` — Claude Code repo marketplace
- `package.json` — Pi package manifest（`pi.skills` 指向 `plugins/dual-review-loop/skills/`、`plugins/pstack/skills/` 与 `plugins/reconciliation/skills/`）
- `plugins/dual-review-loop/` — plugin（skills 三平台共享，manifests 各平台一份）
- `plugins/pstack/` — vendored plugin（上游 cursor/plugins 逐字副本，含原 LICENSE）
- `plugins/reconciliation/` — plugin（独立验收 recon，skills 三平台共享）

## Attribution

Reviewer rubrics are attributed adaptations of MIT-licensed upstream skills —
see `plugins/dual-review-loop/THIRD_PARTY_NOTICES.md`.
`plugins/pstack` is an **unmodified vendored copy** of the MIT-licensed `pstack`
plugin by Lauren Tan (poteto), sourced from the official `cursor/plugins`
repository (commit `6ddd43568b1b1629fa4a51a7e834324e8fae88eb`, 2026-12-17,
v0.15.51). Upstream copyright notice is preserved verbatim in
`plugins/pstack/LICENSE`; provenance and sync instructions in
`plugins/pstack/VENDOR_NOTICE.md`.
