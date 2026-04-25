# XiaoWai WeChat Component Library

This file captures the reusable style components extracted from the current published HTML articles.

These components are the stable style language for XiaoWai's public-account articles.

## 1. Final WeChat Shell

Use this as the default final article shell:

```html
<section>
  <!-- article content -->
</section>
<p style="display: none;">
  <mp-style-type data-value="3">
  </mp-style-type>
</p>
```

Do not add `<!DOCTYPE html>`, `<html>`, `<body>`, max-width wrappers, top signature strips, or title cards for final WeChat copy unless the user explicitly asks for a standalone preview page.

## 2. Standard Body Paragraph

```html
<section style="color:#364152;font-size:15px;line-height:2;margin-bottom:12px;">
  <span leaf="">正文内容。</span>
</section>
```

Use this for the default article paragraph style.

## 3. Centered Numbered Section Header

Use this as the default major heading for polished final WeChat articles:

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

Prefer this over large gradient headers or left-number headers for the optimized current style.

## 4. User Prompt / Quote Card

Use for `我说`, `我给的提示词`, short user prompts, or quoted instructions. Do not use this for code commands.

```html
<section style="margin-bottom:16px;padding:14px 16px;background:#F7FAFF;border-left:4px solid #8DB4E2;border-radius:10px;">
  <section style="color:#7A8B98;font-size:13px;line-height:1.8;margin-bottom:6px;">
    <span leaf="">我说</span>
  </section>
  <section style="color:#364152;font-size:15px;line-height:2;">
    <span leaf="">提示词内容</span>
  </section>
</section>
```

## 5. Blue Insight Card

Use for clarifications, key takeaways, or short side notes.

```html
<section style="padding:14px 16px;background:#F7FAFF;border:1px solid #D8EAFE;border-radius:14px;margin-bottom:18px;">
  <section style="color:#3A4A5A;font-size:15px;line-height:2;">
    <span leaf="">说明内容。</span>
  </section>
</section>
```

## 6. Standard Image Block

Use local or uploaded image URLs as provided by the draft. Keep the image simple and centered.

```html
<section style="text-align: center;" nodeleaf="">
  <img src="/absolute/path.png" style="max-width:100%;border-radius:15px;background-color:transparent;" type="block">
</section>
<section>
  <span leaf=""><br></span>
</section>
```

## 7. Closing Block

Use this instead of a colored closing card for the optimized current style:

```html
<section style="padding-top:14px;border-top:1px solid #E6EDF3;margin-top:28px;margin-bottom:10px;">
  <section style="color:#7A8B98;font-size:13px;line-height:1.8;margin-bottom:8px;">
    <span leaf="">写在最后</span>
  </section>
  <section style="color:#364152;font-size:15px;line-height:2;">
    <span leaf="">结尾正文。</span>
  </section>
</section>
```

## 8. Top Signature Strip

Use when the article benefits from a stable identity marker.
Do not use it in final WeChat HTML by default.

```html
<section style="display:flex;align-items:center;gap:10px;margin-bottom:14px;">
  <span style="display:inline-block;padding:4px 10px;border-radius:999px;background:#1C4E89;color:#ffffff;font-size:12px;font-weight:700;line-height:1.4;">
    <span leaf="">小歪实战</span>
  </span>
  <span style="display:inline-block;width:24px;height:1px;background:#C8D8EE;"></span>
  <span style="color:#7A8B98;font-size:12px;font-weight:600;line-height:1.6;">
    <span leaf="">OpenClaw Skill 篇</span>
  </span>
</section>
```

Suitable labels:
- `小歪实战`
- `小歪观察`

Suitable right-side category text:
- `OpenClaw Skill 篇`
- `AI 与人`
- `CLI 观察`
- `AI 基础篇`

## 9. Intro Hook Card

Use for strong opening contrast in practical or observation articles.
Do not use it by default in final WeChat HTML; prefer plain opening paragraphs unless the user asks for a card-heavy layout.

```html
<section style="margin-bottom:24px;">
  <section style="padding:18px 18px;background:linear-gradient(135deg,#eef7ff 0%,#f9fcff 100%);border-radius:16px;">
    <section style="font-size:14px;color:#4a5a6a;line-height:1.9;">
      <span leaf="">第一句</span>
    </section>
    <section style="font-size:14px;color:#4a5a6a;line-height:1.9;margin-top:8px;">
      <span leaf="">第二句</span>
    </section>
  </section>
</section>
```

Use when:
- the article opens with contrast
- the opening needs one visual anchor

Avoid when:
- the article is short and reflective
- the article is dialogue-led
- the user says they do not want opening blocks

## 10. Secondary Intro Paragraph

```html
<section style="color:#7a8b98;font-size:14px;line-height:1.9;margin-bottom:22px;">
  <span leaf="">补充说明</span>
</section>
```

Use for:
- opening intro
- small transition
- softer bridge paragraph

## 11. Legacy Major Section Header: Green Gradient Style

This is the main section card seen in instructional articles.
Use only when intentionally making a heavier visual article.

```html
<section style="margin:34px 0 20px;">
  <section style="padding:18px;background:linear-gradient(90deg,#eafbf7 0%,rgba(234,251,247,.75) 55%,rgba(234,251,247,0) 100%);border-radius:16px;">
    <section style="display:flex;align-items:flex-start;">
      <section style="display:flex;align-items:center;margin-right:14px;padding-top:2px;">
        <span style="display:inline-block;font-size:34px;font-weight:800;line-height:1;letter-spacing:-1px;background:linear-gradient(#3fc9a6 0%,#168a72 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;"><span leaf="">01</span></span>
        <span style="display:inline-block;width:20px;height:2px;margin-left:8px;border-radius:999px;background:linear-gradient(90deg,#3fc9a6 0%,rgba(63,201,166,0) 100%);"></span>
      </section>
      <section>
        <section style="color:#203040;font-size:24px;font-weight:700;line-height:1.35;">
          <span leaf="">标题</span>
        </section>
        <section style="color:#7a8b98;font-size:13px;line-height:1.8;margin-top:4px;">
          <span leaf="">副标题</span>
        </section>
      </section>
    </section>
  </section>
</section>
```

Use for:
- practical tool articles
- multi-section instructional articles

## 12. Legacy Major Section Header: Flat Blue Number Style

This is the flatter style used in later articles.
Use sparingly; the centered numbered header is the current default.

```html
<section style="margin:28px 0 18px;padding-top:12px;border-top:1px solid #E6EDF3;">
  <section style="display:flex;align-items:center;gap:12px;">
    <section style="width:36px;height:36px;border-radius:999px;background:#DCEBFF;color:#1C4E89;font-size:15px;font-weight:700;line-height:36px;text-align:center;flex-shrink:0;box-shadow:inset 0 0 0 1px #B7CDED;">
      <span leaf="">01</span>
    </section>
    <section style="color:#203040;font-size:22px;font-weight:700;line-height:1.35;">
      <span leaf="">标题</span>
    </section>
  </section>
  <section style="color:#7a8b98;font-size:13px;line-height:1.8;margin-top:6px;margin-left:48px;">
    <span leaf="">副标题</span>
  </section>
</section>
```

Use for:
- flatter visual language
- articles where you want less block weight

## 13. Light Blue Pill Subheading

Use for subsection labels.

```html
<section style="margin-bottom:10px;">
  <span style="display:inline-block;padding:4px 10px;border-radius:999px;background:#DCEBFF;color:#1C4E89;font-size:14px;font-weight:700;line-height:1.6;">
    <span leaf="">它能做什么</span>
  </span>
</section>
```

This is preferred over a thick colored left bar when you want a lighter look.

## 14. Thin Bar Subheading

Use when you want a slightly more editorial subsection marker.

```html
<section style="display:flex;align-items:center;margin-bottom:8px;">
  <span style="display:inline-block;width:4px;height:18px;border-radius:999px;background:#7DA8E6;margin-right:8px;"></span>
  <span style="color:#1F3A5F;font-size:16px;font-weight:700;line-height:1.8;"><span leaf="">比较适合的场景</span></span>
</section>
```

Use sparingly.

## 15. Legacy Blue Info Card

```html
<section style="padding:14px 16px;background:#f8fbff;border:1px solid #e3eeff;border-radius:14px;margin-bottom:18px;">
  <section style="color:#203040;font-size:15px;font-weight:700;line-height:1.8;">
    <span leaf="">标题</span>
  </section>
  <section style="color:#4a5560;font-size:15px;line-height:2;margin-top:6px;">
    <span leaf="">正文</span>
  </section>
</section>
```

Use for:
- clarification
- setup notes
- “这一步最容易混淆”

## 16. Gray Info Card

```html
<section style="padding:14px 16px;background:#f7f8fa;border:1px solid #e6edf3;border-radius:14px;margin-bottom:22px;">
  <section style="color:#203040;font-size:15px;font-weight:700;line-height:1.8;">
    <span leaf="">标题</span>
  </section>
  <section style="color:#4a5560;font-size:15px;line-height:2;margin-top:6px;">
    <span leaf="">正文</span>
  </section>
</section>
```

Use for:
- summary-like lists
- neutral grouped information

## 17. Warning Card

```html
<section style="padding:14px 16px;background:#fff5f5;border:1px solid #fed7d7;border-radius:14px;margin-bottom:18px;">
  <section style="color:#9b2c2c;font-size:14px;font-weight:700;line-height:1.8;">
    <span leaf="">标题</span>
  </section>
  <section style="color:#5f2a2a;font-size:15px;line-height:2;margin-top:4px;">
    <span leaf="">正文</span>
  </section>
</section>
```

Use for:
- safety
- limitation
- “这里最容易出事”

## 18. Legacy Closing Card

```html
<section style="padding:14px 16px;background:#fffaf0;border:1px solid #f1e1b8;border-radius:14px;">
  <section style="color:#9a6b13;font-size:14px;font-weight:600;line-height:1.8;margin-bottom:4px;">
    <span leaf="">最后</span>
  </section>
  <section style="color:#5c4a2d;font-size:15px;line-height:2;">
    <span leaf="">正文</span>
  </section>
</section>
```

Use when the ending needs stronger landing.

## 19. Quiet Numbered List

Use for normal lists inside a section.

```html
<section style="display:flex;align-items:flex-start;margin-bottom:10px;">
  <section style="width:20px;color:#7A8B98;font-size:13px;font-weight:600;line-height:2;text-align:left;flex-shrink:0;margin-right:8px;">
    <span leaf="">1</span>
  </section>
  <section style="color:#4a5560;font-size:15px;line-height:2;flex:1;">
    <span leaf="">正文</span>
  </section>
</section>
```

## 16. Step Timeline Block

Use for installation or procedural sections where each step should contain its own explanation and code/image.

```html
<section style="margin-top:20px;margin-bottom:20px;">
  <section style="display:flex;align-items:stretch;margin-bottom:24px;">
    <section style="width:22px;display:flex;flex-direction:column;align-items:center;flex-shrink:0;margin-right:12px;">
      <section style="width:22px;height:22px;border-radius:999px;background-image:linear-gradient(rgb(111, 170, 255) 0%, rgb(43, 108, 176) 100%);color:rgb(255, 255, 255);font-size:12px;font-weight:700;text-align:center;line-height:22px;">
        <span leaf="">1</span>
      </section>
      <section style="width:2px;flex:1;min-height:16px;background:#E6EDF3;margin-top:4px;border-radius:999px;">
        <span leaf=""><br></span>
      </section>
    </section>
    <section style="flex:1;">
      <section style="font-size:15px;font-weight:700;color:#1F3A5F;margin-bottom:4px;">
        <span leaf="">步骤标题</span>
      </section>
      <section style="font-size:14px;color:#5A6B7B;line-height:1.9;margin-bottom:12px;">
        <span leaf="">说明文字</span>
      </section>
    </section>
  </section>
</section>
```

Rule:
- step explanation, code, images, and notes should stay inside the same step block

## 17. Link Block

Use long visible links like this:

```html
<section style="margin-bottom:20px;">
  <span style="font-size:14px;color:#1C4E89;font-weight:600;line-height:1.9;text-decoration:underline;text-decoration-color:#1C4E89;text-decoration-thickness:1px;text-underline-offset:4px;word-break:break-all;">
    <span leaf="">https://example.com</span>
  </span>
</section>
```

## 18. Underline Styles

Green dashed underline:

```html
<span style="text-decoration:underline;text-decoration-style:dashed;text-decoration-color:#9ce0b0;text-decoration-thickness:2px;text-underline-offset:5px;"><span leaf="">重点内容</span></span>
```

Red dashed underline:

```html
<span style="text-decoration:underline;text-decoration-style:dashed;text-decoration-color:#b2302c;text-decoration-thickness:2px;text-underline-offset:5px;"><span leaf="">警告内容</span></span>
```

## 19. Dialogue Components

For dialogue-led articles, use the chat blocks in `dialogue_layout.md`.

## 20. Selection Guidance

Choose components by article type:

- short human reflection: plain paragraphs + maybe one intro card + one closing card
- tool article: intro card + major section headers + timeline / code / warning card
- concept article: flat blue numbered headers + quiet lists + occasional card
- dialogue article: short intro + chat blocks + minimal extra structure
