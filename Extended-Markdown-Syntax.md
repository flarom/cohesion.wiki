Quoted from the [Markdown Guide](https://www.markdownguide.org/extended-syntax/).

## Tables

To add a table, use three or more hyphens (`---`) to create each column’s header, and use pipes (`|`) to separate each column

```Markdown
| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |
```

The rendered output looks like this:

| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |

Cell widths can vary, as shown below. The rendered output will look the same.

```Markdown
| Syntax | Description |
| --- | ----------- |
| Header | Title |
| Paragraph | Text |
```

> [!TIP]
> Creating tables with hyphens and pipes can be tedious. Cohesion provides a table maker via the 📎 Insert menu, you can also format your tables via the context menu by selecting the table.

### Alignment
You can align text in the columns to the left, right, or center by adding a colon (`:`) to the left, right, or on both side of the hyphens within the header row.

```Markdown
| Syntax    | Description |   Test Text |
| :-------- | :---------: | ----------: |
| Header    |    Title    | Here's this |
| Paragraph |    Text     |    And more |
```

The rendered output looks like this:

| Syntax    | Description |   Test Text |
| :-------- | :---------: | ----------: |
| Header    |    Title    | Here's this |
| Paragraph |    Text     |    And more |

### Checkboxes
You can insert checkboxes on cells using `[ ]` for unchecked and `[x]` for checked boxes.

```Markdown
| Task                    | Status   |
| ----------------------- | -------- |
| Write the press release | [x]      |
| Update the website      | [ ]      |
| Contact the media       | [ ]      |
```

<br>
<br>

## Fenced Code Blocks
The basic Markdown syntax allows you to create [code blocks](https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#code-blocks) by indenting lines by four spaces or one tab. If you find that inconvenient, try using fenced code blocks. Depending on your Markdown processor or editor, you’ll use three backticks (`` ``` ``) or three tildes (`~~~`) on the lines before and after the code block. The best part? You don’t have to indent any lines!

````Markdown
```
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```
````

The rendered output looks like this:

```
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

### Language Declaration
You can also specify a language next to the backticks before the fenced code block.

````Markdown
```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```
````

The rendered output looks like this:

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

If your codeblock is declared as `JavaScript` or `JS` you can also use it to run [scripts](https://github.com/flarom/cohesion/wiki/Scripting).

<br>
<br>

## Expandable Sections (Details)
You can create expandable sections in your document to hide extra details unless the reader chooses to view them. This is useful for optional information, spoilers, or additional examples.

To create an expandable section, use the following syntax:
```Markdown
> [!DETAILS:Your title here]
> Your hidden content goes here.
```

The rendered output looks like this:

<details><summary><span>Your title here</span></summary><div class="content"><p>Your hidden content goes here.</p></div> </details>

<br>
<br>

## CSV Tables
You can render CSV tables as HTML tables by using a `[!CSV]` block.

```Markdown
> [!CSV]
> 1 1, 1 2, 1 3
> 2 1, 2 2, 2 3
> 3 1, 3 2, 3 3
```

The rendered output looks like this:

<table>
<tr><td>1 1</td><td>1 2</td><td>1 3</td></tr>
<tr><td>2 1</td><td>2 2</td><td>2 3</td></tr>
<tr><td>3 1</td><td>3 2</td><td>3 3</td></tr>
</table>

Placing `>` at the start of the line is optional, the following example will render the same output.

```Markdown
> [!CSV]
1 1, 1 2, 1 3
2 1, 2 2, 2 3
3 1, 3 2, 3 3
```

A comma (`,`) is used as the default separator, the used separator can be modified, just like in this example which uses a pipe (`|`)

```Markdown
> [!CSV:|]
> 1 1 | 1 2 | 1 3
> 2 1 | 2 2 | 2 3
> 3 1 | 3 2 | 3 3
```

The rendered output will be the same.

<br>
<br>

## Embed (iframe)
You can embed web content, such as websites, YouTube videos or social media posts, in your document.

To create an embed, use `[!EMBED]` block:

```markdown
> [!EMBED]
> https://www.youtube.com/embed/8GW6sLrK40k
```

## Definition Lists
To create a definition list, type the term on the first line. On the next line, type a colon followed by a space and the definition.

```Markdown
First Term
: This is the definition of the first term.

Second Term
: This is one definition of the second term.
: This is another definition of the second term.
```

The rendered output looks like this:

<dl>
  <dt>First Term</dt>
  <dd>This is the definition of the first term.</dd>
  <dt>Second Term</dt>
  <dd>This is one definition of the second term. </dd>
  <dd>This is another definition of the second term.</dd>
</dl>

<br>
<br>

## Abbreviation
To declare a abbreviation, type an asterisk (`*`) at the start of the line, followed by the abbreviation between brackets, a colon (`:`) and then the abbreviation meaning.

```Markdown
*[HTML]: Hyper Text Markup Language

HTML
```

The rendered output looks like this:

<abbr title="Hyper Text Markup Language">HTML</abbr>

<br>
<br>

## Footnotes
You can create footnotes for listing aditional information in a single place. Footnotes can be created anywhere in the document by starting a line with `[^no]: `, and link to this footnote with `[^no]`

```Markdown
Some word or something that needs explaining[^1].

[^1]: The explanation.
```

<br>
<br>

## Strikethrough
You can strikethrough words by putting a horizontal line through the center of them. The result ~~looks like this~~. This feature allows you to indicate that certain words are a mistake not meant for inclusion in the document. To strikethrough words, use two tilde symbols (`~~`) before and after the words.

```Markdown
~~The world is flat.~~ We now know that the world is round.
```

The rendered output looks like this:

~~The world is flat.~~ We now know that the world is round.

<br>
<br>

## Underline
You can underline words by putting a horizontal line under them. The result <ins>looks like this</ins>. To Underline words, use two underline symbols (`__`) before and after the words.

```Markdown
Some of these words __will be underlined__.
```

The rendered output looks like this:

Some of these words <ins>will be underlined</ins>.

<br>
<br>

## Task Lists
Task lists allow you to create a list of items with checkboxes. To create a task list, add dashes (`-`) and brackets with a space (`[ ]`) in front of task list items. To select a checkbox, add an `x` in between the brackets (`[x]`).

```Markdown
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media
```

The rendered output looks like this:

- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media

<br>
<br>

## Emoji
Emojis can be inserted via shortcodes in the editor. These begin and end with a colon and include the name of an emoji.

```Markdown
Gone camping! :tent: Be back soon.

That is so funny! :joy:
```

The rendered output looks like this:

Gone camping! :tent: Be back soon.

That is so funny! :joy:

<br>
<br>

## Highlight
You can highlight text. <mark>The result looks like this</mark>. To highlight words, use two equal signs (`==`) before and after the words.

```Markdown
I need to highlight these ==very important words==.
```

The rendered output looks like this:

I need to highlight these <mark>very important words</mark>.

<br>
<br>

## Subscript
To create a subscript, use one tilde symbol (`~`) before and after the characters.

```Markdown
H~2~O
```

The rendered output looks like this:

H<sub>2</sub>O

<br>
<br>

## Superscript
To create a superscript, use one caret symbol (`^`) before and after the characters.

```Markdown
X^2^
```

The rendered output looks like this:

X<sup>2</sup>

<br>
<br>

## Ruby Text
Ruby text is a way to display small pronunciation guides (typically for East Asian characters like Japanese kanji or Chinese hanzi). These are shown above or alongside characters to help with reading. In Markdown, you can use ruby syntax like this:

```Markdown
[漢字]^(kan ji)
```

The rendered output looks like this:

<ruby> 漢<rp>（</rp><rt>kan</rt><rp>）</rp> 字<rp>（</rp><rt>ji</rt><rp>）</rp> </ruby>

