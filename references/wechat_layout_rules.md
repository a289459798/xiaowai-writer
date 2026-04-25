# XiaoWai WeChat Layout Rules

These rules define the stable layout language for XiaoWai's public-account articles.

The goal is:
- readable on mobile
- visually consistent
- not over-designed
- recognizable over time

## 1. General Principles

- Content first, style second.
- Use layout to support meaning, not to show off.
- Reduce large decorative blocks unless they clearly help reading.
- One article should not feel like a component showroom.
- Final WeChat HTML should be a fragment starting with `<section>` and ending with the hidden `<mp-style-type data-value="3">` block. Do not add full-page HTML wrappers by default.

## 2. Visual Identity

The current stable direction is a restrained blue system.

Recommended identity markers:
- centered numbered section anchors for major headings
- light-blue tag style for subsection labels
- restrained blue insight cards
- clean white background

Do not overuse gradients or saturated color blocks.
Do not use a top signature strip or large title card in final WeChat HTML unless explicitly requested.

## 3. Paragraph Rules

- body text should generally be around 15px
- line height should stay generous, around 1.9 to 2
- paragraphs should stay short enough for mobile reading
- use space, not too many `<br>` tags, to separate ideas

## 4. Heading Rules

### Major headings

Use only when the article truly needs sectioning.

Appropriate for:
- tool / skill articles
- concept articles
- longer practical articles

Not always needed for:
- short reflective articles
- dialogue-led articles

For polished final WeChat articles, default to the centered numbered heading from `component_library.md`.
Avoid creating a standalone heading for a failed attempt unless the failure itself is the main point. Fold failed attempts into the relevant section.

### Subheadings

For smaller sub-sections:
- prefer light-blue pill or tag style
- avoid thick colored bars unless truly needed

Subheadings should feel lighter than major headings.

## 5. Emphasis Rules

### Underlines

Use two underline types only:
- green dashed underline for key takeaways
- red dashed underline for warnings / risk

Do not underline whole paragraphs.
Underline only the most important fragment in a sentence.

### Frequency

Use emphasis sparingly.
If a card is already visually strong, reduce underline use inside it.

## 6. Card Rules

### Warning card

Use for:
- risk
- limitation
- safety warning
- “this is where things go wrong”

Keep warning cards rare.

### Info card

Use for:
- quick clarification
- small aside that helps understanding

Use only when a normal paragraph feels too easy to miss.

### Closing card

Use when the ending needs more weight.
Do not automatically put every ending in a card.

## 7. Dialogue Rules

If the article is dialogue-led:
- use chat-style UI blocks
- preserve “我 / AI” structure
- keep bridge paragraphs short
- do not add large structural headings unless truly needed

See `dialogue_layout.md`.

## 8. Code Rules

If code or commands appear:
- use the verified WeChat code block structure
- include a small language label when useful
- do not simplify to a plain `pre`
- do not render commands as quote cards

See `code_block_template.md`.

## 9. Lists

### Major section numbers

These should be visually stronger.
They act as anchors.

### Small numbered lists

These should be quieter.
They guide reading but should not compete with major section anchors.

## 10. Links

For visible links in article body:
- often place them on their own line
- style them clearly enough to be noticed
- underline is acceptable
- allow line wrapping for long URLs

## 11. Image Rules

- only include images that help
- every screenshot should have a reason to exist
- ideally add a short sentence before or after the image so the reader knows why they are seeing it

## 12. Special Rule For Short Reflective Articles

For short human pieces:
- fewer big blocks
- fewer headings
- more plain paragraphs
- keep the article airy
- let the strongest line carry the piece

## 13. Final Check

Before finalizing, ask:

1. Is the page too block-heavy?
2. Are the headings necessary?
3. Is the emphasis restrained?
4. Does the layout feel like XiaoWai's, not just a random template?
5. On mobile, does it still read smoothly?
