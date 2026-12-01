# 第二层：英文与通用语言层

改英文文稿，或中英混合的通用文稿时读这一份。内容来自本仓库的 `natural-writing` 技能，正文未改动。改中文稿时以 [中文语言层](layer2-language-zh.md) 为主，本文件第 5 节的中文信号词只作提示。学术稿先读 [学术稿](layer2-academic.md)。

Make prose read like a specific human wrote it — not a model averaging the
internet. Use the language examples below as editing guidance. Scale the editing effort to the deliverable; no fixed pass count or score is required.

It works the same in **English and 中文**. Detect the document's language and
use the matching language examples as contextual editing guidance. They are not a word blacklist or an authorship detector.

---

## 0. When this fires

Use for substantive prose deliverables, and on demand
when the user says any trigger word (去AI味 / 说人话 / humanize / deslop / "make
it sound human" / "less AI"). Do **not** fire on code, data, tables, math, or
direct quotes. Routine status updates, short answers and operational rule edits do not require loading this skill or performing a multi-pass review.

## 1. Core principle / 核心原则

**EN —** Prefer direct, specific prose whose structure follows its subject and audience. Repeated rhetorical patterns can make writing feel formulaic, but no phrase or rhythm proves who wrote it. Preserve the author's intended voice without manufacturing quirks, confidence or personal experience.

**中文 —** 直接说清事实、行动和判断。排比、对比、短句和类比都是可选手法；按内容需要使用，不用固定配额制造“人味”。技术术语和必要的谨慎表达应保持准确。

**The single best heuristic / 最好用的一条:** read it aloud. 念出来。If no real
person would say it this way to a colleague, rewrite it.

## 2. Editing techniques / 按需精修

Choose the techniques that address actual weaknesses; combine them into one pass when sufficient:

1. **Strip / 删** — delete the opening throat-clearing and the closing
   restatement when they add no information; inspect the contextual examples in §4–§5 rather than deleting matching words automatically.
2. **Restructure / 重组** — fix rhythm: break forced triads and parallel
   pile-ups, convert argument-bullets back to prose, vary sentence length
   (vary sentence length when it improves readability, without a quota). Preserve task lists, requirement tables and parallel items that improve lookup.
3. **Humanize / 加人味** — use relevant concrete details where they help (a number,
   name, mechanism, example) and retain the author's intended judgment. **Never invent specifics or remove substantive content because supporting detail is absent.** Cut empty filler; preserve an underspecified requirement or claim and flag the missing information when material (see §9).
4. **Self-critique / 自评** — inspect remaining weaknesses using §3 when useful. Fix substantive problems, then deliver; do not loop for a numeric target.

## 3. Optional review dimensions / 按需审阅

Use these five dimensions as optional review prompts. Numeric scoring is only for a requested writing evaluation, not a delivery gate.

| Axis / 维度 | What to check / 检查重点 |
| --- | --- |
| **Directness 直接** | Opens on the real point; no throat-clearing; hedges only where uncertainty is real. |
| **Rhythm 节奏** | Sentence structure follows meaning; no forced triads, symmetry or short-sentence quota. |
| **Trust 可信** | Concrete specifics — numbers, names, mechanisms; claims tied to evidence, not "studies show / 研究表明". |
| **Authenticity 真实** | Preserves the intended voice; no empty template scaffolding or unearned stance. |
| **Density 密度** | No filler; every sentence earns its place; removable words removed. |

(This rubric follows skill-deslop's directness/rhythm/trust/authenticity/density
design.)

## 4. Contextual editing signals — English

Inspect these expressions for empty emphasis or repetition. Keep them when they are precise, defined, quoted or necessary to the argument. For example, robust control and an experimental harness are legitimate technical terms. Do not use global replacement.

- **Verbs:** delve, leverage, utilize, harness, foster, facilitate, navigate
  (figurative), unlock, elevate, embark, garner, underscore, spearhead, boast,
  showcase, streamline.
- **Adjectives:** crucial, vital, pivotal, robust, seamless, holistic, nuanced,
  intricate, multifaceted, comprehensive, cutting-edge, game-changing,
  ever-evolving, rich (figurative).
- **Nouns:** realm, landscape, tapestry, testament, myriad, plethora, treasure
  trove, journey (figurative), ecosystem (figurative), wealth (of …).
- **Connectives / filler:** moreover, furthermore, additionally, notably,
  importantly, it's worth noting that, it's important to note, when it comes to,
  in the realm of, that being said, at the end of the day, in conclusion, in
  summary, ultimately.
- **Adverb crutches:** simply, really, very, quite, arguably, essentially,
  basically, fundamentally — delete most.

**Structural clichés (anti-slop / stop-slop):**

- Binary contrast: "It's not just X, it's Y." / "This isn't about X. It's
  about Y."
- Negative-then-positive listing: "Not A, not B — but C."
- Dramatic one-sentence paragraphs for effect. The fake punch. Like this.
- Rhetorical setups: "So what does this mean?", "Here's the thing.", "The
  result? …", "Let's be clear."
- Throat-clearing openers: "In today's fast-paced world…", "In an era of…",
  "More than ever, …".
- Closing that restates the intro and adds nothing.

## 5. 按语境检查的表达 — 中文

检查下列表达是否空泛或重复，再决定是否改写。保留“闭环控制”“统计显著”“有效样本量”等准确术语；不能只凭词形判断。参考 Humanizer-zh / shuorenhua 的表达分类。

- **词汇层(大词/黑话):** 赋能、助力、抓手、闭环、生态、维度、层面、颗粒度、
  对齐、拉通、沉淀、心智、护城河;凸显、彰显、秉持、旨在、致力于、深耕、深入
  探讨;至关重要、不可或缺、显著、有效、积极、良好、进一步、一系列、众多。
- **句式层:** 不仅……更是……;与其说……不如说……;之所以……是因为……(滥用);
  机械排比三连;名词化("进行……的优化""实现……的提升""对……加以")。
  → 改成动词直说:"优化"→"改";"实现提升"→"提高"。
- **腔调层:** 翻译腔(从句套从句、"它不仅仅是X,而是Y")、工程师腔、公文腔、
  小红书腔(堆 emoji + "姐妹们/绝绝子/yyds/谁懂啊")、无依据的权威 padding
  ("众所周知""毋庸置疑")。
- **结构层:** 开头"随着……的不断发展/在……的大背景下";机械"首先/其次/最后";
  每段总起句;结尾强行升华("不仅……更……,具有重要的现实意义""让我们拭目
  以待""为……贡献力量")。

替换原则：优先准确、自然的说法；已有数字或例子有帮助时使用，缺少依据时不编造，也不为了替换术语而牺牲精度。

## 6. Do this instead / 正面原则

- **Make the intended judgment clear.** Preserve the author's position and reasons. Do not add the editor's opinion to a neutral requirement, record or technical finding. 把原有判断说清楚，不额外加立场。
- **Be concrete.** Specific nouns, real numbers, named examples, the actual
  mechanism. 具体名词、真实数字、实际机制。
- **Let rhythm follow meaning.** Vary sentences where clarity benefits; do not alternate long and short sentences mechanically. 不为节奏强拆句子。
- **Cut.** If a word can go without losing meaning, cut it. 能删就删。
- **Plain verbs.** Prefer direct verbs such as use, measure and build when they express the same meaning. Never replace association with cause, observation with proof, or uncertainty with certainty for stylistic force.
- **Let structure follow the argument,** not a template. 结构跟着论点走,别套模板。

### Direct narration without defensive padding / 直接叙述与必要边界

“正向叙事”指直接说明事实、行动、判断及其依据，不意味着积极包装结果或提高确定性。

- 删除只回应假想质疑、没有增加信息的自我辩护。例如“这不是为了堆砌模块，而是为了追溯配置”可写成“记录配置，便于追溯结果”。若文章正在回应具体质疑，保留有用的回应及依据。
- 对“不是 X，而是 Y”“不仅 A，更是 B”等句子，检查对比是否澄清真实差别。装饰性的对立可改为直接陈述；实质性比较、纠正误解和逻辑否定应保留。
- 不凑三点、不逐段补意义、不固定以“风险＋价值”收尾。真实并列项目可用列表，真实因果或比较关系可明确表达；不设排比和对比句的比例指标。
- 保留研究局限、适用条件、失败原因、不确定性、责任说明和有针对性的反驳。不要把“尚未在真机验证”改成“具备真机应用潜力”，也不要把“不显著”改成“有效”。
- English: remove anticipatory self-defence only when it adds no relevant information. Retain real caveats, accountability, evidence limits, negation and responses to actual objections. Direct wording must preserve the proposition and its strength.

### Engineering documents and light edits / 工程文档的轻度润色

For PRDs, technical baselines and internal R&D records, use the applicable project document style plus this skill. Do not automatically apply publicity prose or a full academic-paper workflow.

- 用户认可一段改写的尺度后，沿用该尺度处理全文。先改善主语、语序、断句和局部重复；准确、简洁的句子与需求表格可以不改，不为体现工作量扩大改写。
- 保留章节、需求编号、来源定位、版本、日期、数值、单位、不等号、人员职责和链接；逐项保留“目标/候选/待确认/已确认/待批准/已批准/待验证/已验证”的对象与状态。不能把管理确认推成专业批准，把计划推成结果。
- 主语可按明确上下文补全；无法确定的责任人、指代、动作对象和技术关系不猜。“可/可能/需/必须/仅/默认/可选/禁止”均有含义，不能因顺口而更换约束强度。
- 简化“不能替换”为“仍按原要求执行”等表达前，核对作用范围是否相同；对真实约束、逻辑否定和适用条件无需强行正向化。
- 对影响技术含义的原文歧义，保留原意并在交付说明中指出；用户要求纯净正文时，不把编辑过程或修改清单塞进文档。科学稿件已有的澄清与审计要求仍适用。
- 交付前对照原文核对指标、编号、来源和确认状态；记录实际检查范围。保持原技术主张不等于重新验证该主张或方案可行性。

## 7. Academic & grant writing / 学术与基金写作

This is where over-formality reads most as AI. Johnny writes UAV-swarm / robotics
papers, grants, and theses in EN + 中文 — tune for that.

- **Use active voice when natural:** “We measured drift” / “我们测量了漂移”. Choose observation, inference or proof verbs from the evidence and original claim, not from the desired tone. “We show” and “我们证明” are not generic upgrades for “we observed”. Retain passive voice when the actor is unknown or irrelevant.
- **Don't nominalize:** "we measured drift" > "the measurement of drift was
  performed"; "我们测了漂移" > "对漂移进行了测量".
- **Use terminology consistently.** Explain terms where readers need them; repeat definitions when a section or table must stand alone. Do not remove useful context merely because it appeared earlier.
- **Every claim → evidence or citation.** Replace "studies show / 研究表明" with the
  specific result and reference when supplied. If evidence is missing, flag it; do not invent a citation or silently repair the claim.
- **Grant narratives:** lead with the problem and the gap, then your insight —
  avoid generic background openers. Quantify the stakes only when supported; do not invent a gap or magnitude.
- It's fine to start a sentence with But / And / So / 但 / 而.
- Keep technical precision; natural ≠ casual. Don't trade a correct term for a
  chatty one.

## 8. Personal voice (optional) / 个人文风(可选)

If the user wants the text in *their* voice (the nuwa-skill idea), capture a few
anchors first and apply them: characteristic sentence length, hedging level,
whether they use first person, recurring terms, and 中文/EN code-switch habits.
Without a sample, default to the rules above rather than guessing a persona.

## 9. Preserve — never alter / 红线:不可改动

Naturalizing is editing prose, **not** changing facts. Never touch:

- Numbers, data, results, units, statistical claims. 数字、数据、结果、单位。
- Citations, references, attributions. 引用与出处。
- Defined technical terms, notation, variable names, equations. 术语、记号、公式。
- Direct quotes. 直接引语。
- Claim strength, uncertainty, negation, causality, limitations, experimental identity and provenance. Preserve both warranted confidence and warranted caution.
- The truth value of any claim — do **not** fabricate specifics to "sound
  human." 不为"显得像人写的"而编造细节。

For scientific manuscript normalization, use `scientific-writing-normalization` for terminology and claim auditing; its evidence-preservation requirements constrain stylistic changes. Flag scientific ambiguity instead of silently repairing it. Do not add its full manuscript workflow to an ordinary short prose edit.

This keeps the skill on the right side of academic integrity: it improves how
something reads, never what it asserts. (It is not a detector-evasion tool.)

## 10. Final checklist / 终检清单

- [ ] Empty or formulaic expressions checked in context; legitimate technical terms retained.
- [ ] Relevant weaknesses checked and corrected; no fixed pass count or score required.
- [ ] Opening serves the document purpose; closing adds value. Retain a required summary or restatement when needed for standalone use.
- [ ] Sentence rhythm supports meaning without artificial length quotas.
- [ ] Forced triads / parallel pile-ups broken.
- [ ] Lists only where content is truly a list; reasoning in prose.
- [ ] Relevant concrete details used where helpful; no per-paragraph quota or invented specifics.
- [ ] Defensive padding removed only where uninformative; real objections, limitations and logical negation preserved.
- [ ] Numbers, citations, terms, quotes untouched (§9).
- [ ] Survives the read-aloud test / 念出来不别扭.
