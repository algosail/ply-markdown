# @plylang/markdown

Safe Markdown and [[wikilink]] AST parser.
Produces pure Inline and Block values with URL safety checks and zero DOM dependencies.

- [Html](#plylangmarkdownhtml)

### Types

#### `.data Inline | Plain Str | Italic Str | Strong Str | Code Str | Link .text Str .href Str | WikiLink .target Str .label Str ;`

Inline span inside a Markdown block.

#### `.data Block | Heading .level Num .spans ( Array Inline ) | Paragraph ( Array Inline ) | ListBlock .ordered Bool .rows ( Array ( Array Inline ) ) | Quote ( Array Inline ) | Fence .lang Str .code Str | Rule ;`

Block-level Markdown element.

### Words

#### `.def safeHref ( Str -- Bool ) ;`

Returns true for http://, https://, and single-slash rooted URLs without whitespace or backslashes.

```ply
"https://example.com/a" safeHref  ' => true
"/notes/intro" safeHref           ' => true
"javascript:alert(1)" safeHref    ' => false
"//evil.test" safeHref            ' => false
```

#### `.def parseInline ( Str -- ( Array Inline ) ) ;`

Parses inline Markdown spans (bold, italic, code, safe links, and [[wikilinks]]).

#### `.def parseMarkdown ( Str -- ( Array Block ) ) ;`

Parses a Markdown document string into an array of Block values.

```ply
"*мир*" saidSpans                        ' => "e:мир"
"a *b* c" saidSpans                      ' => "t:a |e:b|t: c"
"**жир** и *курсив*" saidSpans           ' => "s:жир|t: и |e:курсив"
"`код`" saidSpans                        ' => "c:код"
"****" saidSpans                         ' => "t:****"
"[урок](/textbook/1)" saidSpans          ' => "l:урок|/textbook/1"
"[a](https://example.com)" saidSpans     ' => "l:a|https://example.com"
"[x](javascript:alert(1))" saidSpans     ' => "t:[x](javascript:alert(1))"
"[a](//evil.com)" saidSpans              ' => "t:[a](//evil.com)"
"[](/textbook/1)" saidSpans              ' => "t:[](/textbook/1)"
"See [[rust]]." saidSpans                ' => "t:See |w:rust|rust|t:."
"[[@notes/rust|Rust Guide]]" saidSpans   ' => "w:@notes/rust|Rust Guide"
"[[]]" saidSpans                         ' => "t:[[]]"
"# Заголовок" saidBlocks                 ' => "h1:t:Заголовок"
"#Заголовок" saidBlocks                  ' => "p:t:#Заголовок"
"#### Нет" saidBlocks                    ' => "p:t:#### Нет"
"раз\r\nдва" saidBlocks                  ' => "p:t:раз два"
"раз\n\nдва" saidBlocks                  ' => "p:t:раз\np:t:два"
"- один\n- два" saidBlocks               ' => "ul:t:один;t:два"
"1. один\n2. два" saidBlocks             ' => "ol:t:один;t:два"
"> a **b**" saidBlocks                   ' => "q:t:a |s:b"
"---" saidBlocks                         ' => "hr"
"```rust\nfn main() {}\n```" saidBlocks  ' => "f(rust):fn main() {}"
"```\n```" saidBlocks                    ' => ""
```

---

## @plylang/markdown/Html

Safe @plylang/dom renderer for parsed Markdown blocks and inline spans.
Never emits raw HTML strings: all text content is escaped by @plylang/dom.

### Words

#### `.def defaultWikiLink ( Str Str -- ( Html Unit ) ) ;`

Default WikiLink renderer: renders the display label inside a plain <span>.

#### `.def renderSpansInto ( ( Html Unit ) ( Str Str -- ( Html Unit ) ) ( Array Inline ) -- ( Html Unit ) ) ;`

Appends an array of Inline spans into an existing Html element using the given WikiLink renderer.

#### `.def renderBlock ( ( Str Str -- ( Html Unit ) ) Block -- ( Html Unit ) ) ;`

Renders a single Markdown Block into an Html element using the given WikiLink renderer.

#### `.def renderBlocksInto ( ( Html Unit ) ( Str Str -- ( Html Unit ) ) ( Array Block ) -- ( Html Unit ) ) ;`

Appends an array of parsed Markdown blocks into an existing Html container.

#### `.def renderMarkdownInto ( ( Html Unit ) ( Str Str -- ( Html Unit ) ) Str -- ( Html Unit ) ) ;`

Parses and appends Markdown directly into an existing Html container with a custom WikiLink renderer.

#### `.def renderMarkdownWith ( ( Str Str -- ( Html Unit ) ) Str -- ( Html Unit ) ) ;`

Parses and renders Markdown into a <div> using a custom WikiLink renderer.

#### `.def renderMarkdown ( Str -- ( Html Unit ) ) ;`

Parses and renders Markdown into a <div> using the default plain-text WikiLink renderer.

```ply
"# Hello\n\nUse **Ply** and `map`." renderMarkdown render  ' => "<div><h2>Hello</h2><p>Use <strong>Ply</strong> and <code>map</code>.</p></div>"
"[site](https://example.com)" renderMarkdown render  ' => "<div><p><a href=\"https://example.com\" target=\"_blank\" rel=\"noopener noreferrer\">site</a></p></div>"
[ [ "/w/" swap concat a swap href ] dip text ] "See [[rust|Rust]]" renderMarkdownWith render  ' => "<div><p>See <a href=\"/w/rust\">Rust</a></p></div>"
"1. One\n2. Two\n\n> Hi\n\n---" renderMarkdown render  ' => "<div><ol><li>One</li><li>Two</li></ol><blockquote><p>Hi</p></blockquote><hr></div>"
```

