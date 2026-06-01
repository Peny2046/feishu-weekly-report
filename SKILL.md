---
name: feishu-weekly-report
description: Generate concise weekly reports from Feishu/Lark materials through lark-cli. Use when the user asks to write, revise, summarize, continue, or imitate a weekly report style using prior weekly reports, last week's next-week plan, current Feishu work documents, Base task views, Sheets, PRDs, meeting notes, or pasted screenshots.
---

# Feishu Weekly Report

## Overview

Use this skill to produce a weekly report that matches the user's existing reporting style: concise, factual, work-oriented, and continuous with prior reports. Prefer `lark-cli` reads for source material; use browser/UI only when CLI cannot discover or read a source.

## Prerequisites

- `lark-cli` is installed and authenticated.
- The user has read access to the relevant Feishu/Lark documents.
- Minimum useful scopes depend on source type:
  - Docs/Wiki docs: `docx:document:readonly`, `docs:document.content:read`, `wiki:wiki:readonly`, `wiki:node:read`
  - Sheets: `sheets:spreadsheet:read`, `sheets:spreadsheet.meta:read`
  - Base: `base:app:read`, `base:table:read`, `base:view:read`, `base:record:read`
  - Discovery only: `search:docs:read` or `space:document:retrieve`

## Workflow

1. **Clarify the week only when necessary.**
   - Default to the current calendar week in the user's timezone.
   - If dates are ambiguous, state the assumed date range briefly.

2. **Collect source material.**
   - Read prior weekly reports first, ideally 2-4 recent entries or a user-provided screenshot.
   - Read last week's `下周计划`; treat it as the promise that this week's report should answer.
   - Read current week work documents, PRDs, Base task views, Sheets, meeting notes, or pasted notes.
   - If the user does not provide URLs, try discovery in this order:
     1. `lark-cli drive +search --as user --query <keyword>` when search scope is available.
     2. `lark-cli drive files list --as user` when directory retrieval scope is available.
     3. The browser/Feishu UI recent documents list, without changing data.
     4. Ask the user for document links if discovery is blocked.
   - For Feishu URLs:
     - Use `lark-cli docs +fetch --api-version v2 --as user --doc <url>` for docx/wiki doc content.
     - Use `lark-cli wiki +node-get --as user --token <url>` to resolve wiki object type and token.
     - Use `lark-cli sheets +info` and `lark-cli sheets +read` for Sheets.
     - Use `lark-cli base +field-list`, `+view-get`, and `+record-list` for Base tables/views.

3. **Build a lightweight personal report profile.**
   - Capture recurring work domains, vocabulary, report structure, level of detail, sentence length, and whether the user prefers paragraphs or numbered items.
   - Do not over-personalize or invent a broad personality profile. Only infer work-report preferences from evidence.

4. **Extract this week's work.**
   - Identify completed or progressed work, decisions made, process/spec definitions, implementation or validation work, coordination tasks, and blockers.
   - Keep only items supported by the supplied sources.
   - Prefer concrete nouns from the source documents, but do not dump low-level details.

5. **Connect last week's plan to this week's report.**
   - Check whether this week's work addresses last week's `下周计划`.
   - Phrase continuity naturally, e.g. "继续推进", "结合联调结果验证", "围绕...进一步梳理".
   - If a planned item is missing from current sources, omit it or mention it cautiously only if the user explicitly asks for gaps.

6. **Draft the weekly report.**
   - Default output sections: `本周工作` and `下周计划`.
   - If the user asks for "分条", use numbered lists.
   - Keep it short: usually 2-3 bullets for `本周工作` and 1-2 bullets for `下周计划`.
   - Use phrases learned from the user's prior reports. For Chinese work reports, common phrasing includes "本周主要...", "完成...", "明确...", "继续推进...", "为后续...打下基础/提供依据/做准备".
   - Avoid marketing language, dramatic claims, and unsupported percentages.

7. **Quality check before responding.**
   - Ensure every major claim is traceable to source material or last week's plan.
   - Ensure this week's work and next week's plan form a coherent chain.
   - Keep the final answer directly usable for Feishu weekly report cells.

## Output Style

Read [references/report-style.md](references/report-style.md) when writing or revising the final text.

## Failure Modes

- If Feishu search or directory listing lacks permissions, use user-provided URLs, visible recent documents, or pasted screenshots instead of repeatedly requesting scopes.
- If a Feishu URL resolves to an unsupported document type, resolve the object type first, then use the relevant `sheets` or `base` command.
- If evidence is thin, produce a conservative draft and label uncertain parts as suggestions only when necessary.
- Do not create, update, delete, share, or send Feishu content while drafting unless the user explicitly asks for that action.
- When publishing or documenting this skill publicly, use only fictional or anonymized examples. Never reuse a user's real company, product, project, customer, metric, or domain-specific work details.
