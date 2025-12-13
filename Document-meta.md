# Document Metadata

Document metadata provides structured information about a document, making it easier to organize, search, and display consistently across Cohesion.

---

## The meta block

The **meta block** is a special block placed at the very top of a document. It is defined by wrapping metadata between `«««` and `»»»`.

You can insert a meta block by pressing `Ctrl`+`;`, via the 📎 Insert menu, or the `/meta` slash command.

### Default meta block

When inserted, Cohesion generates the following default metadata block:

```markdown
«««
title:        Document title
author:       Author name
date:         2025/12/13 12:43
tags:         Uncategorized
description:  No description provided
color:        #3584e4
banner:       cohesion/banners/1.png
icon:         📄
»»»
```

Each line represents a metadata field, composed of a field name and its value.

---

## Metadata Fields

### Title

The `title` field defines the document title. It takes priority over automatically generated titles and is also used as the file name.

```markdown
title: My new document
```

**Search:**

* Search by title using **Ctrl + K** and typing the document name.

---

### Author

The `author` field declares who wrote the document.

```markdown
author: John Author the First, Emily Writer the Second
```

Multiple authors must be separated by commas.

**Search:**

* Prefix the search query with `~` to search by author.

> [!NOTE]
> `author` can also be written as `authors`.

---

### Date

The `date` field indicates when the document was created. There is no strict format requirement.

By default, Cohesion uses `%d/%m/%Y %H:%M` as the date format.

Example:

```markdown
date: 05/06/2025 14:28
```

**Search:**

* Prefix the search query with `@` to search by date.

The default date format can be customized in **Settings**.

> [!NOTE]
> `date` can also be declared as `created date`.

[Learn more about date and time formatting](https://github.com/flarom/cohesion/wiki/Time-Formatting)

---

### Tags

The `tags` field assigns categories to the document using short text labels.

```markdown
tags: example, metadata, cohesion
```

Tags must be separated by commas.

**Search:**

* Prefix the search query with `#` to search by tag.

> [!NOTE]
> `tags` can also be declared as `keywords`.

---

### Description

The `description` field provides a short summary of the document content.

```markdown
description: A quick description about this document
```

> [!NOTE]
> This field may also be declared as `subject` or `comment`.

---

### Color

The `color` field defines the accent color used for the document in the sidebar.

Supported formats:

* Color names
* HEX
* RGB
* HSL

Examples:

```markdown
color: orange
color: #ff4500
color: rgb(255, 69, 0)
color: hsl(16, 100%, 50%)
```

---

### Banner

The `banner` field defines the header image shown at the top of the document.

Accepted values:

* Default Cohesion banners
* Images from Cohesion Resources
* External URLs
* Emojis

```markdown
banner: cohesion/banners/1.png
banner: resources/my-image.png
banner: https://placewaifu.com/image/1920
banner: :cow:
banner: 🐮
banner: :cow::fox_face:
banner: 🐮 :fox_face:
```

---

### Icon

The `icon` field defines the icon shown in the document header.

Accepted values:

* Images from Cohesion Resources
* External URLs
* Emojis
* `<icon>` spans

```markdown
icon: resources/my-icon.png
icon: https://placewaifu.com/image/64
icon: :cow:
icon: <icon>raven</icon>
```

---

## Editing the Meta Block

You can customize the default metadata template via **Settings → Document Metadata**.

### Default Template

```javascript
title:       ~{1:${getFileTitle(index) || "New document"}}
author:      ~{2:Author name}
date:        ${strftime(Settings.getSetting("dateFormat", "%Y/%m/%d %H:%M"))}
tags:        ~{3:Uncategorized}
description: ~{4:No description provided}
color:       ~{5:${'#'+Math.floor(Math.random()*16777215).toString(16).padStart(6,'0')}}
banner:      ~{6:cohesion/banners/1.png}
icon:        ~{7:📄}
```

---

## Field Types

### Locked Fields

Locked fields use static values and cannot be selected during metadata insertion. They are useful for fields like `author`.

```javascript
author: John Author
```

---

### Editable Fields

Editable fields use the syntax:

```
~{n: default value}
```

* `n` defines the tab navigation order when editing metadata.
* `default value` defines the default value.

---

### JavaScript Fields

JavaScript fields are evaluated dynamically using:

```
${...}
```

They allow generating values such as timestamps, random colors, or computed titles.

> [!WARNING]
> Don't use pre-built metadata blocks you don't trust, JavaScript Fields can execute unwanted abritrary code.
