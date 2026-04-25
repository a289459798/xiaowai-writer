# XiaoWai WeChat Article Base Template

This is the default final-output shape for WeChat public-account HTML.

## Output Shell

For final WeChat HTML, output the article fragment directly:

```html
<section>
  <!-- article content -->
</section>
<p style="display: none;">
  <mp-style-type data-value="3">
  </mp-style-type>
</p>
```

Do not wrap final WeChat articles in `<!DOCTYPE html>`, `<html>`, `<body>`, a max-width page shell, a title card, or a top signature strip unless the user explicitly asks for a standalone preview page.

## Default Tool Article Shape

Use this for practical tool/workflow articles:

1. Opening paragraphs: start from the real pain point or concrete trigger.
2. Scope sentence: preserve applicability statements such as `这个教程适用于所有本地助手类工具：OpenClaw、QClaw，甚至是 Claude Code。`
3. Lightweight clarification card if a phrase may be misunderstood, such as `免费` vs `不用 API Key`.
4. Centered numbered section heading `01`.
5. Actual steps with paragraphs, screenshots, code blocks, and user prompt cards.
6. Centered numbered section heading `02`.
7. Alternative path, workaround, or core idea.
8. Centered numbered section heading `03` if the article turns the workflow into a reusable skill/tool.
9. Closing block with `写在最后` using a top border, not a colored closing card.

## Heading Guidance

Use centered numbered headings for longer final WeChat articles:

```html
<section style="margin:30px 0 20px;text-align:center;">
  <section style="display:inline-block;min-width:72%;padding:0 10px 14px;border-bottom:1px solid #E2EAF5;box-sizing:border-box;">
    <section style="display:inline-block;padding:3px 10px;border-radius:999px;background:#EAF2FF;color:#1C4E89;font-size:12px;font-weight:700;line-height:1.5;margin-bottom:10px;">
      <span leaf="">01</span>
    </section>
    <section style="color:#203040;font-size:22px;font-weight:700;line-height:1.45;">
      <span leaf="">标题</span>
    </section>
  </section>
</section>
```

Avoid standalone headings that over-emphasize failure, such as `这条路没跑通`. Put failed attempts inside the relevant section unless the failure itself is the main story.

## Body Rhythm

- Body paragraphs use `color:#364152;font-size:15px;line-height:2;margin-bottom:12px;`.
- Keep paragraphs short and conversational.
- Use bold for concrete names or scope, not for whole sentences.
- Use green dashed underline only for one important phrase at a time.

## Component References

For reusable components, use:
- `component_library.md`
- `dialogue_layout.md` for dialogue-heavy articles
- `code_block_template.md` for code and commands

For deciding the article type, use:
- `article_types.md`
