# XiaoWai Dialogue Layout

Use this reference when an article preserves “我 / AI” style conversation.

## Purpose

Dialogue-led articles should feel like the reader is stepping into the exchange.

Do not flatten the conversation into a normal essay unless the user explicitly asks for that.

## Rules

- preserve dialogue content
- preserve speaker labels
- keep short setup paragraphs outside the chat blocks
- keep bridge paragraphs short
- use the user-provided chat block style as the default visual language

## User Message Block

Use this structure for XiaoWai / user-side message blocks:

```html
<section style="margin-bottom: 18px;display: flex;justify-content: flex-end;">
  <section style="max-width:88%;display:flex;align-items:flex-start;flex-direction:row-reverse;">
    <section style="margin-right:10px;text-align:right;">
      <section style="color: rgb(43, 108, 176);font-size: 13px;line-height: 1.8;margin-right: 2px;margin-bottom: 4px;font-weight: 600;">
        <span leaf="">我</span>
      </section>
      <section style="background: rgb(247, 250, 255);border-width: 1px;border-style: solid;border-color: rgb(216, 234, 254);border-radius: 18px 6px 18px 18px;padding: 14px 16px;text-align: left;">
        <section style="color:#3A4A5A;font-size:15px;line-height:2;">
          <span leaf="">这里是用户内容</span>
        </section>
      </section>
    </section>
  </section>
</section>
```

## AI Reply Block

Use this structure for AI-side reply blocks:

```html
<section style="display: flex;justify-content: flex-start;margin-bottom: 0px;">
  <section style="max-width:92%;display:flex;align-items:flex-start;">
    <section style="margin-left:10px;width:100%;">
      <section style="background: rgb(255, 255, 255);border-width: 1px 1px 1px 4px;border-style: solid;border-color: rgb(221, 241, 234) rgb(221, 241, 234) rgb(221, 241, 234) rgb(39, 176, 138);border-radius: 6px 18px 18px;overflow: hidden;">
        <section style="padding:12px 16px;background:#F5FCF9;border-bottom:1px solid #E7F5EF;">
          <section style="color:#168A72;font-size:15px;font-weight:600;line-height:1.8;">
            <span leaf="">AI回复内容</span>
          </section>
          <section style="color:#7A8B98;font-size:12px;line-height:1.8;margin-top:2px;">
            <span leaf="">内容较长，支持滑动查看</span>
          </section>
        </section>
        <section style="max-height:420px;overflow-y:auto;padding:16px;">
          <section style="color:#364152;font-size:15px;line-height:2;">
            <p style="margin-bottom: 12px;">
              <span leaf="">这里是AI回复</span>
            </p>
          </section>
        </section>
      </section>
    </section>
  </section>
</section>
```

## When To Use Scrollable AI Reply

Use the scrollable long-reply block when:
- the AI reply is genuinely long
- preserving the full reply matters
- the user explicitly wants to keep the whole dialogue

Do not use a scrollable block if the reply is short.

## When To Avoid Dialogue Blocks

Do not use dialogue blocks when:
- the article is not actually dialogue-led
- the user wants a normal article rewrite
- preserving the raw exchange makes the article worse

## Writing Behavior Around Dialogue

- before a dialogue block, use only a short setup sentence if needed
- after a dialogue block, use only a short transition if needed
- do not keep explaining what the reader can already see

## Final Check

Before finalizing:

1. Did I preserve the dialogue faithfully?
2. Are the blocks visually consistent?
3. Did I avoid over-adding commentary?
4. Is the dialogue still readable on mobile?
