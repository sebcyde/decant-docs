# Writing markdown

The Decant macro supports GitHub-flavoured markdown, plus diagrams and maths.

## Formatting

| Write | Get |
|---|---|
| `**bold**`, `_italic_`, `~~strike~~` | **bold**, _italic_, ~~strike~~ |
| `` `code` `` | inline code |
| `[text](https://example.com)` | a link |
| `- item`, `1. item` | lists |
| `- [ ] task`, `- [x] done` | task lists |
| `> quote` | a quote |
| `---` | a divider |
| `[^1]` and `[^1]: note` | footnotes |

Tables use pipes, and colons set alignment:

```markdown
| Name  | Qty |
| :---- | --: |
| Apple |   3 |
```

## Callouts

Start a quote with a type in brackets:

```markdown
> [!NOTE]
> Useful information.
```

The types are `NOTE`, `TIP`, `IMPORTANT`, `WARNING` and `CAUTION`. They appear
in Confluence's panel colours, and become real Confluence panels when imported.

## Code

Fenced code blocks are highlighted for common languages. Add the language after
the opening fence:

````markdown
```python
print("hello")
```
````

## Diagrams

Mermaid diagrams are drawn on the page: flowcharts, sequence diagrams, Gantt
charts, class and state diagrams, and more.

````markdown
```mermaid
flowchart LR
  Idea --> Draft --> Review --> Publish
```
````

## Maths

Use `$...$` inside a sentence and `$$...$$` on its own lines, with LaTeX:

```markdown
Euler: $e^{i\pi} + 1 = 0$

$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$
```

Prices such as $5 are left alone.

## Images

Images inside the macro show as links: Decant does not load files from other
websites, so it stays within Atlassian. To show images on the page, use
**Import markdown**: imported pages display images from web addresses (https).

## Raw HTML

HTML in markdown is shown as text rather than run, which keeps pages safe.
