Answers to the problems people run into most often with ShoutingToad SEO Spider, and to common questions about how it works. Each answer describes what the app actually does, so you can tell a site problem from an app problem.

If your question isn't here, search or open an issue on [GitHub](https://github.com/NDcompany/ShoutingToad/issues) (**Help → Report a problem** opens that page).

Most fixes below involve **Configuration → Spider settings…**. For reference, here are the settings this page mentions:

![The Spider settings dialog with the settings used on this page numbered](images/troubleshooting-and-faq-01-spider-settings.png)

1. **Max URLs** (default 100000) 2. **Threads** (default 6) 3. **Delay between requests (ms)** (default 0) 4. **Request timeout (s)** (default 20) 5. **Respect robots.txt** 6. **Check external links** 7. **Check images, CSS and JavaScript** 8. **Test AI crawler access after the crawl** 9. **Render JavaScript with Chrome or Edge** 10. the browser that will be used for rendering 11. **User agent** presets. All options are explained on [Spider settings](Spider-Settings).

## Crawling problems

### The crawl is blocked (403, 429 or a challenge page)

**Symptoms:** many URLs with status **403 Forbidden**, **429 Too Many Requests** or **503**; the Issues panel shows checks such as *Response Codes: Internal 403 Forbidden* or *Internal 429 Too Many Requests*; the health score is very low; or pages come back with almost no words (a "checking your browser" page).

**Why:** many sites sit behind a firewall, CDN or bot protection (Cloudflare, Akamai, Imperva, DataDome and others). These services block or challenge clients that look automated or send many requests quickly. ShoutingToad identifies itself honestly: its default user agent is `Mozilla/5.0 (compatible; ShoutingToad/1.0.0; +https://github.com/NDcompany/ShoutingToad)`.

**What the app already does with 429:** when the server answers **429**, ShoutingToad backs off and retries that URL up to two more times. It reads the `Retry-After` header, either as a number of seconds or as an HTTP date (no header, or one it can't read, means 5 seconds), up to 300 seconds, and pauses requests to **that host** for that long; other hosts carry on. URLs that still answer 429 are tried again at the end of the crawl. Any that never get through are listed under *Rate Limited, Not Checked*: they are not counted as broken. On the command line, `--max-retry-after` changes the 300 seconds and `--no-retry-pass` skips the last try.

**What you can do:**

1. **Slow down.** Lower **Threads** to 1 or 2 and set **Delay between requests (ms)** to 500–2000. On the command line: `--threads 2 --delay 1000`. This alone fixes most 429s.
2. **Ask the site owner to allow the crawler.** If it's your site (or a client's), add an allow rule for the ShoutingToad user agent or your IP address in the firewall/CDN (for Cloudflare: a WAF custom rule or IP Access rule). This is the reliable fix for bot protection.
3. **Try another user agent** with the **Presets** menu (for example *Chrome (desktop browser)*). Some firewalls only block unknown bots. Note that the `Googlebot` presets are often blocked on purpose by CDNs that verify real Googlebot by IP address, and that robots.txt rules for the chosen bot then apply (see below).
4. **Crawl staging** or a development copy without bot protection.

ShoutingToad doesn't solve CAPTCHAs or JavaScript challenges, and won't try to get around a site's protection. Only crawl sites you own or have permission to audit.

The AI crawler access test reports challenge pages explicitly (for example "Cloudflare challenge", "DataDome captcha"), which also tells you that bot protection is active. See [AI search readiness](AI-Search-Readiness).

### Pages are "Blocked by robots.txt"

By default ShoutingToad obeys robots.txt like a search engine would: URLs that robots.txt disallows are **not fetched** and are listed as **Blocked by robots.txt** (with checks such as *Internal Blocked by Robots.txt* and *Internal Blocked Resource*).

It uses the robots.txt group that matches its user agent: `googlebot`, `bingbot` or `shoutingtoad` if the user agent contains one of those words, otherwise the first word of the user agent; when no group matches, the `*` group applies. So if you pick the **Googlebot Smartphone** preset, the rules for Googlebot are used. This is a good way to see the site as Google does.

To crawl blocked URLs anyway (only on sites you own or have permission to audit):

- In the app, untick **Respect robots.txt**. It is on the welcome screen and in **Spider settings**. Hover over it for an explanation. When it is unticked, the welcome screen warns *robots.txt is ignored: every URL the crawler finds will be fetched.*

  ![The Respect robots.txt check box on the welcome screen](images/troubleshooting-and-faq-02-welcome-robots.png)

- On the command line, add `--ignore-robots`.
- For [redirect validation](Site-Migration#validate-the-redirects-after-launch), a blocked old URL is reported as *blocked by robots.txt (validate with --ignore-robots)*.

If robots.txt or an XML sitemap can't be fetched, the app shows the crawler's note as a notice in the corner of the window (the command line prints it), so you know why sitemap URLs or robots rules are missing.

If the **start URL itself** is blocked, very little gets crawled. That usually means a staging site with `Disallow: /`.

### The crawl only finds one page (or very few)

Check, in this order:

1. **Status of the start URL**: a 403/503 means it's blocked (see above); "No response" means a connection problem: the address is wrong, DNS doesn't resolve, the server is down, or the SSL certificate is broken. Real example with a host that doesn't exist:
   ```
   Crawled 1 URLs in 0.2s (5 URLs/s). Health score: 0/100
     [Issue       High  ] Response Codes: Internal No Response: Connection Failed      1 URLs
     [Issue       High  ] Robots.txt: Robots.txt Unreachable                           1 URLs
   ```
2. **robots.txt** blocks the site (see above).
3. **The links are created by JavaScript** (see [JavaScript sites](#javascript-sites-show-little-content-or-few-links)).
4. **Links go to another host** (for example the start URL is `example.com` but every link points to `www.example.com` or `shop.example.com`). Start from the address the site actually uses, or tick **Treat subdomains as internal** (`--subdomains`).
5. **Include/exclude patterns** in Spider settings filter out the URLs you expect.
6. **Max crawl depth** is too low, or links are `nofollow` (they are not followed unless you tick **Follow nofollow links**).

### The crawl is slow

Crawl speed is mostly decided by the server's response time and by how many requests run at once.

- **Threads** (default 6, up to 64; `--threads`) is the number of requests in flight. More threads are faster on a fast server, but can overload a small one and trigger 429/503 errors.
- **Delay between requests (ms)** (default 0; `--delay`) is a minimum gap between requests across the whole crawl. Any delay slows the crawl down a lot on purpose: 500 ms means at most 2 requests per second, whatever the thread count.
- **Request timeout (s)** (default 20; `--timeout`): pages that hang for the full timeout slow everything down. Check the *Response time* figures; slow pages are an SEO problem in themselves.
- **JavaScript rendering** is much slower than a normal crawl (each page loads in a real browser). Turn it on only when you need it; you can raise **Tabs** (`--render-tabs`, default 4, never more than the thread count) on a powerful computer.
- Untick **Check external links** (`--no-external`) and **Check images, CSS and JavaScript** (`--no-resources`) when you only care about pages. Untick **Test AI crawler access after the crawl** (`--no-ai-bots`) to skip its up to about 90 extra requests.

A `Crawl-delay` line in robots.txt is reported (check *Robots.txt: Crawl-Delay Set*) but not applied automatically; if the site owner asks for a delay, set **Delay between requests (ms)** yourself.

You can **Pause** and **Resume** a crawl at any time, and **Stop** keeps everything crawled so far.

### Huge sites and memory

All crawl data is kept in memory while you work with it. As a rule of thumb, plan for about **50 KB of memory per crawled page**: a 100,000-page crawl needs a few gigabytes. Small URLs (images, CSS) take much less than big HTML pages; the text kept per page is capped at 20,000 characters, and rule-pack selector tests add only two bytes per test per page. As a real measurement, loading and auditing **two** copies of the 3,125-URL demo crawl at once (`shouting-toad compare`) peaked at about 85 MB.

For very large sites:

- Raise **Max URLs** (default 100000, up to 5,000,000 in the app; `--max-urls`) only as far as you need.
- Crawl one section at a time with an include pattern (for example `^https://example\.com/blog/`) or exclude parameters that create endless URL variations (for example `\?sort=|/tag/`).
- Untick **Check external links** and **Check images, CSS and JavaScript** to save requests and memory.
- Use the command line on a machine with more memory; it writes all reports and a `crawl.shoutingtoad` file you can open later.
- Use [List mode](List-Mode) to audit only the URLs that matter (for example from your XML sitemap or analytics).

### JavaScript sites show little content or few links

ShoutingToad reads the HTML the server sends. On sites built with JavaScript frameworks (React, Vue, Angular and others) that build the page in the browser, that HTML can be nearly empty: low word counts, missing titles, and few links to follow.

Tick **Render JavaScript with Chrome or Edge** in Spider settings (`--render` on the command line). ShoutingToad then loads each internal page in the Chrome, Chromium, Edge or Brave already installed on your computer (nothing is downloaded), compares the raw and rendered HTML, follows links that only appear after rendering, and adds the Rendering checks and the contrast and keyboard accessibility checks. See [JavaScript rendering](JavaScript-Rendering).

Even when Google renders your pages, many other crawlers (including most AI crawlers) don't. The checks *Content Only Visible After JavaScript* and *Content Invisible to AI Crawlers Without JavaScript* show where that matters.

### "No Chrome, Chromium or Edge found on this computer"

With rendering on, ShoutingToad looks for a browser in this order: the path you typed in **Browser** (or `--chrome <path>`), then the `CHROME_PATH` environment variable, then the standard install locations:

- **Windows:** Chrome, Chromium, Edge, Brave, Chrome Beta and Chrome Canary under Program Files, Program Files (x86) and your local AppData folder.
- **macOS:** Google Chrome, Chromium, Microsoft Edge, Brave Browser and Chrome Canary in `/Applications` or `~/Applications`.
- **Linux:** `google-chrome`, `google-chrome-stable`, `chromium`, `chromium-browser`, `microsoft-edge`, `microsoft-edge-stable`, `brave-browser` on your PATH, in `/usr/bin`, `/usr/local/bin` or `/snap/bin`, and `/opt/google/chrome/chrome`.

Spider settings shows the browser it found in green (*Using …*) or the problem in red. When a crawl starts, the same message also pops up as a notice in the corner of the window, and so does *Rendering JavaScript with …* when a browser was found. If none is found, you get the message *No Chrome, Chromium or Edge found on this computer, so JavaScript rendering is off for this crawl. Install one, or set its path (--chrome <path> or Spider settings).* The crawl still runs, without rendering. If you typed a path that doesn't exist: *Browser not found at … JavaScript rendering is off for this crawl.*

Fix: install Chrome or Edge, or type the full path of the browser's program file in **Browser** (for example `C:\Program Files\Google\Chrome\Application\chrome.exe`).

### SSL/TLS errors and timeouts

URLs that don't answer are recorded with status 0 and one of these reasons: **Timeout**, **SSL/TLS error**, **Connection failed** or **Request failed**, with the technical detail after a colon. They appear as *Internal No Response: Timeout*, *Connection Failed*, *SSL/TLS Error* or *Other Error*. An SSL/TLS error usually means an expired or misconfigured certificate, which visitors' browsers will also complain about. For timeouts, raise **Request timeout (s)** or lower **Threads**.

### Large pages with a wrong word count and no headings (before 1.5.1)

Up to version 1.5.0, a page whose download broke off was treated as whole, with the status "200 OK". It happened mostly when a crawl read several large pages from one server that sends empty HTTP/2 frames, as Google's servers do. Since 1.5.1 such pages arrive whole, and any other download that breaks off is tried again. If it breaks off twice, the status says "download broke off, page incomplete".

To find such pages in an older crawl, open `internal.csv` and look for rows where all of this is true:

- **Status Code** is 200 and **Content Encoding** is not empty
- **Size (Bytes)** and **Transferred (Bytes)** are the same
- **Word Count** is above 0

Look at a few before you count them: a server that labels its pages wrongly gives the same picture. Crawl those pages again with the newest version. Rows with 0 words are something else: pages that were only checked for being there.

## Installing and starting

### Windows SmartScreen says the app is unrecognised

The installer and the program are not (yet) signed with a commercial code-signing certificate, so Windows SmartScreen may show *Windows protected your PC*. Click **More info → Run anyway**. Only do this for files downloaded from the official [Releases page](https://github.com/NDcompany/ShoutingToad/releases/latest). See [Installation](Installation).

### macOS says the app can't be opened (Gatekeeper)

The first time, don't double-click: **right-click (or Control-click) ShoutingToad.app in Applications and choose Open**, then confirm. After that it opens normally. If macOS still refuses, open **System Settings → Privacy & Security** and click **Open Anyway** next to the message about ShoutingToad.

### Linux: the window doesn't open

The desktop app needs the usual windowing and OpenGL libraries. If it prints `Could not start the window: …` and exits, install them. On Debian/Ubuntu, the project's README lists:

```
sudo apt install libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libgl1-mesa-dev
```

(these are the packages needed to build from source; they also pull in the libraries the app needs at run time). The command-line commands (`crawl`, `list`, `compare`, `migrate`, `validate-redirects`, `checks`, `rules`) never open a window, so you can use them on a server without a desktop.

## Settings and privacy

### Where are my settings stored?

The desktop app saves its settings automatically while it runs and when you close it, using the standard storage of its user-interface toolkit (eframe), in a folder named `shouting-toad`:

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\shouting-toad\data` (for example `C:\Users\you\AppData\Roaming\shouting-toad\data`) |
| macOS | `~/Library/Application Support/shouting-toad` |
| Linux | `~/.local/share/shouting-toad` |

What is saved: all Spider settings (limits, threads, delay, user agent, robots and the other check boxes, include/exclude, custom search, rendering options), the last URL you typed, the list-mode URLs, the theme, the report's client name and "prepared by", the AI provider, model and base URL, and the list of [rule pack](Rule-Packs) paths with their on/off state.

To reset everything, close the app and delete that folder, or click **Reset to defaults** in Spider settings for the crawl options only.

Crawls are **not** saved automatically: use **File → Save crawl…** to keep one. See [Saving, opening and exporting](Saving-Opening-and-Exporting).

### "Unsaved crawl": the app asks before discarding a crawl

When a crawl has finished (or was stopped) and you haven't saved it, the app asks before doing anything that would throw it away: **New crawl**, **Open crawl…**, **Start**, **Clear**, starting a [list-mode](List-Mode) audit, or closing the window.

![The Unsaved crawl prompt](images/troubleshooting-and-faq-03-unsaved-crawl.png)

- **Save…** opens the save dialog; after saving, the action you chose continues. If you cancel the save dialog, the prompt stays open.
- **Don't save** discards the crawl and continues.
- **Cancel** goes back without doing anything.

The prompt doesn't appear once the crawl is saved, or when the open crawl was loaded from a file.

### Are my API keys saved?

No. API keys are **never written to disk**:

- The AI provider key (for the [title and description writer](AI-Title-and-Description-Writer)) stays in memory only. To avoid retyping it, set `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GEMINI_API_KEY` before you start the app.
- The Chrome UX Report key (for [Core Web Vitals](Core-Web-Vitals)) also stays in memory only; the `CRUX_API_KEY` environment variable is picked up too, and on the command line `--crux-key` is never written to disk.

### Does ShoutingToad send data anywhere?

No account, no telemetry. It only talks to the site you crawl and, if you choose, to your AI provider and the Chrome UX Report API.

## Understanding results

### How does the health score work?

The health score (0–100) starts at 100 and loses points for every check that finds something. How many points depends on the check's type and priority, and on how many of your HTML pages it affects:

| Type and priority | Maximum points lost |
| --- | --- |
| Issue, High | 6 |
| Issue, Medium | 3.5 |
| Issue, Low | 2 |
| Warning, High | 2.5 |
| Warning, Medium | 1.5 |
| Warning, Low | 0.7 |
| Opportunity (any priority) | 0.3 |

A check that affects only a few pages costs at least 35% of its points; one that affects all of your internal HTML pages (or more URLs than that) costs the full amount. The total is rounded and kept between 0 and 100. If the crawl found internal URLs but **no** HTML page loaded (every page blocked, an error, or a TLS failure), the score is 0. [Rule pack](Rule-Packs) checks count the same way, so compare scores only between crawls made with the same packs. See [Overview dashboard](Overview-Dashboard).

### A check reports something that is not a problem (false positives)

Some checks depend on context: a Warning means "probably a problem", an Opportunity is a suggestion, not an error. Read the check's description and **How to fix** (click the check in the Issues panel or look it up in [Checks reference](Checks-Reference)) to see exactly what it looks for.

If a check is plainly wrong for a page (for example it reports a missing H1 that is clearly there), please report it so it can be fixed:

1. Click **Help → Report a problem** (it opens [GitHub issues](https://github.com/NDcompany/ShoutingToad/issues)).
2. Include the check name and id (shown in **Help → All checks…**), the URL, what you expected, and if the page is private, a small HTML sample that shows the problem.
3. Say which version you use (shown at the top right of the window, or `shouting-toad --version`).

For a [rule pack](Rule-Packs) rule, contact the pack's author (its homepage link is in the Rule packs dialog), or switch the pack off.

### Why do the numbers differ between two crawls of the same site?

Sites change, servers answer differently under load (timeouts, 429s), and settings matter: Max URLs, depth, robots.txt, include/exclude, external and resource checks, rendering, the user agent, and loaded rule packs. Use the same settings and compare with [Comparing crawls](Comparing-Crawls) to see exactly what changed.

## Command line

### Running the command line in a Windows terminal

On Windows, ShoutingToad installs two programs side by side: `shouting-toad.exe` (the desktop app, which has no console window) and `shouting-toad.com` (the same program built for the terminal). The installer, the portable zip and the PowerShell install script all include both. When you type `shouting-toad …` in Command Prompt or PowerShell, Windows runs the `.com` file first, so the command prints its output, the terminal waits for it to finish, and `%ERRORLEVEL%` / `$LASTEXITCODE` hold its exit code. Shortcuts and double-clicks still open the desktop app.

If your terminal returns immediately without output, you are probably running an older copy that only had `shouting-toad.exe`: update ShoutingToad, or call `shouting-toad.com` explicitly.

### Exit codes

| Code | Meaning |
| --- | --- |
| **0** | Success. |
| **1** | Error: unknown option or command, missing argument, unreadable file, invalid rule pack, invalid redirect map. The message starts with `error:`. |
| **2** | A quality gate was reached: `--fail-on` (an Issue at that priority or above), `--fail-on-check` (that check found something), `--fail-on-new` (a new Issue since the baseline), or `validate-redirects` found a redirect with a problem. |

Example:

```
$ shouting-toad crawl https://books.toscrape.com/ --bogus
error: unknown option '--bogus'
$ echo $?
1
```

A crawl that runs but finds broken pages still exits with 0 unless you set a gate: that's deliberate, so scripts only fail when you decide they should. See [Command line](Command-Line) and [CI and GitHub Actions](CI-and-GitHub-Actions).

### Where does the command line put its files?

In the folder given with `--out`. The defaults are `shoutingtoad-report` (crawl, list), `shoutingtoad-comparison` (compare), `shoutingtoad-migration` (migrate) and `shoutingtoad-redirects` (validate-redirects). Existing files with the same names are overwritten.

---

**Next steps:** [Spider settings](Spider-Settings) · [Checks reference](Checks-Reference) · [Command line](Command-Line) · [Installation](Installation)
