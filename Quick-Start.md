This page walks you through your first crawl, from the welcome screen to a saved crawl file. The example crawls **https://books.toscrape.com/**, a public practice site made for testing crawlers, so you can follow along exactly. It takes about five minutes.

If you have not installed ShoutingToad yet, see [Installation](Installation).

## 1. Open ShoutingToad

Start ShoutingToad from the Start menu, the desktop shortcut, Applications (macOS) or your application menu (Linux). With no crawl loaded, the window shows the welcome screen.

![The welcome screen with the URL box, Start button, shortcut buttons and the robots.txt checkbox](images/quick-start-01-welcome.png)

1. **The URL box.** Type the address of the site you want to crawl here.
2. **Start** begins the crawl.
3. Shortcut buttons:
   - **Audit a list of URLs…** opens [List mode](List-Mode), for checking only the URLs you paste in.
   - **Open a saved crawl…** opens a `.shoutingtoad` file you saved earlier.
   - **Spider settings…** opens the crawl settings (limits, speed, user agent and more; see [Spider settings](Spider-Settings)).
   - **Browse all checks…** lists all 474 checks with their explanations (see [Checks reference](Checks-Reference)).
4. **Respect robots.txt.** Ticked by default: URLs that the site's robots.txt disallows are not fetched and are listed as blocked. Leave it ticked unless you own the site or have permission to audit it.

## 2. Type the website address

Click in the URL box and type `https://books.toscrape.com/`.

![The URL box filled in with https://books.toscrape.com/ and an arrow to Start](images/quick-start-02-url-typed.png)

Good to know:

- You can leave out `https://`. If you type `books.toscrape.com`, ShoutingToad adds `https://` for you. Type `http://` explicitly for sites that only work over plain HTTP.
- The crawl stays on the host you enter. Links to other sites are checked (to find broken external links) but not crawled further. Subdomains count as other sites unless you tick **Treat subdomains as internal** in [Spider settings](Spider-Settings).
- Start from the page you want the crawl to begin at. Usually that is the home page.

If the address cannot be understood, the status bar at the bottom shows an error in red and nothing is crawled:

![Status bar showing: 'not a website' is not a valid URL: invalid international domain name](images/quick-start-12-invalid-url.png)

## 3. (Optional) Limit the crawl for a first test

By default ShoutingToad crawls up to 100,000 URLs and 10 levels of clicks deep. For a quick test on a big site you can set a smaller limit first. Click **Spider settings…** (or **Configuration → Spider settings…**).

![Spider settings with Max URLs set to 150 and the close button](images/quick-start-07-max-urls.png)

1. **Max URLs**: click the number and type a new value, for example `150`, then press **Enter**.
2. Close the window with **×**. Settings are kept for next time.

Every option in this window is explained in [Spider settings](Spider-Settings). robots.txt and sitemap files do not count towards **Max URLs**, so a crawl limited to 150 URLs can show 151 in the status bar.

## 4. Start the crawl

Click **Start** or press **Enter** in the URL box. The welcome screen is replaced by the results, which fill in while the crawl runs.

![A crawl in progress: Pause and Stop enabled, the progress bar, the status bar and the live dashboard](images/quick-start-03-crawl-running.png)

1. **Pause** and **Stop** are now available, and **Start** and **Clear** are greyed out until the crawl ends.
2. **The progress bar** shows URLs crawled as a share of the URLs found so far (crawled + queued). New links are discovered all the time, so the percentage can go down as well as up early in a crawl.
3. **The status bar** shows **Crawling**, the number of URLs fetched, how many are still **queued**, the speed in **URLs/s**, the number of **threads** (parallel requests), the elapsed time and the number of checks.
4. **The Overview dashboard** updates live: health score, counts, top findings, response codes, crawl depth and content types. See [Overview dashboard](Overview-Dashboard).
5. **The Issues panel** on the left fills up as problems are found. See [Issues panel](Issues-Panel).

Notes from the crawler also appear briefly at the right of the status bar: for example problems reading robots.txt or a sitemap, *"Rendering JavaScript with …"* when [JavaScript rendering](JavaScript-Rendering) starts, or a browser that failed to start. Errors are shown in red, other notes in green.

While crawling, the audit is refreshed every few seconds. On crawls over 8,000 URLs the live audit pauses (to keep the window responsive) and the Issues panel shows *"Large crawl: the audit updates when the crawl finishes."*

You can switch to the **URLs** tab at any time to watch URLs arrive in the table:

![The URL table during a crawl, with the URL count growing](images/quick-start-04-live-url-table.png)

The "*N of M URLs*" counter next to the filter box goes up as pages are fetched. You can sort, filter and inspect URLs while the crawl is still running. See [URL table](URL-Table).

## 5. Pause, resume or stop

- **Pause** stops fetching new URLs but keeps everything found so far and the queue. The button changes to **Resume** and the status bar says **Paused** in amber.

  ![Paused crawl: the Resume button and the Paused status](images/quick-start-05-paused.png)

- **Resume** carries on from where the crawl paused.
- **Stop** ends the crawl for good. The results so far are kept and fully audited, the status bar says **Stopped** and a message such as *"Crawl stopped: 130 URLs audited against 474 checks"* appears. You cannot continue a stopped crawl; clicking **Start** begins a new crawl from scratch.

  ![Stopped crawl: the Stopped status, the summary message and the Start and Clear buttons available again](images/quick-start-06-stopped.png)

Stopping early is fine for a first look. The audit and every report work on whatever was crawled.

## 6. The crawl completes

When there is nothing left to fetch, the crawl ends on its own.

![A completed crawl with the Complete status and summary message, the health score card and the Issues panel](images/quick-start-08-crawl-complete.png)

1. The status bar says **Complete** and, for a few seconds, shows a green message such as *"Crawl finished: 151 URLs audited against 474 checks"*. (After **Stop** it reads *"Crawl stopped: …"* instead.)
2. The **Health score** summarises the site's state from 0 to 100 (green from 85, amber from 60, red below). How it is calculated is explained in [Overview dashboard](Overview-Dashboard#health-score).
3. The **Issues panel** lists every check that found something, grouped into categories.
4. **Top findings** lists the most important problems first.

If **Test AI crawler access after the crawl** is ticked in Spider settings (the default), ShoutingToad makes up to about 90 extra requests at the end to see what AI crawlers can fetch; see [AI search readiness](AI-Search-Readiness). If a Chrome UX Report key is set, it then fetches Core Web Vitals field data; see [Core Web Vitals](Core-Web-Vitals).

## 7. First look at the results

A good order for reviewing a new crawl:

1. **Read the health score and the Issues / Warnings / Opportunities counts** on the Overview. Issues are definite problems, Warnings are likely problems worth checking, Opportunities are improvements.
2. **Work through Top findings from the top.** They are sorted by type (Issues first) and priority, then by how many URLs are affected. Click one to list the affected URLs together with an explanation and how to fix it.
3. **Check Response codes.** Any 4xx or 5xx URLs are broken pages or links. On books.toscrape.com there is one 404: the site has no robots.txt file.
4. **Open the URLs tab** to see every URL with its status, indexability, title, word count, depth, inlinks, response time, size and issue count.

![The URLs tab after the crawl, with the quick filters and the column headers](images/quick-start-09-results-urls.png)

5. **Click any URL** to open the inspector at the bottom of the window with its details, issues, links, images, headers, Google snippet preview and structured data. See [URL inspector](URL-Inspector).

What this practice site shows, for example: every page loads jQuery over plain `http://` (**Security: Mixed Content**, an Issue on all 1,116 pages of the full crawl), 80 pages share a title with another page (**Page Titles: Duplicate**), no page has a canonical tag, and the site has no XML sitemap.

## 8. Save the crawl

Crawls are not saved automatically. If you try to do something that would throw away a crawl you have not saved (close the window, **File → New crawl**, **File → Open crawl…**, **Clear**, **Start** a new crawl, or start a [List mode](List-Mode) audit), ShoutingToad asks first:

![The Unsaved crawl prompt with Save…, Don't save and Cancel](images/quick-start-13-unsaved-prompt.png)

1. **Save…** opens the save dialog. Once the file is saved, ShoutingToad carries on with what you asked for. If you cancel the save dialog, the prompt stays open so you can choose again.
2. **Don't save** discards the crawl and carries on.
3. **Cancel** keeps the crawl and does nothing.

The prompt appears only for crawls made since the last save. A crawl you have just opened from a file, or saved, does not trigger it.

To save at any time:

1. Open the **File** menu.
2. Click **Save crawl…**.

![The File menu with Save crawl… highlighted](images/quick-start-10-save-crawl.png)

3. Choose a folder and a name. The suggested name is based on the host, for example `books-toscrape-com.shoutingtoad`.

The status bar confirms *"Saved crawl to …"*. Reopen it later with **File → Open crawl…**, the **Open a saved crawl…** button on the welcome screen, or (Windows installer) by double-clicking the file. The audit is re-run when you open a crawl, so you always see the checks of your current version. Saved crawls are also what you need to [compare two crawls](Comparing-Crawls) or plan a [site migration](Site-Migration). More in [Saving, opening and exporting](Saving-Opening-and-Exporting).

## 9. Share the results

- **Reports → HTML audit report…** creates a self-contained report you can send to a client or print to PDF. See [HTML audit report](HTML-Audit-Report).
- **Export** saves CSV files (all URLs, issues, inlinks, images and more) for Excel or Google Sheets. See [Saving, opening and exporting](Saving-Opening-and-Exporting).

## Tips

- **Be polite to servers.** The default is 6 threads with no delay between requests. For small or fragile sites, lower **Threads** or add a **Delay between requests** in [Spider settings](Spider-Settings).
- **robots.txt.** The **Respect robots.txt** checkbox is also on the welcome screen. If you untick it, a warning appears: *"robots.txt is ignored: every URL the crawler finds will be fetched."* Only do this on sites you own or are allowed to audit.

  ![Respect robots.txt unticked, with the orange warning under it](images/quick-start-11-robots-unticked.png)

- **Your last URL is remembered.** The URL box is pre-filled with the last site you crawled when you reopen the app.
- **JavaScript sites.** If the site builds its content with JavaScript, turn on rendering in Spider settings to see what browsers and Google see. See [JavaScript rendering](JavaScript-Rendering).

## Common questions

**The crawl found only one or two URLs.** The start page may redirect to another host, block the crawler, or have no normal `<a href>` links (for example a JavaScript app). Open the URLs tab, click the start URL and check its **Status** and **Outlinks** in the inspector. Try [JavaScript rendering](JavaScript-Rendering) for JavaScript sites. See also [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

**Why is the health score 0/100?** If no internal page returned a normal HTML page (for example every request failed, or the site only returned errors), the score is 0.

**Can I crawl a site that needs a login?** Not with the desktop app's settings: ShoutingToad crawls what an anonymous visitor can reach.

## Next steps

- [The interface](The-Interface): every part of the window explained.
- [Overview dashboard](Overview-Dashboard), [Issues panel](Issues-Panel), [URL table](URL-Table), [URL inspector](URL-Inspector).
- [Spider settings](Spider-Settings): control what and how fast ShoutingToad crawls.
