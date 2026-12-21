# NotebookLM Audio Overview Prompt

Generate the prompt for NotebookLM **Studio → Audio Overview → Customize**. NotebookLM hosts do not follow exact time splits or second-level pauses, so control the episode by **priority and item counts**, and write the **actual items** into the prompt instead of relative labels like "yesterday's notes".

## Choosing the items

Pick from the review-state table and recent entries, after today's archive:

| Priority | Content | Count |
|---|---|---|
| 1 | Today's new words and chunks, grouped (工作 / 日常) | 3–5 |
| 2 | 重点 items (stubborn errors, confusable pairs) | 2–3 |
| 3 | Items due in the next 1–3 days | 2–3 |
| 4 | One long-term spot check from 已掌握, if due | 0–2 |
| End | Quick Chinese → English recall questions | 3–4 |

Rules:

- Take correct language only from 修改后、生词、语法避坑、今日可背的一句话; never from 我的原句.
- Skip any empty priority level and give its slot to priorities 1–2. Never repeat the same item in two levels.
- Keep the whole prompt under about 1,200 Chinese characters. If it gets longer, cut priority 3–4 items first.

## Template

Fill in the angle-bracket parts and output the result in one code block:

```text
请生成一期节奏紧凑的中文主持英语复习播客。中文讲解，英文单词、词块和例句用清晰标准的英语朗读，不要寒暄和闲聊。只使用「英语笔记」里的内容。

一、今日新词（<YYYY-MM-DD>，最重要，讲得最细）
- 工作：<词块1>、<词块2>
- 日常：<词块3>
每个词慢读两遍并强调重音，用一句中文说明意思和使用场景，再读一遍笔记里的例句。

二、顽固易错点（必讲）
- <易错词或易混词对>：逐个字母拼读，说明区别和我容易错在哪里
- <语法坑>：用一组"对 vs 错"的例句说明

三、近期巩固（快速过一遍）
- <词块>、<词块>（来自 <YYYY-MM-DD>）

四、长期抽查（可选）
- <已掌握词块>

结尾快问快答：说出中文意思后稍作停顿，留出思考时间，再揭晓英文说法和拼写提醒。题目：<中文1>、<中文2>、<中文3>
```

After the code block, remind the user to:

1. Click sync/refresh on the notes source in NotebookLM so today's entry is included.
2. Check that the Audio Overview output language is set to Chinese.
