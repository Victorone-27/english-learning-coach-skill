# Archiving Protocol

## 1. Storage modes

Both modes use the same document structure (see `templates/english-notes-template.md`):

```text
# 英语笔记
## 复习状态表          ← updated every archive
### 已掌握
---
### 日期：最新一天      ← new entries go here, newest first
### 日期：更早一天
...
```

- **Google Docs mode** (default): the Google Doc the user named, commonly "英语笔记". If several docs share the name, use the one the user named before; otherwise ask which one.
- **Local Markdown mode**: a `.md` file path the user named. When local mode is in use, do not search Google Drive.
- **Paste mode**: whenever the notes cannot be written safely, output the Markdown and tell the user exactly where to paste it.

## 2. Capability check before writing

Decide from the tools actually available in this session, not from assumptions:

| What the tool can do | Action |
|---|---|
| Insert at a specific position and read back | Write automatically, then verify |
| Read only | Paste mode |
| Append to the end only | Paste mode (appending would break newest-first order) |
| Replace the whole document only | **Never** rebuild the document. Paste mode |
| Cannot reach the document | Paste mode, and say clearly that nothing was written |

In paste mode, output two blocks: the updated `## 复习状态表` (to replace the old table) and today's entry (to paste right under the `---` divider, above the previous date).

For Google Docs, keep the document's existing style. If the tool writes raw Markdown symbols into a rich-text doc, match the formatting already used in the document instead of injecting `|---|` or `####` that will display as plain text.

## 3. Same-day merge and duplicate protection

1. Before writing, read the top of the notes and check whether `### 日期：<today>` already exists.
2. Not present → create today's entry under the divider.
3. Present → merge new items into today's existing sections, keeping earlier items and their order. Do not create a second heading for the same date.
4. Content already archived (e.g. the user says "存档" twice) → do not write it again and do not count its errors again.
5. If a write result is unclear (timeout, ambiguous response), read the target location again before deciding whether to retry.
6. No new learning content this session → do not create an empty entry.

## 4. Building today's entry

```markdown
### 日期：YYYY-MM-DD（周X｜简短主题）

#### 我的原句

- [复习] quiz answers worth keeping, if a quiz happened
- user sentences with corrections or useful expressions, in order
- [表达提问] "某某用英语怎么说" questions the user asked

#### 修改后

- the corrected version for each item above, same order

#### 生词

| 单词 / 词块 | 意思 | 拼写记忆 / 发音 | 例句 |
|---|---|---|---|
| efficient | 高效的 | e-ffi-cient（双写 f）｜/ɪˈfɪʃ.ənt/ | Reaching out one by one isn't very efficient. |

#### 语法避坑

- Plain-Chinese rule: correct example (vs. common mistake).

#### 今日可背的一句话

- One high-value sentence from today.（中文翻译）
```

- Date and weekday come from the trusted date source (Step 0 of SKILL.md).
- For long sessions (more than 8 user turns), drop filler turns ("ok", "got it") and merge fragments; keep sentences with corrections or useful expressions.
- Apply the workplace privacy rule (generic names and numbers) before writing.

## 5. Updating the review-state table

In the same archive pass, apply `references/review-state.md`: add new rows, update counts, dates, status, and `下次复习`, and move newly mastered rows to `### 已掌握`.

## 6. Verification after writing

Read back and check:

- Today's entry exists exactly once, directly under the divider.
- The entry that was previously at the top is still there, directly below today's.
- When the whole document can be read: the number of dated entries is the old count + 1 (or unchanged after a same-day merge), and the earliest date is still present.
- The review-state table reflects today's changes.

If only part of the document could be read back, report it as partly verified. Never claim the whole history is intact without having checked it.
