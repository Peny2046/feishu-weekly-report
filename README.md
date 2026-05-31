# Feishu Weekly Report Skill

通过飞书 CLI 自动撰写周报。

Generate concise weekly reports from Feishu/Lark documents with `lark-cli`.

This skill helps an AI coding/work assistant read prior weekly reports, learn the user's reporting style, connect last week's plan with this week's work, and draft a coherent weekly report from current Feishu docs, Sheets, Base tables, PRDs, meeting notes, or screenshots.

## What It Does

- Reads prior weekly reports to infer structure, tone, vocabulary, and length.
- Extracts last week's `下周计划` and uses it as continuity context.
- Reads current work materials through `lark-cli`.
- Summarizes current-week work without inventing unsupported details.
- Produces a short report in the user's style, usually with `本周工作` and `下周计划`.

## Requirements

- Codex or another agent runtime that supports local skills.
- [`lark-cli`](https://github.com/larksuite/cli) installed and authenticated.
- Read access to the relevant Feishu/Lark documents.

Recommended read scopes:

```text
docx:document:readonly
docs:document.content:read
wiki:wiki:readonly
wiki:node:read
sheets:spreadsheet:read
sheets:spreadsheet.meta:read
base:app:read
base:table:read
base:view:read
base:record:read
```

Optional discovery scopes:

```text
search:docs:read
space:document:retrieve
drive:drive.metadata:readonly
```

If discovery scopes are unavailable, users can still provide direct document URLs.

## Installation

Copy this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R feishu-weekly-report ~/.codex/skills/
```

Then invoke it explicitly:

```text
Use $feishu-weekly-report to draft this week's weekly report from these prior reports and current work docs:
<prior weekly report URLs>
<current work document URLs>
```

## Example Prompt

```text
Use $feishu-weekly-report to write this week's report.

Prior weekly report:
https://example.feishu.cn/wiki/...

Current week documents:
https://example.feishu.cn/docx/...
https://example.feishu.cn/base/...?... 

Keep it concise and use numbered bullets.
```

## Output Example

```markdown
**本周工作**

1. 完成训练算法 PRD 的进一步梳理，明确固件、算法 SDK、App 和云端的职责边界。

2. 细化 IMU 次数识别、起杠过滤、绳索单双侧计次等核心逻辑，为后续算法开发和联调提供依据。

**下周计划**

1. 结合实际采集数据验证算法逻辑，重点关注计次准确率、速度/行程误差和动作场景稳定性。
```

## Safety And Privacy

- The skill is read-first. It should not create, edit, delete, share, or send Feishu content unless the user explicitly asks.
- The skill should prefer direct document URLs over broad workspace discovery when possible.
- If search or directory traversal is blocked by Feishu permissions, the agent should ask for links instead of repeatedly requesting broader scopes.
- Generated reports should only include claims supported by source materials or user-provided notes.

## Repository Layout

```text
feishu-weekly-report/
├── SKILL.md
├── README.md
├── LICENSE
├── agents/
│   └── openai.yaml
├── examples/
│   └── prompts.md
└── references/
    └── report-style.md
```

## License

MIT
