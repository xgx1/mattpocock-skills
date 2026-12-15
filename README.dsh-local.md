# mattpocock-skills

DSH 技能分组仓：**mattpocock-skills**

- **上游**：https://github.com/mattpocock/skills
- **说明**：本仓内容以本机实际使用的版本为准（可能已对上游做过改名/翻译/本机适配）。
  上游只作祖先与对照——**不要用上游覆盖本地**（见 MyAI `docs/adr/0006`）。

## 内容

- `ask-matt`
- `chief-of-staff`
- `claude-handoff`
- `codebase-design`
- `code-review`
- `diagnosing-bugs`
- `domain-modeling`
- `grilling`
- `grill-me`
- `grill-with-docs`
- `handoff`
- `implement`
- `implement-spec`
- `improve-codebase-architecture`
- `loop-me`
- `pr`
- `prototype`
- `research`
- `retro`
- `setup-matt-pocock-skills`
- `setup-ts-deep-modules`
- `software-factory`
- `tdd`
- `teach`
- `to-questionnaire`
- `to-spec`
- `to-tickets`
- `triage`
- `wait-what`
- `wayfinder`
- `wizard`
- `writing-beats`
- `writing-for-agents`
- `writing-fragments`
- `writing-shape`

由 `dsh-extensions/install-skill.sh` 软链进 `~/.dsh/skills/`。
## 2026-12-16 本地合并（TDD 单入口）

- `skills/engineering/tdd` 成为 TDD 单入口：frontmatter description 增加中文触发词与「本机双模式」说明，
  正文末尾新增「Modes」表。
- 新增 `skills/engineering/tdd/references/write-feature.md`（合并自 `self-dsh/tdd-write-feature`）。
- `self-dsh/tdd-write-feature` 不再单独安装（`skills.disabled` 有 `skill:tdd-write-feature`），
  `tdd-fanout` 与 `add-software-feature` 的引用已改指 `tdd`。
