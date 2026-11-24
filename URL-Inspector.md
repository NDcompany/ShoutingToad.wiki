The **URL inspector** is the panel at the bottom of the **URLs** tab. It shows everything ShoutingToad knows about one URL: its details, the issues it triggers, the links pointing to it and from it, its images, HTTP headers, a Google snippet preview, its structured data, the raw-versus-rendered comparison and Core Web Vitals field data.

## Opening the inspector

1. Click the **URLs** tab.
2. Click any row in the [URL table](URL-Table).

![A selected row and the inspector with its tabs and buttons](images/url-inspector-01-inspector.png)

1. The selected row is highlighted.
2. **Tabs**: choose what to see. Some tab names include a count, for example **Issues (33)**, **Inlinks (2230)** or **Images (20)**.
3. **Copy URL** and **Open in browser**.
4. The content of the chosen tab.

Until you select a row, the inspector says *"Select a URL above to inspect it."* The chosen tab stays selected when you click another URL, so you can step through URLs comparing the same information. Drag the inspector's top edge to make it taller; the content scrolls up and down, and each tab remembers its own scroll position. Long URLs, anchor texts and alt texts are shortened with "…"; hold the mouse over one to read it in full. When the window is too narrow for all the tabs, **Copy URL** and **Open in browser** move to a row of their own.

| Tab | Shows |
| --- | --- |
| [Details](#details) | Status, indexability, title, description, headings, canonical, robots, language, word count, hreflang, depth, source, timing, size, HTTP version. |
| [Issues](#issues) | Every check this URL triggers, with how to fix it. |
| [Inlinks](#inlinks) | Internal pages linking to this URL, with anchor text. |
| [Outlinks](#outlinks) | Links on this page, with the status of each target. |
| [Images](#images) | Images on this page, with alt text, size and dimensions. |
| [HTTP Headers](#http-headers) | The response headers. |
| [SERP Snippet](#serp-snippet) | A preview of the Google result, desktop and mobile. |
| [Structured Data](#structured-data) | The page's JSON-LD, and any parse errors. |
| [Rendered](#rendered) | Raw HTML vs JavaScript-rendered page (when rendering is on). |
| [CWV](#cwv-core-web-vitals) | Real-user Core Web Vitals (when a CrUX API key is set). |

## Copy URL and Open in browser

At the right end of the tab bar:

- **Copy URL** copies the selected URL to the clipboard, ready to paste into a ticket, a spreadsheet or another tool.
- **Open in browser** opens the URL in a new tab of your default browser, so you can see the live page.

## Details

The **Details** tab lists the key facts about the URL. The example is a book page from the demo crawl.

![Details tab: address, status, indexability, content type, title with characters and pixels, meta description](images/url-inspector-02-details.png)

Scroll down for the rest:

![Details tab, lower part: canonical, meta robots, language, word count and Flesch score, hreflang, crawl depth, found via, response time, size, HTTP version](images/url-inspector-03-details-bottom.png)

| Field | Meaning |
| --- | --- |
| **Address** | The full URL. |
| **Status** | HTTP status code and text, for example *200 OK* or *404 Not Found*. For URLs with no response, the reason (for example blocked by robots.txt or a connection error). |
| **Indexability** | **Indexable**, or why not: Blocked by robots.txt, No Response, Redirected, Client Error, Server Error, Non-HTML, Noindex, Canonicalised, External. |
| **Content type** | The `Content-Type` header, for example `text/html`. |
| **Redirects to** | Only for redirects: the target URL. |
| **Title** | The `<title>`, its length in characters and its width in pixels (as Google measures it at 20 px Arial). Here *48 chars, 436 px*. Google typically shows about 580 px on desktop. |
| **Meta description** | The meta description and its length in characters. On this demo page the description is 1,017 characters long, far too long for a snippet (hence the *Over 155 Characters* opportunity). |
| **H1** | All H1 headings, separated by `|`. |
| **H2** | The first five H2 headings. |
| **Canonical** | The canonical URL(s) from the page's `<link rel="canonical">` tags. Empty means none (here: none, so the page gets *Canonicals: Missing*). |
| **Meta robots** | Robots directives such as `noindex`, `nofollow`, `noarchive`. Here `NOARCHIVE,NOCACHE`. |
| **Language** | The `lang` attribute of the page. |
| **Word count** | Words of visible text, and the **Flesch** reading-ease score (higher is easier; 60-70 is plain English, below 30 is very hard). |
| **Hreflang** | Language alternates, one per line as `language: URL`. |
| **Crawl depth** | Clicks from the start page. |
| **Found via** | How the spider first found this URL: **Seed** (the start URL or a list-mode URL), **Link**, **Redirect**, **Image**, **Script**, **Stylesheet**, **Canonical**, **Hreflang**, **Pagination**, **Amp**, **Sitemap** or **Robots**. |
| **Response time** | Time to receive the response, in milliseconds. |
| **Size** | Uncompressed size, the bytes actually transferred, and the compression used (`br`, `gzip`…) or *uncompressed*. Here *9 KB (2 KB transferred, br)*. |
| **HTTP version** | For example *HTTP/2.0*. |
| **Custom search hits** / **Custom extraction** | Only when you set a custom search or extraction in [Spider settings](Spider-Settings) and it matched: the number of matches and the extracted values. |

The title-to-hreflang fields only appear for HTML pages. For other URLs, such as an error page or an image, the list is shorter. Here is the demo site's missing robots.txt, found via **Robots**, returning *404 Not Found*:

![Details of the robots.txt URL: 404 Not Found, Client Error, found via Robots](images/url-inspector-04-details-404.png)

## Issues

The **Issues** tab lists every check the URL triggers, Issues first, then Warnings, then Opportunities, each by priority. The tab name shows the count.

![Issues tab: Security: Mixed Content (Issue) with its fix, then Warnings](images/url-inspector-05-issues.png)

Each entry shows:

- the type badge (**Issue**, **Warning**, **Opportunity**);
- the category and check name as a link, for example **Security: Mixed Content**;
- underneath, in grey, how to fix it, for example *"Load every resource over HTTPS."*

**Click a check name** to filter the URL table to every URL with the same problem (the same as clicking it in the [Issues panel](Issues-Panel)). This is the quickest way to go from "this page has a problem" to "these are all the pages with this problem".

A URL with no problems shows *"No issues found on this URL."* in green:

![No issues found on this URL](images/url-inspector-06-no-issues.png)

## Inlinks

The **Inlinks** tab lists the internal links pointing **to** this URL.

![Inlinks tab: From, Anchor text and Follow columns](images/url-inspector-07-inlinks.png)

| Column | Meaning |
| --- | --- |
| **From** | The page containing the link. |
| **Anchor text** | The clickable text of the link (for image links, the image's alt text). |
| **Follow** | **follow**, or **nofollow** if the link has `rel="nofollow"`. |

Every link is listed, so a page that links twice (as book listings do here, once from the cover image and once from the title) appears twice. The tab name shows the total. The demo home page `index.html` has **Inlinks (2230)**, mostly from the site logo (*Books to Scrape*) and the *Home* breadcrumb on every page:

![Inlinks of the home page: 2230 links, anchor texts Books to Scrape and Home](images/url-inspector-21-inlinks-home.png)

Up to 2,000 rows are shown; use **Export → All inlinks…** for the complete list.

Why it matters: internal links tell search engines which pages are important and what they are about (through the anchor text). Use this tab to find which pages link to a broken URL (select the 404 in the table, then open **Inlinks**), or to check the anchor texts used for an important page.

## Outlinks

The **Outlinks** tab lists the links found **on** this page. The example is the Poetry category page, with 92 links.

![Outlinks tab: To, Status, Anchor text, Rel](images/url-inspector-08-outlinks.png)

| Column | Meaning |
| --- | --- |
| **To** | The link target. |
| **Status** | The target's HTTP status, coloured like the URL table, if the target was crawled. A dash (**—**) means it was not crawled (for example excluded, beyond the limits, or an external link when external checks are off). |
| **Anchor text** | The link text. |
| **Rel** | **nofollow** when the link has `rel="nofollow"`. |

Up to 3,000 links are shown; **Export → All outlinks…** has them all. Look for red statuses (broken links on this page) and blue ones (links to redirects that should point straight at the final URL).

## Images

The **Images** tab lists the images used on the page. The example is the Poetry category page with 19 book covers.

![Images tab: Image URL, Alt text, Size and Dimensions set](images/url-inspector-09-images.png)

| Column | Meaning |
| --- | --- |
| **Image** | The image URL. |
| **Alt text** | The `alt` attribute. **(missing alt attribute)** in red when there is none; **(empty)** when it is `alt=""` (fine for purely decorative images). |
| **Size** | The image file size, if the image was crawled (needs **Check images, CSS and JavaScript** in Spider settings). |
| **Dimensions set** | **yes** if the `<img>` tag has both `width` and `height` attributes, **no** otherwise. |

Why it matters: alt text describes images to screen-reader users and search engines; large files slow pages down; images without width and height make the layout jump while loading (Cumulative Layout Shift). On the demo site no image has dimensions set, which is why every page gets the *Images: Missing Width and Height* opportunity.

## HTTP Headers

The **HTTP Headers** tab shows the response headers the server sent for this URL, exactly as received.

![HTTP Headers tab: date, content-type, last-modified, etag, strict-transport-security, content-encoding](images/url-inspector-10-http-headers.png)

Use it to check caching (`cache-control`, `etag`, `last-modified`), compression (`content-encoding`), redirects (`location`), indexing directives (`x-robots-tag`), canonical headers (`link`) and security headers (`strict-transport-security`, `content-security-policy`, `x-content-type-options`…). Here, for example, `strict-transport-security: max-age=0` explains the *HSTS Max-Age Under One Year* warning, and the absent security headers explain the other Security warnings.

## SERP Snippet

The **SERP Snippet** tab previews how the page could look in Google's results, using its URL, title and meta description.

![SERP Snippet, Desktop: the preview and the length line](images/url-inspector-11-serp-desktop.png)

1. **Desktop** / **Mobile**: switch between the two previews.
2. The preview: URL, title in blue and description in grey, cut off with "…" where Google would typically truncate them.
3. The measurement line: title and description length in characters and in pixels, against the limit for the chosen device.

| | Title limit | Description limit |
| --- | --- | --- |
| Desktop | 580 px | 990 px |
| Mobile | 500 px | 680 px |

The mobile preview is narrower, so text is cut off earlier:

![SERP Snippet, Mobile](images/url-inspector-12-serp-mobile.png)

If the page has no title, the preview says *(no title)*. If it has no meta description, it says *"No meta description, so search engines will choose text from the page."*

Good to know: this is a preview based on pixel widths, not a guarantee. Google sometimes rewrites titles and often picks its own description text. Still, keeping the title within the limit and writing a description that fits gives you the best chance of a complete, attractive result. For suggestions, see [AI title and description writer](AI-Title-and-Description-Writer).

## Structured Data

The **Structured Data** tab shows the page's JSON-LD structured data (schema.org markup in `<script type="application/ld+json">` blocks), formatted for reading. The tab name shows how many JSON-LD blocks could be read.

The demo site (books.toscrape.com) has no structured data, so this example uses a local copy of one of its book pages with three JSON-LD blocks added: a Product, a BreadcrumbList and a deliberately broken Organization block.

![Structured Data: a red parse error at the top, then the Product block formatted](images/url-inspector-13-structured-data.png)

1. **Parse errors** appear at the top in red, for example *"Parse error: trailing comma at line 1 column 82"*. A block with a syntax error is ignored by search engines, so fix these first.
2. Each valid block is shown formatted, separated by a line. Scroll for more blocks:

![Structured Data: the BreadcrumbList block](images/url-inspector-14-structured-data-second-block.png)

Other messages:

- *"No structured data on this page."* when there is neither JSON-LD nor microdata/RDFa (every page of the demo site):

  ![No structured data on this page](images/url-inspector-15-no-structured-data.png)

- *"Microdata or RDFa found (no JSON-LD)."* when the page uses microdata or RDFa instead. The inspector only displays JSON-LD. (Example from quotes.toscrape.com.)

  ![Microdata or RDFa found (no JSON-LD)](images/url-inspector-16-microdata.png)

The inspector shows the markup; the **Structured Data** checks in the [Issues panel](Issues-Panel) validate it (69 checks covering JSON-LD errors and the required and recommended properties for Google rich results). Click the page's **Issues** tab to see which of them it fails.

## Rendered

The **Rendered** tab compares the raw HTML the server sent with the page after JavaScript has run in a real browser. It only has data when **Render JavaScript with Chrome or Edge** is ticked in [Spider settings](Spider-Settings); see [JavaScript rendering](JavaScript-Rendering). The example below is from the quotes.toscrape.com/js/ demo crawl, where the quotes are inserted by JavaScript.

![Rendered tab: raw vs rendered title, H1, canonical, meta robots, word count (13 vs 581), links and render time](images/url-inspector-17-rendered.png)

The table has three columns: the field, **Raw HTML: what crawlers that don't run JavaScript (most AI crawlers) see**, and **Rendered: what browsers and Google see**. Values that differ are shown in amber in the rendered column.

| Row | Meaning |
| --- | --- |
| **Title**, **H1**, **H1 count**, **Canonical**, **Meta robots** | The value in each version. JavaScript that changes these can confuse search engines. |
| **Word count** | Visible words. Here 13 raw against 581 rendered: almost all content needs JavaScript, so crawlers that don't run it see an empty page. |
| **Links** | Number of links; when some exist only after rendering, *"(N only after rendering)"*. |
| **URL** | Only when JavaScript changed the address (for example a redirect). |
| **Render** | Time taken to render, and *"· timed out"* if the page did not finish in time. |

Below the table:

- **Links only in the rendered page** (amber): links that do not exist in the raw HTML.
- **JavaScript errors** (red): errors thrown while the page ran.
- **Accessibility probes**: how many text elements were measured for colour contrast, how many are below the minimum, and how many elements were reached with the Tab key. Then lists of **Low contrast text (WCAG 1.4.3)** with the measured ratio, the required ratio, the colours, how often it occurs and a text sample; **No visible keyboard focus (WCAG 2.4.7)**; and **Click handlers not reachable by keyboard (WCAG 2.1.1)**.
- **Rendered text (start)**: the beginning of the visible text after rendering.

![Rendered tab, lower part: accessibility probes and low contrast text](images/url-inspector-18-rendered-accessibility.png)

Without rendering, the tab says *"Not rendered. Turn on JavaScript rendering in Configuration > Spider settings, then crawl again."*

![Not rendered message](images/url-inspector-19-not-rendered.png)

More: [JavaScript rendering](JavaScript-Rendering) and [Accessibility and WCAG report](Accessibility-and-WCAG-Report).

## CWV (Core Web Vitals)

The **CWV** tab shows real-user Core Web Vitals from Google's Chrome UX Report (CrUX): LCP, INP, CLS, FCP and TTFB at the 75th percentile over the last 28 days, for phones and desktops. This data comes from Google, not from ShoutingToad's own crawl, so it needs a free CrUX API key: enter it in **Configuration → Core Web Vitals (CrUX) API key…** and fetch the data. See [Core Web Vitals](Core-Web-Vitals) for how to get a key.

Without a key (as in the demo crawls), the tab says:

![CWV tab: Not queried. Add a Chrome UX Report API key in Configuration > Core Web Vitals (CrUX) API key…, then fetch.](images/url-inspector-20-cwv-not-queried.png)

Once data has been fetched, the tab shows one of:

- **This URL (75th percentile, last 28 days)**: a table with rows LCP, INP, CLS, FCP, TTFB and columns **Phone** and **Desktop**. Each value is followed by its rating, coloured green (**Good**), amber (**Needs improvement**) or red (**Poor**); *no data* when CrUX has none for that device.
- *"No field data for this URL: it has too few Chrome visitors for the Chrome UX Report."* This is common for small sites and less-visited pages.
- **Whole origin**: the same table for the whole site (origin), shown under the URL's data, or *"No field data for the origin."*

## Tips

- Keep one tab open (for example **SERP Snippet**) and click down the URL table to review many pages quickly.
- From a broken URL: **Inlinks** shows where to fix the links. From a page: **Outlinks** shows the broken links on it.
- The tab counts are useful at a glance: **Inlinks (0)** on an HTML page means nothing links to it; **Images (N)** tells you how many images to check.

## Next steps

- [URL table](URL-Table)
- [Issues panel](Issues-Panel)
- [JavaScript rendering](JavaScript-Rendering), [Core Web Vitals](Core-Web-Vitals), [Checks reference](Checks-Reference)
