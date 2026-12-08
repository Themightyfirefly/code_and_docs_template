---
---

# Basic Markdown Syntax

The following subchapters include the basic markdown syntax that is supported in every markdown file. This applies to the documentation built with Hugo as well as README files. So it is good to keep these in mind.


## Titles

The size (and thus the level) of a title is determined by the number of '#' signs that are preceding the title.


```
# Title Level 1
## Title Level 2
...
```

## Text

In normal text a word or phrase can be **bold** by including it in `**asterisks**` or `__underscores__`.

Alternatively the text can be *italic* if it is included in singular `*asterisks*`.

## Code / Raw Text

To distinguish a part of the text, raw text can be used. For `raw text` in a line include the text in two backticks such as `` `raw text` ``.

````
For a code block break the block over multiple lines, such as

```
A code block
```
````


By adding an abbreviation for the coding language, such as ` ```py` for Python the code block will be colored. This is supported for many different languages and formats.

````
```py
if True:
    return 1
```
````

will result in:

```py
if True:
    return 1
```

# Lists

Numbered lists are formatted automatically. For unnumbered lists use a minus symbol `-`.

1. First element
    1. Another element
2. Second element

- First element
    - Another element
- Second element


## Quotes

> A Quote can be started by adding a `>` sign at the front of the line.
>
>> They can also be nested by repeating the symbol such as `>>`.

> Quotes support any kind of basic **Markdown** syntax.

## Links

Links in markdown include a title that is shown, and a url that is used when accessing the link. `[Google](https://google.com "Google Search")` results in [Google](https://google.com "Google Search"). The second title (`"Google Seach"`) is the title shown when hovering over the link.

If the link does not start with `https://` it is assumed to be a link relative to this page. Through this we can link to other pages in this documentation. `[Example section](/examples)` results in [Example section](/examples).

## Images and Gifs

Images can be loaded into the sources and then displayed via a syntax very similar to the syntax for links. The following image has been placed in the directory that this markdown file is in. Then `![A bunny](bunny.png)` results in ![A bunny](bunny.png)
The given title (`[A bunny]`) for the image is the alt text, which will for example be used in accessibility mode (it will be read out loud for people having reading or eye issues).

The same thing works with gifs. To show a subtitle below the image or gif include it in parantheses. After saving the file in the same directory as this markdown file, `![A bunny lying down](sleepy_bunny.gif "Sleepy bunny")` results in ![A bunny lying down](sleepy_bunny.gif "Sleepy bunny")

# Horizontal Line

To have a line seperating text use `---` without anything else next to it.

---

The same line can be created by `***`.

# Escaping Characters

To write a character that is usually formatted by markdown, prepend it with a backslash. `\*` will result in \*.

# Tables

A table is written as plain text with `|` seperating the content from each column. `|---|` can be used to include a seperation line. Adding a column determines the alignment, such as `|:---|` for left aligned, `|:---:|` for centered, and `|---:|` for right aligned text.

```
|Test|A|B|C|
|---|:---:|:---|---:|
|Example 1|12|124|1455|
|Others|1|2|3|
```

|Test|A|B|C|
|---|:---:|:---|---:|
|Example 1|12|124|1455|
|Others|1|2|3|