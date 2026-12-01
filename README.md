# Say Like Human · 说人话

中文 · [English](README.en.md)

这是一个给 AI 助手用的技能（skill）。装上之后，AI 回答问题时先给答案、再讲理由，汇报进度时说清楚做了什么和结果怎样；你让它改稿时，它只改表达，事实、数字和结论保持原样。

它适用于 Codex、Claude Code 和 Claude，DeepSeek 可以用一份精简的提示词。不需要 API 密钥，也没有其他依赖。

## 为什么做这个

我平时用 Codex 和 Claude 做研究和项目，最常遇到两个麻烦。

第一个是看不懂它们的汇报。一段话里全是"收口""落盘""对齐口径"，字都认识，但不知道到底做完了什么、还差什么，只能一句一句追问。

第二个是它们写的文稿交不出去。比如一份研究计划书的草稿，几乎每段都以"本文不主张……""这并不证明……"结尾，方法部分写的是"应当明确样本量"，却始终没有说样本量是多少。

后来我读到 [HypoxanthineOvO](https://github.com/HypoxanthineOvO) 开源的 [Hypo-Expression](https://github.com/HypoxanthineOvO/Hypo-Expression)，它把这类问题整理成了一套原则和大量真实的改稿例子。我在它的基础上，加上自己原有的对话规则、英文改稿规则和学术稿的检查步骤，合成了这个技能。

## 它分两层

| 层 | 管什么 | 什么时候用 |
| --- | --- | --- |
| 第一层：对话与汇报 | AI 自己对你说的话：回答、技术解释、进度和完成汇报 | 平时每一次对话 |
| 第二层：改稿 | 你要交给别人看的文稿，分中文、英文和学术稿三部分 | 你贴一段文字让它改的时候 |

学术稿那部分会先处理结构上的问题，例如到处都是的免责句、只列备选不做决定的方法，然后核对参考文献和字数，最后再改语言。

两层可以分开用。只想让 AI 的回答好懂，用第一层就够了。

## 一个例子

下面是自拟的例子，用来说明第一层带来的差别。

你问：这次改动对线上有影响吗？

没装的时候，AI 可能这样回答：

> 已完成收口，相关改动已落盘，口径已对齐。整体风险可控，但不能保证所有场景均无影响，建议后续持续观察。

装了之后：

> 有影响，但只在一种情况下：用户如果正好在更新的那两分钟里提交订单，会看到一次"请重试"。其他功能不变。改动已经写进 `order_service.py`，还没有发布，等你确认后我再发。

第二段告诉了你答案、影响范围和现在的状态，你可以直接决定发不发。

## 怎么用

装好以后，直接对 AI 说你要什么：

| 想做什么 | 可以这样说 |
| --- | --- |
| 让解释好懂一点 | "说人话。"或者"重新讲一遍，先说这对下一步有什么影响。" |
| 改一份普通稿件 | "改成发给同事的中文周报，保留数据，不要缩成摘要。" |
| 改论文或开题稿 | "先标出还没定的方法和只有作者才能决定的内容，再润色英文；不要补造数据或引文。" |

## 安装

### Codex

在 macOS、Linux 或 WSL 的终端里执行。下面的命令用于第一次安装：

```sh
git clone https://github.com/JC8426/say-like-human.git
cd say-like-human
mkdir -p "$HOME/.agents/skills"
test ! -e "$HOME/.agents/skills/say-like-human" &&
  cp -R skills/say-like-human "$HOME/.agents/skills/"
```

装好后，在 Codex 里输入 `$say-like-human`，后面接你的任务。技能没有出现在列表里时，重新打开 Codex。

- 只想在一个项目里用：把 `say-like-human` 文件夹放进那个项目的 `.agents/skills/`。
- 以前装过同名的技能：先备份旧的，比较内容后再替换，免得新旧文件混在同一个文件夹里。

技能只在你调用它的时候才起作用。想让 Codex 平时的回复也按这套规则来，需要把[常驻规则](skills/say-like-human/always-on.md)里的那段话加进你自己的 `~/.codex/AGENTS.md`，这一步要手动做。

参见 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

### Claude Code

克隆本仓库后，在仓库根目录运行：

```sh
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/say-like-human" &&
  cp -R skills/say-like-human "$HOME/.claude/skills/"
```

用 `/say-like-human` 调用。只想在当前项目里用，就把文件夹放进项目的 `.claude/skills/`。

想让它平时也生效，把[常驻规则](skills/say-like-human/always-on.md)加进 `~/.claude/CLAUDE.md`，并把里面的技能路径改成 `~/.claude/skills/say-like-human/`。

参见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。

### Claude 网页版

下载[最新版本的技能 ZIP](https://github.com/JC8426/say-like-human/releases/latest/download/say-like-human.zip)，然后在 Claude 里依次打开 **Customize → Skills → + Create skill → Upload a skill**，把它传上去。

也可以自己打包。在仓库根目录运行：

```sh
(cd skills && zip -r ../say-like-human.zip say-like-human)
```

要上传的是技能文件夹打成的 ZIP。GitHub 页面上"Download ZIP"下载的是整个仓库，Claude 读不出里面的技能。看不到上传入口的话，请检查账号或所在组织是否开启了技能功能，详见 [Claude 官方上传说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

### DeepSeek

给 DeepSeek 准备的是一份[提示词](examples/deepseek-prompt.md)，内容是这个技能的精简版。

- **网页或 App**：把提示词贴在对话开头，再发你的问题或文稿。每开一个新对话都要重新贴一次。
- **API**：把提示词作为 Chat Completions 的 `system` 消息，问题或文稿放在 `user` 消息里。API 密钥不要写进提示词，也不要放进仓库。参见 [DeepSeek API 文档](https://api-docs.deepseek.com/api/create-chat-completion/)。

提示词版读不到技能里的参考资料，也无法替你核对论文的引文和原始数据。遇到它没有材料可查的地方，它会标出"待核对"，这些地方需要你自己确认。

如果你用的是支持技能的客户端，只是把背后的模型换成了 DeepSeek，那就按那个客户端的方法安装技能，不用这份提示词。

## 来源与许可

这个仓库由 [JC8426](https://github.com/JC8426) 维护，按 [MIT 许可](LICENSE)发布，可以自由使用、修改和分享。

技能里随附了 Hypo-Expression 1.3.0 的原文，它保留[上游自己的 MIT 许可](skills/say-like-human/vendor/hypo-exp/LICENSE)和版权声明，取用范围和改动见[来源说明](skills/say-like-human/vendor/VENDORED.md)。感谢原作者把这套方法整理出来并开源。
