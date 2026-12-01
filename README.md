# Say Like Human · 说人话

让 AI 先答问题，把理由讲清楚；帮你改稿时，不把事实、数字和结论一并改掉。适合技术解释、进度汇报、中英文文稿和学术写作。不需要额外的 API 密钥或依赖。

| 想做什么 | 怎么问 |
| --- | --- |
| 让解释好懂一点 | “重新讲一遍，先说这对下一步有什么影响。” |
| 改一份普通稿件 | “改成发给同事的中文周报，保留数据，不缩成摘要。” |
| 改论文或开题稿 | “先标出还没定的方法和只有作者才能决定的内容，再润色英文；不要补造数据或引文。” |

普通回复走对话与汇报规则；普通稿按中文或英文改；学术稿先检查研究表述、方法和证据，再改语言。三种用法不必一起运行。

## Codex

在 macOS、Linux 或 WSL 的终端执行（首次安装）：

```sh
git clone https://github.com/JC8426/johnny-say-like-human.git
cd johnny-say-like-human
mkdir -p "$HOME/.agents/skills"
test ! -e "$HOME/.agents/skills/johnny-say-like-human" &&
  cp -R skills/johnny-say-like-human "$HOME/.agents/skills/"
```

在 Codex 输入 `$johnny-say-like-human`，跟上任务。只想给一个项目用，就把目录放进该项目的 `.agents/skills/`。如果已经装过同名技能，先备份和比较再替换，别套出两层同名目录。技能没有出现在列表时，重新打开 Codex。

想让日常回复默认按这套规则写，可以把[常驻规则示例](skills/johnny-say-like-human/always-on.md)合并到自己的用户级 `~/.codex/AGENTS.md`。安装技能本身不会替你修改它。参见 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

## Claude

**Claude Code：** 克隆本仓库后，从仓库根目录运行：

```sh
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/johnny-say-like-human" &&
  cp -R skills/johnny-say-like-human "$HOME/.claude/skills/"
```

用 `/johnny-say-like-human` 调用；只对当前项目用就放进项目的 `.claude/skills/`。可选：把常驻规则合并到 `~/.claude/CLAUDE.md`，把技能路径改成 `~/.claude/skills/johnny-say-like-human/`。参见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。

**Claude 网页版：** 从仓库根目录生成只包含该技能的 ZIP：

```sh
(cd skills && zip -r ../johnny-say-like-human.zip johnny-say-like-human)
```

在 Claude 的 **Customize → Skills → + Create skill → Upload a skill** 上传。若没有上传入口，请检查账号或组织是否启用了相关能力。不要上传 GitHub 自动生成的整个仓库 ZIP。[Claude 官方上传说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

## DeepSeek

**网页或 App：** 把 [DeepSeek 提示词](examples/deepseek-prompt.md) 贴到对话开头，再发正文或问题。它是可复制的写作提示词，不会安装文件、自动读取参考资料或跨会话启用。

**API：** 将同一份提示词作为 Chat Completions 的 `system` 消息内容，正文或问题放在 `user` 消息。不要把 API 密钥放进提示词或仓库。[DeepSeek API 文档](https://api-docs.deepseek.com/api/create-chat-completion/)。

如果你用的是支持 Agent Skills 的客户端，只是把模型换成 DeepSeek，技能应按**客户端**的规则安装。提示词版不会自动核对论文引文或原始数据，缺少材料就明确标注待核对。

## 来源与许可

本仓库只包含 Say Like Human，不包含其他技能或现有的个人全局配置。项目由 [JC8426](https://github.com/JC8426) 维护。随附的 Hypo-Expression 1.3.0 适用[上游 MIT 许可](skills/johnny-say-like-human/vendor/hypo-exp/LICENSE)，详见[来源说明](skills/johnny-say-like-human/vendor/VENDORED.md)。该许可不自动适用于本仓库的其余内容；此仓库暂未为其余内容声明单独的开源许可证。
