---
---

A file in Hugo starts with a header that is seperated by two triple dashes.

```
---
some_setting: value
---

Content ...
```

# Helpful header settings

In the following some settings are listed that are helpful for creating content. Of course there are many more, but these are the most useful ones.

|Setting|Explanation|
|---|---|
|draft: true | prevents the page from being built |
|linkTitle: "some title" | Changes the title of the page in the sidebar |
|weight: 2|Orders pages on the sidebar based on weight|
|prev: "page name"| Adds an arrow back on the bottom of the page to the given page|
|next: "page name"| Adds an arrow forward on the bottom of the page to the given page|
|toc: false|Hides the table of contents|
|math: true|Enables [mathematical notation](https://imfing.github.io/hextra/docs/guide/latex/)|