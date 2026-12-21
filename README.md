# English Learning Coach Skill

一套面向中文母语职场人的英语学习 Agent Skill：**日常 / 职场对话纠错 + 基于复习状态表的间隔复习 + 安全的笔记归档 + NotebookLM 通勤复习播客**，每天只需要说几句指令就能跑完整个学习闭环。

## 核心特性

### 1. 对话纠错（Mode 1）

- 支持纯英文或中英混杂输入。
- 每处修改都分成三类：**【必须改】**（拼写、语法、搭配错误）、**【更自然】**、**【语气选择】**。只有【必须改】会记进错题，不会把你本来就对的表达当成错误。
- 保留原句意思：不会把 "I'll try to finish" 改成 "I'll finish" 这种改变承诺强度的写法。
- 按情况调整篇幅：句子正确就简短回应接着聊，出错多或重复犯错时才给完整讲解，并安排一次主动重练。
- 拼写记忆和发音分开标注：`e-ffi-cient（双写 f）` 用来记拼写，`ef-FI-cient /ɪˈfɪʃ.ənt/` 用来练发音。

### 2. 间隔复习测验（Mode 2）

- 只从你自己的笔记出题。
- 笔记顶部有一张 **复习状态表**，记录每个知识点的累计错误、连续独立答对次数和下次复习日期；复习时优先考逾期、到期和「重点」知识点，真正掌握后自动降低频率，再错会重新进入重点复习。
- 默认 6 题约 3 分钟（3 拼写 + 2 语法 + 1 翻译），也有 1 分钟快速版、强化版和只考拼写的「拼写排雷」。
- 出题不剧透：拼写题只给中文意思、首字母加空格或音节提示，不会把完整单词写在题目里。
- 拼写逐字母严格批改；翻译题分别看意思、语法和目标词块，正确的同义表达也算对。

### 3. 存档与 NotebookLM 播客提示词（Mode 3）

- 支持 **Google Docs** 和 **本地 Markdown** 两种笔记，写不了时会输出 Markdown 让你自己粘贴，绝不整篇重写导致历史丢失。
- 同一天多次存档会合并到当天条目，重复说「存档」不会重复写入。
- 写完自动回读校验，并如实报告是否写入成功。
- 存档前自动把同事、客户姓名和项目代号换成泛称（可以关闭）。
- 生成中文 NotebookLM 音频概览提示词，直接写好当天的具体单词和易错点，按优先级排序，不依赖 NotebookLM 做不到的精确时长分配。

## 目录结构

```text
english-learning-coach/
├── SKILL.md                         # 核心指令：主流程与规则
├── references/
│   ├── review-state.md              # 复习状态表：统计口径、掌握标准、下次复习日期
│   ├── archiving.md                 # 存档流程：存储模式、能力检查、同日合并、回读校验
│   └── notebooklm-prompt.md         # NotebookLM 音频概览提示词模板
├── templates/
│   ├── english-notes-template.md    # 空白笔记模板（从这里开始）
│   └── english-notes-example.md     # 填好内容的示例（仅供参考，不要加入笔记）
├── notebooklm/
│   └── chat-system-prompt.md        # NotebookLM 对话、闪卡、测验的自定义指令
├── README.md
└── LICENSE
```

## 快速开始

### 1. 安装 Skill

把整个 `english-learning-coach/` 文件夹放进支持 Agent Skills（`SKILL.md`）的工具里，例如 Gemini CLI、Claude Code 等。如果只能用系统提示词，就把 `SKILL.md` 和 `references/` 里的内容一起提供给模型。

Google Docs 模式需要客户端能读写 Google Drive / Docs；没有这类工具时，可以用本地 Markdown 模式，或者让 AI 输出内容后你自己粘贴。

### 2. 准备「英语笔记」

- **Google Docs（推荐，搭配 NotebookLM）**：在 Google Drive 新建一个名为 `英语笔记` 的文档，把 `templates/english-notes-template.md` 的内容复制进去，再把它添加为 NotebookLM 笔记本的来源。
- **本地 Markdown**：把 `templates/english-notes-template.md` 复制成你的笔记文件，开始学习时告诉 AI 文件路径。

想看填好后的样子，可以参考 `templates/english-notes-example.md`，但不要把它加进笔记或 NotebookLM。

### 3. 常用指令

| 场景 | 示例指令 |
|---|---|
| 开始学习（先选复习还是直接聊） | `开始今天英语学习` / `Let's practice English` |
| 3 分钟综合复习 | `先来点复习` / `复习考试` |
| 只考拼写 | `拼写排雷` |
| 只复习，不接着聊 | `今天只复习` |
| 只改一句话 | `帮我改一下这句话：...` |
| 只存档 | `英语笔记存档` |
| 只生成播客提示词 | `生成音频概览提示词` |
| 结束打卡（存档 + 小结 + 播客提示词） | `结束今天的英语学习` |

### 4. 搭配 NotebookLM 通勤复习

1. 在 NotebookLM 新建笔记本，添加你的 Google Doc「英语笔记」作为来源。
2. 点击对话框右上角 **配置笔记本（Configure chat）**，粘贴 `notebooklm/chat-system-prompt.md` 里的全局指令，并把「初始关注方向」换成你自己的情况。
3. 每天打卡存档后，在左侧来源里点 **同步刷新**。
4. 把 Skill 生成的提示词粘贴到 **Studio → 音频概览（Audio Overview）→ 自定义（Customize）**，确认输出语言是中文，然后生成。

## License

MIT License
