The internal link finder looks for pages that **mention another page's topic in their text but do not link to it yet**. Each result is a ready-made suggestion: on page A, the phrase "X" appears N times; link it to page B. Adding these contextual links helps visitors find related content and passes ranking signals to the pages you care about, and it costs nothing but a few minutes in your CMS.

It works on the crawl you already have: no extra requests, no AI and no API key.

## Why contextual internal links matter

Links inside body text tell search engines which pages are related and which pages are important, and the anchor text tells them what the target page is about. Pages that get few internal links are crawled less often and tend to rank worse. Navigation menus link everywhere equally; a link from a relevant sentence carries more meaning. The link finder finds the places where such a link is natural, because the text already mentions the topic.

## Opening the link finder

1. Open or run a crawl.
2. Click **Tools** in the menu bar, then **Internal link finder…**. The item is greyed out until there is crawl data. The scan runs when the window opens and takes a moment on large crawls.

   ![The Tools menu with Internal link finder highlighted](images/internal-link-finder-01-tools-menu.png)

## The Internal link finder window

The window opens in the middle of the app. Drag it by its title bar or resize it from its bottom-right corner; on a small screen, scroll sideways inside it to reach the **Context** column. The screenshot shows the books demo crawl (`https://books.toscrape.com/`), where the finder found 49 opportunities, for example book descriptions that mention another book by its title.

![The Internal link finder window with numbered parts](images/internal-link-finder-02-window.png)

1. **Explanation**: *Pages that mention another page's topic (its H1 or title) in their text but do not link to it yet. Adding these contextual links helps visitors and spreads ranking signals.*
2. **N opportunities** (green): how many suggestions were found.
3. **Scan again**: runs the scan again on the current crawl, for example after you re-crawled the site, re-ran the audit or opened another crawl while the window was open.
4. **Export CSV…**: saves every suggestion to `internal_link_opportunities.csv` (your system's save dialog opens). Greyed out when there are no suggestions.
5. **On page**: the page that mentions the topic, where you would add the link.
6. **Phrase**: the text found on that page (in orange), with how many times it appears, for example **the republic (6×)**. This is the anchor text to link.
7. **Link to**: the page the phrase is about: its title, with its URL underneath in grey. This is the link target.
8. **Context**: about 80 characters before and after the first mention, so you can see the sentence without opening the page. It is shown in the page's original upper and lower case, with runs of spaces and line breaks collapsed into single spaces. (The **Phrase** column is lower case, because matching ignores case.)

The table shows the first 3,000 suggestions, sorted by the number of mentions (most first) and then by page URL. The CSV export contains all of them. Scroll inside the window to see more.

## How suggestions are found

1. **Topics.** For every indexable page, ShoutingToad takes its first **H1** and its **title** (with the site name removed from the end, for example *The Republic | Books to Scrape - Sandbox* becomes *The Republic*). These are cleaned: lower case, punctuation trimmed from the ends, spaces collapsed.
2. **Filtering topics.** A phrase is kept only if it:
   - has **2 to 8 words** and at least 8 characters (so single words like "Sapiens" are not used);
   - is not a generic phrase such as *home*, *about us*, *contact us*, *blog*, *news*, *services*, *products*, *shop*, *privacy policy*, *terms and conditions*, *terms of service*, *cookie policy*, *login*, *sign in*, *sign up*, *faq*, *frequently asked questions*, *our team*, *careers*, *search*, *read more*, *learn more* or *get started*;
   - is not the site name itself;
   - belongs to **one page only**. If two pages share the same H1 or title, the phrase is ambiguous and dropped.
3. **Skipping archive pages as targets.** Pages whose URL path contains a segment `tag`, `tags`, `category`, `categories`, `author`, `authors`, `page`, `search` or `feed` are not used as link targets: archive and listing pages make weak targets. (They can still be the page *where* a link is suggested.)
4. **Finding mentions.** The visible text of every indexable page is searched for all the phrases at once. Only whole-word matches count ("the iliad" does not match inside "theiliad"), and when phrases overlap the longest one wins.
5. **Removing what is already done.** A page is never suggested to link to itself, and no suggestion is made when the page **already links** to the target URL.

## Using the results

1. Start at the top: pages that mention a topic several times are the strongest candidates.
2. Read the **Context** to check that the mention really is about the target page. "The children" can be a book title or just two words in a sentence.
3. Open the **On page** URL in your CMS and turn one natural mention into a link to the **Link to** URL. One link per target per page is usually enough; do not link every mention.
4. Use the **Phrase** (or a close variant) as the anchor text: it matches the target page's own H1 or title, which is exactly what descriptive anchor text should be.
5. Re-crawl and click **Scan again**: suggestions you implemented disappear because the link now exists.

Export to CSV to share the list with editors or to work through it in a spreadsheet:

| CSV column | What it contains |
|---|---|
| **Source Page** | The page to add the link on (On page). |
| **Phrase** | The phrase found (lower case). |
| **Mentions** | How many times it appears on the source page. |
| **Suggested Target** | The URL to link to. |
| **Target Title** | The target page's title. |
| **Context** | Text around the first mention. |

## Limits

- **Exact phrases only.** The finder matches the target's H1 or title word for word (ignoring case). Synonyms, plurals, reworded mentions and partial titles are not found. Pages with short or generic titles produce few suggestions; pages with long titles rarely appear verbatim in other pages' text.
- **Whole visible text.** Mentions anywhere in the page's visible text count, including sidebars and footers, not only the main content. Check the context.
- **"Already linked" means the exact URL.** If the page links to a different form of the same URL (with or without a trailing slash, an old URL that redirects, or a URL with parameters), it is not recognised as the same link and the suggestion still appears.
- **Archive pages are not targets.** Tag, category, author, pagination, search and feed URLs (by the path segments listed above) are skipped as targets.
- **Ambiguous topics are dropped.** When several pages share an H1 or title (for example duplicate titles), none of them is used as a target. Fixing [duplicate titles](Issues-Panel) first gives better suggestions.
- **Indexable pages only**, on both sides: noindex pages, pages canonicalised elsewhere and non-200 pages are ignored.
- **Not saved.** The suggestions are calculated from the crawl each time you open the window; export them to keep a copy.

## Next steps

- [AI title and description writer](AI-Title-and-Description-Writer): the other content tool in the Tools menu.
- [URL inspector](URL-Inspector): the **Inlinks** tab shows which pages already link to a page.
- [Issues panel](Issues-Panel): link checks such as **Only One Followed Inlink** and **Non-Descriptive Anchor Text** point to pages that need more or better internal links.
