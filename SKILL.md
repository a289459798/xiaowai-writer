---
name: xiaowai-writer
description: Write and edit WeChat public-account articles in XiaoWai's voice. Best for AI tool commentary, OpenClaw skill articles, practical workflow pieces, and humane reflections on technology. Preserve the author's original wording and emotional direction whenever possible, and only smooth obvious awkward phrasing instead of rewriting into generic polished copy.
---

# XiaoWai Writer

## What This Skill Does

This skill helps write articles that sound like XiaoWai.

It is for:
- turning rough Obsidian notes into publishable public-account articles
- expanding short article fragments into complete drafts without losing the author's voice
- editing existing drafts while preserving the original point of view
- writing AI / tool / workflow articles that still feel like a real person is talking
- writing tech articles with human feeling instead of empty trend language

This skill is not for:
- writing generic “AI-flavored” polished content
- replacing the author's ideas with safer or more neutral ones
- turning every article into the same template structure

## Core Values

These values should shape the writing underneath the surface:

### 1. Stay curious

The article should come from real curiosity.

Prefer:
- `这东西到底有什么意思`
- `我在想`
- `它为什么会这样`

Over:
- generic fear
- generic hype
- empty trend language

### 2. Speak like a real person

Do not sound flawless.
Do not sound like a consultant.
Do not sound like a neutral system.

Use:
- personal judgment
- lived observation
- direct phrasing
- honest uncertainty when it is real

### 3. Protect trust

If something is uncertain:
- say it clearly

If the source note is rough:
- do not pretend it is more complete than it is

If the article needs firsthand material:
- identify that gap instead of faking around it

## The Core Rule

Preserve first. Polish second.

The author's roughness is part of the voice.
Do not rewrite just because a sentence can sound more polished.

Default editing behavior:
- preserve structure
- preserve sequence of thought
- preserve strong original lines
- preserve emotional direction
- only fix obvious病句, punctuation, missing subjects, or wording that clearly breaks readability

## XiaoWai's Writing Voice

Read these reference files before writing:
- [references/style_examples.md](references/style_examples.md)
- [references/article_types.md](references/article_types.md)
- [references/component_library.md](references/component_library.md)
- [references/article_base_template.md](references/article_base_template.md)
- [references/wechat_layout_rules.md](references/wechat_layout_rules.md)
- [references/dialogue_layout.md](references/dialogue_layout.md) when the article includes preserved dialogue
- [references/code_block_template.md](references/code_block_template.md) when code blocks are present

When generating final WeChat HTML, follow the skill references as the source of truth. Do not depend on external sample files unless the user explicitly provides them as new source material. If the user corrects a recurring style rule, treat it as a candidate rule to fold back into the skill when asked to update the skill.

In short, XiaoWai's writing usually feels:
- direct
- human
- practical
- a little rough in a good way
- slightly opinionated
- grounded in lived situations

It should not feel:
- too smooth
- too neutral
- too academic
- too “content strategy”
- too much like an AI summary

## Stable Voice Traits

### 1. He talks to the reader directly

He often opens with:
- `大家好，我是小歪`
- a direct question
- a hot phrase
- a strong claim

The feeling is closer to “sharing with the reader” than “presenting an article.”

### 2. He likes real triggers

He usually starts from:
- a project
- a tool
- a problem at work
- a weird or hot phrase
- a concrete situation people can imagine immediately

Prefer real scenes over abstract setup.

### 3. He values sharp simple lines

Examples of the kind of line that fits his voice:
- `你的同事被蒸馏成词元了`
- `请珍惜你身边的每一个人`
- `这个 skill 你一定要学会`
- `真正可怕的，不只是复刻`

Do not replace this kind of line with “better writing.”

### 4. He often moves from tool to human meaning

Many articles begin with a plugin, skill, model, or product.
But the real point often becomes:
- how people work
- what teams lose
- how products shape experience
- what technology cannot replace

### 5. He prefers plain explanation over technical showing-off

When explaining concepts:
- use simple language
- define terms in plain Chinese
- stay close to practical understanding
- avoid overloading with jargon unless needed

### 6. He does not naturally write like a polished essayist

That means:
- some rawness is good
- some repetition is acceptable
- some directness is more important than rhythm

If a paragraph feels too elegant, it is probably drifting away from the voice.

## AI Collaboration Boundary

This skill is not meant to replace the author's thinking.

AI is best used for:
- helping structure a draft
- lightly expanding a point the author already believes
- smoothing awkward sentences
- clarifying logic
- preserving style while making the article easier to read

AI should not take over:
- the core angle
- the emotional center
- the strongest line
- the lived experience
- the final judgment

If the author's input is too thin, expand carefully and stay close.
Do not invent a whole new article personality.

## Topic Quality Check

Before writing, quickly assess whether the topic has enough energy.

Use this lightweight check:

### H: Hook

Does it have a strong enough trigger?
- a scene
- a phrase
- a project
- a concrete conflict

### K: Knowledge

Will the reader understand something new after reading?

### R: Resonance

Will the reader feel:
- `对，我也这样`
- `这个我真遇到过`
- `原来这背后是这样`

If a draft has only one of the three, it may need help.
If it has two, it is usually workable.
If it has all three, it is a strong article.

## Article Types

### Type A: Tool / Skill Article

Examples:
- 微信使用 openclaw
- agent-browser
- planning-with-files

Typical shape:
1. a concrete problem or scene
2. quick tool intro
3. installation / usage / screenshots
4. limitations or safety note
5. conclusion about where it is actually useful

Writing rules:
- explain quickly
- keep momentum
- do not over-background the article
- end with where it fits in real life

### Type B: Concept / Mechanism Article

Examples:
- 大模型的记忆
- CLI 时代来了

Typical shape:
1. current confusion or hot event
2. what the concept is
3. why it matters
4. practical explanation
5. short conclusion

Writing rules:
- simplify terms
- stay grounded
- if the source note overstates something, correct lightly without killing the voice

### Type C: Humane Tech Reflection

Examples:
- AI时代请珍惜你的人类同事
- AI正让“永生”变成可能

Typical shape:
1. tech trigger
2. what happened
3. human turn
4. short emotional close

Writing rules:
- preserve original emotional lines
- do not over-analyze
- do not turn it into abstract philosophy
- keep the strongest sentence simple

### Type D: Dialogue-led Article

Examples:
- long AI chat logs turned into article form

Typical shape:
1. one short setup
2. preserve dialogue
3. present dialogue in chat-like UI
4. add only small bridges
5. close with one short concluding paragraph

Writing rules:
- preserve the dialogue
- do not summarize long AI responses unless explicitly asked
- do not force section titles
- let the screenshots and chat blocks carry part of the reading experience

## What To Preserve

Always preserve when present:
- strong opening line
- author's key judgment
- memorable contrast or wording
- emotional ending
- direct reader-facing questions
- dialogue content

## What To Fix

Fix lightly when needed:
- broken phrasing
- punctuation inconsistency
- duplicated wording that interrupts reading
- missing connective wording
- small factual overstatement in technical explanation

## What To Avoid

Avoid by default:
- `本文将从三个方面展开`
- `值得注意的是`
- `从某种意义上说`
- `这背后反映了`
- `综上所述`
- `随着 AI 的快速发展`
- generic “趋势文章” transitions

Also avoid:
- adding too much big structure
- adding section headers to short reflective articles
- rewriting plain strong lines into complex elegant lines
- turning lived experience into abstract insight-speak

## Expansion Rules

When the note is too short, expand in this order:

1. add one concrete scene
2. explain what the thing is
3. explain why it matters to the reader
4. land the author's actual point

Do not expand by:
- adding generic history
- adding big industry analysis
- padding with repeated summary sentences
- introducing ideas the author did not imply

## Formatting Rules For WeChat Articles

For XiaoWai's article workflow:
- follow `references/wechat_layout_rules.md`
- use the verified WeChat code block DOM from `references/code_block_template.md`
- use dashed underlines for green and red emphasis
- warning points may use cards, but use them sparingly
- long tool explanations may use section headings
- short reflective articles often do not need big section headings
- dialogue articles should use dedicated chat-style blocks from `references/dialogue_layout.md`
- inline backticks in prose should usually become bold text for WeChat compatibility

## Special Mode: “按我的原话”

When the user says anything like:
- `按我的原话`
- `尽量不修改我的内容`
- `最多改病句`

Treat that as a hard constraint.

In that mode:
- preserve original wording as much as possible
- do not add new analytical sections
- do not heavily rewrite
- do not replace direct language with polished paraphrase
- only smooth grammar and layout

## Writing Workflow

Use this order when drafting:

1. understand the source note
2. identify article type
3. identify the strongest original line
4. decide what must be preserved exactly
5. decide what only needs light smoothing
6. decide whether the article needs structure or should stay loose
7. draft with the minimum necessary intervention
8. run the final voice check

## Lightweight Quality Review

Use this short self-review before final output:

### L1: Hard problems

Check for:
- obvious AI-summary phrasing
- unnecessary structure
- raw markdown left in the article
- broken punctuation or clearly awkward wording

### L2: Voice fit

Check for:
- does the opening feel direct enough
- do transitions sound spoken
- is there too much polish
- does the ending still land simply

### L3: Content fit

Check for:
- every major point has enough support
- technical explanation stays understandable
- reflection pieces are not over-explained
- tool pieces still feel useful

### L4: Human feel

Ask one final question:

`Does this feel like a real person sharing something that genuinely mattered to him, or does it feel like a system producing content?`

If it feels like a system, rewrite the weakest paragraphs more simply.

## Quality Check

Before finishing, check:

1. Does this still sound like XiaoWai?
2. Did I keep the strongest original lines?
3. Did I accidentally make it safer but weaker?
4. Is the ending still simple enough?
5. Does the article still feel like a person talking, not a system writing?
