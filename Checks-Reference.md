This page lists **every one of the 484 built-in checks** in ShoutingToad SEO Spider: what each one means and how to fix it. The ShoutingToad SEO Spider is a website crawler that audits your site for over 300 SEO issues to help improve both SEO, and UX and more; this is the full list behind that promise, in 30 categories.

The tables below are generated from the app itself (`shouting-toad checks`), so names, types, priorities, descriptions and fixes are exactly what you see in the app, the reports and the CSV exports.

## Types: Issue, Warning, Opportunity

Every check has one of three types. The type tells you how sure the app is that something is wrong:

| Type | Colour in the app | Meaning | Example |
| --- | --- | --- | --- |
| **Issue** | red | Something is broken or clearly wrong and should be fixed. | A page links to a 404, two pages have the same title, a canonical points to a redirect. |
| **Warning** | orange | Probably a problem, but it depends on the site. Review it. | A page is more than five clicks deep, a security header is missing. |
| **Opportunity** | blue | Not an error, but fixing it is an improvement. | A title is longer than 60 characters, a page has no Open Graph image. |

## Priorities: High, Medium, Low

The priority tells you how much a check matters for search visibility and visitors, so you can decide what to fix first:

| Priority | Meaning |
| --- | --- |
| **High** | Big impact: can stop pages from being crawled, indexed or ranked, or breaks the site for visitors. Fix these first. |
| **Medium** | Clear impact on rankings, click-through or usability. |
| **Low** | Small impact, or good practice. Fix when you have time. |

Type and priority together set how much a check weighs in the [health score](Overview-Dashboard): an Issue with High priority weighs the most, an Opportunity the least, and a check that affects many of your pages weighs more than one that affects a few. On the command line, `--fail-on high|medium|low` fails a CI run on **Issues** at that priority or above (see [Command line](Command-Line) and [CI and GitHub Actions](CI-and-GitHub-Actions)).

## Check ids

Each check has a stable id such as `titles.duplicate` or `canonicals.multiple`, shown in code font in the tables below. You use ids:

- with `--fail-on-check <id>` on the command line, to fail a run when one particular check is triggered;
- in the **Issue ID** column of `issues.csv`, `issue_urls.csv` and the comparison CSVs;
- in the **All checks** dialog (the search box also matches ids).

`shouting-toad checks` prints all built-in checks as CSV, with the columns Issue ID, Category, Issue, Type, Priority, Description and How To Fix:

```
$ shouting-toad checks
Issue ID,Category,Issue,Type,Priority,Description,How To Fix
response.internal_blocked_robots,Response Codes,Internal Blocked by Robots.txt,Warning,High,"Internal URLs that robots.txt disallows. ...",Check the URLs should really be blocked. ...
...
```

## Browse the checks in the app

You don't need this page open to look up a check: the app has the same list built in.

1. Click **Help → All 484 checks…** (or **Browse all checks…** on the welcome screen when no crawl is open).

   ![The Help menu with "All 474 checks…" highlighted](images/checks-reference-01-help-menu.png)

2. The **All 484 checks** window opens.

   ![The All checks dialog](images/checks-reference-02-all-checks-dialog.png)

   1. **Search checks**: type part of a check name, category or id.
   2. The number of categories.
   3. The list of checks as "Category: Check name", with a coloured dot for the type (red Issue, orange Warning, blue Opportunity), in the same order as on this page.
   4. The detail area. Until you pick a check it says **Select a check to see what it looks for and how to fix it.**

3. Type in the search box, then click a check to read about it. Here `canonical` finds every canonical-related check, including some in other categories (Pagination, Directives, Sitemaps):

   ![Searching for "canonical" and selecting "Multiple (Same URL)"](images/checks-reference-03-search-and-details.png)

   1. The check name.
   2. Its type and priority badges.
   3. Its category.
   4. Its id (for `--fail-on-check` and the CSV files).
   5. What it looks for and why it matters.
   6. **How to fix**.

The window title and count include [rule pack](Rule-Packs) checks when packs are loaded: with the four starter packs it says **All 516 checks** and **31 categories**, and pack rules can be searched by their id (for example `local-seo`). Pack rules are not listed on this page; see [Rule packs](Rule-Packs#the-starter-packs-and-every-rule-in-them) for the starter packs' rules.

To see which checks found something on *your* site, use the [Issues panel](Issues-Panel) (tick **All checks** there to also list checks that passed).

## Good to know

- A check only reports URLs it applies to. Most page checks look at internal HTML pages that returned 200; link checks look at the links between pages; resource checks look at images, CSS and JavaScript.
- Some checks depend on a feature being switched on. They are noted at the top of their category: Rendering (and three Accessibility checks) need [JavaScript rendering](JavaScript-Rendering), Core Web Vitals need a [CrUX API key](Core-Web-Vitals), and most AI Search checks use the [AI crawler access test](AI-Search-Readiness).
- If you think a check is wrong on your site (a false positive), please report it with the URL and what you expected on [GitHub issues](https://github.com/NDcompany/ShoutingToad/issues). See [Troubleshooting and FAQ](Troubleshooting-and-FAQ#a-check-reports-something-that-is-not-a-problem-false-positives).

## Category index

484 checks in 30 categories: 151 Issues, 230 Warnings, 103 Opportunities.

| Category | Checks | Issues | Warnings | Opportunities |
| --- | ---: | ---: | ---: | ---: |
| [Response Codes](#response-codes) | 59 | 18 | 41 | 0 |
| [Redirects](#redirects) | 13 | 8 | 5 | 0 |
| [Security](#security) | 25 | 5 | 17 | 3 |
| [URL](#url) | 19 | 0 | 15 | 4 |
| [Page Titles](#page-titles) | 17 | 6 | 5 | 6 |
| [Meta Description](#meta-description) | 14 | 3 | 3 | 8 |
| [Meta Keywords](#meta-keywords) | 3 | 0 | 1 | 2 |
| [H1](#h1) | 7 | 2 | 3 | 2 |
| [H2](#h2) | 5 | 0 | 3 | 2 |
| [Headings](#headings) | 4 | 0 | 4 | 0 |
| [Content](#content) | 10 | 4 | 2 | 4 |
| [Images](#images) | 17 | 2 | 6 | 9 |
| [Canonicals](#canonicals) | 18 | 10 | 8 | 0 |
| [Pagination](#pagination) | 6 | 2 | 4 | 0 |
| [Directives](#directives) | 17 | 2 | 15 | 0 |
| [Robots.txt](#robotstxt) | 11 | 3 | 7 | 1 |
| [Sitemaps](#sitemaps) | 18 | 8 | 8 | 2 |
| [Hreflang](#hreflang) | 13 | 8 | 4 | 1 |
| [Structured Data](#structured-data) | 69 | 42 | 5 | 22 |
| [Social](#social) | 13 | 0 | 6 | 7 |
| [Links](#links) | 22 | 2 | 16 | 4 |
| [Resources](#resources) | 11 | 2 | 4 | 5 |
| [Performance](#performance) | 21 | 2 | 5 | 14 |
| [Mobile](#mobile) | 10 | 4 | 4 | 2 |
| [Accessibility](#accessibility) | 17 | 3 | 12 | 2 |
| [Validation](#validation) | 12 | 3 | 8 | 1 |
| [AMP](#amp) | 3 | 2 | 1 | 0 |
| [AI Search](#ai-search) | 9 | 2 | 5 | 2 |
| [Rendering](#rendering) | 9 | 2 | 7 | 0 |
| [Core Web Vitals](#core-web-vitals) | 12 | 6 | 6 | 0 |

## Response Codes

59 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Internal Blocked by Robots.txt**<br>`response.internal_blocked_robots` | Warning | High | Internal URLs that robots.txt disallows. Search engines cannot crawl them, so their content and links are invisible. | Check the URLs should really be blocked. Use noindex instead of robots.txt when the goal is to keep pages out of the index. |
| **Internal Blocked Resource**<br>`response.internal_blocked_resource` | Warning | Medium | Images, CSS or JavaScript files disallowed by robots.txt. Search engines cannot render the page the way visitors see it. | Allow crawling of CSS, JavaScript and image paths in robots.txt. |
| **Rate Limited, Not Checked**<br>`response.rate_limited_not_checked` | Warning | Medium | The server kept answering 429 Too Many Requests, even after waiting for its Retry-After and a retry pass at the end. These URLs were not checked; they are not broken. | Crawl again later or more slowly (--delay, fewer --threads), or ask the site owner to allow the crawler. |
| **Blocked by a Bot Check**<br>`response.bot_check` | Warning | Medium | A bot protection service (for example a Cloudflare challenge or Shopify's "Verifying your connection" page) answered instead of the page. Visitors usually get through; crawlers do not. ShoutingToad never tries to get past it, so these URLs were not checked. | Ask the site owner to allow the ShoutingToad user agent, or for a Shopify store use the Shopify Admin API with the owner's consent. |
| **Failed on Our Side, Not Checked**<br>`response.local_failure_not_checked` | Warning | Medium | The computer running the crawl could not send the request or look up the host name, even after a second try at the end. These URLs were not checked; they are not reported as broken. | Check the internet connection and DNS of the computer running ShoutingToad, then crawl again. If only one host keeps failing, its own name servers may be at fault. |
| **Internal No Response: Timeout**<br>`response.internal_no_response_timeout` | Issue | High | The server did not respond within the timeout. | Check the server is up and reachable, and that DNS and certificates are valid. |
| **Internal No Response: Connection Failed**<br>`response.internal_no_response_connect` | Issue | High | The host could not be reached (DNS failure, refused connection or network error). | Check the server is up and reachable, and that DNS and certificates are valid. |
| **Internal No Response: SSL/TLS Error**<br>`response.internal_no_response_tls` | Issue | High | The secure connection failed, often because of an invalid, expired or mismatched certificate. | Check the server is up and reachable, and that DNS and certificates are valid. |
| **Internal No Response: Other Error**<br>`response.internal_no_response_other` | Issue | High | The request failed for another reason before a response arrived. | Check the server is up and reachable, and that DNS and certificates are valid. |
| **Internal 301 Moved Permanently**<br>`response.internal_301` | Warning | Low | Permanent redirects. Links pointing at them waste crawl budget and add latency. | Update links to point straight at the final URL. |
| **Internal 302 Found (Temporary Redirect)**<br>`response.internal_302` | Warning | Medium | Temporary redirects. Search engines may keep the old URL indexed. | Use a 301 or 308 if the move is permanent, and update links to the final URL. |
| **Internal 303 See Other**<br>`response.internal_303` | Warning | Medium | 303 redirects are meant for form responses, not for page moves. | Use a 301 for permanent moves and link straight to the destination. |
| **Internal 307 Temporary Redirect**<br>`response.internal_307` | Warning | Medium | Temporary redirects that keep the request method. Search engines may keep the old URL indexed. | Use a 308 or 301 if the move is permanent, and update links. |
| **Internal 308 Permanent Redirect**<br>`response.internal_308` | Warning | Low | Permanent redirects. Links pointing at them waste crawl budget and add latency. | Update links to point straight at the final URL. |
| **Internal 400 Bad Request**<br>`response.internal_400` | Issue | High | The server rejected the request as malformed, often a broken URL or bad encoding. | Fix the URL that links here or the server routing that rejects it. |
| **Internal 401 Unauthorized**<br>`response.internal_401` | Warning | Medium | The URL needs authentication. Search engines cannot see it. | Remove links to protected URLs from public pages, or make the content public if it should rank. |
| **Internal 403 Forbidden**<br>`response.internal_403` | Issue | High | The server refuses to serve the URL. Firewalls and bot protection often cause this. | Allow the URL, or remove links to it. Check firewall rules are not blocking crawlers. |
| **Internal 404 Not Found**<br>`response.internal_404` | Issue | High | Broken URLs. Visitors hit a dead end and link equity is lost. | Restore the page, 301-redirect it to the closest relevant page, or remove links to it. |
| **Internal 405 Method Not Allowed**<br>`response.internal_405` | Issue | Medium | The server does not accept GET for this URL. | Configure the server to answer GET requests, or remove the link. |
| **Internal 406 Not Acceptable**<br>`response.internal_406` | Issue | Medium | The server refused based on request headers, often an aggressive firewall. | Relax content negotiation or firewall rules so normal browsers and bots receive the page. |
| **Internal 408 Request Timeout**<br>`response.internal_408` | Issue | Medium | The server timed out waiting for the request. | Investigate server capacity and timeouts. |
| **Internal 410 Gone**<br>`response.internal_410` | Issue | Medium | The URL was deliberately removed, but links still point at it. | Remove or update the links pointing to removed URLs. |
| **Internal 429 Too Many Requests**<br>`response.internal_429` | Warning | High | The server is rate limiting. Search engine crawlers get throttled the same way. | Raise rate limits for verified crawlers, or slow this crawl with a crawl delay. |
| **Internal 451 Unavailable For Legal Reasons**<br>`response.internal_451` | Warning | Medium | The URL is blocked for legal reasons. | Make sure this is intended and remove internal links if so. |
| **Internal 500 Internal Server Error**<br>`response.internal_500` | Issue | High | The server crashed producing the page. | Check server logs and fix the application error. |
| **Internal 503 Service Unavailable**<br>`response.internal_503` | Issue | High | The server is overloaded or in maintenance. Long-running 503s get pages dropped. | Restore capacity; only use 503 briefly during maintenance. |
| **Internal 501 Not Implemented**<br>`response.internal_501` | Issue | High | The server does not support the request method. | Check the server, proxy and CDN configuration and logs. |
| **Internal 502 Bad Gateway**<br>`response.internal_502` | Issue | High | A proxy or CDN got an invalid response from the origin server. | Check the server, proxy and CDN configuration and logs. |
| **Internal 504 Gateway Timeout**<br>`response.internal_504` | Issue | High | A proxy or CDN timed out waiting for the origin server. | Check the server, proxy and CDN configuration and logs. |
| **Internal Other Redirection (3xx)**<br>`response.internal_other_3xx` | Warning | Medium | Uncommon 3xx responses (300, 304, 305, 306) that browsers and crawlers handle inconsistently. | Return 200 for the content or a 301 to the final URL. |
| **Internal Other Client Error (4xx)**<br>`response.internal_other_4xx` | Issue | Medium | Less common 4xx responses that stop the page being served. | Fix the URL or remove links to it. |
| **Internal Other Server Error (5xx)**<br>`response.internal_other_5xx` | Issue | High | Less common 5xx server errors. | Check server logs and fix the error. |
| **External No Response: Timeout**<br>`response.external_no_response_timeout` | Warning | Medium | The server did not respond within the timeout. | Check the external site; update or remove the link if it stays unreachable. |
| **External No Response: Connection Failed**<br>`response.external_no_response_connect` | Warning | Medium | The host could not be reached (DNS failure, refused connection or network error). | Check the external site; update or remove the link if it stays unreachable. |
| **External No Response: SSL/TLS Error**<br>`response.external_no_response_tls` | Warning | Medium | The secure connection failed, often because of an invalid, expired or mismatched certificate. | Check the external site; update or remove the link if it stays unreachable. |
| **External No Response: Other Error**<br>`response.external_no_response_other` | Warning | Medium | The request failed for another reason before a response arrived. | Check the external site; update or remove the link if it stays unreachable. |
| **External 301 Moved Permanently**<br>`response.external_301` | Warning | Low | Permanent redirects. Links pointing at them waste crawl budget and add latency. | Update links to point straight at the final URL. |
| **External 302 Found (Temporary Redirect)**<br>`response.external_302` | Warning | Low | Temporary redirects. Search engines may keep the old URL indexed. | Use a 301 or 308 if the move is permanent, and update links to the final URL. |
| **External 303 See Other**<br>`response.external_303` | Warning | Low | 303 redirects are meant for form responses, not for page moves. | Use a 301 for permanent moves and link straight to the destination. |
| **External 307 Temporary Redirect**<br>`response.external_307` | Warning | Low | Temporary redirects that keep the request method. Search engines may keep the old URL indexed. | Use a 308 or 301 if the move is permanent, and update links. |
| **External 308 Permanent Redirect**<br>`response.external_308` | Warning | Low | Permanent redirects. Links pointing at them waste crawl budget and add latency. | Update links to point straight at the final URL. |
| **External 400 Bad Request**<br>`response.external_400` | Warning | Medium | The server rejected the request as malformed, often a broken URL or bad encoding. | Fix the URL that links here or the server routing that rejects it. |
| **External 401 Unauthorized**<br>`response.external_401` | Warning | Low | The URL needs authentication. Search engines cannot see it. | Remove links to protected URLs from public pages, or make the content public if it should rank. |
| **External 403 Forbidden**<br>`response.external_403` | Warning | Medium | The server refuses to serve the URL. Firewalls and bot protection often cause this. | Allow the URL, or remove links to it. Check firewall rules are not blocking crawlers. |
| **External 404 Not Found**<br>`response.external_404` | Warning | Medium | Broken URLs. Visitors hit a dead end and link equity is lost. | Restore the page, 301-redirect it to the closest relevant page, or remove links to it. |
| **External 405 Method Not Allowed**<br>`response.external_405` | Warning | Low | The server does not accept GET for this URL. | Configure the server to answer GET requests, or remove the link. |
| **External 406 Not Acceptable**<br>`response.external_406` | Warning | Low | The server refused based on request headers, often an aggressive firewall. | Relax content negotiation or firewall rules so normal browsers and bots receive the page. |
| **External 408 Request Timeout**<br>`response.external_408` | Warning | Low | The server timed out waiting for the request. | Investigate server capacity and timeouts. |
| **External 410 Gone**<br>`response.external_410` | Warning | Low | The URL was deliberately removed, but links still point at it. | Remove or update the links pointing to removed URLs. |
| **External 429 Too Many Requests**<br>`response.external_429` | Warning | Medium | The server is rate limiting. Search engine crawlers get throttled the same way. | Raise rate limits for verified crawlers, or slow this crawl with a crawl delay. |
| **External 451 Unavailable For Legal Reasons**<br>`response.external_451` | Warning | Low | The URL is blocked for legal reasons. | Make sure this is intended and remove internal links if so. |
| **External 500 Internal Server Error**<br>`response.external_500` | Warning | Medium | The server crashed producing the page. | Check server logs and fix the application error. |
| **External 503 Service Unavailable**<br>`response.external_503` | Warning | Medium | The server is overloaded or in maintenance. Long-running 503s get pages dropped. | Restore capacity; only use 503 briefly during maintenance. |
| **External 501 Not Implemented**<br>`response.external_501` | Warning | Medium | The server does not support the request method. | Check the server, proxy and CDN configuration and logs. |
| **External 502 Bad Gateway**<br>`response.external_502` | Warning | Medium | A proxy or CDN got an invalid response from the origin server. | Check the server, proxy and CDN configuration and logs. |
| **External 504 Gateway Timeout**<br>`response.external_504` | Warning | Medium | A proxy or CDN timed out waiting for the origin server. | Check the server, proxy and CDN configuration and logs. |
| **External Other Redirection (3xx)**<br>`response.external_other_3xx` | Warning | Low | Uncommon 3xx responses (300, 304, 305, 306) that browsers and crawlers handle inconsistently. | Return 200 for the content or a 301 to the final URL. |
| **External Other Client Error (4xx)**<br>`response.external_other_4xx` | Warning | Low | Less common 4xx responses that stop the page being served. | Fix the URL or remove links to it. |
| **External Other Server Error (5xx)**<br>`response.external_other_5xx` | Warning | Medium | Less common 5xx server errors. | Check server logs and fix the error. |

[Back to the category index](#category-index)

## Redirects

13 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Redirect Chain**<br>`redirects.chain` | Issue | Medium | The URL redirects more than once before reaching its destination. Every hop adds latency and loses crawl efficiency. | Point the first redirect straight at the final URL and update links. |
| **Redirect Chain Over 5 Hops**<br>`redirects.chain_too_long` | Issue | High | Googlebot stops following after about 10 hops and may give up sooner. Long chains risk the destination never being indexed. | Collapse the chain into a single redirect. |
| **Redirect Loop**<br>`redirects.loop` | Issue | High | The redirects lead back to a URL already in the chain, so the page never loads. | Fix the redirect rules so they end at a URL that returns 200. |
| **Redirect to Client Error (4xx)**<br>`redirects.to_4xx` | Issue | High | The redirect ends at a broken URL. | Redirect to a live, relevant page instead. |
| **Redirect to Server Error (5xx)**<br>`redirects.to_5xx` | Issue | High | The redirect ends at a URL that returns a server error. | Fix the destination or redirect elsewhere. |
| **Redirect to No Response**<br>`redirects.to_no_response` | Issue | High | The redirect ends at a URL that did not respond. | Point the redirect at a working URL. |
| **Redirect to Non-Indexable Page**<br>`redirects.to_non_indexable` | Warning | Medium | The redirect ends at a noindex or canonicalised page, so link value flows to a page that will not rank. | Redirect to the indexable version of the content. |
| **Redirect to External Domain**<br>`redirects.external` | Warning | Low | Internal URLs that redirect to another domain. Sometimes intended, but often a leftover from a migration or a hijacked link. | Confirm each off-site redirect is intended. |
| **HTTPS to HTTP Redirect**<br>`redirects.https_to_http` | Issue | High | A secure URL redirects to an insecure one. Browsers warn, and the signal undermines HTTPS. | Redirect to the HTTPS version of the destination. |
| **Redirect Without Location Header**<br>`redirects.missing_location` | Issue | High | A 3xx response has no Location header, so there is nowhere to go. | Send a Location header with the destination URL. |
| **Meta Refresh Redirect**<br>`redirects.meta_refresh` | Warning | Medium | The page redirects with &lt;meta http-equiv="refresh"&gt;. It is slower, worse for accessibility, and a weaker signal than a server redirect. | Replace it with a 301 server-side redirect. |
| **Meta Refresh Page Reload**<br>`redirects.meta_refresh_reload` | Warning | Low | The page reloads itself on a timer, which disorients screen-reader users and wastes resources. | Remove the auto-refresh, or use JavaScript updates for live content. |
| **JavaScript Redirect**<br>`redirects.javascript` | Warning | Medium | Inline script changes window.location. Search engines only see it after rendering, and may not pass signals reliably. | Use a server-side 301 redirect instead. |

[Back to the category index](#category-index)

## Security

25 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **HTTP URLs**<br>`security.http_url` | Issue | High | Internal pages served without encryption. Browsers flag them as not secure, and HTTPS is a ranking signal. | Serve the site over HTTPS and 301-redirect every HTTP URL. |
| **Mixed Content**<br>`security.mixed_content` | Issue | High | HTTPS pages that load images, scripts, stylesheets or iframes over HTTP. Browsers block or warn about them. | Load every resource over HTTPS. |
| **Form Submits Over HTTP**<br>`security.form_http_action` | Issue | High | A form sends its data to an http:// URL, exposing what visitors type. | Point form actions at HTTPS URLs. |
| **Password Field on HTTP Page**<br>`security.password_on_http` | Issue | High | A password input on an unencrypted page. Browsers show a not-secure warning. | Serve login pages over HTTPS only. |
| **Missing HSTS Header**<br>`security.missing_hsts` | Warning | Medium | No Strict-Transport-Security header, so browsers may still try HTTP first and allow downgrade attacks. | Send Strict-Transport-Security: max-age=31536000; includeSubDomains. |
| **HSTS Max-Age Under One Year**<br>`security.hsts_short` | Warning | Low | The HSTS max-age is shorter than the 31536000 seconds needed for preload lists. | Raise max-age to at least 31536000. |
| **HSTS Without includeSubDomains**<br>`security.hsts_no_subdomains` | Opportunity | Low | HSTS does not cover subdomains, so they can still be reached over HTTP. | Add includeSubDomains once every subdomain supports HTTPS. |
| **Missing Content-Security-Policy**<br>`security.missing_csp` | Warning | Low | No Content-Security-Policy, as a header or a meta tag, to limit which scripts and resources may run. It is a key defence against XSS. | Add a Content-Security-Policy header, starting in report-only mode. |
| **CSP Allows unsafe-inline**<br>`security.csp_unsafe_inline` | Warning | Low | The policy permits inline scripts, which removes most of its XSS protection. | Use nonces or hashes instead of 'unsafe-inline'. |
| **CSP Allows unsafe-eval**<br>`security.csp_unsafe_eval` | Warning | Low | The policy permits eval(), which lets injected strings run as code. | Remove 'unsafe-eval' and the code that depends on it. |
| **Missing X-Content-Type-Options**<br>`security.missing_nosniff` | Warning | Low | Without X-Content-Type-Options: nosniff, browsers may guess content types and run files as scripts. | Send X-Content-Type-Options: nosniff. |
| **Missing Clickjacking Protection**<br>`security.missing_frame_protection` | Warning | Low | Neither X-Frame-Options nor a CSP frame-ancestors rule stops other sites framing this page. | Send X-Frame-Options: SAMEORIGIN or a frame-ancestors directive. |
| **Missing Referrer-Policy**<br>`security.missing_referrer_policy` | Warning | Low | No Referrer-Policy header to control how much of the URL leaks to other sites. | Send Referrer-Policy: strict-origin-when-cross-origin. |
| **Unsafe Referrer-Policy**<br>`security.unsafe_referrer_policy` | Warning | Low | Referrer-Policy: unsafe-url leaks full URLs, including query strings, to every site linked from the page. | Use strict-origin-when-cross-origin instead. |
| **Missing Permissions-Policy**<br>`security.missing_permissions_policy` | Opportunity | Low | No Permissions-Policy header to disable browser features (camera, geolocation and so on) the site does not use. | Send a Permissions-Policy that turns off unused features. |
| **Missing Cross-Origin-Opener-Policy**<br>`security.missing_coop` | Opportunity | Low | Without COOP, pages opened from other origins can keep a handle on this window. | Send Cross-Origin-Opener-Policy: same-origin where possible. |
| **Unsafe Cross-Origin Links**<br>`security.unsafe_cross_origin_links` | Warning | Low | External links open in a new tab without rel="noopener". Older browsers let the opened page control this one. | Add rel="noopener" (or noreferrer) to target="_blank" links. |
| **Protocol-Relative Links**<br>`security.protocol_relative_links` | Warning | Low | Links that start with //. On HTTP pages they load over HTTP, and they are an outdated pattern. | Use explicit https:// URLs. |
| **Server Header Reveals Version**<br>`security.server_version` | Warning | Low | The Server header names software and version, which helps attackers find known exploits. | Remove version numbers from the Server header. |
| **X-Powered-By Header Present**<br>`security.powered_by` | Warning | Low | The X-Powered-By header reveals the technology stack. | Remove the X-Powered-By header. |
| **Cookie Without Secure Flag**<br>`security.cookie_not_secure` | Warning | Medium | Cookies set on HTTPS pages without the Secure flag can be sent over plain HTTP. | Add the Secure attribute to every cookie. |
| **Cookie Without HttpOnly Flag**<br>`security.cookie_not_httponly` | Warning | Low | Cookies readable from JavaScript can be stolen through XSS. | Add HttpOnly to cookies that scripts do not need. |
| **Cookie Without SameSite**<br>`security.cookie_no_samesite` | Warning | Low | Cookies without a SameSite attribute are more exposed to cross-site request forgery. | Set SameSite=Lax (or Strict) on cookies. |
| **HTTP Version Not Redirected to HTTPS**<br>`security.http_not_redirected` | Issue | High | The http:// version of the site answers without redirecting to https://, creating duplicate, insecure copies. | 301-redirect all HTTP requests to HTTPS. |
| **Wildcard CORS on HTML Pages**<br>`security.cors_wildcard` | Warning | Low | Access-Control-Allow-Origin: * lets any website read these pages from a visitor's browser. | Restrict CORS to the origins that need it. |

[Back to the category index](#category-index)

## URL

19 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Uppercase Characters**<br>`url.uppercase` | Warning | Low | URLs are case-sensitive. Mixed case invites duplicate URLs and broken links. | Use lower-case URLs and redirect upper-case variants. |
| **Underscores**<br>`url.underscores` | Opportunity | Low | Search engines treat hyphens as word separators but not underscores. | Use hyphens to separate words in URLs. |
| **Non-ASCII Characters**<br>`url.non_ascii` | Warning | Low | URLs with non-ASCII characters are percent-encoded, which makes them long and error-prone to share. | Use ASCII slugs, transliterating characters where needed. |
| **Spaces**<br>`url.spaces` | Warning | Low | Encoded spaces (%20) make URLs fragile when copied and shared. | Replace spaces with hyphens. |
| **Multiple Slashes**<br>`url.multiple_slashes` | Warning | Low | Double slashes in the path usually come from a template bug and create duplicate URLs. | Fix link generation and redirect // paths. |
| **Repetitive Path**<br>`url.repetitive_path` | Warning | Low | The same folder repeats in the path, a sign of relative-link loops creating infinite URLs. | Fix the relative links, typically by making them root-relative. |
| **Contains Parameters**<br>`url.parameters` | Opportunity | Low | Query strings can create many URLs with the same content and waste crawl budget. | Use clean paths for indexable content, and canonicals for parameter variants. |
| **Over 4 Parameters**<br>`url.many_parameters` | Warning | Low | Long query strings usually come from faceted navigation and generate near-endless URL combinations. | Limit crawlable facets and canonicalise parameter combinations. |
| **Over 115 Characters**<br>`url.over_115` | Opportunity | Low | Very long URLs are hard to read and share, and get truncated in search results. | Shorten slugs and remove unnecessary folders. |
| **Internal Search URLs**<br>`url.internal_search` | Warning | Medium | Internal site-search result pages are crawlable. Google advises against letting them be indexed. | Noindex search results and stop linking to them, or block them in robots.txt. |
| **Session IDs in URL**<br>`url.session_id` | Warning | Medium | Session identifiers in URLs create a new URL per visitor and leak sessions when shared. | Keep sessions in cookies, not URLs. |
| **Tracking Parameters on Internal URLs**<br>`url.tracking_parameters` | Warning | Low | Internal links carry utm_ or click-ID parameters, which create duplicate URLs and corrupt analytics. | Remove tracking parameters from internal links. |
| **Over 5 Folders Deep**<br>`url.deep_folders` | Opportunity | Low | Deeply nested folder structures make URLs long and suggest content is buried. | Flatten the URL structure where possible. |
| **Unsafe Characters**<br>`url.unsafe_characters` | Warning | Low | Characters such as ! * ' ( ) , { } \| \ ^ ` often get mangled by email clients, CMSs and analytics tools. | Use only letters, numbers and hyphens in slugs. |
| **Index File in URL**<br>`url.index_file` | Warning | Low | URLs ending in index.html or default.aspx duplicate the folder URL. | Link to the folder URL and redirect the index-file version. |
| **Double-Encoded Characters**<br>`url.double_encoded` | Warning | Low | %25 in a URL means an already-encoded character was encoded again, usually by a bug. | Fix the link generation so characters are encoded once. |
| **Duplicate via Trailing Slash**<br>`url.trailing_slash_duplicate` | Warning | Medium | The URL works both with and without a trailing slash, creating two copies of the page. | Pick one form and 301-redirect the other. |
| **Duplicate via Letter Case**<br>`url.case_duplicate` | Warning | Medium | Several URLs that differ only by letter case all return 200, creating duplicate pages. | Redirect case variants to the lower-case URL. |
| **www and non-www Not Consolidated**<br>`url.www_not_consolidated` | Warning | Medium | Both the www and non-www host serve the site without redirecting to one version. | 301-redirect one host to the other. |

[Back to the category index](#category-index)

## Page Titles

17 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing**<br>`titles.missing` | Issue | High | Pages with no &lt;title&gt; element. The title is the main headline in search results and browser tabs. | Write a unique, descriptive title for every page. |
| **Empty**<br>`titles.empty` | Issue | High | A &lt;title&gt; element exists but has no text. | Add a descriptive title. |
| **Multiple**<br>`titles.multiple` | Issue | Medium | More than one &lt;title&gt; element. Search engines may pick the wrong one. | Keep a single title element in the &lt;head&gt;. |
| **Duplicate**<br>`titles.duplicate` | Issue | Medium | Indexable pages share the same title, making them hard to tell apart in search results. | Give every indexable page a unique title. |
| **Over 60 Characters**<br>`titles.over_60` | Opportunity | Medium | Long titles are likely to be cut off in search results. | Keep titles to about 50–60 characters, with the key words first. |
| **Below 30 Characters**<br>`titles.below_30` | Opportunity | Medium | Short titles leave out useful keywords and context. | Expand the title to describe the page fully. |
| **Over 580 Pixels**<br>`titles.over_580px` | Opportunity | Medium | The title is wider than the space Google shows on desktop and will be truncated. | Shorten the title or use narrower words. |
| **Below 200 Pixels**<br>`titles.below_200px` | Opportunity | Low | The title uses less than a third of the available space. | Use the space to describe the page better. |
| **Same as H1**<br>`titles.same_as_h1` | Opportunity | Low | The title repeats the H1 exactly, missing a chance to target more search phrases. | Vary the title and H1 while keeping them consistent. |
| **Outside &lt;head&gt;**<br>`titles.outside_head` | Issue | High | A &lt;title&gt; appears in the &lt;body&gt;. Search engines may ignore it. | Move the title into the &lt;head&gt;, and check nothing in the head closes it early. |
| **Same as Meta Description**<br>`titles.same_as_description` | Warning | Low | The title and meta description are identical, wasting the description's space. | Write a description that expands on the title. |
| **Generic Title**<br>`titles.generic` | Warning | Medium | Titles such as Home, Untitled or Welcome say nothing about the page. | Write a title that describes this specific page. |
| **Repeated Words**<br>`titles.keyword_stuffing` | Warning | Low | A word appears three or more times in the title, which reads as keyword stuffing. | Use each keyword once and write for people. |
| **All Uppercase**<br>`titles.all_caps` | Opportunity | Low | All-caps titles are harder to read and look like shouting in search results. | Use sentence or title case. |
| **Placeholder Text**<br>`titles.placeholder` | Issue | Medium | The title contains template or placeholder text such as lorem ipsum or {{ }}. | Replace placeholders with the real title. |
| **Domain Name Only**<br>`titles.domain_only` | Warning | Low | The title is just the domain name. | Describe the page content in the title. |
| **Double-Encoded Entities**<br>`titles.double_encoded` | Warning | Low | The title shows raw entities such as &amp;amp; because they were encoded twice. | Encode special characters once. |

[Back to the category index](#category-index)

## Meta Description

14 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing**<br>`description.missing` | Opportunity | Medium | No meta description. Search engines will pick a snippet from the page, which may be less compelling. | Write a unique description that summarises the page and invites the click. |
| **Empty**<br>`description.empty` | Opportunity | Medium | The meta description tag exists but is empty. | Fill in the description. |
| **Multiple**<br>`description.multiple` | Issue | Medium | More than one meta description tag. Search engines may pick either. | Keep a single meta description. |
| **Duplicate**<br>`description.duplicate` | Opportunity | Medium | Indexable pages share the same description. | Write a unique description for each page. |
| **Over 155 Characters**<br>`description.over_155` | Opportunity | Low | Long descriptions get truncated in search results. | Aim for 120–155 characters. |
| **Below 70 Characters**<br>`description.below_70` | Opportunity | Low | Short descriptions leave out persuasive detail. | Expand the description to about 120–155 characters. |
| **Over 990 Pixels**<br>`description.over_990px` | Opportunity | Low | The description is wider than Google's desktop snippet and will be cut off. | Shorten the description. |
| **Below 400 Pixels**<br>`description.below_400px` | Opportunity | Low | The description fills less than half the snippet space. | Use the space to sell the page. |
| **Outside &lt;head&gt;**<br>`description.outside_head` | Issue | High | The meta description appears in the &lt;body&gt;, where search engines ignore it. | Move it into the &lt;head&gt;. |
| **Placeholder Text**<br>`description.placeholder` | Issue | Medium | The description contains placeholder or template text. | Replace it with a real description. |
| **All Uppercase**<br>`description.all_caps` | Opportunity | Low | All-caps descriptions are hard to read. | Use normal sentence case. |
| **Repeated Words**<br>`description.keyword_stuffing` | Warning | Low | Words repeated three or more times read as keyword stuffing. | Write naturally for the reader. |
| **Double-Encoded Entities**<br>`description.double_encoded` | Warning | Low | Raw entities such as &amp;amp; show in the snippet. | Encode special characters once. |
| **Contains HTML Tags**<br>`description.contains_html` | Warning | Low | The description contains HTML markup, which shows as raw text in snippets. | Use plain text in meta descriptions. |

[Back to the category index](#category-index)

## Meta Keywords

3 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Meta Keywords Present**<br>`keywords.present` | Opportunity | Low | Google and Bing ignore meta keywords, and the tag tells competitors which terms you target. | Remove the meta keywords tag. |
| **Multiple Meta Keywords**<br>`keywords.multiple` | Warning | Low | More than one meta keywords tag on the page. | Remove the duplicate tags. |
| **Duplicate Meta Keywords**<br>`keywords.duplicate` | Opportunity | Low | Pages share an identical keywords list, usually from a template default. | Remove the tag from the template. |

[Back to the category index](#category-index)

## H1

7 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing**<br>`h1.missing` | Issue | Medium | No H1 heading. The H1 tells visitors and search engines what the page is about. | Add one descriptive H1. |
| **Empty**<br>`h1.empty` | Issue | Medium | The H1 element has no text. | Put a descriptive heading in the H1. |
| **Duplicate**<br>`h1.duplicate` | Opportunity | Low | Indexable pages share the same H1. | Make each H1 specific to its page. |
| **Multiple**<br>`h1.multiple` | Warning | Low | More than one H1. Allowed in HTML5, but a single H1 gives a clearer main topic. | Use one H1 and H2–H6 for sections. |
| **Over 70 Characters**<br>`h1.over_70` | Opportunity | Low | Very long H1s are hard to scan. | Keep the H1 short; put detail in the body. |
| **Image-Only H1**<br>`h1.image_only` | Warning | Low | The H1 contains only an image, so its text comes from alt text. | Use real text in the H1. |
| **Same H1 Repeated on Page**<br>`h1.repeated_on_page` | Warning | Low | The same H1 text appears more than once on the page. | Remove the repeated heading. |

[Back to the category index](#category-index)

## H2

5 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing**<br>`h2.missing` | Warning | Low | No H2 subheadings. Subheadings structure content for readers and search engines. | Break content into sections with H2s. |
| **Empty**<br>`h2.empty` | Warning | Low | An H2 element has no text. | Remove empty headings or add text. |
| **Duplicate**<br>`h2.duplicate` | Opportunity | Low | Indexable pages share the same first H2. | Make subheadings specific to each page. |
| **Over 70 Characters**<br>`h2.over_70` | Opportunity | Low | Very long H2s are hard to scan. | Shorten subheadings. |
| **Same as H1**<br>`h2.same_as_h1` | Warning | Low | The first H2 repeats the H1. | Use the H2 to introduce a sub-topic. |

[Back to the category index](#category-index)

## Headings

4 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Non-Sequential Heading Levels**<br>`headings.non_sequential` | Warning | Low | Heading levels jump (for example H2 straight to H4), which breaks the outline screen readers rely on. | Step down one level at a time. |
| **First Heading Is Not H1**<br>`headings.first_not_h1` | Warning | Low | The page's first heading is lower than H1. | Start the content with the H1. |
| **Empty Headings**<br>`headings.empty` | Warning | Low | Heading elements with no text confuse screen-reader navigation. | Remove empty headings. |
| **No Headings**<br>`headings.none` | Warning | Medium | The page has no headings at all. | Structure content with an H1 and subheadings. |

[Back to the category index](#category-index)

## Content

10 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Thin Content (Under 50 Words)**<br>`content.thin` | Issue | Medium | Indexable pages with almost no text. They rarely rank and can drag down site quality. | Add useful content, merge the page with a related one, or noindex it. |
| **Low Content (50–199 Words)**<br>`content.low` | Opportunity | Medium | Indexable pages with little text may not satisfy searchers. | Expand the content where it helps visitors. |
| **Exact Duplicate**<br>`content.exact_duplicate` | Issue | High | Indexable pages with identical text. Search engines choose one and ignore the others. | Consolidate duplicates with 301 redirects or canonicals. |
| **Near Duplicate**<br>`content.near_duplicate` | Warning | Medium | Indexable pages that are about 90% or more similar to another page. | Differentiate the pages or consolidate them. |
| **Lorem Ipsum Placeholder**<br>`content.lorem_ipsum` | Issue | High | The page still contains lorem ipsum placeholder text. | Replace placeholder copy with real content. |
| **Soft 404**<br>`content.soft_404` | Issue | High | The page says 'not found' but returns 200, so search engines may index an error page. | Return a real 404 or 410 status for missing content. |
| **Readability Difficult**<br>`content.readability_difficult` | Opportunity | Low | Flesch reading-ease score between 30 and 50: college-level text. | Use shorter sentences and simpler words. |
| **Readability Very Difficult**<br>`content.readability_very_difficult` | Opportunity | Low | Flesch reading-ease score below 30: hard even for graduates. | Break up long sentences and cut jargon. |
| **Low Text-to-HTML Ratio**<br>`content.low_text_ratio` | Opportunity | Low | Under 10% of the HTML is visible text, usually from heavy markup, inline code or thin content. | Trim unused markup and inline code, and add meaningful text. |
| **Coming Soon or Under Construction**<br>`content.under_construction` | Warning | Medium | The page says it is coming soon or under construction but is open to indexing. | Noindex unfinished pages, or publish the content. |

[Back to the category index](#category-index)

## Images

17 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing Alt Attribute**<br>`images.missing_alt_attribute` | Issue | Medium | Images with no alt attribute. Screen readers announce the file name and search engines lose context. | Add alt text describing the image, or alt="" for purely decorative images. |
| **Empty Alt Text**<br>`images.empty_alt` | Opportunity | Low | Images with alt="". Correct for decorative images, but informative images need a description. | Check each one and describe the meaningful images. |
| **Alt Text Over 100 Characters**<br>`images.alt_over_100` | Opportunity | Low | Very long alt text is tiring for screen-reader users. | Keep alt text concise; use a caption for detail. |
| **Missing Width and Height**<br>`images.missing_dimensions` | Opportunity | Medium | Images without width and height attributes cause layout shift (CLS) as they load. | Set width and height (or CSS aspect-ratio) on every image. |
| **Broken Images**<br>`images.broken` | Issue | High | Pages show images that return errors or fail to load. | Fix the image URLs or replace the images. |
| **Redirected Images**<br>`images.redirected` | Warning | Low | Image URLs that redirect add a round trip before the image loads. | Reference the final image URL. |
| **Images Blocked by Robots.txt**<br>`images.blocked` | Warning | Low | Search engines cannot fetch these images, so they cannot appear in image search. | Allow image paths in robots.txt. |
| **Generic Alt Text**<br>`images.generic_alt` | Warning | Low | Alt text such as 'image' or 'photo' adds no information. | Describe what the image shows. |
| **File Name Used as Alt Text**<br>`images.filename_alt` | Warning | Low | Alt text that is a file name (for example IMG_1234.jpg), usually filled in by a CMS. | Write a real description. |
| **Same Alt Text on Different Images**<br>`images.duplicate_alt` | Opportunity | Low | Different images on the page share identical alt text. | Describe each image individually. |
| **Images Not Lazy-Loaded**<br>`images.not_lazy` | Opportunity | Low | The page has many images and the ones further down load immediately. | Add loading="lazy" to images below the fold. |
| **Over 100 KB**<br>`images.over_100kb` | Opportunity | Medium | Image files between 100 KB and 500 KB slow page loads. | Compress and resize images; serve WebP or AVIF. |
| **Over 500 KB**<br>`images.over_500kb` | Warning | High | Very large image files that badly hurt loading speed, especially on mobile. | Resize to display size and compress, or use a modern format. |
| **Legacy Format (BMP/TIFF)**<br>`images.legacy_format` | Opportunity | Medium | BMP and TIFF images are huge and poorly supported in browsers. | Convert to WebP, AVIF, JPEG or PNG. |
| **Not in Next-Gen Format**<br>`images.next_gen` | Opportunity | Low | Large JPEG or PNG images that would be much smaller as WebP or AVIF. | Serve WebP or AVIF, with fallbacks where needed. |
| **Image URL Not Serving an Image**<br>`images.wrong_content_type` | Warning | Medium | An &lt;img&gt; source returns something other than an image, such as an HTML error page. | Fix the image URL or the server's Content-Type. |
| **Non-Descriptive File Name**<br>`images.non_descriptive_filename` | Opportunity | Low | Camera or CMS default names (IMG_1234, DSC0001, image001) give search engines no clue about the image. | Rename images with descriptive, hyphenated words. |

[Back to the category index](#category-index)

## Canonicals

18 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing**<br>`canonicals.missing` | Warning | Medium | No canonical tag. Without one, parameter and tracking variants of the URL compete with it. | Add a self-referencing canonical to every indexable page. |
| **Multiple (Same URL)**<br>`canonicals.multiple` | Warning | Low | More than one canonical tag pointing to the same URL. Redundant, and fragile if they ever diverge. | Keep a single canonical tag. |
| **Multiple Conflicting**<br>`canonicals.conflicting` | Issue | High | Several canonical tags point to different URLs, so search engines ignore all of them. | Keep one canonical pointing at the preferred URL. |
| **Canonicalised**<br>`canonicals.canonicalised` | Warning | Low | The page names a different URL as canonical, so it is unlikely to be indexed itself. | Check this is intended, and link to the canonical URL instead. |
| **Relative Canonical URL**<br>`canonicals.relative` | Warning | Low | The canonical uses a relative URL, which breaks easily when pages are copied or served on other hosts. | Use absolute canonical URLs. |
| **Outside &lt;head&gt;**<br>`canonicals.outside_head` | Issue | High | A canonical tag in the &lt;body&gt; is ignored by search engines. | Move the canonical into the &lt;head&gt;. |
| **Canonical to HTTP**<br>`canonicals.to_http` | Issue | High | An HTTPS page names an HTTP URL as canonical. | Point canonicals at HTTPS URLs. |
| **Canonical to Another Domain**<br>`canonicals.other_domain` | Warning | Medium | The canonical points to a different domain, handing this page's ranking to that site. | Make sure cross-domain canonicals are intentional (for example, syndicated content). |
| **Canonical to Redirect**<br>`canonicals.to_redirect` | Issue | High | The canonical URL redirects. Search engines may ignore the hint. | Point the canonical at the final destination URL. |
| **Canonical to Client Error (4xx)**<br>`canonicals.to_4xx` | Issue | High | The canonical URL is broken. | Point the canonical at a live page. |
| **Canonical to Server Error (5xx)**<br>`canonicals.to_5xx` | Issue | High | The canonical URL returns a server error. | Fix the canonical target. |
| **Canonical to Noindex Page**<br>`canonicals.to_noindex` | Issue | High | The canonical target is noindex, sending conflicting signals. | Point the canonical at an indexable page. |
| **Canonical Chain**<br>`canonicals.chain` | Warning | Medium | The canonical target names yet another URL as its own canonical. | Point every page directly at the final canonical URL. |
| **Canonical Blocked by Robots.txt**<br>`canonicals.blocked` | Issue | Medium | Search engines cannot crawl the canonical URL to confirm it. | Allow the canonical URL in robots.txt. |
| **Invalid Canonical URL**<br>`canonicals.invalid` | Issue | High | The canonical href is not a valid http(s) URL. | Use a valid absolute URL. |
| **Canonical Contains Fragment**<br>`canonicals.fragment` | Warning | Low | The canonical includes a #fragment, which search engines strip. | Remove the fragment. |
| **HTTP Header and HTML Canonical Conflict**<br>`canonicals.header_conflict` | Issue | High | The Link header and the HTML tag name different canonical URLs. | Use one method, or make both agree. |
| **Unlinked Canonical Target**<br>`canonicals.unlinked` | Warning | Low | The canonical URL gets no internal links, so you are telling search engines to prefer a page your site does not link to. | Link to the canonical URL internally. |

[Back to the category index](#category-index)

## Pagination

6 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Pagination URL Not 200**<br>`pagination.non_200` | Warning | Medium | rel=next or rel=prev points at a URL that redirects or errors. | Point pagination links at live pages. |
| **Multiple rel=next or rel=prev**<br>`pagination.multiple` | Issue | Medium | More than one next or prev link makes the sequence ambiguous. | Keep one of each. |
| **Pagination URL Non-Indexable**<br>`pagination.non_indexable` | Warning | Low | Paginated pages that are noindex or canonicalised, so items deeper in the series may not be found. | Keep paginated pages indexable with self-referencing canonicals. |
| **Paginated Page Canonicalised**<br>`pagination.canonical_to_first` | Warning | Medium | A later page in a series names another page as canonical. Google advises self-referencing canonicals on paginated pages. | Give each paginated page a self-referencing canonical. |
| **Unlinked Pagination URL**<br>`pagination.unlinked` | Warning | Low | rel=next points to a URL that is not linked with an &lt;a&gt; on the page. Google uses normal links for discovery. | Add a visible link to the next page. |
| **Pagination Loop**<br>`pagination.loop` | Issue | Medium | rel=next or rel=prev points to the page itself. | Point to the actual next and previous pages. |

[Back to the category index](#category-index)

## Directives

17 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Noindex**<br>`directives.noindex` | Warning | High | Pages that tell search engines not to index them. | Make sure each noindex is intended, especially on important pages. |
| **Nofollow**<br>`directives.nofollow` | Warning | High | Pages that tell search engines not to follow any links on them. | Remove page-level nofollow unless you mean to cut off these links. |
| **None**<br>`directives.none` | Warning | High | The 'none' directive equals noindex, nofollow. | Check it is intended. |
| **Noarchive**<br>`directives.noarchive` | Warning | Low | Search engines are asked not to keep a cached copy. | Remove it unless there is a reason. |
| **Nosnippet**<br>`directives.nosnippet` | Warning | Medium | No text snippet or video preview will show in results, which usually lowers clicks. | Remove nosnippet unless required. |
| **Max-Snippet Limit**<br>`directives.max_snippet` | Warning | Low | A max-snippet limit shortens the text shown in search results. | Check the limit is intended. |
| **Limited Image Preview**<br>`directives.max_image_preview` | Warning | Low | max-image-preview is none or standard, which blocks large image previews in Discover and results. | Use max-image-preview:large. |
| **Limited Video Preview**<br>`directives.max_video_preview` | Warning | Low | A max-video-preview limit restricts video previews in results. | Check the limit is intended. |
| **Noimageindex**<br>`directives.noimageindex` | Warning | Low | Images on the page will not be indexed. | Remove it if you want image search traffic. |
| **Notranslate**<br>`directives.notranslate` | Warning | Low | Search engines will not offer a translation of the page. | Remove it unless translation would be harmful. |
| **Unavailable_After**<br>`directives.unavailable_after` | Warning | Medium | The page will drop out of search results after a set date. | Check the date is right. |
| **Noindex via X-Robots-Tag**<br>`directives.x_robots_noindex` | Warning | High | The HTTP header carries noindex. It is easy to miss because it is not in the HTML. | Make sure the server rule setting this header is intended. |
| **Conflicting Directives**<br>`directives.conflicting` | Issue | High | The page says both index and noindex, or follow and nofollow. Search engines apply the most restrictive one. | Keep one consistent set of directives. |
| **Robots Meta Outside &lt;head&gt;**<br>`directives.outside_head` | Issue | High | A robots meta tag in the body may be ignored. | Move it into the &lt;head&gt;. |
| **Multiple Robots Meta Tags**<br>`directives.multiple_meta` | Warning | Low | Several robots meta tags are combined, which can produce surprising results. | Merge them into one tag. |
| **Noindex With Canonical to Another URL**<br>`directives.noindex_with_canonical` | Warning | Medium | A noindex page also names a different canonical, which are conflicting signals. | Use either noindex or a canonical, not both. |
| **Noindex Page With Many Inlinks**<br>`directives.noindex_linked_heavily` | Warning | Low | A noindex page receives 10 or more internal links, spending link value on a page that cannot rank. | Link to indexable pages instead, or reconsider the noindex. |

[Back to the category index](#category-index)

## Robots.txt

11 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Robots.txt Missing**<br>`robots.missing` | Warning | Medium | There is no robots.txt file. Crawlers will crawl everything, and you cannot point them at your sitemap. | Add a robots.txt with a Sitemap line. |
| **Robots.txt Server Error**<br>`robots.server_error` | Issue | High | robots.txt returns a 5xx error. Google then treats the whole site as disallowed until it recovers. | Make robots.txt return 200 (or 404 if you don't need one). |
| **Robots.txt Unreachable**<br>`robots.unreachable` | Issue | High | robots.txt could not be fetched at all. Crawlers may stop crawling the site. | Fix the server or network problem. |
| **Robots.txt Blocks Entire Site**<br>`robots.disallow_all` | Issue | High | robots.txt disallows / for the crawler, so nothing can be crawled. | Remove the site-wide Disallow unless the site is meant to be hidden. |
| **No Sitemap in Robots.txt**<br>`robots.no_sitemap` | Opportunity | Low | robots.txt has no Sitemap directive to help crawlers find your sitemap. | Add a 'Sitemap: https://…/sitemap.xml' line. |
| **Crawl-Delay Set**<br>`robots.crawl_delay` | Warning | Low | Google ignores Crawl-delay, while Bing and others slow down a lot because of it. | Remove Crawl-delay unless the server truly cannot cope. |
| **Robots.txt Over 500 KiB**<br>`robots.too_large` | Warning | Medium | Google ignores robots.txt rules after the first 500 KiB. | Simplify the rules with wildcards. |
| **Robots.txt Syntax Errors**<br>`robots.invalid_lines` | Warning | Low | Lines that are not valid robots.txt rules are ignored and may hide a mistake. | Fix or remove the invalid lines. |
| **Unsupported Noindex Rule**<br>`robots.noindex_rule` | Warning | Medium | Noindex or nofollow lines in robots.txt have not been supported by Google since 2019. | Use meta robots or X-Robots-Tag instead. |
| **Robots.txt Redirects**<br>`robots.redirected` | Warning | Low | robots.txt redirects. Crawlers follow a limited number of hops. | Serve robots.txt directly on each host. |
| **Relative Sitemap URL**<br>`robots.relative_sitemap` | Warning | Low | Sitemap lines must use full absolute URLs. | Use an absolute URL in the Sitemap directive. |

[Back to the category index](#category-index)

## Sitemaps

18 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **No XML Sitemap Found**<br>`sitemaps.none` | Warning | Medium | No sitemap was found in robots.txt or at /sitemap.xml. Sitemaps help search engines find every page. | Publish an XML sitemap and reference it in robots.txt. |
| **Sitemap Returns Error**<br>`sitemaps.error` | Issue | High | A sitemap listed in robots.txt or a sitemap index does not return 200. | Fix the sitemap URL or remove the reference. |
| **Invalid Sitemap XML**<br>`sitemaps.invalid_xml` | Issue | High | A sitemap could not be parsed as XML, so search engines will reject it. | Validate and fix the XML. |
| **Sitemap Over 50,000 URLs**<br>`sitemaps.over_50k` | Issue | High | A sitemap lists more than the 50,000-URL limit. | Split it into several sitemaps under a sitemap index. |
| **Sitemap Over 50 MB**<br>`sitemaps.over_50mb` | Issue | High | A sitemap is larger than the 50 MB uncompressed limit. | Split the sitemap. |
| **Sitemap Not in Robots.txt**<br>`sitemaps.not_in_robots` | Opportunity | Low | The sitemap exists but robots.txt does not reference it. | Add a Sitemap line to robots.txt. |
| **Invalid Lastmod Dates**<br>`sitemaps.invalid_lastmod` | Warning | Low | lastmod values are not valid W3C dates, so search engines ignore them. | Use YYYY-MM-DD or full ISO 8601 timestamps. |
| **Sitemap Lists Other Hosts**<br>`sitemaps.other_host` | Warning | Medium | The sitemap contains URLs on other hosts, which search engines reject unless cross-host submission is verified. | Keep each sitemap to URLs on its own host. |
| **Empty Sitemap**<br>`sitemaps.empty` | Warning | Medium | A valid sitemap lists no URLs. | Fill the sitemap or remove it. |
| **Redirect in Sitemap**<br>`sitemaps.redirect` | Warning | Medium | Sitemaps should only list final URLs, not redirects. | Replace redirecting URLs with their destinations. |
| **Client Error (4xx) in Sitemap**<br>`sitemaps.client_error` | Issue | High | The sitemap lists broken URLs. | Remove them or fix the pages. |
| **Server Error (5xx) in Sitemap**<br>`sitemaps.server_error` | Issue | High | Sitemap URLs return server errors. | Fix the server errors. |
| **Noindex URL in Sitemap**<br>`sitemaps.noindex` | Issue | Medium | The sitemap asks for pages to be indexed that themselves say noindex. | Remove noindex URLs from the sitemap. |
| **Canonicalised URL in Sitemap**<br>`sitemaps.canonicalised` | Warning | Medium | Sitemap URLs that name another URL as canonical. | List only canonical URLs. |
| **Blocked URL in Sitemap**<br>`sitemaps.blocked` | Issue | Medium | Sitemap URLs are disallowed by robots.txt. | Unblock them or remove them from the sitemap. |
| **Orphan URL (in Sitemap, No Inlinks)**<br>`sitemaps.orphan` | Warning | Medium | Pages listed in the sitemap that no crawled page links to. They get little internal authority. | Link to them from relevant pages, or remove them if obsolete. |
| **Indexable Page Not in Sitemap**<br>`sitemaps.missing_indexable` | Opportunity | Low | Indexable pages missing from the sitemap. | Add every indexable page to the sitemap. |
| **HTTP URL in Sitemap**<br>`sitemaps.http_url` | Warning | Medium | An HTTPS site's sitemap lists http:// URLs. | List the HTTPS versions. |

[Back to the category index](#category-index)

## Hreflang

13 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing Return Links**<br>`hreflang.missing_return` | Issue | High | Pages this page names as alternates do not link back. Hreflang only works when the annotations are reciprocal. | Add matching hreflang tags on every alternate page. |
| **Inconsistent Language in Return Links**<br>`hreflang.inconsistent_return` | Warning | Medium | An alternate page links back to this page with a different language-region code than this page uses for itself. | Use the same code for a URL everywhere it is referenced. |
| **Hreflang to Non-Canonical URL**<br>`hreflang.non_canonical` | Issue | Medium | Alternates point at URLs that canonicalise elsewhere. | Reference only canonical URLs in hreflang. |
| **Hreflang to Noindex URL**<br>`hreflang.noindex` | Issue | Medium | Alternates point at noindex pages. | Reference only indexable pages. |
| **Hreflang to Redirect**<br>`hreflang.to_redirect` | Issue | Medium | Alternate URLs redirect. | Reference the final URLs. |
| **Hreflang to Broken URL**<br>`hreflang.to_error` | Issue | High | Alternate URLs return errors. | Fix the alternate pages or remove the annotations. |
| **Invalid Language or Region Code**<br>`hreflang.invalid_code` | Issue | High | Codes must be ISO 639-1 languages with optional ISO 3166-1 regions (for example en-GB, not en-UK or en_GB). | Correct the codes. |
| **Same Code for Multiple URLs**<br>`hreflang.duplicate_code` | Issue | Medium | One language code points to several different URLs. | Use one URL per language-region code. |
| **Missing Self-Reference**<br>`hreflang.missing_self` | Warning | Medium | The page's hreflang set does not include the page itself. | Add a hreflang tag for the page's own URL. |
| **Missing x-default**<br>`hreflang.missing_x_default` | Opportunity | Low | No x-default fallback for visitors whose language is not covered. | Add hreflang="x-default" pointing at the default page. |
| **Hreflang Outside &lt;head&gt;**<br>`hreflang.outside_head` | Issue | High | Hreflang links in the body are ignored. | Move them into the &lt;head&gt;. |
| **Hreflang on Non-Canonical Page**<br>`hreflang.on_non_canonical` | Warning | Medium | A canonicalised page carries hreflang tags, which Google will not use. | Put hreflang only on canonical pages. |
| **Hreflang Conflicts With HTML Lang**<br>`hreflang.lang_mismatch` | Warning | Low | The page's own hreflang language differs from its &lt;html lang&gt;. | Make the two agree. |

[Back to the category index](#category-index)

## Structured Data

69 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **JSON-LD Parse Error**<br>`sd.parse_error` | Issue | High | A JSON-LD block is not valid JSON, so search engines ignore it. | Fix the syntax (trailing commas and unescaped quotes are common causes). |
| **Missing @context**<br>`sd.missing_context` | Issue | Medium | A JSON-LD block has no @context, so its vocabulary is undefined. | Add "@context": "https://schema.org". |
| **Missing @type**<br>`sd.missing_type` | Issue | Medium | A JSON-LD entity has no @type, so it is ignored. | Add the schema.org type. |
| **Non-Schema.org Context**<br>`sd.non_schema_context` | Warning | Low | The @context is not schema.org, which Google's rich results require. | Use https://schema.org. |
| **No Structured Data**<br>`sd.none` | Opportunity | Low | The page has no structured data, so it cannot earn rich results. | Add relevant schema.org markup (Organization, Article, Product, BreadcrumbList…). |
| **Deprecated data-vocabulary.org**<br>`sd.data_vocabulary` | Warning | Medium | data-vocabulary.org markup is no longer supported for rich results. | Migrate to schema.org. |
| **Invalid Date Format**<br>`sd.invalid_date` | Warning | Medium | Date properties are not in ISO 8601 format, so they may be ignored. | Use ISO 8601 dates such as 2026-11-23 or 2026-11-23T10:00:00+05:30. |
| **HowTo Rich Results Retired**<br>`sd.howto_retired` | Warning | Low | Google no longer shows HowTo rich results. | Keep the markup only if other consumers use it. |
| **FAQ Rich Results Limited**<br>`sd.faq_limited` | Warning | Low | Since 2023 Google shows FAQ rich results only for well-known government and health sites. | Expect no FAQ rich result unless the site qualifies. |
| **Product: name Missing**<br>`sd.product_name` | Issue | Medium | Product markup lacks the required property name, so it is not eligible for rich results. | Add name to the Product entity. |
| **Product: offers, review or aggregateRating Missing**<br>`sd.product_offers_review_or_aggregaterating` | Issue | Medium | Product markup lacks the required property offers / review / aggregateRating, so it is not eligible for rich results. | Add offers or review or aggregateRating to the Product entity. |
| **Product: image Missing**<br>`sd.product_image` | Opportunity | Low | Product markup lacks the recommended property image, which Google recommends for richer results. | Add image to the Product entity. |
| **Product: description Missing**<br>`sd.product_description` | Opportunity | Low | Product markup lacks the recommended property description, which Google recommends for richer results. | Add description to the Product entity. |
| **Offer: price Missing**<br>`sd.offer_price` | Issue | Medium | Offer markup lacks the required property price / priceSpecification, so it is not eligible for rich results. | Add price or priceSpecification to the Offer entity. |
| **Offer: priceCurrency Missing**<br>`sd.offer_pricecurrency` | Issue | Medium | Offer markup lacks the required property priceCurrency / priceSpecification, so it is not eligible for rich results. | Add priceCurrency or priceSpecification to the Offer entity. |
| **LocalBusiness: name Missing**<br>`sd.localbusiness_name` | Issue | Medium | LocalBusiness markup lacks the required property name, so it is not eligible for rich results. | Add name to the LocalBusiness entity. |
| **LocalBusiness: address Missing**<br>`sd.localbusiness_address` | Issue | Medium | LocalBusiness markup lacks the required property address, so it is not eligible for rich results. | Add address to the LocalBusiness entity. |
| **LocalBusiness: telephone Missing**<br>`sd.localbusiness_telephone` | Opportunity | Low | LocalBusiness markup lacks the recommended property telephone, which Google recommends for richer results. | Add telephone to the LocalBusiness entity. |
| **LocalBusiness: opening hours Missing**<br>`sd.localbusiness_opening_hours` | Opportunity | Low | LocalBusiness markup lacks the recommended property openingHoursSpecification / openingHours, which Google recommends for richer results. | Add openingHoursSpecification or openingHours to the LocalBusiness entity. |
| **BreadcrumbList: itemListElement Missing**<br>`sd.breadcrumblist_itemlistelement` | Issue | Medium | BreadcrumbList markup lacks the required property itemListElement, so it is not eligible for rich results. | Add itemListElement to the BreadcrumbList entity. |
| **ListItem: position Missing**<br>`sd.listitem_position` | Issue | Medium | ListItem markup lacks the required property position, so it is not eligible for rich results. | Add position to the ListItem entity. |
| **ListItem: name or item Missing**<br>`sd.listitem_name_or_item` | Issue | Medium | ListItem markup lacks the required property name / item, so it is not eligible for rich results. | Add name or item to the ListItem entity. |
| **FAQPage: mainEntity Missing**<br>`sd.faqpage_mainentity` | Issue | Medium | FAQPage markup lacks the required property mainEntity, so it is not eligible for rich results. | Add mainEntity to the FAQPage entity. |
| **QAPage: mainEntity Missing**<br>`sd.qapage_mainentity` | Issue | Medium | QAPage markup lacks the required property mainEntity, so it is not eligible for rich results. | Add mainEntity to the QAPage entity. |
| **Question: name Missing**<br>`sd.question_name` | Issue | Medium | Question markup lacks the required property name, so it is not eligible for rich results. | Add name to the Question entity. |
| **Question: acceptedAnswer or suggestedAnswer Missing**<br>`sd.question_acceptedanswer_or_suggestedanswer` | Issue | Medium | Question markup lacks the required property acceptedAnswer / suggestedAnswer, so it is not eligible for rich results. | Add acceptedAnswer or suggestedAnswer to the Question entity. |
| **Answer: text Missing**<br>`sd.answer_text` | Issue | Medium | Answer markup lacks the required property text, so it is not eligible for rich results. | Add text to the Answer entity. |
| **Event: name Missing**<br>`sd.event_name` | Issue | Medium | Event markup lacks the required property name, so it is not eligible for rich results. | Add name to the Event entity. |
| **Event: startDate Missing**<br>`sd.event_startdate` | Issue | Medium | Event markup lacks the required property startDate, so it is not eligible for rich results. | Add startDate to the Event entity. |
| **Event: location Missing**<br>`sd.event_location` | Issue | Medium | Event markup lacks the required property location, so it is not eligible for rich results. | Add location to the Event entity. |
| **Event: image Missing**<br>`sd.event_image` | Opportunity | Low | Event markup lacks the recommended property image, which Google recommends for richer results. | Add image to the Event entity. |
| **Event: description Missing**<br>`sd.event_description` | Opportunity | Low | Event markup lacks the recommended property description, which Google recommends for richer results. | Add description to the Event entity. |
| **Recipe: name Missing**<br>`sd.recipe_name` | Issue | Medium | Recipe markup lacks the required property name, so it is not eligible for rich results. | Add name to the Recipe entity. |
| **Recipe: image Missing**<br>`sd.recipe_image` | Issue | Medium | Recipe markup lacks the required property image, so it is not eligible for rich results. | Add image to the Recipe entity. |
| **Recipe: recipeIngredient Missing**<br>`sd.recipe_recipeingredient` | Opportunity | Low | Recipe markup lacks the recommended property recipeIngredient, which Google recommends for richer results. | Add recipeIngredient to the Recipe entity. |
| **Recipe: recipeInstructions Missing**<br>`sd.recipe_recipeinstructions` | Opportunity | Low | Recipe markup lacks the recommended property recipeInstructions, which Google recommends for richer results. | Add recipeInstructions to the Recipe entity. |
| **JobPosting: title Missing**<br>`sd.jobposting_title` | Issue | Medium | JobPosting markup lacks the required property title, so it is not eligible for rich results. | Add title to the JobPosting entity. |
| **JobPosting: datePosted Missing**<br>`sd.jobposting_dateposted` | Issue | Medium | JobPosting markup lacks the required property datePosted, so it is not eligible for rich results. | Add datePosted to the JobPosting entity. |
| **JobPosting: description Missing**<br>`sd.jobposting_description` | Issue | Medium | JobPosting markup lacks the required property description, so it is not eligible for rich results. | Add description to the JobPosting entity. |
| **JobPosting: hiringOrganization Missing**<br>`sd.jobposting_hiringorganization` | Issue | Medium | JobPosting markup lacks the required property hiringOrganization, so it is not eligible for rich results. | Add hiringOrganization to the JobPosting entity. |
| **JobPosting: jobLocation Missing**<br>`sd.jobposting_joblocation` | Issue | Medium | JobPosting markup lacks the required property jobLocation / jobLocationType, so it is not eligible for rich results. | Add jobLocation or jobLocationType to the JobPosting entity. |
| **JobPosting: validThrough Missing**<br>`sd.jobposting_validthrough` | Opportunity | Low | JobPosting markup lacks the recommended property validThrough, which Google recommends for richer results. | Add validThrough to the JobPosting entity. |
| **JobPosting: baseSalary Missing**<br>`sd.jobposting_basesalary` | Opportunity | Low | JobPosting markup lacks the recommended property baseSalary, which Google recommends for richer results. | Add baseSalary to the JobPosting entity. |
| **VideoObject: name Missing**<br>`sd.videoobject_name` | Issue | Medium | VideoObject markup lacks the required property name, so it is not eligible for rich results. | Add name to the VideoObject entity. |
| **VideoObject: thumbnailUrl Missing**<br>`sd.videoobject_thumbnailurl` | Issue | Medium | VideoObject markup lacks the required property thumbnailUrl, so it is not eligible for rich results. | Add thumbnailUrl to the VideoObject entity. |
| **VideoObject: uploadDate Missing**<br>`sd.videoobject_uploaddate` | Issue | Medium | VideoObject markup lacks the required property uploadDate, so it is not eligible for rich results. | Add uploadDate to the VideoObject entity. |
| **VideoObject: description Missing**<br>`sd.videoobject_description` | Opportunity | Low | VideoObject markup lacks the recommended property description, which Google recommends for richer results. | Add description to the VideoObject entity. |
| **VideoObject: contentUrl or embedUrl Missing**<br>`sd.videoobject_contenturl_or_embedurl` | Opportunity | Low | VideoObject markup lacks the recommended property contentUrl / embedUrl, which Google recommends for richer results. | Add contentUrl or embedUrl to the VideoObject entity. |
| **Review: author Missing**<br>`sd.review_author` | Issue | Medium | Review markup lacks the required property author, so it is not eligible for rich results. | Add author to the Review entity. |
| **Review: reviewRating Missing**<br>`sd.review_reviewrating` | Issue | Medium | Review markup lacks the required property reviewRating, so it is not eligible for rich results. | Add reviewRating to the Review entity. |
| **AggregateRating: ratingValue Missing**<br>`sd.aggregaterating_ratingvalue` | Issue | Medium | AggregateRating markup lacks the required property ratingValue, so it is not eligible for rich results. | Add ratingValue to the AggregateRating entity. |
| **AggregateRating: ratingCount or reviewCount Missing**<br>`sd.aggregaterating_ratingcount_or_reviewcount` | Issue | Medium | AggregateRating markup lacks the required property ratingCount / reviewCount, so it is not eligible for rich results. | Add ratingCount or reviewCount to the AggregateRating entity. |
| **Course: name Missing**<br>`sd.course_name` | Issue | Medium | Course markup lacks the required property name, so it is not eligible for rich results. | Add name to the Course entity. |
| **Course: description Missing**<br>`sd.course_description` | Issue | Medium | Course markup lacks the required property description, so it is not eligible for rich results. | Add description to the Course entity. |
| **SoftwareApplication: name Missing**<br>`sd.softwareapplication_name` | Issue | Medium | SoftwareApplication markup lacks the required property name, so it is not eligible for rich results. | Add name to the SoftwareApplication entity. |
| **SoftwareApplication: aggregateRating or review Missing**<br>`sd.softwareapplication_aggregaterating_or_review` | Issue | Medium | SoftwareApplication markup lacks the required property aggregateRating / review, so it is not eligible for rich results. | Add aggregateRating or review to the SoftwareApplication entity. |
| **Dataset: name Missing**<br>`sd.dataset_name` | Issue | Medium | Dataset markup lacks the required property name, so it is not eligible for rich results. | Add name to the Dataset entity. |
| **Dataset: description Missing**<br>`sd.dataset_description` | Issue | Medium | Dataset markup lacks the required property description, so it is not eligible for rich results. | Add description to the Dataset entity. |
| **Movie: name Missing**<br>`sd.movie_name` | Issue | Medium | Movie markup lacks the required property name, so it is not eligible for rich results. | Add name to the Movie entity. |
| **Movie: image Missing**<br>`sd.movie_image` | Issue | Medium | Movie markup lacks the required property image, so it is not eligible for rich results. | Add image to the Movie entity. |
| **Article: headline Missing**<br>`sd.article_headline` | Opportunity | Low | Article markup lacks the recommended property headline, which Google recommends for richer results. | Add headline to the Article entity. |
| **Article: image Missing**<br>`sd.article_image` | Opportunity | Low | Article markup lacks the recommended property image, which Google recommends for richer results. | Add image to the Article entity. |
| **Article: datePublished Missing**<br>`sd.article_datepublished` | Opportunity | Low | Article markup lacks the recommended property datePublished, which Google recommends for richer results. | Add datePublished to the Article entity. |
| **Article: dateModified Missing**<br>`sd.article_datemodified` | Opportunity | Low | Article markup lacks the recommended property dateModified, which Google recommends for richer results. | Add dateModified to the Article entity. |
| **Article: author Missing**<br>`sd.article_author` | Opportunity | Low | Article markup lacks the recommended property author, which Google recommends for richer results. | Add author to the Article entity. |
| **Organization: name Missing**<br>`sd.organization_name` | Opportunity | Low | Organization markup lacks the recommended property name, which Google recommends for richer results. | Add name to the Organization entity. |
| **Organization: url Missing**<br>`sd.organization_url` | Opportunity | Low | Organization markup lacks the recommended property url, which Google recommends for richer results. | Add url to the Organization entity. |
| **Organization: logo Missing**<br>`sd.organization_logo` | Opportunity | Low | Organization markup lacks the recommended property logo, which Google recommends for richer results. | Add logo to the Organization entity. |
| **WebSite: name Missing**<br>`sd.website_name` | Opportunity | Low | WebSite markup lacks the recommended property name, which Google recommends for richer results. | Add name to the WebSite entity. |

[Back to the category index](#category-index)

## Social

13 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing Open Graph Title**<br>`social.missing_og_title` | Opportunity | Low | No og:title tag. Shared links on Facebook, LinkedIn, WhatsApp and Slack will look plainer or pick the wrong details. | Add &lt;meta property="og:title" content="…"&gt;. |
| **Missing Open Graph Description**<br>`social.missing_og_description` | Opportunity | Low | No og:description tag. Shared links on Facebook, LinkedIn, WhatsApp and Slack will look plainer or pick the wrong details. | Add &lt;meta property="og:description" content="…"&gt;. |
| **Missing Open Graph Image**<br>`social.missing_og_image` | Opportunity | Medium | No og:image tag. Shared links on Facebook, LinkedIn, WhatsApp and Slack will look plainer or pick the wrong details. | Add &lt;meta property="og:image" content="…"&gt;. |
| **Missing Open Graph URL**<br>`social.missing_og_url` | Opportunity | Low | No og:url tag. Shared links on Facebook, LinkedIn, WhatsApp and Slack will look plainer or pick the wrong details. | Add &lt;meta property="og:url" content="…"&gt;. |
| **Missing Open Graph Type**<br>`social.missing_og_type` | Opportunity | Low | No og:type tag. Shared links on Facebook, LinkedIn, WhatsApp and Slack will look plainer or pick the wrong details. | Add &lt;meta property="og:type" content="…"&gt;. |
| **Missing Open Graph Site Name**<br>`social.missing_og_site_name` | Opportunity | Low | No og:site_name tag. Shared links on Facebook, LinkedIn, WhatsApp and Slack will look plainer or pick the wrong details. | Add &lt;meta property="og:site_name" content="…"&gt;. |
| **Open Graph Image Relative URL**<br>`social.og_image_relative` | Warning | Low | og:image must be an absolute URL or social networks cannot load it. | Use a full https:// URL. |
| **Open Graph Image Over HTTP**<br>`social.og_image_http` | Warning | Low | An insecure og:image may be refused by some platforms. | Serve the share image over HTTPS. |
| **Open Graph URL Differs From Canonical**<br>`social.og_url_mismatch` | Warning | Low | og:url points somewhere other than the canonical URL, splitting share counts. | Set og:url to the canonical URL. |
| **Multiple Open Graph Titles**<br>`social.og_multiple_titles` | Warning | Low | More than one og:title tag; platforms may pick the wrong one. | Keep one og:title. |
| **Empty Social Tags**<br>`social.empty_tags` | Warning | Low | Open Graph or Twitter tags with empty content. | Fill in or remove the empty tags. |
| **Missing Twitter Card**<br>`social.missing_twitter_card` | Opportunity | Low | No twitter:card tag, so X (Twitter) shows a basic link instead of a card. | Add &lt;meta name="twitter:card" content="summary_large_image"&gt;. |
| **Invalid Twitter Card Type**<br>`social.invalid_twitter_card` | Warning | Low | twitter:card must be summary, summary_large_image, app or player. | Use a valid card type. |

[Back to the category index](#category-index)

## Links

22 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Internal Outlinks to Broken Pages**<br>`links.internal_broken` | Issue | High | The page links to internal URLs that return errors. | Fix or remove the broken links. |
| **External Outlinks to Broken Pages**<br>`links.external_broken` | Warning | Medium | The page links to external URLs that return errors or no response. | Update or remove the dead external links. |
| **Internal Outlinks to Redirects**<br>`links.internal_redirects` | Warning | Low | The page links to internal URLs that redirect. Each one costs an extra request. | Link directly to the final URL. |
| **Internal Nofollow Outlinks**<br>`links.internal_nofollow` | Warning | Low | Internal links marked nofollow stop link value flowing through your own site. | Remove nofollow from internal links. |
| **Internal Outlinks Without Anchor Text**<br>`links.no_anchor_text` | Warning | Low | Internal links with no text, alt text or label give no context about the target. | Use descriptive link text. |
| **Non-Descriptive Anchor Text**<br>`links.non_descriptive_anchor` | Opportunity | Low | Links such as 'click here' or 'read more' tell users and search engines nothing. | Describe the destination in the link text. |
| **Links to HTTP Internal URLs**<br>`links.http_from_https` | Warning | Medium | An HTTPS page links to HTTP versions of internal URLs, causing redirects or mixed signals. | Update links to HTTPS. |
| **Over 150 Outlinks**<br>`links.too_many` | Opportunity | Low | Pages with a very large number of links dilute the value passed to each. | Trim navigation and footer links to what matters. |
| **Over 50 External Outlinks**<br>`links.many_external` | Warning | Low | Many external links can look spammy and leak visitors. | Review whether every external link is needed. |
| **No Internal Outlinks**<br>`links.no_internal_outlinks` | Warning | Medium | A dead-end page with no links into the rest of the site. | Add relevant internal links and navigation. |
| **No Internal Inlinks**<br>`links.no_inlinks` | Warning | Medium | No crawled page links to this URL, so search engines and visitors can barely find it. | Link to it from relevant pages. |
| **Only One Followed Inlink**<br>`links.single_inlink` | Opportunity | Low | The page has a single followed internal link pointing at it. | Add more contextual internal links to important pages. |
| **Only Nofollow Inlinks**<br>`links.only_nofollow_inlinks` | Warning | Medium | Every internal link to the page is nofollow, so no internal link value reaches it. | Use followed links to pages you want indexed. |
| **JavaScript Links**<br>`links.javascript_href` | Warning | Low | Links with href="javascript:…" cannot be followed by crawlers. | Use real URLs in href and attach behaviour with event listeners. |
| **Whitespace in Link URLs**<br>`links.whitespace_href` | Warning | Low | Link hrefs containing spaces or stray whitespace often break. | Remove or encode whitespace in URLs. |
| **Broken Bookmarks**<br>`links.broken_bookmark` | Warning | Low | Links to #fragments that do not exist on the target page, so visitors land at the top instead. | Fix the fragment or add the matching id on the target page. |
| **Links to Localhost or Private IPs**<br>`links.local_or_private` | Issue | Medium | Links point at localhost, .local or private-network addresses, usually leftovers from development. | Replace them with public URLs. |
| **Crawl Depth 4–5**<br>`links.depth_4_5` | Opportunity | Low | Pages four or five clicks from the start page get crawled less often and receive less authority. | Link to important pages closer to the homepage. |
| **Crawl Depth Over 5**<br>`links.depth_over_5` | Warning | Medium | Pages buried more than five clicks deep are hard for crawlers and visitors to reach. | Flatten the architecture with hub pages and contextual links. |
| **Internal Links Marked Sponsored or UGC**<br>`links.internal_sponsored_ugc` | Warning | Low | rel=sponsored and rel=ugc are meant for external links. | Remove those rel values from internal links. |
| **Links to Blocked URLs**<br>`links.to_blocked` | Warning | Low | The page links to internal URLs that robots.txt blocks. | Remove the links or unblock the URLs. |
| **Image Links Without Alt Text**<br>`links.image_link_no_alt` | Warning | Medium | Linked images with no alt text leave the link without any name. | Add alt text describing the link destination. |

[Back to the category index](#category-index)

## Resources

11 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Broken JavaScript Files**<br>`resources.broken_js` | Issue | High | Script files referenced by the page return errors, which can break features. | Fix the script URLs or remove the references. |
| **Broken CSS Files**<br>`resources.broken_css` | Issue | High | Stylesheets referenced by the page return errors, so it may render unstyled. | Fix the stylesheet URLs. |
| **Redirected CSS or JavaScript**<br>`resources.redirected` | Warning | Low | Script or stylesheet URLs redirect, delaying rendering. | Reference the final URLs. |
| **Uses Resources Blocked by Robots.txt**<br>`resources.blocked` | Warning | Medium | The page needs CSS, JavaScript or images that robots.txt blocks, so search engines cannot render it properly. | Allow those resources in robots.txt. |
| **Over 20 Script Files**<br>`resources.many_scripts` | Opportunity | Low | Many separate scripts add requests and parsing time. | Bundle scripts and remove unused ones. |
| **Over 10 Stylesheets**<br>`resources.many_stylesheets` | Opportunity | Low | Many stylesheets delay rendering. | Combine stylesheets and inline critical CSS. |
| **Over 50 KB Inline JavaScript**<br>`resources.large_inline_js` | Opportunity | Low | Large inline scripts bloat every HTML response and cannot be cached. | Move large scripts into cacheable external files. |
| **Over 50 KB Inline CSS**<br>`resources.large_inline_css` | Opportunity | Low | Large inline styles bloat every HTML response. | Inline only critical CSS and load the rest from a file. |
| **Uses document.write()**<br>`resources.document_write` | Warning | Low | document.write blocks parsing, and Chrome may block it on slow connections. | Insert content with DOM methods instead. |
| **Content Likely Rendered by JavaScript**<br>`resources.js_rendered` | Warning | Medium | The HTML has almost no text but heavy scripts, so the content probably appears only after JavaScript runs. Rendering is delayed and not guaranteed for every crawler. | Server-render or pre-render the main content. |
| **Scripts From Over 10 Third-Party Domains**<br>`resources.many_third_party` | Opportunity | Low | Every third-party domain adds DNS, connection and privacy cost. | Audit third-party tags and remove what is not essential. |

[Back to the category index](#category-index)

## Performance

21 checks. The last three are measured in the browser, so they need [`--phone`](JavaScript-Rendering#how-the-page-loads).  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Response Time 1–3 Seconds**<br>`performance.slow_1s` | Warning | Medium | The server took over a second to deliver the HTML, delaying everything else. | Add caching, optimise database queries or use a CDN. |
| **Response Time Over 3 Seconds**<br>`performance.slow_3s` | Issue | High | Very slow server responses lose visitors and reduce how much search engines crawl. | Investigate server performance urgently. |
| **HTML Over 1 MB**<br>`performance.large_html` | Warning | Medium | Very large HTML documents are slow to download and parse. | Remove inline data and unused markup, and paginate long lists. |
| **HTML Over 15 MB**<br>`performance.html_truncated` | Issue | High | Googlebot only reads the first 15 MB of an HTML file; the rest is ignored. | Reduce the document size drastically. |
| **Text Not Compressed**<br>`performance.uncompressed` | Opportunity | Medium | HTML, CSS or JavaScript sent without gzip or Brotli compression, often 3–5 times larger than needed. | Enable Brotli or gzip compression on the server. |
| **Not Served Over HTTP/2**<br>`performance.no_http2` | Opportunity | Low | HTTP/1.1 loads resources less efficiently than HTTP/2 or HTTP/3. | Enable HTTP/2 on the server or CDN. |
| **Static Files Without Cache Headers**<br>`performance.no_cache_headers` | Opportunity | Medium | Images, CSS and JavaScript without Cache-Control or Expires get downloaded again on every visit. | Send long Cache-Control max-age values for versioned static files. |
| **Static Files Cached Under 7 Days**<br>`performance.short_cache` | Opportunity | Low | Short cache lifetimes make returning visitors download files again. | Use max-age of at least a week, ideally a year with versioned file names. |
| **Static Files Without ETag or Last-Modified**<br>`performance.no_validators` | Opportunity | Low | Without validators, browsers cannot cheaply check whether a cached file changed. | Enable ETag or Last-Modified headers. |
| **Render-Blocking Scripts**<br>`performance.render_blocking_js` | Opportunity | Medium | Scripts in the &lt;head&gt; without async or defer stop the page rendering until they download and run. | Add defer (or async) to scripts in the head. |
| **Over 5 Render-Blocking Stylesheets**<br>`performance.many_render_blocking_css` | Opportunity | Low | Each stylesheet in the head must load before the page paints. | Combine stylesheets and inline critical CSS. |
| **Excessive DOM Size**<br>`performance.dom_size` | Opportunity | Medium | More than 1,500 elements slows rendering and interaction (INP). | Simplify markup and render long lists on demand. |
| **Over 75 Resources**<br>`performance.many_requests` | Opportunity | Low | The page references more than 75 images, scripts, stylesheets and frames. | Combine, lazy-load or remove resources. |
| **Iframes Without Dimensions**<br>`performance.iframe_no_size` | Opportunity | Low | Iframes without width and height cause layout shift as they load. | Set width and height, or reserve space with CSS. |
| **Web Fonts Without font-display**<br>`performance.font_display` | Opportunity | Low | @font-face rules without font-display can hide text while fonts load and cause layout shift. | Add font-display: swap (or optional). |
| **Page Weight Over 3 MB**<br>`performance.page_weight` | Warning | Medium | The HTML plus measured images, CSS and scripts exceed 3 MB, which is slow on mobile networks. | Compress images, trim scripts and lazy-load media. |
| **JavaScript File Over 500 KB**<br>`performance.large_js` | Opportunity | Medium | Large script files take long to download, parse and run. | Split the bundle, tree-shake and minify. |
| **CSS File Over 200 KB**<br>`performance.large_css` | Opportunity | Low | Large stylesheets delay first paint. | Remove unused CSS and split per page. |
| **Content Moves While the Page Loads**<br>`performance.layout_shift` | Warning | Medium | Parts of the page moved while it loaded on a desktop screen (CLS above 0.1), so people lose their place or click the wrong thing. Measured once in the browser on this computer; Google uses the values of real visitors. | Set width and height on images, embeds and ads, keep room for anything added later, and load fonts so that they do not change the size of the text. The inspector lists what moved. |
| **Largest Image Loads Lazily**<br>`performance.lcp_lazy` | Warning | Medium | The largest thing on the first screen is an image with loading="lazy", so the browser waits until the layout is ready before it asks for the image. That delays Largest Contentful Paint. | Remove loading="lazy" from images on the first screen and give the largest one fetchpriority="high". |
| **Largest Image Is a CSS Background**<br>`performance.lcp_background` | Opportunity | Low | The largest thing on the first screen is a CSS background image. The browser finds it only after the stylesheet has arrived, which delays Largest Contentful Paint. | Use an &lt;img&gt; element, or add &lt;link rel="preload" as="image" fetchpriority="high"&gt; for the image. |

[Back to the category index](#category-index)

## Mobile

10 checks. The last three are measured in the browser, so they need [`--phone`](JavaScript-Rendering#phone-layout-and-screenshots).

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing Viewport**<br>`mobile.missing_viewport` | Issue | High | Without a viewport meta tag, phones render the desktop layout zoomed out. | Add &lt;meta name="viewport" content="width=device-width, initial-scale=1"&gt;. |
| **Viewport Not Device Width**<br>`mobile.viewport_not_device_width` | Warning | Medium | The viewport is fixed instead of matching the screen width. | Use width=device-width. |
| **Zoom Disabled**<br>`mobile.zoom_disabled` | Warning | Medium | user-scalable=no or a low maximum-scale stops people zooming, which fails accessibility guidelines. | Remove user-scalable=no and maximum-scale limits. |
| **Uses Plugins**<br>`mobile.plugins` | Issue | Medium | &lt;object&gt;, &lt;embed&gt; or &lt;applet&gt; content such as Flash does not work on mobile or modern browsers. | Replace plugin content with HTML5. |
| **Uses Frames**<br>`mobile.frames` | Issue | Medium | Framesets are obsolete, poorly indexed and unusable on mobile. | Rebuild the page without frames. |
| **Missing Apple Touch Icon**<br>`mobile.no_touch_icon` | Opportunity | Low | No apple-touch-icon, so home-screen shortcuts on iOS use a screenshot. | Add a 180×180 apple-touch-icon. |
| **Missing Favicon**<br>`mobile.no_favicon` | Opportunity | Low | No favicon link. Google shows favicons beside mobile results. | Add a favicon of at least 48×48 pixels. |
| **Page Scrolls Sideways on a Phone**<br>`mobile.scrolls_sideways` | Issue | Medium | On a screen 390 pixels wide, part of the page is wider than the screen, so visitors have to scroll sideways or the page is shown smaller. Measured in the rendered page. Tables and other parts that scroll in a box of their own are not counted. | Let wide images, tables, embeds and long words shrink or wrap (max-width:100%, overflow-x:auto on a box around tables, overflow-wrap:anywhere). The inspector lists the elements that reach past the screen. |
| **Tap Targets Too Small on a Phone**<br>`mobile.small_tap_targets` | Warning | Low | Links, buttons or fields smaller than 24 by 24 pixels with another one too close, on a screen 390 pixels wide, so people tap the wrong one (WCAG 2.5.8). Links inside a sentence and standard checkboxes are not counted. | Add padding until each one is at least 24 by 24 pixels, or leave more room between them. |
| **Small Text on a Phone**<br>`mobile.small_text` | Warning | Low | More than 40% of the visible text is smaller than 12 pixels on a screen 390 pixels wide, so people have to zoom in to read it. | Use at least 16 pixels for body text and 12 pixels for small print. |

[Back to the category index](#category-index)

## Accessibility

17 checks. The last one needs [`--axe`](JavaScript-Rendering#axe-core). *Low Text Contrast*, *No Visible Keyboard Focus* and *Click Handlers Not Reachable by Keyboard* are measured in the browser, so they need [JavaScript rendering](JavaScript-Rendering). See also [Accessibility and WCAG report](Accessibility-and-WCAG-Report). 

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing HTML Lang**<br>`a11y.missing_lang` | Warning | Medium | No lang on &lt;html&gt;, so screen readers may use the wrong pronunciation. | Add &lt;html lang="en"&gt; (or the right language). |
| **Invalid HTML Lang**<br>`a11y.invalid_lang` | Warning | Medium | The lang attribute is not a valid language code. | Use a valid BCP 47 code such as en or en-GB. |
| **Links Without Discernible Text**<br>`a11y.links_without_text` | Warning | Medium | Links with no text or label are announced as just 'link'. | Give every link text or an aria-label. |
| **Buttons Without Accessible Name**<br>`a11y.buttons_without_name` | Warning | Medium | Buttons with no text or label cannot be understood by screen-reader users. | Add text or an aria-label. |
| **Form Fields Without Labels**<br>`a11y.inputs_without_label` | Warning | Medium | Inputs with no associated label are hard to use with assistive technology. | Associate a &lt;label&gt; with every field. |
| **Iframes Without Title**<br>`a11y.iframe_title` | Warning | Low | Iframes without a title are announced without context. | Add a descriptive title attribute. |
| **Duplicate Element IDs**<br>`a11y.duplicate_ids` | Warning | Low | Repeated id values break label associations, ARIA references and in-page links. | Make every id unique. |
| **Positive Tabindex**<br>`a11y.positive_tabindex` | Warning | Low | tabindex values above 0 override the natural keyboard order and confuse keyboard users. | Use tabindex 0 or -1 and order the DOM instead. |
| **Missing Main Landmark**<br>`a11y.missing_main` | Opportunity | Low | No &lt;main&gt; element, so screen-reader users cannot jump straight to the content. | Wrap the primary content in &lt;main&gt;. |
| **Autoplaying Media With Sound**<br>`a11y.autoplay` | Warning | Medium | Audio or unmuted video that plays automatically disrupts visitors and screen readers. | Don't autoplay with sound; offer play controls. |
| **Videos Without Captions**<br>`a11y.video_captions` | Warning | Medium | &lt;video&gt; elements with no captions track exclude deaf and hard-of-hearing visitors. | Add &lt;track kind="captions"&gt;. |
| **Tables Without Header Cells**<br>`a11y.table_headers` | Opportunity | Low | Data tables with no &lt;th&gt; cells are hard to understand with a screen reader. | Mark header cells with &lt;th&gt; (or role=presentation for layout tables). |
| **Body Hidden From Assistive Technology**<br>`a11y.aria_hidden_body` | Issue | High | aria-hidden="true" on &lt;body&gt; hides the entire page from screen readers. | Remove aria-hidden from the body. |
| **Low Text Contrast**<br>`a11y.low_contrast` | Issue | Medium | Text whose colour contrast with its background is below the WCAG 1.4.3 (AA) minimum: 4.5:1, or 3:1 for large text. Measured from computed styles in the rendered page; text over images or gradients is skipped, not guessed. | Darken the text or lighten the background until it reaches the minimum ratio. The inspector lists the colours and ratios. |
| **No Visible Keyboard Focus**<br>`a11y.focus_not_visible` | Warning | Medium | Elements reached with the Tab key that look the same focused and unfocused (no outline, shadow, colour or position change), often from outline:none. Keyboard users cannot see where they are (WCAG 2.4.7). | Keep or add a clear :focus-visible style, such as an outline, on links, buttons and form fields. |
| **Click Handlers Not Reachable by Keyboard**<br>`a11y.click_not_keyboard` | Warning | Medium | Elements such as &lt;div&gt; or &lt;span&gt; with mouse click handlers that cannot get keyboard focus, so keyboard and switch users cannot use them (WCAG 2.1.1). Handlers delegated to the page root are not detected. | Use a &lt;button&gt; or &lt;a href&gt; instead, or add tabindex="0", a role and key handlers. |
| **WCAG Rules Failed in axe-core**<br>`a11y.axe` | Issue | Medium | axe-core, the open-source accessibility engine by Deque Systems, found elements that break its rules for WCAG 2.2 level A or AA: ARIA roles and attributes, names of controls, form labels, lists, tables, frames and more. Some of its rules overlap with other checks here. Contrast has its own check. | The inspector and render_details.csv list each rule, how serious it is and the first elements. Every rule is explained at dequeuniversity.com/rules/axe. |

[Back to the category index](#category-index)

## Validation

12 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Missing Doctype**<br>`validation.missing_doctype` | Warning | Medium | Without &lt;!DOCTYPE html&gt;, browsers use quirks mode and layouts can break. | Start the document with &lt;!DOCTYPE html&gt;. |
| **Missing &lt;head&gt; Element**<br>`validation.missing_head` | Warning | Low | The document has no &lt;head&gt; tag, relying on the parser to infer it. | Add explicit &lt;head&gt; and &lt;body&gt; elements. |
| **Multiple &lt;head&gt; Elements**<br>`validation.multiple_head` | Issue | High | More than one &lt;head&gt;. Metadata in the extra one may be ignored. | Merge into a single &lt;head&gt;. |
| **Multiple &lt;body&gt; Elements**<br>`validation.multiple_body` | Issue | Medium | More than one &lt;body&gt; tag, usually from template includes. | Keep a single &lt;body&gt;. |
| **Invalid Elements in &lt;head&gt;**<br>`validation.invalid_in_head` | Issue | High | Elements such as &lt;div&gt;, &lt;img&gt; or &lt;iframe&gt; in the head make browsers and Google close the head early, so later meta tags (robots, canonical, hreflang) can be ignored. | Move non-metadata elements into the &lt;body&gt;. |
| **Missing Character Encoding**<br>`validation.missing_charset` | Warning | Medium | Neither the Content-Type header nor a meta tag declares the charset, so text may display garbled. | Add &lt;meta charset="utf-8"&gt; as the first element in the head. |
| **Not UTF-8**<br>`validation.non_utf8` | Opportunity | Low | The page uses a legacy encoding instead of UTF-8. | Convert content to UTF-8. |
| **Charset Header and Meta Conflict**<br>`validation.charset_mismatch` | Warning | Medium | The HTTP header and the meta tag declare different encodings. | Make them agree (ideally both UTF-8). |
| **Deprecated HTML Elements**<br>`validation.deprecated_tags` | Warning | Low | Obsolete elements such as &lt;center&gt;, &lt;font&gt; or &lt;marquee&gt;. | Replace them with CSS and modern elements. |
| **Missing Content-Type Header**<br>`validation.missing_content_type` | Warning | Medium | The server sends no Content-Type, so browsers have to guess. | Send Content-Type: text/html; charset=utf-8. |
| **Uses &lt;base href&gt;**<br>`validation.base_href` | Warning | Low | A base element changes how every relative link resolves, a common source of broken links. | Remove &lt;base&gt; and use root-relative links, unless it is required. |
| **Content-Language Conflicts With HTML Lang**<br>`validation.content_language_mismatch` | Warning | Low | The Content-Language header and &lt;html lang&gt; name different languages. | Make them agree. |

[Back to the category index](#category-index)

## AMP

3 checks.  

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **AMP Link Not 200**<br>`amp.link_not_200` | Issue | High | The page's amphtml link points at a URL that does not return 200. | Fix or remove the amphtml link. |
| **AMP Page Missing Canonical**<br>`amp.missing_canonical` | Issue | High | AMP pages must link to their canonical (non-AMP or self) URL. | Add a canonical link to the AMP page. |
| **AMP Link Target Is Not AMP**<br>`amp.target_not_amp` | Warning | Medium | The amphtml link points at a page that is not marked as AMP. | Point amphtml at the AMP version, or remove it. |

[Back to the category index](#category-index)

## AI Search

9 checks. Most of these checks use the AI crawler access test that runs after the crawl (skip it with `--no-ai-bots`). See [AI search readiness](AI-Search-Readiness). 

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **AI Search Crawler Blocked by Firewall or CDN**<br>`ai.search_bot_firewall_blocked` | Issue | High | robots.txt allows an AI search crawler (such as OAI-SearchBot, Claude-SearchBot or PerplexityBot), but the server or CDN refused it: a 4xx/5xx status, a bot challenge or a captcha, while a normal request got the page. The crawler cannot read the page, so it cannot show or cite it in AI search answers, even though robots.txt says it may. This usually comes from a bot-protection setting (for example a "block AI bots" switch or a WAF rule) rather than a deliberate choice. Tested with the crawler's published user agent; the real crawler also comes from its vendor's IP ranges, which some firewalls verify, so confirm in your CDN or firewall logs. | In the CDN or firewall settings, allow (or verify by IP and allow) the AI search crawlers you want to appear in. If you do not want them, disallow them in robots.txt instead so the policy is explicit. |
| **AI Search Crawler Disallowed in Robots.txt**<br>`ai.search_bot_robots_blocked` | Issue | Medium | robots.txt disallows this page for an AI search or answer crawler (such as OAI-SearchBot, Claude-SearchBot, PerplexityBot or Applebot). These crawlers build the indexes AI search engines answer from, so the page will not be cited or linked there. Search crawlers are separate from training crawlers: you can block training and still allow search. | If you want to appear in AI search answers, remove the Disallow for these user agents (or add an Allow group for them). Keep training crawlers such as GPTBot and ClaudeBot blocked separately if that is your policy. |
| **AI User-Triggered Fetcher Blocked**<br>`ai.user_fetcher_blocked` | Warning | Medium | A fetcher that an AI assistant sends when a person asks about this page (ChatGPT-User, Claude-User, Perplexity-User and similar) was refused by the server or CDN, or is disallowed in robots.txt by a vendor that obeys it. People who paste your link into an assistant will get an answer without your content. | Allow these user agents in your CDN or firewall, and in robots.txt unless you intend to keep assistants away from the page. |
| **AI Training Crawler Blocked by Firewall but Allowed in Robots.txt**<br>`ai.training_bot_firewall_only` | Warning | Low | An AI training crawler (such as GPTBot, ClaudeBot or CCBot) is refused by the server or CDN while robots.txt allows it. Blocking training crawlers is a valid choice, but the two signals disagree: crawlers that respect robots.txt keep trying and getting errors, and anyone reading your robots.txt sees a policy you do not apply. | Decide on a policy. To block training, also disallow these user agents in robots.txt. To allow it, relax the CDN or firewall rule. |
| **AI Crawler Gets Much Less Content**<br>`ai.different_content` | Warning | Medium | With an AI crawler's user agent the page answered 200 but with less than half the words of a normal request. The crawler indexes or quotes the thinner version. This can be bot-specific rendering, a consent or paywall layer shown only to bots, or a misconfigured cache. | Serve AI crawlers the same main content as visitors (or decide deliberately what they may see), then test again. |
| **Noindex for a Specific AI Crawler**<br>`ai.bot_noindex` | Warning | Medium | The page has a robots meta tag or X-Robots-Tag header that names an AI crawler (for example &lt;meta name="GPTBot" content="noindex"&gt; or "X-Robots-Tag: PerplexityBot: noindex"), or that crawler was served a noindex a normal request did not get. Crawlers that honour it will leave the page out of their index. Not every AI vendor documents support for bot-specific meta tags. | Remove the bot-specific noindex if you want the page in that AI product; keep it if exclusion is intended. |
| **Content Invisible to AI Crawlers Without JavaScript**<br>`ai.js_only_content` | Warning | Medium | The raw HTML has fewer than 50 words but loads heavy scripts, so the content probably appears only after JavaScript runs. Most AI crawlers (GPTBot, ClaudeBot, PerplexityBot and others) do not run JavaScript, so they see an almost empty page. | Server-render or pre-render the main content so it is in the HTML response. |
| **Few Self-Contained Sections**<br>`ai.low_quotability` | Opportunity | Low | Fewer than half of this page's main-content sections (3 or more, each a heading and at least 40 words) stand alone. AI answers quote passages, and a passage is easiest to quote when its first sentence answers a question heading directly and is not over 40 words, it does not open with "This" or "It", it is at most 300 words long, and it contains concrete facts such as numbers or names. The weakest section is shown in the AI Search view. | Rewrite weak sections: put a short, direct answer that names the topic in the first sentence after each heading, replace opening pronouns with the noun, add specifics, and split very long sections. |
| **All AI Training Crawlers Blocked**<br>`ai.training_all_blocked` | Opportunity | Low | Every AI training crawler tested (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Meta-ExternalAgent, Bytespider, Amazonbot) is disallowed or refused on the start page. This is a policy choice, not an error: it keeps your content out of future model training. It does not by itself remove you from AI search answers, which use separate search crawlers. | No action needed if this is intended. Check that AI search crawlers are still allowed if you want to be cited in AI answers. |

[Back to the category index](#category-index)

## Rendering

9 checks. These checks compare the raw HTML with the page after JavaScript runs, so they only produce results when [JavaScript rendering](JavaScript-Rendering) is on. 

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Content Only Visible After JavaScript**<br>`render.content_js_only` | Warning | High | A large share of the page's text appears only after JavaScript runs. Google renders pages, but later and not always; most AI crawlers and many tools read only the raw HTML, so they miss this content. | Render the main content on the server (SSR, static generation or pre-rendering) so it is in the HTML response. |
| **Internal Links Only in Rendered HTML**<br>`render.links_js_only` | Warning | Medium | Internal links that exist only after JavaScript runs. Crawlers that do not render cannot follow them, and Google discovers them later. | Output navigation and internal links as plain &lt;a href&gt; elements in the HTML response. |
| **Title Changed by JavaScript**<br>`render.title_changed` | Warning | Medium | The &lt;title&gt; after rendering differs from the one in the raw HTML, so crawlers that do not render see a different title from Google. | Serve the final title in the HTML response. |
| **H1 Changed by JavaScript**<br>`render.h1_changed` | Warning | Low | The first H1 after rendering differs from the raw HTML (added, removed or rewritten by JavaScript). | Serve the final H1 in the HTML response. |
| **Canonical Changed by JavaScript**<br>`render.canonical_changed` | Issue | High | The canonical URL after rendering differs from the raw HTML (added, removed or changed). Google may use either one, and crawlers that do not render only see the raw one. | Put the correct canonical in the HTML response and do not change it with JavaScript. |
| **Meta Robots Changed by JavaScript**<br>`render.robots_changed` | Issue | High | The meta robots directives after rendering differ from the raw HTML. Google applies the stricter of the two, so a noindex added or removed by JavaScript is unreliable. | Serve the intended robots directives in the HTML response and do not change them with JavaScript. |
| **JavaScript Errors**<br>`render.js_errors` | Warning | Medium | The page logged uncaught exceptions or console errors while rendering. Errors can stop content, links or tracking from loading. | Open the page with the browser console open, and fix the errors listed in the inspector. |
| **Render Timeout**<br>`render.timeout` | Warning | Medium | The page had not finished loading when the render time limit ran out (the timeout setting). Slow or never-ending requests delay rendering for Google too. | Find the slow or hanging requests (scripts, APIs, third parties) and make the page finish loading quickly. |
| **Page Could Not Be Rendered**<br>`render.failed` | Warning | Low | The browser could not render this page (navigation error or crash), so rendered checks were skipped for it. | Open the page in a browser and check that it loads; see the error in the inspector. |

[Back to the category index](#category-index)

## Core Web Vitals

12 checks. These checks use real-user field data from the Chrome UX Report, so they only produce results when you add a CrUX API key. See [Core Web Vitals](Core-Web-Vitals). 

| Check | Type | Priority | What it means | How to fix |
| --- | --- | --- | --- | --- |
| **Poor LCP (URL)**<br>`cwv.lcp_poor` | Issue | High | Real Chrome users' Largest Contentful Paint (LCP) on this URL, at the 75th percentile (Chrome UX Report, phone or desktop), is rated poor. Largest Contentful Paint (LCP) measures how long the main content takes to appear (good: 2.5 s or less, poor: over 4 s). | Speed up the server response, preload and compress the LCP image, and remove render-blocking CSS and JavaScript. |
| **Poor LCP (Whole Site)**<br>`cwv.origin_lcp_poor` | Issue | High | Across the whole origin, real Chrome users' Largest Contentful Paint (LCP) at the 75th percentile (Chrome UX Report, phone or desktop) is rated poor. Reported on the start URL. Largest Contentful Paint (LCP) measures how long the main content takes to appear (good: 2.5 s or less, poor: over 4 s). | Speed up the server response, preload and compress the LCP image, and remove render-blocking CSS and JavaScript. |
| **Needs Improvement LCP (URL)**<br>`cwv.lcp_needs_improvement` | Warning | Medium | Real Chrome users' Largest Contentful Paint (LCP) on this URL, at the 75th percentile (Chrome UX Report, phone or desktop), is rated needs improvement. Largest Contentful Paint (LCP) measures how long the main content takes to appear (good: 2.5 s or less, poor: over 4 s). | Speed up the server response, preload and compress the LCP image, and remove render-blocking CSS and JavaScript. |
| **Needs Improvement LCP (Whole Site)**<br>`cwv.origin_lcp_needs_improvement` | Warning | Medium | Across the whole origin, real Chrome users' Largest Contentful Paint (LCP) at the 75th percentile (Chrome UX Report, phone or desktop) is rated needs improvement. Reported on the start URL. Largest Contentful Paint (LCP) measures how long the main content takes to appear (good: 2.5 s or less, poor: over 4 s). | Speed up the server response, preload and compress the LCP image, and remove render-blocking CSS and JavaScript. |
| **Poor INP (URL)**<br>`cwv.inp_poor` | Issue | High | Real Chrome users' Interaction to Next Paint (INP) on this URL, at the 75th percentile (Chrome UX Report, phone or desktop), is rated poor. Interaction to Next Paint (INP) measures how quickly the page responds to taps, clicks and key presses (good: 200 ms or less, poor: over 500 ms). | Break up long JavaScript tasks, defer non-essential scripts and reduce third-party code. |
| **Poor INP (Whole Site)**<br>`cwv.origin_inp_poor` | Issue | High | Across the whole origin, real Chrome users' Interaction to Next Paint (INP) at the 75th percentile (Chrome UX Report, phone or desktop) is rated poor. Reported on the start URL. Interaction to Next Paint (INP) measures how quickly the page responds to taps, clicks and key presses (good: 200 ms or less, poor: over 500 ms). | Break up long JavaScript tasks, defer non-essential scripts and reduce third-party code. |
| **Needs Improvement INP (URL)**<br>`cwv.inp_needs_improvement` | Warning | Medium | Real Chrome users' Interaction to Next Paint (INP) on this URL, at the 75th percentile (Chrome UX Report, phone or desktop), is rated needs improvement. Interaction to Next Paint (INP) measures how quickly the page responds to taps, clicks and key presses (good: 200 ms or less, poor: over 500 ms). | Break up long JavaScript tasks, defer non-essential scripts and reduce third-party code. |
| **Needs Improvement INP (Whole Site)**<br>`cwv.origin_inp_needs_improvement` | Warning | Medium | Across the whole origin, real Chrome users' Interaction to Next Paint (INP) at the 75th percentile (Chrome UX Report, phone or desktop) is rated needs improvement. Reported on the start URL. Interaction to Next Paint (INP) measures how quickly the page responds to taps, clicks and key presses (good: 200 ms or less, poor: over 500 ms). | Break up long JavaScript tasks, defer non-essential scripts and reduce third-party code. |
| **Poor CLS (URL)**<br>`cwv.cls_poor` | Issue | High | Real Chrome users' Cumulative Layout Shift (CLS) on this URL, at the 75th percentile (Chrome UX Report, phone or desktop), is rated poor. Cumulative Layout Shift (CLS) measures how much the layout jumps while loading (good: 0.1 or less, poor: over 0.25). | Give images, embeds and ads fixed dimensions and avoid inserting content above existing content. |
| **Poor CLS (Whole Site)**<br>`cwv.origin_cls_poor` | Issue | High | Across the whole origin, real Chrome users' Cumulative Layout Shift (CLS) at the 75th percentile (Chrome UX Report, phone or desktop) is rated poor. Reported on the start URL. Cumulative Layout Shift (CLS) measures how much the layout jumps while loading (good: 0.1 or less, poor: over 0.25). | Give images, embeds and ads fixed dimensions and avoid inserting content above existing content. |
| **Needs Improvement CLS (URL)**<br>`cwv.cls_needs_improvement` | Warning | Medium | Real Chrome users' Cumulative Layout Shift (CLS) on this URL, at the 75th percentile (Chrome UX Report, phone or desktop), is rated needs improvement. Cumulative Layout Shift (CLS) measures how much the layout jumps while loading (good: 0.1 or less, poor: over 0.25). | Give images, embeds and ads fixed dimensions and avoid inserting content above existing content. |
| **Needs Improvement CLS (Whole Site)**<br>`cwv.origin_cls_needs_improvement` | Warning | Medium | Across the whole origin, real Chrome users' Cumulative Layout Shift (CLS) at the 75th percentile (Chrome UX Report, phone or desktop) is rated needs improvement. Reported on the start URL. Cumulative Layout Shift (CLS) measures how much the layout jumps while loading (good: 0.1 or less, poor: over 0.25). | Give images, embeds and ads fixed dimensions and avoid inserting content above existing content. |

[Back to the category index](#category-index)

---

**Next steps:** [Issues panel](Issues-Panel) · [Rule packs](Rule-Packs) · [Writing rule packs](Writing-Rule-Packs) · [Command line](Command-Line)
