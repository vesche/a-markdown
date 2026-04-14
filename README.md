# a-markdown

A Markdown parser and renderer for the [a language](https://github.com/vesche/a). Converts Markdown to HTML or ANSI terminal output.

## Install

```bash
a pkg add markdown "github:vesche/a-markdown@^0.1"
```

## Usage

```a
use markdown

fn main() {
  let md = "# Hello\n\nThis is **bold** and *italic*.\n\n- one\n- two"

  ; Render to HTML
  let html = markdown.render(md)
  println(html)

  ; Render to terminal with colors
  let ansi = markdown.render_ansi(md)
  println(ansi)
}
```

## API

| Function | Description |
|----------|-------------|
| `markdown.parse(text) -> [map]` | Parse Markdown into a block AST |
| `markdown.to_html(blocks) -> str` | Render block AST to HTML |
| `markdown.to_ansi(blocks) -> str` | Render block AST to ANSI terminal output |
| `markdown.render(text) -> str` | Convenience: parse then HTML |
| `markdown.render_ansi(text) -> str` | Convenience: parse then ANSI |

## Supported syntax

### Block elements

- **Headings** -- `# h1` through `###### h6`
- **Paragraphs** -- consecutive non-blank lines
- **Fenced code blocks** -- triple backtick with optional language
- **Blockquotes** -- `> ` prefix, recursive
- **Unordered lists** -- `- `, `* `, `+ ` items
- **Ordered lists** -- `1. `, `2. ` items
- **Horizontal rules** -- `---`, `***`, `___`

### Inline elements

- **Bold** -- `**text**` or `__text__`
- **Italic** -- `*text*` or `_text_`
- **Code** -- `` `text` ``
- **Links** -- `[text](url)`
- **Images** -- `![alt](url)`
- **Strikethrough** -- `~~text~~`

HTML output escapes `<`, `>`, `&`, and `"` entities.

## Block AST format

`parse()` returns an array of maps, each with a `"tag"` key:

```
#{"tag": "h", "level": 1, "text": "..."}
#{"tag": "p", "text": "..."}
#{"tag": "code", "lang": "python", "text": "..."}
#{"tag": "quote", "children": [...]}
#{"tag": "ul", "items": ["...", "..."]}
#{"tag": "ol", "items": ["...", "..."]}
#{"tag": "hr"}
```

## Run tests

```bash
cd a-markdown
a run tests/test_markdown.a
```

## License

MIT
