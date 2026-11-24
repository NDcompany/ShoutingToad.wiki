AI search readiness shows whether AI assistants and AI search engines (ChatGPT, Claude, Perplexity, Apple, DuckDuckGo, Google's AI training token and others) can actually reach your pages, and how easy your content is for them to quote. It goes further than reading robots.txt: after the crawl, ShoutingToad requests your most important pages **as each AI crawler** and compares the answer with a normal request, so it also catches firewalls, CDNs and bot protection that block AI crawlers even though robots.txt allows them.

## Why it matters

More and more people ask an AI assistant instead of typing a search. These assistants answer from pages their crawlers have fetched. If their crawler cannot fetch a page, the page cannot be shown, cited or linked in those answers, however well it ranks in Google.

There are three kinds of AI crawlers, and you may want to treat them differently:

| Purpose (as labelled in the app) | What the crawler does | Typical decision |
|---|---|---|
| **Search / answers** | Builds the index an AI search or answer engine answers from (for example OAI-SearchBot for ChatGPT search). | Allow, if you want to appear and be cited in AI answers. |
| **User-triggered** | Fetches a page at the moment a person asks the assistant about it (for example when someone pastes your link into ChatGPT). | Allow, so people asking about your page get your content. |
| **Training** | Collects content to train future AI models. | Your choice. Blocking training does **not** remove you from AI search answers, which use the separate search crawlers. |

Two common problems this page helps you find:

1. **A firewall or CDN blocks AI crawlers** that robots.txt allows, often because of a "block AI bots" switch or a bot-protection rule. Nobody notices, because the site works fine in a browser.
2. **Content that needs JavaScript.** Most AI crawlers do not run JavaScript, so they only see the raw HTML.

## Turning the access test on or off

The access test runs automatically **after each crawl**, controlled by **Test AI crawler access after the crawl (up to about 90 extra requests)** in **Configuration → Spider settings…**. It is **on** by default.

![The "Test AI crawler access after the crawl" option in Spider settings](images/ai-search-readiness-07-spider-settings-checkbox.png)

- It does not run in [List mode](List-Mode) (a list of URLs is not a site to test), and not when you stop the crawl.
- On the command line it also runs by default; add `--no-ai-bots` to skip it.
- Turn it off when you must keep the number of requests to a minimum, or when the site's firewall would treat the test requests as an attack.

## Opening the window

1. Open or run a crawl.
2. Click **Tools** in the menu bar, then **AI search readiness…**. The item is greyed out until there is crawl data.

   ![The Tools menu with AI search readiness highlighted](images/ai-search-readiness-01-tools-menu.png)

The window has two parts: the crawler access matrix (top) and the quotability table (bottom). Scroll inside the window to see both. The screenshots show the books demo crawl (`https://books.toscrape.com/`), a site that lets every crawler in.

## Part 1: Can AI crawlers fetch your pages?

![The AI search readiness window with numbered parts](images/ai-search-readiness-02-window.png)

1. **Can AI crawlers fetch your pages?**: the heading of the access test.
2. **How the test works**: each crawler's robots.txt rules are evaluated, then the page is requested with the crawler's published user agent and compared with a normal request. Real AI crawlers also come from known IP ranges, which some firewalls check, so confirm blocks in your CDN logs.
3. **Tested pages**: **Page 1** is always the start page (after redirects); Pages 2-5 are the most-linked indexable pages of the crawl. After each URL you see what a **normal request** got: for example **normal request HTTP 200 · 297 words without JavaScript**. Extra notes appear when they apply: *the crawl's user agent was refused, so a browser user agent was used*, and *requests claiming to be Googlebot are refused too (impostor check)*.
4. **Columns**: **Crawler** (the crawler's robots.txt name), **Operator** (the company) and one column per tested page.
5. **Purpose groups**: the rows are grouped into **Search / answers**, **User-triggered** and **Training**.
6. **Result cells**: what that crawler got on that page. Green **OK 200 · 297 words** means the same answer as a normal request, with the number of words the crawler received (without JavaScript).
7. **Robots.txt-only tokens**: Google-Extended and Applebot-Extended are not separate crawlers; Google and Apple fetch with their normal crawlers and only read these names in robots.txt to decide whether content may be used for AI training. So they are never fetched: the cell shows only whether robots.txt allows them, for example **Allowed · robots.txt token only**.

Hover over a crawler's name to see the exact user agent string used for the test and where it comes from (the vendor's documentation, or server logs when the vendor does not publish one):

![Hovering over OAI-SearchBot shows its user agent and source](images/ai-search-readiness-03-hover-tooltip.png)

### Colours and results

| Colour | Meaning |
|---|---|
| Green | **OK**: same status and content as a normal request. |
| Red | **Blocked** for this crawler: robots.txt disallows it (for a crawler that obeys robots.txt, including the robots.txt-only tokens), or the server or CDN refused it while a normal request worked. |
| Orange | Something to look at, but not counted as a block (redirect, less content, rate limited, inconclusive, impostor check). |
| Grey | Not fetched, but not blocked either: a robots.txt-only token that robots.txt allows, or a crawler that was not tested. |

Every result a cell can show:

| Result | What it means |
|---|---|
| **OK** *status* · *N* **words** | Same answer and content as a normal request. |
| **Redirected** *status* · to *URL* | The crawler was redirected where a normal request got the page. |
| **Less content** *status* · *N words vs M for a normal request* | A 200 answer with less than half the words of a normal request (only judged when the normal page has 50 words or more). |
| **Blocked** *status* · *who* | A 4xx answer (for example 401, 403, 406, 451) where a normal request got 200. *Who* names the CDN or firewall recognised from the response headers (Cloudflare, DataDome, Akamai, Imperva, Sucuri, Vercel, Amazon CloudFront, Fastly) or *the server*. |
| **Challenge** *status* · *type* | A bot challenge or captcha page instead of the content, for example *Cloudflare challenge (cf-mitigated: challenge)*, DataDome, Imperva, HUMAN (PerimeterX), SiteGround, reCAPTCHA or hCaptcha. |
| **Rate limited** 429 | Too many requests. This may be caused by the test's own pace, so it is not reported as a block. |
| **Error** *status* | A 5xx answer, or no response, where a normal request worked. |
| **Inconclusive** | The normal request was refused too, so there is nothing to compare with. |
| **Refused (impostor check)** | The crawler was refused, but so was a request claiming to be Googlebot. The firewall checks that crawlers really come from their vendor's IP addresses, so the real crawler may well get through. Not reported as a block. |
| **Disallowed by robots.txt** | robots.txt disallows this page for this crawler, so it was not fetched. |
| **robots.txt disallows ·** *result* | The crawler was fetched anyway because its vendor says a user-triggered fetch may ignore robots.txt (ChatGPT-User, Perplexity-User, Meta-ExternalFetcher); the result follows. |
| **Allowed / Disallowed · robots.txt token only** | A robots.txt-only token (see 7 above). |
| **Not tested** · *reason* | Not requested, for example **skipped: no response on the start page**. |
| **· noindex for this bot** | Added when the answer served to this crawler carries a `noindex` (meta tag or `X-Robots-Tag`) that a normal request did not get. |

![The legend, the llms.txt note and the start of the quotability table](images/ai-search-readiness-04-legend-and-quotability.png)

1. **Legend** under the matrix: explains **Refused (impostor check)**, **Inconclusive** and **Rate limited (429)**.
2. **llms.txt note**: whether `/llms.txt` was found, for example **/llms.txt: not found (HTTP 404)**. llms.txt is a proposed convention; logs studied so far show AI crawlers rarely request it, so it is listed for information only and does not affect any finding.
3. **Quotable sections per page**: the second part of the window (see below).

If the test did not run for the crawl (it was off, the crawl was stopped, or it was a list-mode crawl), the top part only says **The AI crawler access test did not run for this crawl. It runs after a crawl finishes when "Test AI crawler access" is on in Spider settings.**

## The 18 AI crawlers tested

ShoutingToad keeps one registry of AI crawlers, checked against each vendor's documentation in November 2026.

| Crawler | Operator | Purpose | Notes |
|---|---|---|---|
| OAI-SearchBot | OpenAI | Search / answers | |
| Claude-SearchBot | Anthropic | Search / answers | |
| PerplexityBot | Perplexity | Search / answers | |
| Applebot | Apple | Search / answers | Apple reads Applebot-Extended (below) when Applebot fetches. |
| DuckAssistBot | DuckDuckGo | Search / answers | |
| ChatGPT-User | OpenAI | User-triggered | The vendor says robots.txt may not apply to user requests, so it is fetched even when disallowed. |
| Claude-User | Anthropic | User-triggered | |
| Perplexity-User | Perplexity | User-triggered | May ignore robots.txt (fetched even when disallowed). |
| Meta-ExternalFetcher | Meta | User-triggered | May ignore robots.txt (fetched even when disallowed). |
| MistralAI-User | Mistral AI | User-triggered | |
| GPTBot | OpenAI | Training | |
| ClaudeBot | Anthropic | Training | |
| Google-Extended | Google | Training | robots.txt token only, not fetched. |
| Applebot-Extended | Apple | Training | robots.txt token only, not fetched. |
| CCBot | Common Crawl | Training | |
| Meta-ExternalAgent | Meta | Training | |
| Bytespider | ByteDance | Training | Not documented by ByteDance; user agent as seen in server logs. |
| Amazonbot | Amazon | Training | Amazon also uses it for Alexa answers. |

Vendors raise version numbers in their user agents from time to time. Sites match on the crawler's name, so a test with an older version number still tests the same rules.

## How the fetch test works

After the crawl finishes:

1. **Choosing pages.** While crawling, ShoutingToad counts how many pages link to each internal URL. It tests the **start page** plus the **four most-linked indexable pages** (5 pages at most), so you test the pages that matter most.
2. **The normal request.** Each page is requested with the crawl's own user agent. If that is refused, it tries again with a desktop Chrome user agent, so a site that only blocks unknown crawlers can still be compared.
3. **The impostor control.** Each page is also requested with Googlebot's user agent. No site blocks the real Googlebot on purpose, so if a request that only *claims* to be Googlebot is refused while the normal one works, the firewall must be checking crawlers' IP addresses. In that case refusals of AI crawlers are shown as **Refused (impostor check)** instead of **Blocked**: the real crawler, coming from its vendor's IP range, may well get through.
4. **robots.txt.** For each crawler, the site's robots.txt is evaluated for the page with the crawler's name. A crawler that robots.txt keeps out is not fetched, unless its vendor says user-triggered fetches may ignore robots.txt.
5. **The crawler requests.** Each remaining crawler is requested with its published user agent, and the answer is compared with the normal one (status, challenge pages, redirects, word count, noindex). The start page is tested first; a crawler that got no answer at all there (a firewall that lets requests hang) is not tried again on the other pages.
6. **llms.txt** is requested once, for information.

All this takes roughly `pages × (crawlers fetched + 2) + 1` requests, about 90 for five pages, made with up to 4 at a time and respecting the crawl delay from Spider settings. If the crawl could not load any page because robots.txt keeps out the crawl's own user agent (with **Respect robots.txt** on), the start URL is listed but not requested, and only robots.txt is evaluated.

### robots.txt blocks versus firewall blocks

| | robots.txt block | Firewall / CDN block |
|---|---|---|
| Where it is set | The `robots.txt` file. | CDN, WAF or bot-protection settings, or the server. |
| Who sees it | Everyone (the file is public), so the policy is explicit. | Nobody, until someone tests. |
| What the crawler gets | It does not request the page (if it obeys robots.txt). | It requests the page and gets 403, a challenge page, an error or nothing. |
| In ShoutingToad | **Disallowed by robots.txt** | **Blocked**, **Challenge** or **Error** (or **Refused (impostor check)** when the firewall verifies IP addresses) |

**Good to know:** the test uses the crawlers' published user agents from your computer's IP address. A firewall that verifies the real crawlers' IP ranges can treat the real crawler differently, in either direction. Confirm any block in your CDN or firewall logs before you change settings.

## Part 2: Quotable sections per page

AI answers quote **passages**, not whole pages. A passage is easy to quote when it stands alone: it starts with a direct answer, names its subject instead of saying "it", is not too long, and contains concrete facts.

ShoutingToad scores every indexable page while crawling (no extra requests):

- It takes the **main content**: the `<main>` element (or `role="main"`), else `<article>`, else the body without its `<header>`. Navigation, footers, asides, forms, buttons, dialogs, scripts and similar are skipped.
- It splits that content at headings (H1-H6). Each heading and the text after it is a **section**. Sections under **40 words** (cards, teasers, labels) are not scored.
- A section **stands alone** when none of these problems apply:

| Problem (as shown in **Why**) | Rule |
|---|---|
| **over 300 words** | The section is longer than 300 words, so an answer engine has to cut it. Split it with subheadings. |
| **opens with this/it/they** | The first sentence starts with a word like *this, that, these, it, its, they, their, he, she, such, also, however, moreover*. Quoted alone, the reader does not know what it refers to. |
| **first sentence does not answer the heading directly** | The heading asks a question (ends with `?` or starts with *what, how, why, when, where, who, which, can, does, do, is, are, should, will*) and the first sentence does not share a significant word with it, or the first sentence is longer than 40 words. |
| **no numbers or names** | No digit and no capitalised word (other than at the start of a sentence) anywhere in the section. |

![The Quotable, Weakest section and Why columns](images/ai-search-readiness-05-quotability-columns.png)

The table lists up to 1,000 pages, **weakest first** (lowest share of standalone sections, then pages with more sections):

| Column | What it shows |
|---|---|
| **URL** | The page. |
| **1. Quotable** | *standalone sections* **of** *scored sections*, for example **0 of 1**. Grey (neutral) when the page has fewer than 3 scored sections, because the finding only applies from 3 sections; otherwise orange when fewer than half stand alone and green when at least half do. |
| **2. Weakest section** | The heading of the first section that has a problem (first 80 characters). |
| **3. Why** | The problems of that section. |

The table is wide; use the horizontal scroll bar at the bottom of the window to reach the right-hand columns. If no indexable page has a headed section of 40 words or more, the part says **No indexable page has headed sections of 40 words or more.**

On the books demo site every book page has one scored section, **Product Description**, and the reasons vary: some descriptions are over 300 words, some open with "This", and so on. A page only becomes a finding (**Few Self-Contained Sections**) when it has 3 or more scored sections, so these single-section pages are shown in grey and are not reported as findings.

## The AI Search checks

The access test and quotability scoring feed the **AI Search** category in the [Issues panel](Issues-Panel). The access checks only apply to the tested pages (the training check only to the start page). On the books crawl all nine show 0; here they are with **All checks** on:

![The nine AI Search checks](images/ai-search-readiness-06-checks.png)

| Check | Type / priority | What it means | What to do |
|---|---|---|---|
| **AI Search Crawler Blocked by Firewall or CDN** (`ai.search_bot_firewall_blocked`) | Issue, High | robots.txt allows an AI search crawler, but the server or CDN refused it (4xx/5xx, challenge or captcha) while a normal request got the page. It cannot show or cite the page. Usually a bot-protection setting rather than a deliberate choice. | In the CDN or firewall, allow (or verify by IP and allow) the AI search crawlers you want to appear in. If you do not want them, disallow them in robots.txt so the policy is explicit. |
| **AI Search Crawler Disallowed in Robots.txt** (`ai.search_bot_robots_blocked`) | Issue, Medium | robots.txt disallows the page for an AI search crawler, so it will not be cited or linked there. | Remove the Disallow for these user agents (or add an Allow group). Block training crawlers separately if that is your policy. |
| **AI User-Triggered Fetcher Blocked** (`ai.user_fetcher_blocked`) | Warning, Medium | A user-triggered fetcher (ChatGPT-User, Claude-User, Perplexity-User…) was refused by the server or CDN, or is disallowed by robots.txt for a vendor that obeys it. People who paste your link into an assistant get an answer without your content. | Allow these user agents in your CDN or firewall, and in robots.txt unless you mean to keep assistants away. |
| **AI Training Crawler Blocked by Firewall but Allowed in Robots.txt** (`ai.training_bot_firewall_only`) | Warning, Low | A training crawler is refused by the server or CDN while robots.txt allows it. Blocking is valid, but the two signals disagree: crawlers that respect robots.txt keep trying and getting errors. | Decide on a policy: to block training, also disallow these user agents in robots.txt; to allow it, relax the firewall rule. |
| **AI Crawler Gets Much Less Content** (`ai.different_content`) | Warning, Medium | With an AI crawler's user agent the page answered 200 but with less than half the words of a normal request: bot-specific rendering, a consent or paywall layer shown only to bots, or a misconfigured cache. | Serve AI crawlers the same main content as visitors (or decide deliberately what they may see), then test again. |
| **Noindex for a Specific AI Crawler** (`ai.bot_noindex`) | Warning, Medium | A robots meta tag or `X-Robots-Tag` header names an AI crawler with `noindex` (for example `<meta name="GPTBot" content="noindex">` or `X-Robots-Tag: PerplexityBot: noindex`), or the crawler was served a noindex a normal request did not get. Not every AI vendor documents support for this. | Remove it if you want the page in that AI product; keep it if exclusion is intended. |
| **Content Invisible to AI Crawlers Without JavaScript** (`ai.js_only_content`) | Warning, Medium | The raw HTML has fewer than 50 words but loads heavy scripts, so the content probably only appears after JavaScript runs, and most AI crawlers see an almost empty page. Works without rendering. | Server-render or pre-render the main content. Confirm with [JavaScript rendering](JavaScript-Rendering). |
| **Few Self-Contained Sections** (`ai.low_quotability`) | Opportunity, Low | Fewer than half of the page's scored sections (and at least 3 sections) stand alone. | Put a short, direct answer that names the topic in the first sentence after each heading, replace opening pronouns with the noun, add specifics, and split very long sections. |
| **All AI Training Crawlers Blocked** (`ai.training_all_blocked`) | Opportunity, Low | Every training crawler (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Meta-ExternalAgent, Bytespider, Amazonbot) is disallowed or refused on the start page. A policy choice, not an error. It does not remove you from AI search answers. | No action needed if intended. Check that AI search crawlers are still allowed. |

## In the HTML report and ai_bots.csv

The [HTML audit report](HTML-Audit-Report) has an **AI search readiness** section with the same explanation, the list of tested pages, the crawler × page table (blocked cells in red, OK in green), the legend and the llms.txt note. When the test did not run it says **The AI crawler access test was not run for this crawl.**

![The AI search readiness section of the HTML report for the books crawl](images/ai-search-readiness-08-html-report-section.png)

**ai_bots.csv** is written by **Export → Everything to a folder…** in the app and by every [command line](Command-Line) crawl. It has one row per crawler and tested page (18 crawlers × 5 pages = 90 rows for the books crawl). The command line also prints a one-line summary:

```
AI crawlers: 10 of 10 search and user-triggered bots can fetch the start page. Training bots blocked: 0 of 8
```

When crawlers are blocked the line adds `; blocked:` with each crawler and the reason, and crawlers that could not be judged from your connection are counted as untestable.

| ai_bots.csv column | What it contains |
|---|---|
| **Crawler** | The crawler's robots.txt name, for example `OAI-SearchBot`. |
| **Operator** | The company, for example `OpenAI`. |
| **Purpose** | `Search / answers`, `User-triggered` or `Training`. |
| **URL** | The tested page. |
| **Robots.txt** | `Allowed` or `Disallowed` for this crawler and page. |
| **Result** | The same text as the matrix cell, for example `OK 200 · 297 words` or `Allowed · robots.txt token only`. |
| **Status** | HTTP status the crawler got (empty when not fetched). |
| **Detail** | Who refused it, the challenge type, the redirect target or the error. |
| **Words (crawler)** | Words in the answer the crawler got, without JavaScript (empty when not fetched). |
| **Words (normal request)** | Words a normal request got. |
| **Noindex for crawler** | `Yes` when the crawler was served a noindex the normal request did not get. |

Real rows from the books crawl:

```
Crawler,Operator,Purpose,URL,Robots.txt,Result,Status,Detail,Words (crawler),Words (normal request),Noindex for crawler
OAI-SearchBot,OpenAI,Search / answers,https://books.toscrape.com/,Allowed,OK 200 · 297 words,200,,297,297,
ChatGPT-User,OpenAI,User-triggered,https://books.toscrape.com/,Allowed,OK 200 · 297 words,200,,297,297,
Google-Extended,Google,Training,https://books.toscrape.com/,Allowed,Allowed · robots.txt token only,,,,297,
```

| Command-line option | What it does |
|---|---|
| `--no-ai-bots` | Skip the AI crawler access test after the crawl. ai_bots.csv then only has its header row. |

## Practical advice

- **Allow the search and user-triggered crawlers** if you want to be found and cited in AI answers. They work like search engine crawlers: they bring visibility and, in many products, a link to your page.
- **Decide on training crawlers deliberately.** Blocking GPTBot, ClaudeBot, CCBot, Google-Extended and the others keeps your content out of future model training, and does not affect AI search crawlers. Allowing them is also a valid choice. Put the decision in robots.txt, for example:

  ```
  User-agent: GPTBot
  User-agent: ClaudeBot
  User-agent: CCBot
  User-agent: Google-Extended
  User-agent: Applebot-Extended
  Disallow: /
  ```

- **Make the firewall agree with robots.txt.** If your CDN has a "block AI bots" switch, check what it blocks; many block search crawlers too. Prefer robots.txt for policy and the firewall for abuse.
- **Serve content in the HTML.** Most AI crawlers do not run JavaScript. Check **Content Invisible to AI Crawlers Without JavaScript**, and use [JavaScript rendering](JavaScript-Rendering) to compare raw and rendered pages.
- **Write quotable sections**: a question or clear topic as the heading, a direct one-sentence answer that names the subject, specific facts, and sections under 300 words.
- **Re-test after changes.** Re-crawl, or [compare crawls](Comparing-Crawls) to confirm a block is gone.

## Next steps

- [JavaScript rendering](JavaScript-Rendering) · [Spider settings](Spider-Settings) · [HTML audit report](HTML-Audit-Report)
- [Command line](Command-Line) · [Checks reference](Checks-Reference)
