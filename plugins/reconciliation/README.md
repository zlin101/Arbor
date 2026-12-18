# reconciliation

General-purpose **reconciliation (recon)** workflow for independent acceptance between a
main agent (Verifier) and an assistant/worker (Builder).

Core rule: **the agent that made the change does not sign its own PASS.** Acceptance is
based on the original requirements and the actual artifact/runtime state, never on the
Builder's self-reported summary alone.

## Skills

- `reconciliation` — 建立 Builder→Verifier 移交契约（任务引用、精确 scope、可复现证据、副作用边界）；Verifier 独立复核真实产物（scope、复现、上游门禁、回滚/密钥卫生），签发 PASS / FAIL / BLOCKED；需求冲突或 BLOCKED 时升级给 Owner

## When to use

- 委派实现任务后、在接受或关闭任何实质性/高风险变更之前
- 被要求执行 recon/reconciliation 时
- 与 dual-review-loop 互补：代码变更先过 review 门禁，recon 做最终独立验收；非代码变更（配置、部署、运维、文档）跳过代码 review 门禁、直接验证运行态

## Verdicts

- **PASS** — 所有验收标准均有直接观察到的证据，本轮关闭
- **FAIL** — 存在具体、已观察到的差异，引用 file/line 或命令证据发回 Builder 定点修复后再跑一轮
- **BLOCKED** — 因权限/环境/关键证据缺失无法完成验证（非实现缺陷），升级 Owner 决策后再验

## Precedence

项目门禁优先 → 强制独立 recon（实质性变更、跨模块、部署/集群/数据库、无确定性测试覆盖的高风险变更）→ 轻量自验（仅低风险可逆改动，仍需核对真实 diff 并记录真实验证输出）。
