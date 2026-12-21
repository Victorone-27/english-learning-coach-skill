# Review-State Table Rules

The review-state table is the single source of truth for what the user gets wrong, what is due, and what is mastered. It sits directly under the `# 英语笔记` title, above all dated entries.

## Format

```markdown
## 复习状态表

| 知识点 | 类型 | 累计错误 | 最近出错 | 连续独立答对 | 最近测试 | 下次复习 | 状态 |
|---|---|---|---|---|---|---|---|
| efficient | 拼写 | 2 | 2026-12-18 | 0 | 2026-12-18 | 2026-12-19 | 学习中 |
| wait for someone | 语法 | 3 | 2026-12-15 | 1 | 2026-12-20 | 2026-12-22 | 重点 |
| follow up with | 词块 | 0 | — | 1 | 2026-12-20 | 2026-12-22 | 学习中 |

### 已掌握

| 知识点 | 类型 | 掌握日期 | 下次抽查 |
|---|---|---|---|
| align with | 词块 | 2026-12-10 | 2027-01-09 |
```

- **类型**: 拼写 / 语法 / 词块 / 发音.
- **状态**: 学习中 / 重点 / 已掌握.
- Use full `YYYY-MM-DD` dates. Use `—` for "never".

## What gets a row

- Every 【必须改】 error the user actually made.
- New words and chunks worth reviewing (from 生词 and 今日可背的一句话), even with 0 errors.
- Never: optional 【更自然】/【语气选择】 suggestions, AI examples, quoted history, or template examples.

One row per knowledge point. Different misspellings of the same word belong to the same row.

## Counting rules

1. **Error**: the user produced a 【必须改】 mistake on this point. Count at most once per point per day, no matter how often it was corrected that day.
2. **Independent correct**: the user answered correctly without seeing the answer or a revealing hint. Only this increases `连续独立答对`.
3. **Correct after hint / copying / re-practice right after the answer**: record `最近测试`, but do not change `连续独立答对`.
4. Any new error resets `连续独立答对` to 0.
5. Never guess counts. If history is missing, leave the field as `?` and say so.

## Status changes

- **重点**: `累计错误 >= 3` and not mastered. Prioritize in quizzes; mention in Mode 1 when the same pattern shows up.
- **已掌握**: independently correct on at least 3 different days, with at least 7 days between the first and last of those days. Move the row to `### 已掌握` and set `下次抽查` to +30 days.
- **Relapse**: a 已掌握 item answered wrong goes back to the main table as 重点, with `连续独立答对` = 0.

## Next review date

Set `下次复习` whenever the row changes (computed from the session date with a date tool, not by mental arithmetic):

| Result today | 下次复习 |
|---|---|
| New item, or error today | +1 day |
| `连续独立答对` = 1 | +2 days |
| `连续独立答对` = 2 | +4 days |
| `连续独立答对` = 3 | +7 days |
| `连续独立答对` >= 4 | +14 days |
| 已掌握 | +30 days (下次抽查) |

These are starting values; the user may ask to change them.

## Keeping it small

- Keep the main table to about 40 active rows. If it grows beyond that, quiz overdue and 重点 rows first, and add fewer new 0-error chunks per day.
- The 已掌握 list is read only when a long-term spot check is due.
