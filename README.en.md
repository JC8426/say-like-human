# Say Like Human · 说人话

[中文](README.md) · English

Say Like Human is a skill for AI assistants. With it installed, the assistant answers the question first and then gives its reasons, and its progress reports say what was done and what came of it. When you ask it to revise a draft, it changes the wording and leaves the facts, numbers and conclusions as they are.

It works with Codex, Claude Code and Claude, and there is a short prompt for DeepSeek. It needs no API key and has no other dependencies.

Most of the instructions inside the skill are written in Chinese, and the conversation layer assumes you talk to your assistant in Chinese. The layers for English drafts and academic drafts are written in English.

## Why I made this

I use Codex and Claude for research and project work, and two things kept getting in my way.

The first was that I could not follow their reports. A paragraph would be full of shop talk such as "收口" (wrapped up), "落盘" (persisted) and "对齐口径" (aligned on definitions). I knew every word and still could not tell what had been finished and what was left, so I had to ask again, sentence by sentence.

The second was that the drafts they wrote could not be handed to anyone. One research proposal draft ended almost every paragraph with "this proposal does not claim…" or "this does not establish…". Its method section said the sample size "must be specified" and never said what the sample size was.

Then I read [Hypo-Expression](https://github.com/HypoxanthineOvO/Hypo-Expression), open-sourced by [HypoxanthineOvO](https://github.com/HypoxanthineOvO). It sets out a group of principles for this kind of problem, with many real before-and-after examples. I built this skill on top of it, adding my own conversation rules, my rules for revising English, and a checklist for academic drafts.

## Two layers

| Layer | What it covers | When it applies |
| --- | --- | --- |
| Layer 1: conversation and reporting | What the assistant says to you: answers, technical explanations, progress and completion reports | Every conversation |
| Layer 2: revision | Drafts you will give to other people, in three parts: Chinese, English and academic | When you paste a text and ask for a revision |

The academic part deals with structure first: disclaimers scattered through the draft, and methods that list options without choosing one. It then checks the references and the word count, and revises the language last.

The two layers can be used separately. If you only want answers you can follow, Layer 1 is enough.

## An example

The example below is made up to show what Layer 1 changes.

You ask: will this change affect production?

Without the skill, the assistant might answer:

> The loop is closed, the changes have landed and the definitions are aligned. Overall risk is manageable, although we cannot guarantee that no scenario is affected. Continued monitoring is recommended.

With the skill:

> Yes, in one case: a user who submits an order during the two minutes of the update will see "please retry" once. Nothing else changes. The change is written to `order_service.py` and has not been deployed; I will deploy it after you confirm.

The second answer gives you the answer, the scope of the effect and the current state, so you can decide whether to deploy.

## How to use it

Once it is installed, tell the assistant what you want:

| What you want | What you can say |
| --- | --- |
| A clearer explanation | "说人话" ("say it like a human"), or "Explain that again, and start with what it means for the next step." |
| A revised everyday draft | "Turn this into a weekly report for my colleagues. Keep the data and do not shorten it into a summary." |
| A revised paper or proposal | "First mark the methods that are still undecided and the points only the author can decide, then polish the English. Do not add data or citations." |

## Installation

### Codex

Run this in a terminal on macOS, Linux or WSL. The commands are for a first installation:

```sh
git clone https://github.com/JC8426/say-like-human.git
cd say-like-human
mkdir -p "$HOME/.agents/skills"
test ! -e "$HOME/.agents/skills/say-like-human" &&
  cp -R skills/say-like-human "$HOME/.agents/skills/"
```

Then type `$say-like-human` in Codex, followed by your task. If the skill does not appear in the list, reopen Codex.

- To use it in one project only, put the `say-like-human` folder in that project's `.agents/skills/`.
- If a skill with the same name is already installed, back up the old one and compare the contents before replacing it, so that old and new files do not end up mixed in one folder.

The skill only takes effect when you call it. To have Codex follow these rules in its everyday replies, add the text in [always-on rules](skills/say-like-human/always-on.md) to your own `~/.codex/AGENTS.md`. You do this step by hand.

See the [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

### Claude Code

Clone this repository, then run this from its root:

```sh
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/say-like-human" &&
  cp -R skills/say-like-human "$HOME/.claude/skills/"
```

Call it with `/say-like-human`. To use it in the current project only, put the folder in the project's `.claude/skills/`.

To keep it active in everyday replies, add the [always-on rules](skills/say-like-human/always-on.md) to `~/.claude/CLAUDE.md` and change the skill path in them to `~/.claude/skills/say-like-human/`.

See the [Claude Code skills documentation](https://code.claude.com/docs/en/skills).

### Claude on the web

Download the [latest skill ZIP](https://github.com/JC8426/say-like-human/releases/latest/download/say-like-human.zip). In Claude, open **Customize → Skills → + Create skill → Upload a skill** and upload it.

You can also build the ZIP yourself. From the repository root:

```sh
(cd skills && zip -r ../say-like-human.zip say-like-human)
```

Upload the ZIP of the skill folder. The "Download ZIP" button on the GitHub page gives you the whole repository, and Claude cannot read the skill from that file. If you do not see an upload option, check whether skills are enabled for your account or organisation; see [Claude's upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### DeepSeek

For DeepSeek there is a [prompt](examples/deepseek-prompt.md), which is a short version of this skill. The prompt itself is written in Chinese.

- **Web or app**: paste the prompt at the start of the conversation, then send your question or draft. Paste it again in every new conversation.
- **API**: send the prompt as the `system` message of Chat Completions and put your question or draft in the `user` message. Keep your API key out of the prompt and out of the repository. See the [DeepSeek API documentation](https://api-docs.deepseek.com/api/create-chat-completion/).

The prompt version cannot read the reference files inside the skill, and it cannot check a paper's citations or raw data for you. Where it has nothing to check against, it marks the passage as "待核对" (to be verified), and you need to confirm those passages yourself.

If your client supports skills and you have only switched the underlying model to DeepSeek, install the skill the way that client expects and leave this prompt aside.

## Sources and licence

This repository is maintained by [JC8426](https://github.com/JC8426) and released under the [MIT licence](LICENSE). You are free to use, modify and share it.

The skill bundles the original text of Hypo-Expression 1.3.0, which keeps [its own MIT licence](skills/say-like-human/vendor/hypo-exp/LICENSE) and copyright notice. What was taken and what was changed is recorded in the [vendoring note](skills/say-like-human/vendor/VENDORED.md). My thanks to the original author for putting this method together and open-sourcing it.
