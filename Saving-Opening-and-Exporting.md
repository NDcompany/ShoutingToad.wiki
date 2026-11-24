ShoutingToad keeps a whole crawl in one `.shoutingtoad` file that you can open again later, compare with another crawl or share with a colleague. The **Export** menu turns the crawl into CSV files for Excel, Google Sheets, Looker Studio or your own scripts, and the **Reports** menu makes shareable HTML reports. This page covers the **File** and **Export** menus, the crawl file format and every CSV file with its columns.

## The File menu

![The File menu with its four items numbered](images/saving-opening-and-exporting-01-file-menu.png)

| # | Item | What it does |
|---|---|---|
| 1 | **New crawl** | Clears the current crawl and returns to the welcome screen. A crawl that is running is stopped first. Asks first if the crawl is not saved. |
| 2 | **Open crawl…** | Opens a saved crawl file (`.shoutingtoad`, or a plain `.json` crawl file). Asks first if the current crawl is not saved. |
| 3 | **Save crawl…** | Saves the current crawl to a `.shoutingtoad` file. |
| 4 | **Exit** | Closes ShoutingToad. Asks first if the crawl is not saved. |

**Save crawl…** is greyed out until there is something to save:

![The File menu with Save crawl greyed out](images/saving-opening-and-exporting-02-file-menu-no-data.png)

### Saving a crawl

1. Click **File** → **Save crawl…** (you can also save while a crawl is paused or running; you get what has been crawled so far).
2. Your system's save dialog opens. The suggested name is the site's host with dashes, for example `books-toscrape-com.shoutingtoad`. Choose a folder and click **Save**.
3. The status bar confirms "Saved crawl to …".

### The Unsaved crawl prompt

When a crawl finishes (or you stop it), ShoutingToad marks it as unsaved. If you then do something that would throw it away, it asks first:

![The Unsaved crawl prompt with its three buttons numbered](images/saving-opening-and-exporting-06-unsaved-crawl-prompt.png)

"This crawl has not been saved. Save it before you continue?"

1. **Save…**: opens the save dialog. When the crawl has been saved, ShoutingToad carries on with what you asked for. If you cancel the save dialog, the prompt stays open.
2. **Don't save**: throws the crawl away and carries on.
3. **Cancel**: keeps the crawl and does nothing.

The prompt appears before **File** → **New crawl**, **File** → **Open crawl…**, **Start**, **Clear**, starting a [list mode](List-Mode) audit, and **Exit** or closing the window. It does not appear for a crawl you opened from a file or have already saved.

### Opening a crawl

There are four ways to open a saved crawl:

- **File** → **Open crawl…**, or the **Open a saved crawl…** button on the welcome screen. Your system's open dialog shows `.shoutingtoad` and `.json` files.
- **Double-click** the file. On Windows this works when you leave **Open .shoutingtoad crawl files with ShoutingToad** ticked in the installer. On macOS and Linux, use "Open with" and choose ShoutingToad, or one of the methods below.
- From a terminal: `shouting-toad open path/to/crawl.shoutingtoad`, or simply `shouting-toad path/to/crawl.shoutingtoad`.
- In a CI job, every `crawl` and `list` run writes `crawl.shoutingtoad` into its output folder: download it and open it in the app to explore the results.

When the file has loaded, the status bar shows "Opened … (N URLs)" and the audit runs again on the loaded pages.

Good to know: the checks run when you **open** the file, with the version of ShoutingToad and the [rule packs](Rule-Packs) you have now. A crawl saved months ago, opened in a newer version, can show slightly different findings (and health score) than it did on the day, because checks were added or improved. The pages themselves (status codes, headers, HTML data) are exactly what was crawled.

### The .shoutingtoad file format

A `.shoutingtoad` file is the complete crawl as gzip-compressed JSON:

- It holds the start URL, start and finish times, site-wide data (robots.txt, sitemaps, host variants, the AI crawler test, Core Web Vitals field data if you fetched it) and every crawled URL with its response, headers and parsed HTML data.
- It is written as a series of gzip members, which together are one valid gzip stream. Any gzip tool can decompress it: `gunzip -c crawl.shoutingtoad > crawl.json` gives you the JSON.
- Compression is several times smaller than the raw JSON: the 3,125-URL demo crawl is 2.6 MB.
- ShoutingToad can also open an uncompressed `.json` file with the same structure.

Use the files to keep a history of your site (one file per month), to compare crawls ([Comparing crawls](Comparing-Crawls)), to build a redirect map ([Site migration](Site-Migration)) and as the baseline for CI regression checks ([CI and GitHub Actions](CI-and-GitHub-Actions)).

## The Export menu

![The Export menu with its nine items numbered](images/saving-opening-and-exporting-03-export-menu.png)

Each item opens your system's save dialog with a suggested file name. The file is written as UTF-8 CSV with a header row and the status bar confirms "Saved …".

| # | Item | Suggested file | One row per |
|---|---|---|---|
| 1 | **All URLs (internal.csv)…** | `internal.csv` | URL in the crawl (internal and external) |
| 2 | **Issues summary…** | `issues.csv` | finding (check that was triggered) |
| 3 | **Every issue with its URLs…** | `issue_urls.csv` | finding and URL |
| 4 | **All inlinks…** | `inlinks.csv` | link pointing to a crawled URL |
| 5 | **All outlinks…** | `outlinks.csv` | link on a crawled page |
| 6 | **All images…** | `images.csv` | image on a crawled page |
| 7 | **Redirect chains…** | `redirects.csv` | URL that redirects |
| 8 | **Current table view…** | `view.csv` | row currently shown in the URL table |
| 9 | **Everything to a folder…** | (a folder) | eleven files at once |

The whole menu is greyed out until there is crawl data:

![The Export menu greyed out](images/saving-opening-and-exporting-05-export-menu-no-data.png)

You can export while a crawl is running. The files then contain what has been crawled and audited so far.

Tip for Excel users: the files are UTF-8 without a byte order mark. If accented letters or symbols such as `·` look wrong after double-clicking a file, import it instead (**Data** → **From Text/CSV**, file origin **65001: Unicode (UTF-8)**). Google Sheets reads them correctly.

The examples below are real rows from the demo crawl of `https://books.toscrape.com/`.

### 1. All URLs (internal.csv)

Every URL the crawler fetched, with the key SEO data for each. Despite its name it contains external URLs, images, CSS and JavaScript too; filter the **Type** column (or use **Current table view**) to narrow it down.

| Column | Meaning |
|---|---|
| Address | The URL |
| Type | HTML, JavaScript, CSS, Image, PDF, XML, Text, Other, or Unknown (no response) |
| Status Code | HTTP status code; 0 when there was no response |
| Status | Status text, for example "OK", "Not Found", "Blocked by robots.txt" or the connection error |
| Indexability | Indexable, Noindex, Canonicalised, Redirected, Client Error, Server Error, Non-HTML, Blocked by robots.txt, No Response or External |
| Title 1, Title 1 Length, Title 1 Pixel Width | The first `<title>`, its length in characters and its estimated width in pixels in Google's results |
| Meta Description 1, Meta Description 1 Length | The first meta description and its length |
| H1-1, H1 Count | The first `<h1>` and how many `<h1>` the page has |
| H2-1 | The first `<h2>` |
| Canonical | The first canonical URL found in the HTML |
| Meta Robots | The robots meta tag values |
| X-Robots-Tag | The X-Robots-Tag HTTP header values |
| Word Count | Words of visible text in the raw HTML |
| Flesch Reading Ease | Readability score (higher is easier) |
| Size (Bytes), Transferred (Bytes) | Uncompressed size, and bytes transferred over the network (after gzip or brotli) |
| Response Time (ms) | Time to receive the response |
| Crawl Depth | Clicks from the start URL (0 = start URL, or a URL from a list) |
| Inlinks, Outlinks, Images | Internal links pointing here, links on this page, images on this page |
| HTTP Version, Content Encoding | For example HTTP/2.0 and br |
| Redirect URL | Where a redirect points |
| Issues | Number of findings for this URL |
| Custom Search Hits, Custom Extraction | Results of [custom search and extraction](Spider-Settings#6-custom-search--extraction) |
| Rendered Word Count, JS-only Links, JS Errors | Filled only with [JavaScript rendering](JavaScript-Rendering) |
| LCP, INP, CLS, FCP and TTFB p75 for Phone and Desktop (10 columns) | Filled only when [Core Web Vitals](Core-Web-Vitals) field data was fetched |

Excerpt (selected columns):

| Address | Type | Status Code | Indexability | Title 1 | Title 1 Length | Title 1 Pixel Width | Meta Description 1 Length | H1 Count | Meta Robots | Word Count | Crawl Depth | Inlinks | Issues |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| https://books.toscrape.com/ | HTML | 200 | Indexable | All products \| Books to Scrape - Sandbox | 40 | 371 | 0 | 1 | NOARCHIVE,NOCACHE | 297 | 0 | 0 | 33 |
| https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html | HTML | 200 | Indexable | A Light in the Attic \| Books to Scrape - Sandbox | 48 | 436 | 1017 | 1 | NOARCHIVE,NOCACHE | 239 | 1 | 24 | 26 |

### 2. Issues summary (issues.csv)

One row per finding, most important first (Issues before Warnings before Opportunities, then by priority and number of URLs). This is the file to paste into an audit spreadsheet or a task tracker.

| Column | Meaning |
|---|---|
| Issue ID | The check's ID (use it with `--fail-on-check`, see [Command line](Command-Line)) |
| Category, Issue | Where the check belongs and its name |
| Type | Issue, Warning or Opportunity |
| Priority | High, Medium or Low |
| URLs | Number of URLs affected |
| % of Internal HTML | Share of internal HTML pages affected (for checks that also hit images or other files, the share of all internal URLs) |
| Description, How To Fix | What the check means and what to do |

| Issue ID | Category | Issue | Type | Priority | URLs | % of Internal HTML | How To Fix |
|---|---|---|---|---|---|---|---|
| security.mixed_content | Security | Mixed Content | Issue | High | 1116 | 100.0 | Load every resource over HTTPS. |
| content.exact_duplicate | Content | Exact Duplicate | Issue | High | 29 | 2.6 | Consolidate duplicates with 301 redirects or canonicals. |
| security.http_not_redirected | Security | HTTP Version Not Redirected to HTTPS | Issue | High | 1 | 0.1 | 301-redirect all HTTP requests to HTTPS. |
| titles.duplicate | Page Titles | Duplicate | Issue | Medium | 80 | 7.2 | Give every indexable page a unique title. |

### 3. Every issue with its URLs (issue_urls.csv)

One row for every affected URL of every finding: the file to filter when you hand out fixes ("all URLs with Duplicate titles"). Columns: **Issue ID**, **Category**, **Issue**, **Type**, **Priority**, **Address**.

| Issue ID | Category | Issue | Type | Priority | Address |
|---|---|---|---|---|---|
| titles.duplicate | Page Titles | Duplicate | Issue | Medium | https://books.toscrape.com/ |
| titles.duplicate | Page Titles | Duplicate | Issue | Medium | https://books.toscrape.com/index.html |

### 4. All inlinks (inlinks.csv)

Every link that points to a crawled URL, grouped by destination. Use it to see which pages link to a broken URL before you fix or redirect it, or to review anchor text.

| Column | Meaning |
|---|---|
| Destination, Destination Status | The linked URL and its status code |
| Source | The page that contains the link |
| Anchor Text | The link text (for an image link without text, the image alt text) |
| Follow | Follow or Nofollow |
| Rel | The rel values: nofollow, sponsored, ugc, noopener |

| Destination | Destination Status | Source | Anchor Text | Follow | Rel |
|---|---|---|---|---|---|
| https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html | 200 | https://books.toscrape.com/ | A Light in the Attic | Follow | |
| https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html | 200 | https://books.toscrape.com/index.html | A Light in the Attic | Follow | |

### 5. All outlinks (outlinks.csv)

Every link on every crawled page, grouped by source page. Columns: **Source**, **Destination**, **Destination Status**, **Anchor Text**, **Type** (Internal or External), **Follow**, **Rel**.

| Source | Destination | Destination Status | Anchor Text | Type | Follow |
|---|---|---|---|---|---|
| https://books.toscrape.com/ | https://books.toscrape.com/index.html | 200 | Books to Scrape | Internal | Follow |
| https://books.toscrape.com/catalogue/page-11.html | https://books.toscrape.com/catalogue/page-12.html | | next | Internal | Follow |

Good to know: **Type** says whether the destination belongs to the crawled site. **Destination Status** comes from the crawl, so a link to a URL that was not crawled (because of **Max crawl depth**, **Max URLs**, an exclude pattern or robots.txt) has an empty status, as in the second row above: page 12 is deeper than the default depth of 10.

### 6. All images (images.csv)

Every image on every crawled page. Use it to fix missing alt text, oversized files and missing dimensions.

| Column | Meaning |
|---|---|
| Page, Image | The page and the image URL |
| Alt Text, Alt Attribute | The alt text, and whether the `alt` attribute is Present or Missing (an empty `alt=""` is Present) |
| Width & Height Set | true when both `width` and `height` attributes are set (prevents layout shift) |
| Lazy | true when the image is lazy-loaded |
| Image Status, Image Size (Bytes), Content Type | From the image's own response (empty if images were not checked) |

| Page | Image | Alt Text | Alt Attribute | Width & Height Set | Lazy | Image Status | Image Size (Bytes) | Content Type |
|---|---|---|---|---|---|---|---|---|
| https://books.toscrape.com/ | https://books.toscrape.com/media/cache/2c/da/2cdad67c44b002e7ead0cc35693c0e8b.jpg | A Light in the Attic | Present | false | false | 200 | 9876 | image/jpeg |

### 7. Redirect chains (redirects.csv)

One row per URL that redirects, with where the chain ends. Columns: **Address**, **Status** (301, 302, 307, 308…), **Redirect To** (the next hop), **Hops** (number of redirects to the final URL), **Final Address**, **Final Status** and **Loop** (true when the chain loops back on itself).

Chains of more than one hop waste crawl budget and slow visitors down; update links and redirects so each old URL goes straight to its final destination. The demo site has no redirects, so its file only has the header row:

```text
Address,Status,Redirect To,Hops,Final Address,Final Status,Loop
```

### 8. Current table view (view.csv)

Exports exactly the rows the [URL table](URL-Table) shows right now, in its current order, with the same columns as `internal.csv`. Filter the table first: pick a finding in the [Issues panel](Issues-Panel), a quick filter (HTML, Images, Not 200…), or type in the search box. In this example the table shows the 80 pages with duplicate titles:

![Export menu with Current table view highlighted, and the URL table filtered to 80 of 3125 URLs](images/saving-opening-and-exporting-04-current-table-view.png)

Good to know: the **Inlinks** and **Issues** columns in this file are recalculated for the exported rows alone, so they can be lower than in the full `internal.csv`. Use `internal.csv` when you need those numbers for the whole site.

### 9. Everything to a folder

Asks for a folder (your system's folder picker) and writes eleven files into it in one go, replacing files with the same names:

| File | Same as |
|---|---|
| `report.html` | The [HTML audit report](HTML-Audit-Report), with the client name and "prepared by" you last entered in the report dialog |
| `issues.csv` | Issues summary |
| `issue_urls.csv` | Every issue with its URLs |
| `internal.csv` | All URLs |
| `inlinks.csv` | All inlinks |
| `outlinks.csv` | All outlinks |
| `images.csv` | All images |
| `redirects.csv` | Redirect chains |
| `ai_bots.csv` | The AI crawler access test: one row per crawler and tested page (header only when the test did not run). Columns: Crawler, Operator, Purpose, URL, Robots.txt, Result, Status, Detail, Words (crawler), Words (normal request), Noindex for crawler |
| `accessibility.html`, `accessibility.csv` | The [accessibility report](Accessibility-and-WCAG-Report), as from **Reports** → **Accessibility (WCAG/EAA) report…** |

The status bar confirms "Exported 11 files to …".

The [command line](Command-Line) writes the same eleven files plus `crawl.shoutingtoad`. In the desktop app, save the crawl itself with **File** → **Save crawl…**.

## Other exports

Some windows have their own export buttons:

- **Reports** → [HTML audit report](HTML-Audit-Report), [Accessibility (WCAG/EAA) report](Accessibility-and-WCAG-Report) and [CI workflow](CI-and-GitHub-Actions).
- [AI title and description writer](AI-Title-and-Description-Writer): the suggestions as CSV.
- [Internal link finder](Internal-Link-Finder): the link opportunities as CSV.
- [Comparing crawls](Comparing-Crawls) and [Site migration](Site-Migration): comparison reports and redirect maps.

## Next steps

[HTML audit report](HTML-Audit-Report) · [URL table](URL-Table) · [Comparing crawls](Comparing-Crawls) · [Command line](Command-Line)
