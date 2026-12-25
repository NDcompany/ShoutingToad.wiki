**List mode** audits exactly the URLs you give it, instead of crawling a whole site. ShoutingToad fetches each URL, runs all of its checks on it and shows the results in the same tables, panels and reports as a normal crawl, but it does not follow links to discover more pages.

## When to use list mode

- **Checking a set of pages**: your top landing pages, the pages in a campaign, the URLs a client sent you, the pages Google Search Console reports as having problems.
- **Checking fixes**: after you fix titles, broken links or redirects on twenty pages, audit just those twenty instead of re-crawling the whole site.
- **Checking sitemap URLs**: paste the URLs from an XML sitemap to see whether every listed URL returns 200, is indexable and has a self-referencing canonical.
- **Checking old URLs after a migration**: paste the old URLs to see where each one redirects. The [command line](Command-Line) command `validate-redirects` automates this against a redirect map (see [Site migration](Site-Migration)).
- **Pages that are not linked**: landing pages for ads, or pages only reachable through a search form.

## How list mode differs from spider mode

| | Spider mode (default) | List mode |
|---|---|---|
| Starting point | One start URL | Every URL in your list (depth 0) |
| Follows links to find more pages | Yes, up to **Max crawl depth** | No |
| Follows canonical, hreflang, pagination and AMP links | Yes | No |
| Follows redirects | Yes | Yes: the target of a redirect is fetched too, so you can see where it ends. A target on another site is only checked for being there, not read |
| Checks images, CSS and JavaScript on the pages | If ticked in Spider settings | If ticked in Spider settings |
| Checks external links on the pages | If ticked in Spider settings | If ticked in Spider settings |
| Downloads and audits robots.txt | Yes | Yes, and obeys it if **Respect robots.txt** is ticked |
| Downloads XML sitemaps, crawls sitemap-only URLs | Yes | No |
| Checks http/https and www/non-www variants of the site | Yes | No |
| AI crawler access test | Yes, if ticked | Never (a list is often old or redirecting URLs, not a site) |

Every other setting in [Spider settings](Spider-Settings) applies: threads, delay, timeout, user agent, robots.txt, rendering, custom search and extraction. Include and exclude patterns have no effect, because there are no discovered links to filter.

From the command line, list mode can also read [archived pages](Archived-Pages) and [very long lists](Crawling-Many-Sites).

## Auditing a list of URLs

1. Click **Mode** in the menu bar, then **List: audit a list of URLs…**. On the welcome screen you can also click **Audit a list of URLs…**.

   ![The Mode menu with "List: audit a list of URLs…" highlighted, and the button on the welcome screen](images/list-mode-01-mode-menu.png)

   The other item, **Spider: crawl a whole site**, is the default mode: type a URL in the address bar and click **Start**. Choosing it only closes the menu.

2. The **List mode: audit specific URLs** window opens.

   ![The empty list mode window](images/list-mode-02-list-dialog.png)

   1. The instructions: one URL per line; only these URLs are audited and links are not followed.
   2. The text box. Paste or type your URLs, one per line. The grey example text disappears when you start typing. You can resize the window from its bottom-right corner.
   3. The **Audit N URLs** button. N is the number of non-empty lines. It is greyed out while the box is empty.

3. Paste your URLs, one full URL (`https://…`) per line. You can keep notes in the list: blank lines, lines that start with `#` and lines that are not valid URLs are skipped. Duplicates are fetched only once.

   ![A comment line, five URLs and an invalid line pasted, and the "Audit 5 URLs" button](images/list-mode-03-list-filled.png)

   The button counts only the lines that will really be audited: comment lines and lines that are not valid URLs are left out, so here it says **Audit 5 URLs**.

4. Click **Audit N URLs**. The window closes and the audit runs like a normal crawl: watch the progress bar and the status bar, and use **Pause** or **Stop** if you need to. If there is a crawl you have not saved yet, ShoutingToad first asks whether to save it (see [Saving, opening and exporting](Saving-Opening-and-Exporting#the-unsaved-crawl-prompt)).

   If lines were skipped because they are not valid URLs, the status bar says so (comment lines are skipped without a notice):

   ![The status bar notice "Skipped 1 line(s) that are not valid URLs"](images/list-mode-06-skipped-notice.png)

   If no line at all is a valid URL, the audit does not start and the status bar shows "None of the lines is a valid URL".

5. When it finishes, the status bar shows "Crawl finished: … URLs audited against 484 checks", and the [Overview dashboard](Overview-Dashboard), [Issues panel](Issues-Panel) and [URL table](URL-Table) work as usual.

   ![The URL table after a list audit](images/list-mode-04-results-table.png)

   1. **Depth 0**: robots.txt and the URLs from your list. In this example one of the five URLs returns 404, which the Issues panel reports as "Internal 404 Not Found".
   2. **Depth 1**: the images, CSS, JavaScript and external links found on those pages, which are checked because **Check images, CSS and JavaScript** and **Check external links** are ticked in Spider settings.

   ![The status bar after the list audit: Complete, 37 URLs, Crawl finished: 37 URLs audited against 474 checks](images/list-mode-05-status-bar.png)

Tip: to audit only the URLs in your list, untick **Check images, CSS and JavaScript** and **Check external links** in [Spider settings](Spider-Settings) first. The audit is then faster and the URL table shows just your URLs (plus robots.txt and any redirect targets). Image and resource checks need those files, so leave the boxes ticked when you want those findings.

Your list stays in the window (and is remembered when you close the app), so after fixing the pages you can open the window again and click the button to re-check them.

## Good to know

- **Site-wide checks.** Checks that compare pages with each other (duplicate titles, duplicate content, orphan pages, inlinks) only see the pages in your list. A title that is duplicated elsewhere on the site is not reported unless both pages are in the list. Pages in a list have few or no inlinks, because the pages linking to them were not crawled.
- **Several sites in one list** work: each URL's host counts as internal, and each host's robots.txt is fetched and obeyed. The site-wide robots.txt checks report on the first URL's site.
- **Saving and exporting** work exactly as for a spider crawl. See [Saving, opening and exporting](Saving-Opening-and-Exporting).
- **Comparing** a list audit before and after a fix shows exactly which findings were fixed. See [Comparing crawls](Comparing-Crawls).

## Command-line equivalent

The `list` command does the same from a terminal or a CI job. Put the URLs in a text file, one per line. Like the desktop app, the command line skips blank lines, lines that start with `#` and invalid lines (with a warning for each invalid line), so you can keep comments in the file.

```text
# Book pages fixed last week
https://books.toscrape.com/
https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html
https://books.toscrape.com/catalogue/tipping-the-velvet_999/index.html
https://books.toscrape.com/catalogue/this-page-does-not-exist/index.html
not a url
```

```console
$ shouting-toad list urls.txt --out list1 --no-resources
warning: skipping 'not a url' is not a valid URL: invalid international domain name
Crawling https://books.toscrape.com/ …

Crawled 5 URLs in 1.8s (3 URLs/s). Health score: 77/100
Audit took 0.0s, writing reports took 0.1s
2 issues, 11 warnings, 20 opportunities (484 checks run)
  [Issue       High  ] Security: Mixed Content                                      3 URLs
  [Issue       High  ] Response Codes: Internal 404 Not Found                       1 URLs
  [Warning     Medium] Canonicals: Missing                                          3 URLs
  ...
Reports written to list1
```

`list` takes the same options as `crawl` (`--threads`, `--delay`, `--no-resources`, `--fail-on`, `--baseline` and so on) and writes the same report files. See [Command line](Command-Line) for all of them. Adding `--fail-on-check response.internal_404` makes the command exit with code 2 when any listed page is a 404, which is handy in a CI job that checks your most important URLs after every deploy.

## Next steps

[Spider settings](Spider-Settings) · [URL table](URL-Table) · [Saving, opening and exporting](Saving-Opening-and-Exporting) · [Site migration](Site-Migration) · [Command line](Command-Line)
