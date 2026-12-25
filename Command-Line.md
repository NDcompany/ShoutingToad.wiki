ShoutingToad is a desktop app and a command-line tool in one program. Run it without arguments and the window opens; run it with a command such as `crawl` and it works headless in the terminal: it crawls, audits with all 484 checks and writes the reports to a folder. Use the command line for scheduled audits, CI pipelines ([CI and GitHub Actions](CI-and-GitHub-Actions)), servers without a screen and scripts.

All examples on this page are real runs against `https://books.toscrape.com/`, a public practice site made for crawler testing, and the demo crawl files. Long outputs are trimmed with `...` and long folder paths are shortened.

## Running the program

The program is called `shouting-toad`. On Windows there are two files side by side: `shouting-toad.exe` (the desktop app) and `shouting-toad.com` (the same program built for terminals). When you type `shouting-toad` in Command Prompt or PowerShell, Windows runs the `.com` file, so you see the output and get the exit code. Double-clicking or the Start menu runs the `.exe`.

| System | Where it is | How to run it from a terminal |
|---|---|---|
| Windows (installer) | `C:\Program Files\ShoutingToad\` (both files), or `%LOCALAPPDATA%\Programs\ShoutingToad\` for a per-user install | Tick **Add shouting-toad to PATH** in the installer (it is unticked by default), open a new terminal and type `shouting-toad`. Otherwise use the full path. |
| Windows (`install_windows.ps1`) | `%LOCALAPPDATA%\Programs\ShoutingToad\` (both files) | The script adds the folder to your user PATH unless you pass `-NoPath`. |
| macOS | Inside the app: `/Applications/ShoutingToad.app/Contents/MacOS/shouting-toad` | Use the full path, or link it: `ln -s /Applications/ShoutingToad.app/Contents/MacOS/shouting-toad /usr/local/bin/shouting-toad` |
| Linux (`install_linux.sh`) | `~/.local/bin/shouting-toad` (or `/usr/local/bin` when installed as root) | Works directly if that folder is on your PATH; the script tells you if it is not. |
| Any system (downloaded archive) | Wherever you unpacked it | `./shouting-toad` in that folder (on Windows, `.\shouting-toad` in PowerShell or `shouting-toad` in Command Prompt) |

See [Installation](Installation) for the installers.

### Windows terminals

In Command Prompt and PowerShell, just type `shouting-toad …` (with the folder on your PATH, or from inside it). Windows picks `shouting-toad.com`, which prints its output in the terminal, waits until it is finished and returns the exit code:

```console
PS> shouting-toad --version
shouting-toad 1.5.1
PS> shouting-toad crawl
error: crawl needs a URL
PS> $LASTEXITCODE
1
```

```console
C:\> shouting-toad crawl
error: crawl needs a URL
C:\> echo %ERRORLEVEL%
1
```

In **Git Bash** and similar shells, `shouting-toad` runs `shouting-toad.exe`, which attaches to the terminal; output and exit codes work there too.

Good to know: if you call `shouting-toad.exe` explicitly by its full path from Command Prompt or PowerShell, you start the desktop build, and the shell does not wait for it: the prompt can come back before the output and the exit code is lost. Call `shouting-toad.com` (or just `shouting-toad`) instead. If you must use the `.exe`, in PowerShell pipe its output (`& "C:\Program Files\ShoutingToad\shouting-toad.exe" crawl … | Out-Host`, then `$LASTEXITCODE`) or use `Start-Process … -Wait -NoNewWindow -PassThru` and read `.ExitCode`.

In Git Bash, an argument that starts with `/` (such as `--include "/blog/"`) is turned into a Windows path before the program sees it. Run `export MSYS_NO_PATHCONV=1` first, or write the pattern without the leading slash (`blog/`).

## Commands at a glance

| Command | What it does |
|---|---|
| `shouting-toad` | Opens the desktop app |
| `shouting-toad open FILE` or `shouting-toad FILE.shoutingtoad` | Opens the desktop app with a saved crawl loaded |
| `shouting-toad crawl URL [OPTIONS]` | Crawls a site and writes reports |
| `shouting-toad list FILE [OPTIONS]` | Audits only the URLs in a text file |
| `shouting-toad compare BEFORE AFTER [OPTIONS]` | Compares two saved crawls |
| `shouting-toad migrate OLD NEW [--out DIR]` | Proposes a redirect map from an old site's crawl to a new site's crawl |
| `shouting-toad validate-redirects MAP.csv [OPTIONS]` | Checks that every old URL redirects straight to its new URL |
| `shouting-toad reextract DIR --extract REGEX [--search REGEX] --out FILE.csv` | Re-runs custom extraction and search over the pages a crawl kept with `--save-html`, offline |
| `shouting-toad sample FILE [OPTIONS]` | Picks a repeatable sample of rows from a crawl or CSV, and can fetch each URL again |
| `shouting-toad scan URL [--json]` | Takes a quick look at one site without writing report files |
| `shouting-toad export-bundles CRAWL --out DIR` | Writes one compact JSON file per page of a saved crawl |
| `shouting-toad page-data CRAWL --gsc Pages.csv` | Joins page exports from Search Console, GA4 and Bing to a saved crawl |
| `shouting-toad alt-text CRAWL` | Suggests [descriptions for pictures](Picture-Descriptions-and-AI-Labels) that have none |
| `shouting-toad check-sources URL-or-FILE` | Looks up the [quotes and numbers](Checking-Sources) of a text on the pages it links to |
| `shouting-toad wayback list\|history\|download\|relink` | Works with [archived pages](Archived-Pages) |
| `shouting-toad checks` | Prints every check as CSV |
| `shouting-toad rules validate PATH…` | Checks rule pack files |
| `shouting-toad rules list PATH…` | Lists the rules in rule packs |
| `shouting-toad --version` (or `-V`) | Prints the version |
| `shouting-toad --help` (or `-h`, `help`) | Prints the help text; add it after a command for that command's options |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Error: unknown command or option, missing or invalid value, unreadable file, invalid rule pack, output folder not writable |
| 2 | A quality gate was reached: `--fail-on`, `--fail-on-check` or `--fail-on-new` found what you asked it to fail on, or `validate-redirects` found a wrong redirect |
| 3 | Too many URLs failed on your side (local network or DNS); see `--max-local-errors` |
| 4 | archive.org asked us to stop; run the command again later |

Errors are printed on the error output, starting with `error:`:

```console
$ shouting-toad crawl
error: crawl needs a URL
$ shouting-toad crawl https://books.toscrape.com/ --threads x
error: --threads must be a number
$ shouting-toad crawl https://books.toscrape.com/ --frobnicate
error: unknown option '--frobnicate'
$ shouting-toad crawl https://books.toscrape.com/ --fail-on-new high
error: --fail-on-new needs --baseline <previous.shoutingtoad>
```

## The help text

```console
$ shouting-toad --version
shouting-toad 1.5.1
$ shouting-toad --help
ShoutingToad SEO Spider: crawls a website and audits it for over 300 SEO and UX issues.

USAGE:
    shouting-toad                         Open the desktop app
    shouting-toad crawl <URL> [OPTIONS]   Crawl a site and write reports
    shouting-toad list <FILE> [OPTIONS]   Audit only the URLs in FILE (one per line)
    shouting-toad compare <BEFORE> <AFTER> [--out DIR]
                                          Compare two saved crawls (.shoutingtoad)
    shouting-toad migrate <OLD> <NEW> [--out DIR]
                                          Propose a redirect map from an old site's
                                          crawl to the new site's crawl
    shouting-toad validate-redirects <MAP.csv> [--out DIR] [--crawl FILE] [OPTIONS]
                                          Check that every old URL in MAP (old,new)
                                          301-redirects straight to its new URL;
                                          crawls the old URLs unless --crawl is given
    shouting-toad reextract <DIR> --extract <REGEX> [--search <REGEX>] --out <FILE.csv>
                                          Re-run --extract and --search over the pages a
                                          crawl kept with --save-html, offline
    shouting-toad checks                  Print every check as CSV
    shouting-toad rules validate <PATH>…  Check rule pack files (or folders of them)
    shouting-toad rules list <PATH>…      List the rules in rule packs
    shouting-toad --version | --help
...
```

The rest of the help text lists the options, output files and exit codes described below.

## crawl

```text
shouting-toad crawl <URL> [OPTIONS]
```

Crawls the site from the start URL, exactly like the **Start** button in the app (spider mode), audits it and writes the reports. Options can go before or after the URL.

```console
$ shouting-toad crawl https://books.toscrape.com/ --max-urls 50 --out run1 --summary-md run1/summary.md --badge run1/seo-badge.svg
Crawling https://books.toscrape.com/ …
  50 crawled, 0 queued
  note: Testing AI crawler access on 5 page(s)

Crawled 51 URLs in 14.7s (3 URLs/s). Health score: 73/100
Audit took 0.0s, writing reports took 0.1s
4 issues, 14 warnings, 22 opportunities (484 checks run)
  [Issue       High  ] Security: Mixed Content                                     50 URLs
  [Issue       High  ] Content: Exact Duplicate                                     2 URLs
  [Issue       High  ] Security: HTTP Version Not Redirected to HTTPS               1 URLs
  [Issue       Medium] Page Titles: Duplicate                                       2 URLs
  [Warning     Medium] Canonicals: Missing                                         50 URLs
  [Warning     Medium] Content: Near Duplicate                                     21 URLs
  [Warning     Medium] Robots.txt: Robots.txt Missing                               1 URLs
  [Warning     Medium] Sitemaps: No XML Sitemap Found                               1 URLs
  [Warning     Low   ] Security: HSTS Max-Age Under One Year                       50 URLs
  ...
  [Warning     Low   ] Directives: Noarchive                                       50 URLs
AI crawlers: 10 of 10 search and user-triggered bots can fetch the start page. Training bots blocked: 0 of 8
Reports written to run1
```

What the output tells you:

- **Progress** lines every 50 URLs ("50 crawled, 0 queued") and **notes** (for example the AI crawler test or the browser used for rendering) go to the error output, so you can redirect the summary separately.
- **Crawled N URLs in … Health score**: the number of URLs (robots.txt is included, which is why 50 becomes 51), the speed and the [health score](HTML-Audit-Report#how-the-health-score-is-calculated).
- **N issues, N warnings, N opportunities**: how many different checks were triggered, by type.
- **The top 15 findings**, most important first, with type, priority, category, name and number of URLs.
- **AI crawlers**: a one-line summary of the AI crawler access test.
- **Reports written to**: the output folder.

### Output files

Every `crawl` and `list` run writes these files into the output folder (created if needed; existing files with the same names are replaced):

| File | Contents |
|---|---|
| `report.html` | The [HTML audit report](HTML-Audit-Report) |
| `issues.csv` | One row per finding |
| `issue_urls.csv` | One row per finding and URL |
| `internal.csv` | One row per URL with its SEO data |
| `inlinks.csv`, `outlinks.csv` | Every link, by destination and by source |
| `images.csv` | Every image on every page |
| `redirects.csv` | Every redirecting URL with its chain |
| `ai_bots.csv` | The AI crawler test: one row per crawler and tested page (header only when the test did not run) |
| `accessibility.html`, `accessibility.csv` | The [accessibility report](Accessibility-and-WCAG-Report) |
| `robots.csv` | Every host's robots.txt: status, rules for our user agent, sitemaps |
| `hosts.csv` | One row per host: pages tried and OK, errors, bot checks, TLS certificate |
| `tech.csv` | Technologies found on each page |
| `schema.csv` | Business details from the JSON-LD on each page |
| `render_details.csv` | What each check on a rendered page found, with `--render`: the elements, colours, errors and phone layout problems |
| `retry_pass.csv` | URLs that were tried again, when there were any |
| `run.json` | The version, command, settings and timings of the run |
| `crawl.shoutingtoad` | The whole crawl; open it in the app (`shouting-toad open run1/crawl.shoutingtoad`) |

The CSV columns are described in [Saving, opening and exporting](Saving-Opening-and-Exporting). With `--baseline`, `--summary-md` or `--badge`, more files are written (see [Quality gates](#quality-gates-for-ci)).

### Crawl options

Every option of the [Spider settings](Spider-Settings) dialog has a flag, except **Follow nofollow links**, which is desktop-only. The command line always starts from the defaults; it does not read the settings you made in the app.

| Option | Default | What it does |
|---|---|---|
| `--out <DIR>` | `shoutingtoad-report` | Output folder |
| `--max-urls <N>` | 100000 | Stop after discovering N URLs |
| `--max-depth <N>` | 10 | Maximum link depth from the start URL |
| `--threads <N>` | 6 | Concurrent requests (1 to 64; values outside are clamped) |
| `--delay <MS>` | 0 | Minimum delay between requests, across all threads, in milliseconds |
| `--timeout <SECS>` | 20 | Request timeout in seconds |
| `--user-agent <UA>` | ShoutingToad's own | Custom user agent (quote it: it contains spaces) |
| `--include <REGEX>` | none | Only crawl internal URLs matching the regular expression |
| `--exclude <REGEX>` | none | Skip internal URLs matching the regular expression |
| `--search <REGEX>` | none | Count the matches of the regular expression in each page's HTML source (the **Custom Search Hits** column of `internal.csv`) |
| `--extract <REGEX>` | none | Keep each match (its first group, if it has one) from each page's HTML source, up to 50 a page, joined with ` \| ` in the **Custom Extraction** column of `internal.csv` |
| `--save-html <DIR>` | off | Keep every fetched HTML page in DIR, gzip-compressed, for [reextract](#reextract). See [Keeping the HTML](#keeping-the-html) |
| `--save-html-max-kb <N>` | 5120 | With `--save-html`: do not keep pages larger than N KB (decompressed) |
| `--subdomains` | off | Treat subdomains as internal |
| `--ignore-robots` | off | Do not obey robots.txt |
| `--no-external` | off | Do not check external links |
| `--no-resources` | off | Do not check images, CSS and JavaScript |
| `--no-sitemaps` | off | Do not crawl URLs found only in XML sitemaps |
| `--no-ai-bots` | off | Skip the AI crawler access test after the crawl |
| `--render` | off | Render pages with the Chrome or Edge installed on this computer (compares raw and rendered HTML; adds contrast and focus checks) |
| `--chrome <PATH>` | detect | Browser to render with; also turns on `--render` |
| `--render-tabs <N>` | 4 | Browser tabs rendering at once (1 to 16, never more than `--threads`) |
| `--phone` | off | Also check every page on a phone screen, and how it loads; loads images; turns on `--render` |
| `--axe` | off | Also run the WCAG A and AA rules of axe-core on every page; turns on `--render` |
| `--ai-labels` | off | Download every picture and read whether it says it was [made or edited with AI](Picture-Descriptions-and-AI-Labels#ai-labels) |
| `--screenshots <DIR>` | none | Also save a full-page desktop and phone picture of every page in this folder; turns on `--phone` |
| `--crux-key <KEY>` | `CRUX_API_KEY` | Google API key for Chrome UX Report field data (Core Web Vitals). Never written to disk |
| `--crux-max-urls <N>` | 500 | Indexable URLs to query in CrUX besides the origin |
| `--rules <PATH>` | none | Add the checks in a rule pack file, or in every `.toml` pack in a folder (repeatable) |
| `--quiet`, `-q` | off | Only print the summary (no progress lines or notes) |

### Quality gates (for CI)

| Option | What it does |
|---|---|
| `--fail-on <LEVEL>` | Exit with code 2 if any finding of type **Issue** at this priority or higher is found: `high`, `medium` or `low`. Warnings and opportunities never fail the gate. |
| `--fail-on-check <ID>` | Exit with code 2 if this check is triggered. Repeatable. Get the IDs from `shouting-toad checks`, `issues.csv` or `rules list`. |
| `--baseline <FILE>` | Compare with a previous crawl (`.shoutingtoad`) and write `comparison.html`, `comparison.csv`, `comparison_issue_urls.csv` and `url_changes.csv`. A missing file is treated as the first run, not as an error. |
| `--fail-on-new <LEVEL>` | With `--baseline`: exit with code 2 only for findings of type Issue at this priority or higher that affect URLs they did not affect in the baseline. |
| `--summary-md <FILE>` | Write a Markdown summary (for a pull request comment or `$GITHUB_STEP_SUMMARY`) |
| `--badge <FILE>` | Write an SEO health score badge (SVG) |

These are explained with real runs in [CI and GitHub Actions](CI-and-GitHub-Actions). A quick example:

```console
$ shouting-toad list urls.txt --out gate-list2 --no-resources --fail-on-check response.internal_404 --quiet
...
Reports written to gate-list2
Failing: a check named with --fail-on-check was triggered.
$ echo $?
2
```

An unknown check ID stops the run before anything is crawled:

```console
$ shouting-toad crawl https://books.toscrape.com/ --fail-on-check content.missing_h1_typo
error: unknown check id 'content.missing_h1_typo' (run `shouting-toad checks` or `shouting-toad rules list`)
```

## list

```text
shouting-toad list <FILE> [OPTIONS]
```

Audits only the URLs in FILE, like [list mode](List-Mode) in the app: links are not followed and the AI crawler test does not run. One URL per line; blank lines and lines starting with `#` are skipped, and invalid lines are skipped with a warning. It takes every `crawl` option and writes the same files.

```console
$ cat urls.txt
# Book pages fixed last week
https://books.toscrape.com/
https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html
https://books.toscrape.com/catalogue/tipping-the-velvet_999/index.html
https://books.toscrape.com/catalogue/this-page-does-not-exist/index.html
not a url
$ shouting-toad list urls.txt --out list1 --no-resources
warning: skipping 'not a url' is not a valid URL: invalid international domain name
Crawling https://books.toscrape.com/ …

Crawled 5 URLs in 1.8s (3 URLs/s). Health score: 77/100
Audit took 0.0s, writing reports took 0.1s
2 issues, 11 warnings, 20 opportunities (484 checks run)
  [Issue       High  ] Security: Mixed Content                                      3 URLs
  [Issue       High  ] Response Codes: Internal 404 Not Found                       1 URLs
  ...
Reports written to list1
```

## compare

```text
shouting-toad compare <BEFORE.shoutingtoad> <AFTER.shoutingtoad> [--out DIR] [--fail-on-new LEVEL] [--summary-md FILE] [--badge FILE]
```

Compares two saved crawls of the same site and writes `comparison.html`, `comparison.csv`, `comparison_issue_urls.csv` and `url_changes.csv` to the output folder (default `shoutingtoad-comparison`). Both crawls are audited again with the current checks. The baseline is the first file; `--baseline` is not accepted here. See [Comparing crawls](Comparing-Crawls) for the reports.

```console
$ shouting-toad compare books-before/crawl.shoutingtoad books/crawl.shoutingtoad --out cmp --fail-on-new high --summary-md cmp/summary.md --badge cmp/badge.svg
Compared with https://books.toscrape.com/: health 72 -> 71 (-1), 1624 added, 0 removed, 0 changed URLs
  new: 3 issues, 14 warnings, 33 opportunities; fixed: 0 issues, 0 warnings, 1 opportunities
  NEW [Issue High] Security: Mixed Content (426 URLs, e.g. https://books.toscrape.com/catalogue/the-cat-in-the-hat-beginner-books-b-1_235/index.html)
  NEW [Issue High] Content: Exact Duplicate (12 URLs, e.g. https://books.toscrape.com/catalogue/category/books/childrens_11/index.html)
Loaded in 0.0s, audited in 0.1s, compared in 0.00s, 0.2s in total
Reports written to cmp
Failing: new issues at or above the --fail-on-new threshold were found.
$ echo $?
2
```

Without `--fail-on-new`, `compare` always exits with 0 when it succeeds.

## migrate

```text
shouting-toad migrate <OLD.shoutingtoad> <NEW.shoutingtoad> [--out DIR]
```

Matches every indexable URL of the old site's crawl to the best URL in the new site's crawl and writes a redirect map in several formats to the output folder (default `shoutingtoad-migration`). See [Site migration](Site-Migration) for how the matching works and how to review the map.

```console
$ shouting-toad migrate books/crawl.shoutingtoad newsite-crawl/crawl.shoutingtoad --out mig
Mapped 1116 indexable old URLs to http://127.0.0.1:8765/ in 0.05s (0.2s with loading)
  Path match     1
  Title match    1064
  Unmatched      51
Wrote redirect_map.csv, redirects.htaccess, redirects.nginx.conf, _redirects and cloudflare_bulk_redirects.csv to mig
$ head -3 mig/redirect_map.csv
old,new,confidence,reason
https://books.toscrape.com/,http://127.0.0.1:8765/,100,Path match: same path
https://books.toscrape.com/catalogue/category/books/travel_2/index.html,http://127.0.0.1:8765/genre/travel/,90,"Title match: same title ""travel"""
```

| File | Use |
|---|---|
| `redirect_map.csv` | Columns `old,new,confidence,reason`: review it, fix the unmatched rows |
| `redirects.htaccess` | Apache rules |
| `redirects.nginx.conf` | nginx rules |
| `_redirects` | Netlify |
| `cloudflare_bulk_redirects.csv` | Cloudflare bulk redirects import |

## validate-redirects

```text
shouting-toad validate-redirects <MAP.csv> [--out DIR] [--crawl FILE] [crawl options]
```

Reads a redirect map (a CSV whose first two columns are old URL and new URL, such as `redirect_map.csv` from `migrate`) and checks that every old URL redirects permanently (301 or 308) and in one hop to its new URL. The problems it reports are: not redirected, temporary redirect (302, 307), redirect chain, redirect to a different URL than mapped, redirect loop, redirect target not crawled, no response, blocked by robots.txt (validate with `--ignore-robots`) and old URL not in the crawl. Results go to `redirect_validation.csv` in the output folder (default `shoutingtoad-redirects`), and the first 20 problems are printed. Exit code 2 when any redirect is wrong.

- Without `--crawl`, the old URLs are written to `old_urls.txt` in the output folder and audited first in list mode, with any crawl options you add (`--threads`, `--delay`, `--user-agent`, `--ignore-robots`, `--rules`, `--render`, `--chrome`, `--render-tabs`, `--crux-key` and so on). Options can go before or after the map file. All the normal list-mode report files are written to the same folder.
- With `--crawl FILE`, an existing crawl of the old URLs is used instead and nothing is fetched.

Before the redirects go live (the old URLs still answer 200), every row is a problem:

```console
$ shouting-toad validate-redirects map-small.csv --crawl books/crawl.shoutingtoad --out val
Redirect map: 0 OK, 3 with problems (details in val\redirect_validation.csv)
  https://books.toscrape.com/ -> http://127.0.0.1:8765/: not redirected (200)
  https://books.toscrape.com/catalogue/category/books/travel_2/index.html -> http://127.0.0.1:8765/genre/travel/: not redirected (200)
  https://books.toscrape.com/index.html -> http://127.0.0.1:8765/: not redirected (200)
$ echo $?
2
$ cat val/redirect_validation.csv
Old URL,Mapped Target,Status,Hops,Final URL,Final Status,Result
https://books.toscrape.com/,http://127.0.0.1:8765/,200,0,https://books.toscrape.com/,200,not redirected (200)
...
```

Run it again after launch, without `--crawl`, so the old URLs are fetched live.

Without `--crawl`, crawl options can go anywhere on the line, also before the map file:

```console
$ shouting-toad validate-redirects --rules rules/ecommerce.toml map-small.csv --out val2 --no-ai-bots --quiet

Crawled 42 URLs in 4.2s (10 URLs/s). Health score: 73/100
...
Redirect map: 0 OK, 3 with problems (details in val2edirect_validation.csv)
  https://books.toscrape.com/ -> http://127.0.0.1:8765/: not redirected (200)
  ...
```

## Keeping the HTML

`--save-html DIR` (with `crawl` or `list`) keeps the HTML of every page the crawl fetched, so you can look for new things in it later without crawling again. Each page is stored as the server sent it (decompressed, before any JavaScript rendering), gzip-compressed, one file per page, named after the SHA-256 of its URL: `DIR/d1/d142438e…html.gz`. `DIR/index.csv` gets one row per page as it is saved:

| Column | Contents |
|---|---|
| `url` | The URL the crawl started from: the URL in your list (or the link) when it redirected, otherwise the page itself |
| `final_url` | The URL whose HTML this is |
| `status` | HTTP status (200, or a 4xx/5xx error page) |
| `content_type` | The `Content-Type` header |
| `fetched_at` | When it was fetched, in UTC |
| `bytes` | Size of the HTML (decompressed) |
| `sha256` | SHA-256 of the HTML, to spot identical pages |
| `file` | The file, relative to DIR |

Only HTML pages are kept: not redirects, images, CSS, JavaScript, robots.txt or sitemaps, and never URLs that robots.txt blocks (they are not fetched). Pages over `--save-html-max-kb` (default 5120 KB) are skipped. A second crawl into the same folder adds to it; a page fetched again replaces its file.

```console
$ shouting-toad crawl https://books.toscrape.com/ --max-urls 20 --threads 2 --delay 500 --no-resources --no-external --no-ai-bots --save-html books-html --out bh --quiet
Crawled 21 URLs in 20.0s (1 URLs/s). Health score: 72/100
...
$ head -2 books-html/index.csv
url,final_url,status,content_type,fetched_at,bytes,sha256,file
https://books.toscrape.com/,https://books.toscrape.com/,200,text/html,2026-11-30T20:35:13Z,51294,9fdd63da…,d1/d142438e….html.gz
```

The 20 pages of this run take 51 KB each as HTML and 4.7 KB each kept. Real sites vary more: 341 small business homepages took 200 KB each as HTML on average and 38 KB each kept (median 16 KB), about 4 GB per 100,000 pages.

## reextract

```text
shouting-toad reextract <DIR> --extract <REGEX> [--search <REGEX>] --out <FILE.csv>
```

Runs `--extract` and `--search` over the pages a crawl kept with `--save-html`, offline, exactly as the crawl would have (same text decoding, same 50-match limit), and writes one row per page: `url,final_url,status,fetched_at,search_hits,extract_count,extract` (matches joined with ` | `). Give `--extract`, `--search` or both. It uses every CPU core.

```console
$ shouting-toad reextract books-html --extract '<p class="price_color">([^<]+)</p>' --search 'star-rating' --out prices.csv
20 pages re-extracted to prices.csv
$ head -2 prices.csv
url,final_url,status,fetched_at,search_hits,extract_count,extract
https://books.toscrape.com/,https://books.toscrape.com/,200,2026-11-30T20:35:13Z,20,20,£51.77 | £53.74 | £50.10 | £47.82 | …
```

A missing or unreadable page file is reported and skipped.

## page-data

Shows which pages with traffic have problems. It joins page exports from Google Search Console, Google Analytics 4 and Bing Webmaster Tools to a crawl you already saved. It only reads the files: no account, no API key, nothing is sent anywhere.

```text
shouting-toad page-data report/crawl.shoutingtoad --gsc Pages.csv --ga4 ga4.csv --out page-data.csv
```

| Option | File |
|---|---|
| `--gsc FILE` | Search Console: **Performance → Export → Download CSV**, then `Pages.csv` from the zip |
| `--ga4 FILE` | A GA4 report exported as CSV, with a page or landing page column and sessions (or views) |
| `--bing FILE` | The page report of Bing Webmaster Tools, with clicks and impressions |
| `--out FILE` | Where to write the result. Without it, the rows go to the screen |

Give at least one export. The result has one row per page, most clicks first: the URL, whether it is in the crawl, status, indexability, the number of high, medium and low priority Issues, the top three issues, clicks, impressions, CTR, position, sessions, Bing clicks and Bing impressions.

- **In Crawl = no** means a page gets traffic but the crawl did not find it: an orphan page, a removed page, or one outside the crawl's limits.
- Indexable pages without any data are listed at the end, with empty numbers.
- An address that differs only in `http`, `www.` or a final slash counts as the same page.

## checks

Prints the full check catalogue as CSV (columns `Issue ID, Category, Issue, Type, Priority, Description, How To Fix`): 484 checks plus the header line. Save it to a file to look up IDs for `--fail-on-check`:

```console
$ shouting-toad checks > checks.csv
$ head -3 checks.csv
Issue ID,Category,Issue,Type,Priority,Description,How To Fix
response.internal_blocked_robots,Response Codes,Internal Blocked by Robots.txt,Warning,High,"Internal URLs that robots.txt disallows. Search engines cannot crawl them, so their content and links are invisible.",Check the URLs should really be blocked. Use noindex instead of robots.txt when the goal is to keep pages out of the index.
response.internal_blocked_resource,Response Codes,Internal Blocked Resource,Warning,Medium,"Images, CSS or JavaScript files disallowed by robots.txt. Search engines cannot render the page the way visitors see it.","Allow crawling of CSS, JavaScript and image paths in robots.txt."
```

You can also pipe it into other tools (`shouting-toad checks | grep titles.` or `| head`). See [Checks reference](Checks-Reference) for all checks explained.

## rules validate and rules list

```text
shouting-toad rules validate <PATH>…
shouting-toad rules list <PATH>…
```

Check [rule pack](Rule-Packs) files, or every `.toml` pack in a folder. `validate` prints one line per pack and "All rule packs are valid."; `list` also prints every rule with its ID, type, priority, category and name. Exit code 1 on any problem.

```console
$ shouting-toad rules validate rules/
E-commerce (ecommerce) 1.0.0 by N&D Co.: 10 rules in rules/ecommerce.toml
Local SEO (local-seo) 1.0.0 by N&D Co.: 9 rules in rules/local-seo.toml
Shopify (shopify) 1.0.0 by N&D Co.: 10 rules in rules/shopify.toml
WordPress (wordpress) 1.0.0 by N&D Co.: 13 rules in rules/wordpress.toml
All rule packs are valid.
$ shouting-toad rules list rules/shopify.toml
Shopify (shopify) 1.0.0 by N&D Co.: 10 rules in rules/shopify.toml
  shopify/collection-product-links             Warning     Low    Links: Links to collection-scoped product URLs
  shopify/collection-product-indexable         Issue       Medium Canonicals: Collection-scoped product URL is indexable
  shopify/variant-url-indexable                Warning     Medium Canonicals: ?variant= URL is indexable
  ...
$ shouting-toad rules validate broken.toml
error: broken.toml:1: unknown field `id`, expected `pack` or `rule`
1 problem(s) found
$ shouting-toad rules
usage: shouting-toad rules validate <PATH>…
       shouting-toad rules list <PATH>…
```

See [Writing rule packs](Writing-Rule-Packs) for the file format.

## open

```console
shouting-toad open books/crawl.shoutingtoad
shouting-toad books/crawl.shoutingtoad
```

Both open the desktop app with the crawl loaded, as **File** → **Open crawl…** does. Any argument ending in `.shoutingtoad` works this way, which is what double-clicking a crawl file uses.

## Recipes

### Crawl politely

Two requests at a time, at most two requests per second, no AI crawler test:

```console
$ shouting-toad crawl https://books.toscrape.com/ --threads 2 --delay 500 --no-ai-bots --out polite
```

For a site you do not own, keep robots.txt respected (the default) and keep the default user agent so the owner can see who is crawling. See [Spider settings](Spider-Settings#politeness-and-speed).

### Audit one section with include and exclude

```console
$ shouting-toad crawl https://books.toscrape.com/ --max-urls 30 --threads 2 --delay 500 --include "/catalogue/category/" --exclude "page-[0-9]+\.html" --no-resources --no-external --no-ai-bots --out polite --quiet
Crawled 31 URLs in 18.5s (2 URLs/s). Health score: 76/100
...
$ cut -d, -f1,3 polite/internal.csv | head -5
Address,Status Code
https://books.toscrape.com/robots.txt,404
https://books.toscrape.com/,200
https://books.toscrape.com/catalogue/category/books_1/index.html,200
https://books.toscrape.com/catalogue/category/books/travel_2/index.html,200
```

Add `--no-resources` when you use `--include`: include and exclude do not apply to images, CSS and JavaScript, and without it the first page's images can use up `--max-urls` before the section is reached.

### Ignore robots.txt on your own site

```console
$ shouting-toad crawl https://staging.example.com/ --ignore-robots --out staging
```

Only do this on sites you own or have permission to audit. robots.txt is still downloaded and audited.

### Crawl as Googlebot

```console
$ shouting-toad crawl https://www.example.com/ --user-agent "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"
```

The `Googlebot` group of robots.txt then applies. Some firewalls block requests that claim to be Googlebot but do not come from Google.

### Render JavaScript

```console
$ shouting-toad crawl https://quotes.toscrape.com/js/ --render --render-tabs 2 --max-urls 8 --no-resources --no-external --no-ai-bots --out render1
Crawling https://quotes.toscrape.com/js/ …
  note: Rendering JavaScript with C:\Program Files\Google\Chrome\Application\chrome.exe (2 tabs)

Crawled 9 URLs in 9.3s (1 URLs/s). Health score: 61/100
...
  [Issue       Medium] Accessibility: Low Text Contrast                             7 URLs
  [Issue       Medium] Content: Thin Content (Under 50 Words)                       3 URLs
...
$ cut -d, -f1,17,32-34 render1/internal.csv | head -3
Address,Word Count,Rendered Word Count,JS-only Links,JS Errors
https://quotes.toscrape.com/robots.txt,0,,,
https://quotes.toscrape.com/js/,12,254,0,0
```

The raw HTML of the start page has 12 words; after rendering it has 254. If no browser is found, a warning is printed and the crawl runs without rendering. Use `--chrome PATH` to pick a browser. See [JavaScript rendering](JavaScript-Rendering).

### Core Web Vitals field data without exposing your key

Put the Google API key in the `CRUX_API_KEY` environment variable instead of on the command line, so it does not end up in your shell history, process list or CI logs. ShoutingToad never writes the key to disk.

```bash
# macOS / Linux / Git Bash
export CRUX_API_KEY="your-key"     # better: load it from a password manager or CI secret
shouting-toad crawl https://www.example.com/ --crux-max-urls 200
```

```powershell
# PowerShell
$env:CRUX_API_KEY = "your-key"
shouting-toad crawl https://www.example.com/ --crux-max-urls 200 | Out-Host
```

In GitHub Actions, store the key as a repository secret and pass it as `env: CRUX_API_KEY: ${{ secrets.CRUX_API_KEY }}` on the step. See [Core Web Vitals](Core-Web-Vitals).

### Add rule packs

```console
$ shouting-toad crawl https://books.toscrape.com/ --rules rules/ecommerce.toml --max-urls 25 --no-ai-bots --no-external --out rules1
Loaded 10 rules from 1 rule pack(s)
Crawling https://books.toscrape.com/ …

Crawled 26 URLs in 5.5s (5 URLs/s). Health score: 72/100
Audit took 0.0s, writing reports took 0.1s
4 issues, 14 warnings, 21 opportunities (494 checks run)
...
```

484 built-in checks plus 10 rules gives 494 checks. Pass `--rules` several times, or a folder, to load more packs. An invalid pack stops the run with exit code 1 before anything is crawled. Rule IDs work with `--fail-on-check`.

### Schedule a weekly audit

Linux or macOS (cron, every Monday at 06:00, keeping one dated folder per run):

```cron
0 6 * * 1  /usr/local/bin/shouting-toad crawl https://www.example.com/ --quiet --out /srv/seo/$(date +\%F)
```

Windows Task Scheduler: create a task that runs `shouting-toad.exe` with the arguments `crawl https://www.example.com/ --quiet --out C:\SEO\weekly`.

Compare each run with the previous one using `--baseline` (see [CI and GitHub Actions](CI-and-GitHub-Actions)).

## Next steps

[CI and GitHub Actions](CI-and-GitHub-Actions) · [Spider settings](Spider-Settings) · [List mode](List-Mode) · [Comparing crawls](Comparing-Crawls) · [Site migration](Site-Migration) · [Rule packs](Rule-Packs)
