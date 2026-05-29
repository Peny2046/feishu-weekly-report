# Report Style

## Default Format

Use this structure unless the user requests a different one:

```markdown
**本周工作**

1. ...

2. ...

**下周计划**

1. ...

2. ...
```

For English or non-Chinese reports, keep the same logic but translate headings and phrasing to the user's prior report language.

## Style Rules

- Write in the user's prior report language. Default to concise Chinese for Feishu workplace reports when no other language is evident.
- Prefer one sentence per bullet; allow two clauses when needed.
- Keep the report work-focused and understated.
- Use "完成", "明确", "梳理", "细化", "推进", "验证", "优化", "对齐" for work actions.
- Use "为后续...提供依据/做准备/打下基础" only when the source supports a downstream purpose.
- Avoid "显著", "全面", "大幅", "深度", "赋能", "闭环" unless the user's prior report uses them.
- Avoid overexplaining implementation details; summarize technical work at the decision/process/validation level.

## Continuity Pattern

When prior report has `下周计划`, make this week's `本周工作` answer it:

- Prior: "推进正式数据采集" -> Current: "结合实际采集数据验证..."
- Prior: "优化脚本字段和画面要求" -> Current: "继续整理动作库/课程库相关需求..."
- Prior: "为后续算法优化提供数据基础" -> Current: "围绕训练算法 PRD 细化指标和验收标准..."

## Length Targets

- Very concise: 2 bullets in `本周工作`, 1 bullet in `下周计划`.
- Normal: 3 bullets in `本周工作`, 2 bullets in `下周计划`.
- Detailed: only when the user asks for more detail.

## Evidence Rules

- Treat prior weekly reports as style and continuity evidence, not as proof of current-week completion.
- Treat current-week docs, task tables, meeting notes, and user-provided notes as current-week evidence.
- If a source shows a plan or PRD but not completion, phrase as "梳理/明确/细化/对齐" rather than "完成开发/落地".
- Do not invent metrics, dates, owners, blockers, or completion status.
