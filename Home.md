**The ShoutingToad SEO Spider is a website crawler that audits your site for over 300 SEO issues to help improve both SEO, and UX and more.**

It is free and open source (AGPL-3.0), made by N&D Co., and runs on Windows, macOS and Linux. Point it at a website and it visits every page the way a search engine would. It then checks each page against **484 built-in checks in 30 categories**: broken links, redirects, titles, descriptions, headings, canonicals, hreflang, structured data, security headers, performance, accessibility, AI search readiness and more. Every finding tells you what is wrong, why it matters and how to fix it.

[![ShoutingToad main window with a crawl of books.toscrape.com loaded](images/home-01-main-window.png)](images/home-01-main-window.png)

This wiki is the complete user guide. It covers every menu, dialog, option and command, with a screenshot for every step. The examples use [books.toscrape.com](https://books.toscrape.com/) and [quotes.toscrape.com](https://quotes.toscrape.com/), two public practice sites built for testing crawlers, so you can follow along and get the same results.

## Start here

1. **[Installation](Installation)**: download and install ShoutingToad on Windows, macOS or Linux.
2. **[Quick start: your first crawl](Quick-Start)**: crawl a site and read the results in five minutes.
3. **[The interface](The-Interface)**: a guided tour of every part of the window.

## The guide

### Reading your results
| Page | What you will learn |
|---|---|
| [Overview dashboard](Overview-Dashboard) | The health score, the summary cards, top findings, response codes, crawl depth and content types |
| [Issues panel](Issues-Panel) | Issues, Warnings and Opportunities, priorities, categories, and filtering URLs by a finding |
| [URL table](URL-Table) | Quick filters, search, every column, and sorting |
| [URL inspector](URL-Inspector) | Everything about one URL: details, issues, inlinks, outlinks, images, headers, SERP snippet, structured data, rendered HTML and Core Web Vitals |

### Setting up a crawl
| Page | What you will learn |
|---|---|
| [Spider settings](Spider-Settings) | Every crawl option: limits, speed, user agent, robots.txt, sitemaps, rendering and more |
| [List mode](List-Mode) | Auditing only the URLs you paste in |
| [Saving, opening and exporting](Saving-Opening-and-Exporting) | Crawl files and every CSV export |

### Reports and automation
| Page | What you will learn |
|---|---|
| [HTML audit report](HTML-Audit-Report) | The shareable report for clients and teams |
| [Accessibility and WCAG report](Accessibility-and-WCAG-Report) | Accessibility checks mapped to WCAG 2.2 and the European Accessibility Act |
| [Command line](Command-Line) | Every command and option for scripts and servers |
| [CI and GitHub Actions](CI-and-GitHub-Actions) | Stop SEO regressions before they ship, with pull request summaries and a health badge |

### Advanced analysis
| Page | What you will learn |
|---|---|
| [JavaScript rendering](JavaScript-Rendering) | Compare raw HTML with what browsers and Google see |
| [Core Web Vitals](Core-Web-Vitals) | Real-user LCP, INP and CLS from the Chrome UX Report |
| [AI search readiness](AI-Search-Readiness) | What ChatGPT, Claude, Perplexity and other AI crawlers can really fetch |
| [AI title and description writer](AI-Title-and-Description-Writer) | Suggested titles and meta descriptions, offline or with your own AI provider |
| [Picture descriptions and AI labels](Picture-Descriptions-and-AI-Labels) | Suggested alt text, and which pictures say they were made with AI |
| [Checking sources](Checking-Sources) | Whether an article's quotes and numbers are on the pages it links to |
| [Internal link finder](Internal-Link-Finder) | Pages that mention a topic but don't link to it |
| [Comparing crawls](Comparing-Crawls) | What changed between two crawls: new, fixed and changed findings |
| [Site migration](Site-Migration) | Map old URLs to new ones, export redirect rules, then validate them after launch |

### Extending and reference
| Page | What you will learn |
|---|---|
| [Rule packs](Rule-Packs) | Add extra checks for Shopify, WordPress, local SEO and e-commerce |
| [Writing rule packs](Writing-Rule-Packs) | Write your own checks in a simple text format, no coding needed |
| [Checks reference](Checks-Reference) | All 484 built-in checks with what they mean and how to fix them |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Answers to common problems |

## Why ShoutingToad

- **No limits, no account.** Crawl as many URLs as your computer can hold. No sign-up, no licence key, no tracking.
- **Every finding explains itself.** Each check has a plain description and a fix, a type (Issue, Warning or Opportunity) and a priority, so you know what to do first.
- **Built for today's search.** Includes AI crawler access tests, JavaScript rendering, Core Web Vitals field data and accessibility checks.
- **Works where you work.** A desktop app for exploring, plus a command line and CI mode for automation.
- **Extensible.** Anyone can add checks with [rule packs](Rule-Packs) and share them.

[![The Overview dashboard after a crawl](images/home-02-overview.png)](images/home-02-overview.png)

## Get help

- Found a bug or a wrong finding? [Open an issue](https://github.com/NDcompany/ShoutingToad/issues).
- Downloads: [latest release](https://github.com/NDcompany/ShoutingToad/releases/latest).
- Source code and licence: [github.com/NDcompany/ShoutingToad](https://github.com/NDcompany/ShoutingToad).
