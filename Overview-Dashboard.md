The **Overview** tab is the first thing you see after a crawl. It summarises the whole site on one screen: a health score, the key counts, the most important findings and charts of response codes, crawl depth and content types. Use it to decide what to fix first, then click through to the affected URLs.

To open it, click **Overview** above the main area (it is selected automatically when a crawl starts or a crawl file is opened). It updates live while a crawl runs.

![The Overview tab with its five areas numbered](images/overview-dashboard-01-overview.png)

1. [Summary cards](#summary-cards): the health score and six counts.
2. [Top findings](#top-findings): the 18 most important findings.
3. [Response codes](#response-codes): how many URLs returned 2xx, 3xx, 4xx, 5xx or nothing.
4. [Crawl depth](#crawl-depth): how many clicks from the start page your pages are.
5. [Content types](#content-types): HTML pages, images, CSS, JavaScript and other files.

The screenshots on this page use the full books.toscrape.com demo crawl (3,125 URLs, 1,116 internal HTML pages).

## Summary cards

![The seven summary cards, numbered](images/overview-dashboard-02-cards.png)

| # | Card | What it counts | Why it matters |
| --- | --- | --- | --- |
| 1 | **Health score** | A 0-100 score for the whole crawl, coloured green (85 and above), amber (60-84) or red (below 60). | A quick way to track progress over time and to compare sites. See [Health score](#health-score) below. |
| 2 | **URLs crawled** | Every URL fetched: pages, images, CSS, JavaScript, external links checked, robots.txt and so on. | Shows the size of the crawl. Matches the URL count in the status bar. |
| 3 | **Internal HTML pages** | Internal URLs that returned status 200 with an HTML page. | These are the pages that on-page checks (titles, descriptions, headings, content…) run on, and the base for the health score. |
| 4 | **Indexable pages** | Internal 200 HTML pages that search engines may index: not noindex, not canonicalised to another URL, not blocked by robots.txt and not a meta-refresh redirect. | If this is much lower than Internal HTML pages, look at the Non-Indexable filter in the [URL table](URL-Table): you may be hiding pages by accident. |
| 5 | **Issues** (red) | Number of *checks* of type Issue that found at least one URL. | Issues are definite problems, such as broken links, duplicate titles or mixed content. Fix these first. |
| 6 | **Warnings** (amber) | Number of Warning checks that found something. | Likely problems that deserve a look, such as missing canonicals or deep pages. |
| 7 | **Opportunities** (blue) | Number of Opportunity checks that found something. | Improvements that can help, such as adding structured data or Open Graph tags. |

The Issues, Warnings and Opportunities cards count **checks**, not URLs. "4 Issues" means four different Issue checks were triggered, each possibly on many URLs. The same numbers appear on the toggle buttons at the top of the [Issues panel](Issues-Panel).

On a narrow window the cards wrap onto more rows.

## Health score

The health score turns all the triggered checks into one number between 0 and 100. It starts at 100, and every check that found something takes points off. How many points depends on three things:

1. **The type and priority of the check:**

   | Type | High priority | Medium priority | Low priority |
   | --- | --- | --- | --- |
   | Issue | 6 | 3.5 | 2 |
   | Warning | 2.5 | 1.5 | 0.7 |
   | Opportunity | 0.3 | 0.3 | 0.3 |

2. **How widespread the problem is.** The "spread" is the number of affected URLs divided by the number of internal HTML pages (capped at 1, meaning every page).
3. **The formula** for each triggered check is: *weight × (0.35 + 0.65 × spread)*. So a check costs at least 35% of its weight even if it affects a single URL, and its full weight when it affects every page.

The score is 100 minus the total, rounded and kept between 0 and 100. One special case: if the crawl reached internal URLs (not blocked by robots.txt) but **none** of them returned a normal HTML page, for example because every request failed or every page returned an error, the score is **0**.

**Worked example (books.toscrape.com, 71/100):**

| Check | Type and priority | Affected | Points lost |
| --- | --- | --- | --- |
| Security: Mixed Content | Issue, High | 1,116 of 1,116 pages | 6 × (0.35 + 0.65 × 1) = **6.0** |
| Content: Exact Duplicate | Issue, High | 29 pages | 6 × (0.35 + 0.65 × 0.026) = **2.2** |
| Security: HTTP Version Not Redirected to HTTPS | Issue, High | 1 (site-wide finding) | 6 × 0.35 ≈ **2.1** |
| Page Titles: Duplicate | Issue, Medium | 80 pages | 3.5 × (0.35 + 0.65 × 0.072) ≈ **1.4** |
| Canonicals: Missing | Warning, Medium | every page | **1.5** |
| 15 other Warnings | Warning, Medium/Low | various | about **8.7** |
| 35 Opportunities | Opportunity | various | about **7.3** |
| **Total** | | | **about 29 → score 71** |

What this tells you:

- **Fixing one widespread high-priority Issue moves the score the most.** Loading jQuery over HTTPS on this site would remove the Mixed Content Issue and add 6 points.
- **Many small Opportunities add up**, but each one costs at most 0.3 points.
- **A problem on one page still counts**, because broken things matter even when they are rare (35% of the weight).
- The score is a guide for prioritising and tracking progress, not a ranking factor used by search engines. Compare scores of the same site over time rather than across very different sites.

Enabled [rule packs](Rule-Packs) add their own checks, which count towards the score in the same way. Core Web Vitals checks only take part when you have fetched field data (see [Core Web Vitals](Core-Web-Vitals)), and rendering checks only when [JavaScript rendering](JavaScript-Rendering) is on. The same score appears in the [HTML audit report](HTML-Audit-Report), in [comparisons](Comparing-Crawls) and in the CI badge ([CI and GitHub Actions](CI-and-GitHub-Actions)).

## Top findings

![Top findings: up to 18 triggered checks with their type badge and URL count](images/overview-dashboard-03-top-findings.png)

Top findings lists up to 18 triggered checks, sorted by:

1. **Type**: Issues first, then Warnings, then Opportunities.
2. **Priority**: High, then Medium, then Low.
3. **Number of affected URLs**: most first.

Each line shows a coloured badge (**Issue**, **Warning** or **Opportunity**), the category and check name (for example *Security: Mixed Content*) and, on the right, how many URLs are affected.

**Click a finding** to jump to the URLs tab, filtered to the affected URLs:

![The URLs tab after clicking Content: Exact Duplicate, with the explanation card and Show all URLs button](images/overview-dashboard-04-finding-clicked.png)

The card at the top of the table shows the type and priority badges, the check name, a description of the problem and *How to fix* advice. Click **Show all URLs** to remove the filter and see every URL again. This works exactly like clicking the check in the [Issues panel](Issues-Panel).

If nothing was found, the list says *"No issues found."* (or *"Collecting data…"* at the very start of a crawl). For the complete list, use the [Issues panel](Issues-Panel).

## Response codes

![Response codes chart: 2xx Success, 3xx Redirect, 4xx Client error, 5xx Server error, No response / blocked](images/overview-dashboard-05-response-codes.png)

Each bar shows how many crawled URLs (of all types, internal and external) returned a status in that range, as a share of all URLs:

| Bar | Colour | Meaning | What to do |
| --- | --- | --- | --- |
| **2xx Success** | Green | The URL loaded normally (usually 200 OK). | Nothing; this should be almost everything. |
| **3xx Redirect** | Blue | The URL redirects elsewhere (301, 302, 307, 308). | Update internal links to point straight at the final URL; check for chains. |
| **4xx Client error** | Red | Not found, gone, forbidden and similar (404, 410, 403…). | Fix or remove links to these URLs, or redirect them. |
| **5xx Server error** | Red | The server failed (500, 502, 503…). | Investigate the server; search engines drop pages that keep failing. |
| **No response / blocked** | Grey | No HTTP status: blocked by robots.txt, timed out, DNS or connection errors. | Check robots.txt rules and server reachability. |

On the demo site the one 4xx URL is `https://books.toscrape.com/robots.txt`, because the site has no robots.txt file. To see the URLs behind a bar, use the **Not 200** quick filter in the [URL table](URL-Table) and sort by **Status**, or click the relevant check under **Response Codes** in the Issues panel.

## Crawl depth

![Crawl depth chart for internal HTML pages, depth 0 to 10+](images/overview-dashboard-06-crawl-depth.png)

Crawl depth is the number of clicks from the start page. The start page is depth 0, pages it links to are depth 1, and so on. The chart counts **internal HTML pages** (status 200) at each depth; depths of 10 and more are grouped as **10+**. The longest bar is scaled to full width.

Why it matters: pages many clicks away from the home page get crawled less often and usually rank worse, and users rarely reach them. As a rule of thumb, keep important pages within 3 clicks. ShoutingToad flags deep pages with the checks **Links: Crawl Depth 4–5** and **Links: Crawl Depth Over 5**. On the demo site most pages are 1 to 4 clicks deep, but 116 pages are deeper than 5 and a couple reach 10+. That is typical of long "next page" chains in paginated categories; better category navigation or links from popular pages would bring them closer.

Spider settings has a **Max crawl depth** limit (default 10). Pages beyond the limit are not followed further, so the 10+ bar can also mean "the limit was reached".

## Content types

![Content types chart: CSS, HTML, Image, JavaScript](images/overview-dashboard-07-content-types.png)

How many crawled URLs are of each type, worked out from the response's `Content-Type` header: **HTML**, **Image**, **CSS**, **JavaScript**, **PDF**, **XML**, **Text**, **Other**, and **Unknown** (no response). Only the types found in the crawl are listed, in alphabetical order.

Use it as a sanity check: a crawl that is mostly images or has very few HTML pages may need [include/exclude patterns](Spider-Settings), and if you see no CSS or JavaScript at all, **Check images, CSS and JavaScript** may be turned off. The **HTML**, **Images**, **CSS** and **JavaScript** quick filters in the [URL table](URL-Table) list these URLs.

## During a crawl

The dashboard refreshes about once a second while crawling, and the audit behind it every few seconds (for crawls up to 8,000 URLs; larger crawls are audited once at the end). Early numbers change quickly. For example the health score may start high and drop as more pages are found.

![The Overview after a few seconds of crawling](images/overview-dashboard-08-live.png)

## Tips

- Treat the Overview as your to-do list: work through **Top findings** from the top, clicking each to see the URLs and the fix.
- After fixing problems on the site, crawl again and use [Comparing crawls](Comparing-Crawls) to see what was fixed and how the health score changed.
- Use **Reports → HTML audit report…** to share the same summary with clients or colleagues.

## Next steps

- [Issues panel](Issues-Panel): the complete list of findings.
- [URL table](URL-Table): filter and sort every URL.
- [Checks reference](Checks-Reference): what every check means.
