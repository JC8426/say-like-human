---
name: johnny-say-like-human
description: >-
  Say Like Human · 说人话。让 AI 的回答读得懂，让对外交付的文稿读着像人写的。
  两层：第一层管助手和 用户的日常对话、技术解释、进度与完成汇报；第二层管对外文稿的改稿，
  包括中文语言层、英文语言层和学术稿的 dehedge 与核对。触发：说人话、看不懂、别用黑话、
  去AI味、润色、改稿、dehedge、say like human、make it readable、de-AI。
---

# Say Like Human · 说人话

这个技能有两层，按任务选一层读，不必全读。

| 任务 | 读哪份 |
| --- | --- |
| 和用户 对话、解释技术问题、汇报进度、交付结果 | [第一层：对话与汇报](layer1-conversation.md) |
| 改中文文稿（公众号、报告、说明、邮件） | [第二层：中文语言层](layer2-language-zh.md) |
| 改英文文稿，或中英混合的通用文稿 | [第二层：英文与通用语言层](layer2-language-en.md) |
| 改学术稿（proposal、论文、学位论文章节、课程报告） | 先读 [第二层：学术稿](layer2-academic.md)，再按语言读上面对应的语言层 |

用户说"说人话"时：如果他在评价助手刚才的回答，按第一层重新回答同一个问题；如果他贴了一段文稿，按第二层改稿。

## 两层怎么分工

第一层管助手自己说的话。目标是 用户只看这一条回复，就知道答案和主要理由，不用追问"所以呢""到底改了什么"。

第二层管要交给别人看的文稿。用户读懂内容之后，用这一层把文稿改到可以对外交付的质量。文稿正文按文稿作者的身份写；交付时附带的说明仍是助手对用户 说的话，按第一层写。

两层共用三个判断问题，遇到一个可疑的写法时依次看：

1. 它在这里承载了什么。删掉以后，读者是否失去信息、关系或作者的态度。
2. 它是否符合当前文体的惯例。
3. 同类写法是否过密。

这三个问题出自 Hypo-Expression 的语言层。按功能判断，不按词表判断：破折号、"不是……而是……"、三项并列本身都不是问题。

## 常驻规则

第一层每一条回复都要用到，而技能只在相关任务出现时才加载。把 [always-on.md](always-on.md) 的内容贴进 Codex 的 `AGENTS.md` 或 Claude Code 的 `CLAUDE.md`，让它在每次会话里生效。

## 不做的事

- 不改事实、数字、引用、术语、直接引语，也不改判断的强弱。
- 不以通过 AI 检测为目标。有人天生这样写，检测工具也会把人写的文字判成机器写的。
- 不替作者做决定。总体、样本量、主要结论这类选择由作者定，需要时在对话里问。

## 来源与许可

- 第一层在 原有的 `johnny-conversation-style` 基础上，补充了 Hypo-Expression"沟通"操作中的规则。
- 第二层的中文语言层引用 Hypo-Expression 的核心原则和语言层；英文与通用语言层来自本仓库的 `natural-writing`；学术稿部分是 `academic-dehedge` 的 0.2 版。
- [Hypo-Expression](https://github.com/HypoxanthineOvO/Hypo-Expression)（作者 HypoxanthineOvO，MIT 许可）1.3.0 版的技能目录原样保存在 [vendor/hypo-exp](vendor/hypo-exp/)，许可全文见 [vendor/hypo-exp/LICENSE](vendor/hypo-exp/LICENSE)，取用说明见 [vendor/VENDORED.md](vendor/VENDORED.md)。感谢原作者把这套判例整理出来并开源。
