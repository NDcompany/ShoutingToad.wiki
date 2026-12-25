Since 1.5.0. `check-sources` answers one question about an article: are its quotes and numbers really on the pages it links to? Run it before you publish, and again on older articles, because source pages change.

```
shouting-toad check-sources https://example.com/blog/post
shouting-toad check-sources draft.html another-draft.html --out check.csv
```

It takes web addresses and saved HTML files. No AI is used, and nothing is sent except normal requests to the linked pages.

## What is checked

- Every sentence with a link to **another site**. Links within your own site are not sources.
- **Quotes** of three words or more. Capitals, punctuation and the style of the quote marks make no difference. A quote with `...` or `[...]` in it is checked in parts.
- **Numbers**: percentages, amounts and counts. Years, dates, versions and bare numbers below 10 are left out. "1.5 million", "1.5M" and "1,500,000" are the same.
- A sentence that only names its source, such as "Source: the 2026 report", stands for the sentence before it. If the sentence before that one has a link too, both pages are read.
- When a sentence has several links, it is enough that one of the pages has it.

Menus, headers, footers and forms are skipped.

## The answers

`source_check.csv` has one row per quote or number, with the page, the sentence and the linked page.

| Result | Meaning |
|---|---|
| **Found** | The linked page has this quote or number. It does not prove that it means the same there |
| **Rounded (the page says 39.9%)** | The page has a more exact figure that rounds to yours |
| **Not found** | Look at it yourself. See below |
| **Page not read: ...** | Why: an HTTP error, a bot check, robots.txt, a file that is not a web page, or almost no text without JavaScript |

**Not found does not mean wrong.** The usual reasons:

- The figure is yours, and the link explains something else in the sentence.
- It is in a picture, a chart or a part of the page that needs JavaScript.
- The link goes to a list of reports, not to the report itself. A better link helps your readers too.
- The site shows different visitors different versions of a page, or the page has changed since you wrote the sentence.

## Limits

- PDF files are not read.
- Pages are read without JavaScript.
- robots.txt is respected and bot checks are never bypassed, so some sources stay unread.
- It runs on the command line only.
