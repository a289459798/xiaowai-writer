# XiaoWai WeChat Code Block Template

Use this exact structure for code or command blocks in WeChat articles.

Do not simplify it to plain `pre` / `code`.

## Verified DOM

```html
<section class="code-snippet__fix code-snippet__js">
  <ul class="code-snippet__line-index code-snippet__js">
    <li>
    </li>
  </ul>
  <pre class="code-snippet__js" data-lang="">
<code><span leaf="">11111</span></code>
</pre>
</section>
```

## Recommended Wrapped Version

When showing the language label:

```html
<section style="margin-top:14px;margin-bottom:18px;">
  <section style="background:#F7F8FA;border-radius:12px;overflow:hidden;">
    <section style="padding:6px 12px;font-size:12px;color:#7A8B98;border-bottom:1px solid #E6EDF3;">
      <span leaf="">bash</span>
    </section>
    <section class="code-snippet__fix code-snippet__js">
      <ul class="code-snippet__line-index code-snippet__js">
        <li></li>
      </ul>
      <pre class="code-snippet__js" data-lang="bash"><code><span leaf="">openclaw skills list</span></code></pre>
    </section>
  </section>
</section>
```

## Rules

- Use this for commands and code.
- Command blocks must remain real `pre` / `code` blocks using the verified `code-snippet__fix code-snippet__js` structure. Do not convert commands into blue quote cards or monospace paragraphs.
- If the source note includes fenced code, convert it into this structure.
- If the source note includes standalone commands not wrapped in fences, but they clearly function like command examples, they can still be rendered as code blocks.
- Do not leak raw Markdown fences into the final article.

## In Prose

For prose references like:
- `task_plan.md`
- `findings.md`
- `progress.md`

Prefer bold text in WeChat articles instead of backticks when the user has established that WeChat rendering is a problem.

## Final Check

Before finalizing:

1. Is every code block using the verified DOM?
2. Is the language label reasonable?
3. Did any raw Markdown code fences remain?
