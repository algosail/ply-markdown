# @plylang/markdown

Safe GitHub Flavored Markdown, [[wikilink]], and {kanji|kana} furigana AST parser.
Produces pure Inline and Block values with URL safety checks and zero DOM dependencies.

- [Html](#plylangmarkdownhtml)

### Types

#### `.data Inline | Plain Str | Italic ( Array Inline ) | Strong ( Array Inline ) | Strike ( Array Inline ) | Code Str | Link .spans ( Array Inline ) .href Str .title ( Maybe Str ) | Image .alt Str .src Str .title ( Maybe Str ) | WikiLink .target Str .label Str | Ruby .base Str .reading Str | FootnoteRef Str | LineBreak ;`

Inline span inside a Markdown block.

#### `.data TableAlign | ColDefault | ColLeft | ColCenter | ColRight ;`

Column alignment for a Markdown table.

#### `.data ListKind | BulletList | OrderedList Num ;`

List kind: unordered bullet list or ordered list with starting number.

#### `.data ListItem .checked ( Maybe Bool ) .blocks ( Array Block ) ;`

Single item inside a list block.
checked is Just true/false for GFM task list items (- [x] / - [ ]), Nothing for regular items.

#### `.data AlertKind | AlertNote | AlertTip | AlertImportant | AlertWarning | AlertCaution ;`

GitHub Alert callout kind.

#### `.data FootnoteDef .label Str .blocks ( Array Block ) ;`

Footnote definition collected from [^label]: ... blocks.

#### `.data LinkDef .href Str .title ( Maybe Str ) ;`

Link reference definition collected from [label]: url "optional title".

#### `.data Block | Heading .level Num .spans ( Array Inline ) | Paragraph ( Array Inline ) | ListBlock .kind ListKind .tight Bool .items ( Array ListItem ) | Quote ( Array Block ) | Alert .kind AlertKind .blocks ( Array Block ) | Details .open Bool .summary ( Maybe ( Array Inline ) ) .blocks ( Array Block ) | Fence .lang ( Maybe Str ) .code Str | Table .headers ( Array ( Array Inline ) ) .aligns ( Array TableAlign ) .rows ( Array ( Array ( Array Inline ) ) ) | Footnotes ( Array FootnoteDef ) | Rule ;`

Block-level Markdown element.

### Words

#### `.def safeHref ( Str -- Bool ) ;`

Returns true for http://, https://, single-slash rooted URLs, and #anchors without whitespace or backslashes.

#### `.def parseInline ( Str -- ( Array Inline ) ) ;`

Parses inline Markdown spans without reference link definitions.

#### `.def parseMarkdown ( Str -- ( Array Block ) ) ;`

Parses a GitHub Flavored Markdown document string into an array of Block values.

---

## @plylang/markdown/Html

Safe @plylang/dom renderer for GitHub Flavored Markdown blocks and inline spans.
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

