## Styling text
Styling text is made by wrapping text with symbols like `*`, `_`, `~`, `` `,

| Style                    | Syntax                       | Keyboard shortcut |
| ------------------------ | ---------------------------- | ----------------- |
| **Bold**                 | `**Bold**`                   | `Ctrl+B`          |
| *Italic*                 | `*Italic*`                   | `Ctrl+I`          |
| __Underline__            | `__Underline__`              | *none*            |
| ~~Strikethrough~~        | `~~Strikethrough~~`          | *none*            |
| `Pre formatted`          | `` `Pre formatted` ``        | *none*            |
| <mark>Highlighted</mark> | `==Highlighted==`            | *none*            |
| <sub>Subscript</sub>     | `~Subscript~`                | *none*            |
| <sup>Superscript</sup>   | `^Superscript^`              | *none*            |

## Headings
Headings are created using the `#` symbol at the start of the line. The amount of `#` represents the level of the header.

```Markdown
# Heading 1
## Heading 2
### Heading 3
```

Aditionally, you can use `=` and `-` under the header line to create levels one and two headers as well.

```Markdown
Heading 1
=========

Heading 2
---------
```

## Lists
Lists can be used to organize items, steps or tasks.

### Unordered lists
Unordered lists are created using line prefixes such as `-`, `+`, `*`.

```Markdown
- This is a list item
- This is another list item
    - This is a list sub-item
```

- This is a list item
- This is another list item
    - This is a list sub-item

### Ordered lists
Ordered lists are used to organize items or steps that have to be made in a specific sequence.

```Markdown
1. This is the first step
2. This is the seccond step
      1. This is the first step, inside of the step two.
    2. This is the seccond step, inside of the step two.
3. This is the third step.
```

1. This is the first step
2. This is the seccond step
    1. This is the first step, inside of the step two.
    2. This is the seccond step, inside of the step two.
3. This is the third step.

### Task lists
Task lists are used to organize tasks in a easy to read way.

```Markdown
- [ ] This is a task list item
- [x] This is a completed task list item
- [ ] This task requires two sub-tasks
	- [x] This sub-task is completed
    - [ ] But this one isn't
```

- [ ] This is a task list item
- [x] This is a completed task list item
- [ ] This task requires two sub-tasks
	- [x] This sub-task is completed
    - [ ] But this one isn't

Cohesion also allows you to create `Cancelled` and `Partially completed` task list items.

```Markdown
- [-] I cancelled this task.
- [/] But this one is nearly completed!
	- [x] Just
    - [x] One
    - [x] More
    - [ ] Task!
```

## Tables
Tables are used to organize data in two dimensions, corelating values between one or two headers. Markdown tables are a bit tricky to create, so Cohesion packs a table generator, via the 📎 Insert menu, and a table formatter via the editor context menu.

To create a table in markdown, you first have create the table header, by separating each column with a `|` character on the first line. And to separate this header from the data, fill the seccond line with `-` characters. Now the data can be placed, also separated by `|`.
```Markdown
| Column 1 | Column 2 |
|----------|----------|
| Data 1,1 | Data 1,2 |
| Data 2,1 | Data 2,2 |
```
| Column 1 | Column 2 |
|----------|----------|
| Data 1,1 | Data 1,2 |
| Data 2,1 | Data 2,2 |

## Links
Links are used to connect your document between other documents or websites.

### Document links
To create a document link, simply write the document title between two sets of brackets: 
```Markdown
[[Other document]]
```

### Website links
To link a website, simply paste it's link between `<` and `>`:
`<https://example.com>` becomes '<https://example.com>'.

You can also give it a title:
`[My home](https://flarom.neocities.org)` becomes '[My home](https://flarom.neocities.org)'.

And you can also give it a tooltip:
`[My home](https://flarom.neocities.org"Make yourself at home!")` becomes '[My home](https://flarom.neocities.org"Make yourself at home!")'.

### Linking media
To link media like images, audio and video, you can use this syntax: `[Alt text](https://domain.com/image.png)`, that will be converted into a picture with alt text. Cohesion also allows you to insert videos and audio with this syntax.

> [!NOTE]
> Not every editor allow linking audio and video with the same syntax as images.
> Some will require you to use the HTML tags `<audio>` and `<video>`, or will just not render the media.

You can also save your pictures and files in the Cohesion Resources pseudo-folder by opening the resources via the Main menu, or by inserting media from the 📎Insert menu.

Resources saved in Cohesion Resources can be inserted via the `resources/` directory:

```Markdown
![My image](resources/image.png)
```

> [!NOTE]
> Cohesion isn't a cloud storage service. The files uploaded to Cohesion Resources are actually still stored in your device, but in a folder that Cohesion can write and read.
>
> Cohesion can not, and will not, use this data for any other application.