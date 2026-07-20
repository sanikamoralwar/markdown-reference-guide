# Markdown Learning Guide

This repository is a beginner-friendly guide to learning **Markdown** for writing professional `README.md` files on GitHub. It covers the most commonly used Markdown syntax with examples and outputs.

---

## Headings

Markdown supports **6 levels of headings**. The more `#` symbols you add, the smaller the heading becomes.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

### Output

# Heading 1

## Heading 2

### Heading 3

#### Heading 4

##### Heading 5

###### Heading 6

---

## Bold Text

Use two asterisks `**` or two underscores `__` before and after the word.

```markdown
**This is bold text**
__This is also bold text__
```

### Output

**This is bold text**
**This is also bold text**

---

## Italic Text

Use one asterisk `*` or one underscore `_` before and after the word.

```markdown
*This is italic text*
_This is also italic text_
```

### Output

*This is italic text*
*This is also italic text*

---

## Bold and Italic Together

Use three asterisks `***` before and after the word.

```markdown
***This is bold and italic text***
```

### Output

***This is bold and italic text***

---

## Line Breaks

To break a line, use `<br>` or leave **two spaces** at the end of the line.

```markdown
This is the first line.<br>
This is the second line.
```

### Output

This is the first line.<br>This is the second line.

---

## Links

Use the following syntax to create a clickable link:

```markdown
[OpenAI](https://www.openai.com)
```

### Output

[OpenAI](https://www.openai.com)

---

## Images

Use the following syntax to display an image:

```markdown
![Markdown Logo](https://upload.wikimedia.org/wikipedia/commons/4/48/Markdown-mark.svg)
```

### Output

![Markdown Logo](https://upload.wikimedia.org/wikipedia/commons/4/48/Markdown-mark.svg)

---

## Blockquotes

Use `>` before the text to create a quote.

```markdown
> Markdown makes writing documentation simple and readable.
```

### Output

> Markdown makes writing documentation simple and readable.

---

## Unordered List

```markdown
- Item 1
- Item 2
  - Sub Item 1
  - Sub Item 2
```

### Output

* Item 1
* Item 2

  * Sub Item 1
  * Sub Item 2

---

## Ordered List

```markdown
1. First item
2. Second item
3. Third item
```

### Output

1. First item
2. Second item
3. Third item

---

## Task Lists (Checkboxes)

```markdown
- [ ] Learn Markdown basics
- [ ] Practice writing README files
- [x] Create a GitHub repository
```

### Output

* [ ] Learn Markdown basics
* [ ] Practice writing README files
* [x] Create a GitHub repository

---

## Inline Code

Use backticks `` ` `` to highlight commands or code.

```markdown
Use `git status` to check the repository status.
```

### Output

Use `git status` to check the repository status.

---

## Code Blocks

Use triple backticks to add multi-line code blocks.

````markdown
```bash
git add .
git commit -m "Added README.md"
git push origin main
```
````

### Output

```bash
git add .
git commit -m "Added README.md"
git push origin main
```

---

## Tables

```markdown
| Syntax | Description |
|--------|-------------|
| `#` | Heading |
| `**text**` | Bold text |
| `*text*` | Italic text |
| `` `code` `` | Inline code |
```

### Output

| Syntax       | Description |
| ------------ | ----------- |
| `#`          | Heading     |
| `**text**`   | Bold text   |
| `*text*`     | Italic text |
| `` `code` `` | Inline code |

---

## Horizontal Line

Use three hyphens `---` to create a horizontal line.

```markdown
---
```

### Output

---

## Escaping Special Characters

Use a backslash `\` before a special character if you want to display it as plain text.

```markdown
\*This will not be italic\*
```

### Output

*This will not be italic*

---

## GitHub Badges

You can add badges to make your README look professional.

```markdown
![GitHub stars](https://img.shields.io/github/stars/your-username/your-repo?style=social)
```

### Output

![GitHub stars](https://img.shields.io/github/stars/your-username/your-repo?style=social)

---

## How to Add This to GitHub

1. Create a new repository on GitHub.
2. Click **Add file** → **Create new file**.
3. Name the file `README.md`.
4. Copy and paste this entire Markdown content.
5. Add a commit message like `Added Markdown Learning Guide`.
6. Click **Commit new file**.

---

## Push Using Git Commands

```bash
git add README.md
git commit -m "Added Markdown Learning Guide"
git push origin main
```

---

## Conclusion

Markdown is an essential skill for developers because it helps create clean, professional, and easy-to-read documentation on GitHub. Practice these examples regularly to improve your README writing skills.
