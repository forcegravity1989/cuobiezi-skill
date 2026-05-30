# Session Analyzer：你的 AI 编码助手，到底在干什么？

你每天跟 AI 编码助手交互好几小时——Claude Code、Cursor、Codex CLI、Gemini——但你真的知道它背后在做什么吗？调了多少工具，想了多久，哪些操作挂掉了？

说实话，大多数人不知道。

会话文件散在 `~/.claude/projects/`、`~/.cursor/projects/`、`~/.codex/sessions/` 这些目录里，像个黑盒似的。想复盘一次会话？得手动打开 JSONL 一行一行翻——那滋味，跟读电话号码簿差不离。

Session Analyzer 就是干这个的。

## 六种格式，一次搞定

市面上的 AI 编码助手各有各的会话格式：Claude Code 用 JSONL，Cursor 也用 JSONL 但结构不同，OpenCode 有 `step_start/step_finish` 边界标记，Codex CLI 分 legacy 和 newer 两种，Gemini CLI 用单文件 JSON 对象——五种格式，五种结构，五种存储路径。再加上 claude-replay extract 输出的 Replay JSONL，一共六种。

Session Analyzer 基于 [claude-replay](https://github.com/es617/claude-replay) 的格式解析引擎，把这六种格式统一解析成标准的 Turn 结构。扔进去一段文本，它自己就能判断是哪种格式，不用你手动指定。检测顺序是定好的：Replay → Codex → OpenCode → Claude Code → Cursor → Gemini（全文检测优先），自动匹配。

## 两种方式进数据：本地发现和文件上传

本地发现是我觉得最有用的功能。点一下"扫描"，它自动扫一遍你机器上的会话目录——`~/.claude/projects/`、`~/.cursor/projects/`、`~/.codex/sessions/`、`~/.gemini/tmp/`——把所有会话文件列出来。项目名称、轮次多少、调了几个工具、文件大小、最后修改时间，看一眼就知道了。还能按来源分组过滤，搜索项目名称。

文件上传适合会话不在本机的情况。拖拽上传 JSONL/JSON，或者直接粘贴文本内容，都行。

## 三个视角看同一份会话

会话浏览把解析后的 Turn 以可折叠的轮次展示。用户说了什么、助手回复了什么、想了什么（thinking block）、工具调用的参数和返回结果——全在每一轮里。想搜关键词？想只看错误？都有过滤。

统计面板从数据角度看。会话时长、总轮次、用户消息数、助手回复块数、工具调用总数、错误次数、思考块数、文本块数、用户字数、助手字数——十个维度摆在卡片网格里。工具使用有详情表和频率柱状图。我看了几个自己的会话，发现 Read 工具调得最多，Shell 其次——还挺反映工作习惯的。哪个工具报错最多？看一眼柱状图颜色就知道。

原始数据给需要看底层 JSONL 的人。50,000 字符以内完整展示，超长截断，一键复制。

## 技术栈

Next.js 16（App Router + React 19），Tailwind CSS 4，TypeScript 5，Lucide React 图标，Geist 字体。暗黑主题。2026 年该有的都有。

## 谁适合用？

天天跟 AI 编码助手打交道的人——用它复盘工作流，看哪些操作耗时长、哪些工具用得频繁、哪里容易出错。评估 AI 编码助手效率的团队——不用再一行行翻 JSONL，数据都在面板上。好奇 AI 到底在背后做了什么的人——打开本地发现，点开一个会话看就行了。

项目地址在 [claude-replay](https://github.com/es617/claude-replay)，解析引擎的功劳归原作者。Session Analyzer 是把它包装成了 Web 界面，加了统计和浏览。