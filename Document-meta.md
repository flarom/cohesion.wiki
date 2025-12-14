Document metadata provides structured information about a document, making it easier to organize, search, and display consistently across Cohesion.

---

## The meta block

The **meta block** is a special block placed at the very top of a document. It is defined by wrapping metadata between `«««` and `»»»`.

You can insert a meta block by pressing `Ctrl`+`;`, via the 📎 Insert menu, or the `/meta` slash command.

### Default meta block

When inserted, Cohesion generates the following default metadata block:

```markdown
«««
title:       Document title
project:     Documents
description: No description provided
tags:        Uncategorized
author:      Author name
date:        2025/12/13 12:43
icon:        📄
banner:      cohesion/banners/1.png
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

### Project
The `project` field groups documents logically inside the sidebar and search system.

```markdown
project: Cohesion Wiki
```

Project names are not case-sensitive and may include inline styling, [icons](https://fonts.google.com/icons) and color metadata.

```markdown
project: [paid:green] Finances
```

**Search:**

* Prefix the search query with `/` to search by project.

> [!NOTE]
> This field may also be declared as `folder`.

---

### Description

The `description` field provides a short summary of the document content.

```markdown
description: A quick description about this document
```

> [!NOTE]
> This field may also be declared as `subject` or `comment`.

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

### Icon

The `icon` field defines the icon shown in the document header.

Accepted values:

* Images from Cohesion Resources
* External URLs
* Emojis
* `[icon:color]` spans

```markdown
icon: resources/my-icon.png
icon: https://placewaifu.com/image/64
icon: :cow:
icon: [raven]
icon: [raven:blue]
icon: [raven:#3366ff]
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

## Editing the Meta Block

You can customize the default metadata template via **Settings → Document Metadata**.

### Default Template

```yaml
title:       ~{1:${getFileTitle(index) || "New document"}}
project:     ~{2:Documents}
description: ~{3:No description provided}
tags:        ~{4:Uncategorized}
author:      ~{5:Author name}
date:        ~{6:${strftime(Settings.getSetting("dateFormat", "%Y/%m/%d %H:%M"))}}
icon:        ~{7:📄}
banner:      ~{8:cohesion/banners/1.png}
#language:    ~{9:Blank}
#license:     ~{10:Blank}
#source:      ~{11:Blank}
```

---

## Field Types

### Commented Fields

Commented fields start with `#` and don't show up when inserting metadata.

### Locked Fields

Locked fields use static values and cannot be selected during metadata insertion. They are useful for fields like `author`.

```yaml
author: John Author
```

---

### Editable Fields

Editable fields use the syntax:

```yaml
~{n: default value}
```

* `n` defines the tab navigation order when editing metadata.
* `default value` defines the default value.

---

### JavaScript Fields

JavaScript fields are evaluated dynamically using:

```yaml
${...}
```

They allow generating dinamic values based on any condition.

> [!WARNING]
> Don't use pre-built metadata blocks you don't trust, JavaScript Fields can execute unwanted abritrary code.
