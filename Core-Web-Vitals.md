Core Web Vitals are Google's measurements of how fast, responsive and stable a page feels to real visitors. ShoutingToad can pull this **field data** from Google's free **Chrome UX Report (CrUX) API** for your whole site and for each indexable URL it crawled, show it in the inspector, flag slow pages in the Issues panel, and add it to the exports and the HTML report. You need your own free Google API key; it is kept in memory only and never saved.

> The screenshots on this page show the dialog and the empty states as they look without a key. No CrUX results are shown, because none were fetched for this guide.

## What the metrics mean

CrUX collects timings from real Chrome users who opted in, over the **last 28 days**, and reports the **75th percentile (p75)**: the value that 75% of visits were as good as or better than. Google uses the same data and thresholds for the Core Web Vitals report in Search Console and as a page experience signal.

| Metric | What it measures | Good | Needs improvement | Poor |
|---|---|---|---|---|
| **LCP**, Largest Contentful Paint | How long the main content (the largest image or text block) takes to appear. | 2.5 s or less | up to 4 s | over 4 s |
| **INP**, Interaction to Next Paint | How quickly the page responds to taps, clicks and key presses. | 200 ms or less | up to 500 ms | over 500 ms |
| **CLS**, Cumulative Layout Shift | How much the layout jumps while loading (a unitless score). | 0.1 or less | up to 0.25 | over 0.25 |
| FCP, First Contentful Paint | When the first text or image appears (diagnostic, shown but not checked). | 1.8 s or less | up to 3 s | over 3 s |
| TTFB, Time to First Byte | How long the server takes to start answering (diagnostic, shown but not checked). | 800 ms or less | up to 1.8 s | over 1.8 s |

LCP, INP and CLS are the three Core Web Vitals. ShoutingToad shows all five metrics and rates each one with the thresholds above.

### Field data, not lab data

These are measurements from real visitors on real devices and networks, not a simulated test run on your computer. That makes them the numbers Google actually uses, but it also means:

- **Only pages with enough Chrome traffic have data.** Pages with few visitors return "no data". New pages appear after about 28 days of traffic.
- **The data lags.** A fix shows up gradually over the next four weeks as the 28-day window moves.
- ShoutingToad does not measure performance in its own browser for these checks. For speed issues it can detect itself (large pages, slow responses, render-blocking resources), see the Performance category in the [Checks reference](Checks-Reference).

### Origin data and URL data

CrUX answers at two levels:

- **Origin**: all pages on the site (for example `https://www.example.com`) together. Almost every site with real traffic has origin data.
- **URL**: one exact page. Only popular pages have enough visits for URL-level data.

ShoutingToad queries the origin once and each indexable URL separately, for **phones** and **desktops**. A page's rating in the checks is the **worse** of its phone and desktop values.

## Step 1: Get a free Google API key

The Chrome UX Report API is free to use. You need a Google account.

1. Go to the Google Cloud console at `https://console.cloud.google.com/` and sign in.
2. Pick an existing project in the project selector at the top, or create a new one (for example "CrUX for ShoutingToad").
3. Open **APIs & Services → Library**, search for **Chrome UX Report API**, open it and click **Enable**.
4. Open **APIs & Services → Credentials**, click **Create credentials** and choose **API key**. Google shows the new key; copy it.
5. Recommended: click the key to edit it and, under **API restrictions**, choose **Restrict key** and select only **Chrome UX Report API**. Then the key cannot be used for anything else if it leaks.

Treat the key like a password: do not paste it into shared documents, screenshots or files you commit to a repository.

## Step 2: Enter the key in the app

1. Click **Configuration** in the menu bar, then **Core Web Vitals (CrUX) API key…**.

   ![The Configuration menu with Core Web Vitals (CrUX) API key highlighted](images/core-web-vitals-01-configuration-menu.png)

2. The **Core Web Vitals (Chrome UX Report)** window opens:

   ![The Core Web Vitals dialog with numbered controls](images/core-web-vitals-02-dialog.png)

   1. **Introduction**: *Real-user field data (LCP, INP, CLS, FCP, TTFB) for the site and each indexable URL, from Google's free Chrome UX Report API.* The small text below reminds you where to create a key and that the key stays in memory only and is never saved; `CRUX_API_KEY` in the environment is picked up too.
   2. **API key**: paste your key here. The field hides what you type.
   3. **URLs to query**: how many indexable URLs to query besides the origin, from 0 to 100,000 (default **500**). URLs are taken in crawl order. Set 0 to fetch only the origin.
   4. **Fetch automatically after each crawl**: when ticked (the default) and a key is entered, field data is fetched as soon as a crawl finishes.
   5. **Quota note**: *Free quota: 150 queries a minute. Each URL takes 2 queries (phone and desktop), so 500 URLs take about 7 min.* The numbers update when you change **URLs to query**.
   6. **Fetch now**: fetches field data for the crawl that is open. It is greyed out until a key is entered and there is crawl data, and while a crawl is running.

3. Click **Fetch now** (or start a new crawl with **Fetch automatically after each crawl** ticked).
4. While data is being fetched, the button is replaced by a progress bar (*done/total* URLs, counting the origin) and a **Cancel** button. A line above shows **Querying CrUX for** *origin* **and** *N* **URLs…**. You can close the window; fetching continues in the background.
5. When it finishes, the status line reads, for example, *N of M URLs have field data; origin has data. Q queries.*, a notice appears at the bottom of the window, and the audit runs again so the Core Web Vitals checks fill in. If fetching stopped early, the line ends with **Stopped:** and the reason, and an error notice appears; data fetched before the stop is kept.

| Control | What it does | Default |
|---|---|---|
| API key | Your Chrome UX Report API key. Kept in memory only. | Empty, or `CRUX_API_KEY` from the environment |
| URLs to query | Indexable URLs to query besides the origin (0-100,000). | 500 |
| Fetch automatically after each crawl | Fetch as soon as a crawl finishes, if a key is set. | On |
| Fetch now | Fetch for the open crawl now. | |
| Cancel | Stop fetching (appears while fetching). | |

### Your key is never saved

The key lives only in the app's memory. It is not stored in the app's settings (the Core Web Vitals dialog state is deliberately kept out of the saved settings), not written into `.shoutingtoad` crawl files, and not included in any export. Close the app and the key is gone. It is sent only to Google's endpoint `chromeuxreport.googleapis.com`, as the API requires.

To avoid pasting it every time, set the `CRUX_API_KEY` environment variable before starting the app; the dialog picks it up and fills the **API key** field.

## Quota and pacing

- The free quota is **150 queries per minute** per Google Cloud project. ShoutingToad spaces its queries to stay under it (one every 0.4 seconds).
- Every target takes **2 queries** (phone and desktop): the origin plus each URL. 500 URLs = 1,002 queries, about 7 minutes.
- If Google still answers **429 Too Many Requests**, ShoutingToad waits (as long as Google's `Retry-After` header says, or 60 seconds) and retries, up to three times, then stops with **CrUX API quota exceeded (429); try again later or lower the URL cap**.
- **404** from CrUX simply means "no data for this URL and device" and is not an error.
- A bad key or an API that is not enabled stops fetching at once with **CrUX API refused the request (…)** and Google's explanation.
- For big sites, lower **URLs to query** to your most important pages, or rely on origin data.

## Reading the results: the CWV inspector tab

Select a page in the URL table and click the **CWV** tab in the inspector.

![The CWV tab before any data is fetched](images/core-web-vitals-03-cwv-tab-not-queried.png)

What the tab shows depends on the data:

| State | What you see |
|---|---|
| Not fetched yet (no key, or the URL was not among the URLs queried) | **Not queried. Add a Chrome UX Report API key in Configuration > Core Web Vitals (CrUX) API key…, then fetch.** |
| Queried, but CrUX has no data for this URL | **No field data for this URL: it has too few Chrome visitors for the Chrome UX Report.** |
| URL data available | **This URL (75th percentile, last 28 days)**: a table with the rows LCP, INP, CLS, FCP and TTFB and the columns **p75**, **Phone** and **Desktop**. Each cell shows the value and its rating (**Good** in green, **Needs improvement** in orange, **Poor** in red), or **no data** when CrUX has no value for that metric and device. |
| Origin data fetched | Below the URL part, **Whole origin** with the same table for the whole site, or **No field data for the origin.** |

Because origin data is shown on every page once fetched, you get the site-wide picture even on pages with too little traffic for their own data.

## The Core Web Vitals checks

The **Core Web Vitals** category in the [Issues panel](Issues-Panel) has 12 checks. They stay at **Core Web Vitals (0)** until field data has been fetched. Tick **All checks** to list them:

![The 12 Core Web Vitals checks, listed with All checks on](images/core-web-vitals-04-checks.png)

For each of LCP, INP and CLS there are four checks:

| Check | ID | Type / priority | Fires when |
|---|---|---|---|
| **Poor LCP (URL)** | `cwv.lcp_poor` | Issue, High | This URL's p75 LCP is rated Poor on phone or desktop. |
| **Poor LCP (Whole Site)** | `cwv.origin_lcp_poor` | Issue, High | The origin's p75 LCP is Poor. Reported on the start URL. |
| **Needs Improvement LCP (URL)** | `cwv.lcp_needs_improvement` | Warning, Medium | This URL's worst p75 LCP is Needs improvement. |
| **Needs Improvement LCP (Whole Site)** | `cwv.origin_lcp_needs_improvement` | Warning, Medium | The origin's worst p75 LCP is Needs improvement. Reported on the start URL. |

The INP checks (`cwv.inp_poor`, `cwv.origin_inp_poor`, `cwv.inp_needs_improvement`, `cwv.origin_inp_needs_improvement`) and CLS checks (`cwv.cls_…`) follow the same pattern. A page is only counted once per metric: a Poor value fires the Poor check, not the Needs Improvement one.

How to fix, as the app suggests:

| Metric | Fix |
|---|---|
| LCP | Speed up the server response, preload and compress the LCP image, and remove render-blocking CSS and JavaScript. |
| INP | Break up long JavaScript tasks, defer non-essential scripts and reduce third-party code. |
| CLS | Give images, embeds and ads fixed dimensions and avoid inserting content above existing content. |

## In exports and reports

Once fetched, field data becomes part of the crawl:

- **internal.csv** (Export → All URLs) gets ten columns: `LCP p75 Phone (ms)`, `INP p75 Phone (ms)`, `CLS p75 Phone`, `FCP p75 Phone (ms)`, `TTFB p75 Phone (ms)` and the same five for Desktop. Cells are empty when the URL was not queried or has no data.
- The [HTML audit report](HTML-Audit-Report) gets a **Core Web Vitals (field data, Chrome UX Report)** section with the whole-origin table and the URL counts. Without field data the section is left out.
- Saving the crawl keeps the field data (but never the key), so you can reopen it later without querying again.

## Command line

| Option | What it does |
|---|---|
| `--crux-key <KEY>` | Google API key for Chrome UX Report field data. Never written to disk. |
| `CRUX_API_KEY` (environment variable) | Used when `--crux-key` is not given. Better for CI, where you store it as a secret. |
| `--crux-max-urls <N>` | Indexable URLs to query besides the origin (default 500). |

The command line queries CrUX after the crawl and before writing the reports, then prints, for example, `CrUX: origin has data, N of M URLs with field data (Q queries)`. If the key is wrong, it warns and carries on without field data. Real output with a deliberately invalid key:

```
$ shouting-toad crawl https://books.toscrape.com/ --max-urls 30 --crux-key NOT-A-REAL-KEY --crux-max-urls 5 --out books-ai
Crawling https://books.toscrape.com/ …
  note: Testing AI crawler access on 5 page(s)
Querying Chrome UX Report for https://books.toscrape.com and 5 URLs …
warning: Core Web Vitals skipped: CrUX API refused the request (400): API key not valid. Please pass a valid API key.
```

In GitHub Actions, store the key as a repository secret and pass it as `CRUX_API_KEY` in the step's environment; see [CI and GitHub Actions](CI-and-GitHub-Actions).

## Tips

- Start with **origin** data (set **URLs to query** to 0) to see whether the site has a problem at all, then query URLs to find which templates cause it.
- Low-traffic sites often have origin data but no URL data. That is normal, not a fault.
- Use the ratings to prioritise templates: if all product pages show Poor LCP, fix the product template once.
- Field data changes slowly. After deploying a fix, check again after a few weeks, or [compare crawls](Comparing-Crawls) month by month.

## Common questions

**I entered a key but the checks are still at 0.** Click **Fetch now** (fetching only happens automatically after a crawl), and wait until the progress bar finishes. If the status says **Stopped:**, read the reason.

**Why do most URLs say "No field data"?** CrUX only publishes URLs with enough Chrome visits in the last 28 days. This is a privacy threshold set by Google.

**Does fetching send my crawl to Google?** Only the origin and the URLs being queried are sent to the CrUX API, one request per URL and device, with your key.

## Next steps

- [HTML audit report](HTML-Audit-Report) · [Saving, opening and exporting](Saving-Opening-and-Exporting)
- [Command line](Command-Line) · [CI and GitHub Actions](CI-and-GitHub-Actions)
- [Checks reference](Checks-Reference)
