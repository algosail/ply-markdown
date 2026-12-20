# @plylang/markdown

Safe Markdown and [[wikilink]] AST parser.
Produces pure Inline and Block values with URL safety checks and zero DOM dependencies.

- [Html](#plylangmarkdownhtml)

### Types

#### `.data Inline | Plain Str | Italic ( Array Inline ) | Strong ( Array Inline ) | Code Str | Link .spans ( Array Inline ) .href Str | WikiLink .target Str .label Str | Ruby .base Str .reading Str ;`

Inline span inside a Markdown block.

#### `.data TableAlign | ColDefault | ColLeft | ColCenter | ColRight ;`

Column alignment for a Markdown table.

#### `.data Block | Heading .level Num .spans ( Array Inline ) | Paragraph ( Array Inline ) | ListBlock .ordered Bool .rows ( Array ( Array Inline ) ) | Quote ( Array Block ) | Fence .lang Str .code Str | Table .headers ( Array ( Array Inline ) ) .aligns ( Array TableAlign ) .rows ( Array ( Array ( Array Inline ) ) ) | Rule ;`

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

Parses inline Markdown spans (bold, italic, code, safe links, [[wikilinks]], and {base|reading} furigana).

#### `.def parseMarkdown ( Str -- ( Array Block ) ) ;`

Parses a Markdown document string into an array of Block values.

```ply
"*мир*" saidSpans  ' => "e(t:мир)"
"a *b* c" saidSpans  ' => "t:a |e(t:b)|t: c"
"**жир** и *курсив*" saidSpans  ' => "s(t:жир)|t: и |e(t:курсив)"
"`код`" saidSpans  ' => "c:код"
"****" saidSpans  ' => "t:****"
"[урок](/textbook/1)" saidSpans  ' => "l:t:урок|/textbook/1"
"[a](https://example.com)" saidSpans  ' => "l:t:a|https://example.com"
"[x](javascript:alert(1))" saidSpans  ' => "t:[x](javascript:alert(1))"
"[a](//evil.com)" saidSpans  ' => "t:[a](//evil.com)"
"[](/textbook/1)" saidSpans  ' => "t:[](/textbook/1)"
"See [[rust]]." saidSpans  ' => "t:See |w:rust|rust|t:."
"[[@notes/rust|Rust Guide]]" saidSpans  ' => "w:@notes/rust|Rust Guide"
"[[]]" saidSpans  ' => "t:[[]]"
"# Заголовок" saidBlocks  ' => "h1:t:Заголовок"
"#Заголовок" saidBlocks  ' => "p:t:#Заголовок"
"#### Нет" saidBlocks  ' => "p:t:#### Нет"
"раз\r\nдва" saidBlocks  ' => "p:t:раз два"
"раз\n\nдва" saidBlocks  ' => "p:t:раз\np:t:два"
"- один\n- два" saidBlocks  ' => "ul:t:один;t:два"
"1. один\n2. два" saidBlocks  ' => "ol:t:один;t:два"
"> a **b**" saidBlocks  ' => "q[p:t:a |s(t:b)]"
"---" saidBlocks  ' => "hr"
"```rust\nfn main() {}\n```" saidBlocks  ' => "f(rust):fn main() {}"
"```\n```" saidBlocks  ' => ""
"| A | B |\n| - | - |\n| 1 | 2 |\n| 3 | 4 |" saidBlocks  ' => "tbl(t:A;t:B|-,-):t:1;t:2/t:3;t:4"
"| Left | Center | Right |\n| :--- | :---: | ---: |\n| a | b | c |" saidBlocks  ' => "tbl(t:Left;t:Center;t:Right|L,C,R):t:a;t:b;t:c"
"Name | Val\n--- | ---:\n**x** | `1`" saidBlocks  ' => "tbl(t:Name;t:Val|-,R):s(t:x);c:1"
"| A | B |\n| --- | --- |" saidBlocks  ' => "tbl(t:A;t:B|-,-):"
"| Col | Link |\n| --- | --- |\n| a\\|b | [[rust|Rust]] |" saidBlocks  ' => "tbl(t:Col;t:Link|-,-):t:a|b;w:rust|Rust"
"| A | B |\n| --- | --- |\n| 1 |\n| 2 | 3 | 4 |" saidBlocks  ' => "tbl(t:A;t:B|-,-):t:1;/t:2;t:3"
"| A | B |\n| --- |" saidBlocks  ' => "p:t:| A | B | | --- |"
"Intro\n| A | B |\n| - | - |\n| 1 | 2 |" saidBlocks  ' => "p:t:Intro\ntbl(t:A;t:B|-,-):t:1;t:2"
"| Solo |\n| :---: |\n| val |" saidBlocks  ' => "tbl(t:Solo|C):t:val"
"| | B |\n| - | - |\n| a | \\|" saidBlocks  ' => "tbl(;t:B|-,-):t:a;t:|"
"| A | B |\n| --- | :: |" saidBlocks  ' => "p:t:| A | B | | --- | :: |"
"{本|ほん}" saidSpans  ' => "r:本|ほん"
"これは{日本語|にほんご}です。" saidSpans  ' => "t:これは|r:日本語|にほんご|t:です。"
"{ 東京 | とうきょう }" saidSpans  ' => "r:東京|とうきょう"
"`{本|ほん}`" saidSpans  ' => "c:{本|ほん}"
"{本} {本|} {|ほん} {a|b|c}" saidSpans  ' => "t:{本} {本|} {|ほん} {a|b|c}"
"{foo {本|ほん}" saidSpans  ' => "t:{foo |r:本|ほん"
"| Word | Meaning |\n| --- | --- |\n| {本|ほん} | book |" saidBlocks  ' => "tbl(t:Word;t:Meaning|-,-):r:本|ほん;t:book"
"**{分|わ}ける** и *{上手|じょうず}な {人|ひと}*" saidSpans  ' => "s(r:分|わ|t:ける)|t: и |e(r:上手|じょうず|t:な |r:人|ひと)"
"[{本|ほん}](/word/hon)" saidSpans  ' => "l:r:本|ほん|/word/hon"
"*デパート**へ** いきます*" saidSpans  ' => "e(t:デパート|s(t:へ)|t: いきます)"
"***{本|ほん}***" saidSpans  ' => "s(e(r:本|ほん))"
"- {今日|きょう}は **{分|わ}ける**\n\n> **注意:** **{入|い}れる**" saidBlocks  ' => "ul:r:今日|きょう|t:は |s(r:分|わ|t:ける)\nq[p:s(t:注意:)|t: |s(r:入|い|t:れる)]"
"> **Ответы:**\n> 1. **この** — {本|ほん}\n> 2. **あの** — {山|やま}\n>\n> Итог" saidBlocks  ' => "q[p:s(t:Ответы:);ol:s(t:この)|t: — |r:本|ほん;s(t:あの)|t: — |r:山|やま;p:t:Итог]"
"> - **のる** → `くるまに`\n> - **みる** → {見|み}る" saidBlocks  ' => "q[ul:s(t:のる)|t: → |c:くるまに;s(t:みる)|t: → |r:見|み|t:る]"
"> > {本|ほん}" saidBlocks  ' => "q[q[p:r:本|ほん]]"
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
"| Name | Kind | Score |\n| :--- | :---: | ---: |\n| **Ply** | `lang` | 100 |" renderMarkdown render  ' => "<div><table><thead><tr><th style=\"text-align:left\">Name</th><th style=\"text-align:center\">Kind</th><th style=\"text-align:right\">Score</th></tr></thead><tbody><tr><td style=\"text-align:left\"><strong>Ply</strong></td><td style=\"text-align:center\"><code>lang</code></td><td style=\"text-align:right\">100</td></tr></tbody></table></div>"
"| A | B |\n| - | - |" renderMarkdown render  ' => "<div><table><thead><tr><th>A</th><th>B</th></tr></thead></table></div>"
[ [ "/w/" swap concat a swap href ] dip text ] "| Topic | Note |\n| --- | --- |\n| [[rust|Rust]] | <safe> |" renderMarkdownWith render  ' => "<div><table><thead><tr><th>Topic</th><th>Note</th></tr></thead><tbody><tr><td><a href=\"/w/rust\">Rust</a></td><td>&lt;safe&gt;</td></tr></tbody></table></div>"
"{本|ほん}を読む" renderMarkdown render  ' => "<div><p><ruby>本<rp>(</rp><rt>ほん</rt><rp>)</rp></ruby>を読む</p></div>"
"| Kanji | Reading |\n| --- | --- |\n| {日本語|にほんご} | {<x>|y} |" renderMarkdown render  ' => "<div><table><thead><tr><th>Kanji</th><th>Reading</th></tr></thead><tbody><tr><td><ruby>日本語<rp>(</rp><rt>にほんご</rt><rp>)</rp></ruby></td><td><ruby>&lt;x&gt;<rp>(</rp><rt>y</rt><rp>)</rp></ruby></td></tr></tbody></table></div>"
"**{分|わ}ける** *{上手|じょうず}* [{本|ほん}](/w/hon)" renderMarkdown render  ' => "<div><p><strong><ruby>分<rp>(</rp><rt>わ</rt><rp>)</rp></ruby>ける</strong> <em><ruby>上手<rp>(</rp><rt>じょうず</rt><rp>)</rp></ruby></em> <a href=\"/w/hon\"><ruby>本<rp>(</rp><rt>ほん</rt><rp>)</rp></ruby></a></p></div>"
"> **Ответы:**\n> 1. **この** — {本|ほん}\n> 2. **あの** — {山|やま}" renderMarkdown render  ' => "<div><blockquote><p><strong>Ответы:</strong></p><ol><li><strong>この</strong> — <ruby>本<rp>(</rp><rt>ほん</rt><rp>)</rp></ruby></li><li><strong>あの</strong> — <ruby>山<rp>(</rp><rt>やま</rt><rp>)</rp></ruby></li></ol></blockquote></div>"
"*デパート**へ** いきます*" renderMarkdown render  ' => "<div><p><em>デパート<strong>へ</strong> いきます</em></p></div>"
```

