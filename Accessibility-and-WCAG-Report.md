ShoutingToad checks every crawled page for common accessibility barriers, such as images without alt text, form fields without labels, missing page language and low text contrast, and turns the results into an **accessibility starter report** mapped to the WCAG 2.2 success criteria. The report helps you find problems early and prioritise fixes, and gives a starting point for work under the European Accessibility Act (EAA).

> **Read this first:** automated testing finds only part of the accessibility barriers on a site. ShoutingToad relates its checks to **17 of the 55** WCAG 2.2 Level A and AA success criteria, and even those 17 are only partly covered. A page with no failures here is not therefore accessible or compliant. The report says the same thing in a yellow box at the top, and it is not a conformance or legal compliance statement.

## Why accessibility matters for SEO and UX

Accessible pages work for more people: screen-reader users, keyboard-only users, people with low vision or colour blindness, older visitors and anyone on a small screen in bright sunlight. Many fixes help search engines too: alt text describes images to Google Images, a page title and `lang` attribute describe the page, and real links (`<a href>`) instead of click handlers are links crawlers can follow. In the EU, the **European Accessibility Act** applies accessibility requirements to many online shops, banking, transport and e-book services from 28 June 2025.

## The accessibility checks

All accessibility checks are in the **Accessibility** category of the [Issues panel](Issues-Panel). Tick **All checks** at the top of the panel to list checks that found nothing too. Here is the full list on the books crawl, with **All checks** on:

![The Accessibility category with All checks on; the three boxed checks need JavaScript rendering](images/accessibility-and-wcag-report-01-accessibility-checks.png)

Thirteen checks read the raw HTML, so they run on every crawl. The three **boxed** checks (**Low Text Contrast**, **No Visible Keyboard Focus** and **Click Handlers Not Reachable by Keyboard**) are measured in a real browser, so they only run when [JavaScript rendering](JavaScript-Rendering) is on.

| Check | Type / priority | What it finds | How to fix | WCAG |
|---|---|---|---|---|
| **Body Hidden From Assistive Technology** (`a11y.aria_hidden_body`) | Issue, High | `aria-hidden="true"` on `<body>` hides the entire page from screen readers. | Remove `aria-hidden` from the body. | 1.3.1, 4.1.2 |
| **Low Text Contrast** (`a11y.low_contrast`) *rendering* | Issue, Medium | Text whose colour contrast with its background is below the WCAG 1.4.3 (AA) minimum: 4.5:1, or 3:1 for large text. Measured from the computed styles in the rendered page; text over images or gradients is skipped, not guessed. | Darken the text or lighten the background until it reaches the minimum ratio. The Rendered tab lists the colours and ratios. | 1.4.3 |
| **WCAG Rules Failed in axe-core** (`a11y.axe`) *`--axe`* | Issue, Medium | axe-core found elements that break its rules for WCAG level A or AA. The report has a table of the rules. See [axe-core](JavaScript-Rendering#axe-core). | The Rendered tab and `render_details.csv` name the rules and elements. | per rule |
| **Missing HTML Lang** (`a11y.missing_lang`) | Warning, Medium | No `lang` on `<html>`, so screen readers may use the wrong pronunciation. | Add `<html lang="en">` (or the right language). | 3.1.1 |
| **Invalid HTML Lang** (`a11y.invalid_lang`) | Warning, Medium | The `lang` attribute is not a valid language code. | Use a valid BCP 47 code such as `en` or `en-GB`. | 3.1.1 |
| **Links Without Discernible Text** (`a11y.links_without_text`) | Warning, Medium | Links with no text or label are announced as just "link". | Give every link text or an `aria-label`. | 2.4.4, 4.1.2 |
| **Buttons Without Accessible Name** (`a11y.buttons_without_name`) | Warning, Medium | Buttons with no text or label cannot be understood by screen-reader users. | Add text or an `aria-label`. | 4.1.2 |
| **Form Fields Without Labels** (`a11y.inputs_without_label`) | Warning, Medium | Inputs with no associated label are hard to use with assistive technology. | Associate a `<label>` with every field. | 1.3.1, 4.1.2 |
| **Autoplaying Media With Sound** (`a11y.autoplay`) | Warning, Medium | Audio or unmuted video that plays automatically disrupts visitors and screen readers. | Don't autoplay with sound; offer play controls. | 1.4.2 |
| **Videos Without Captions** (`a11y.video_captions`) | Warning, Medium | `<video>` elements with no captions track exclude deaf and hard-of-hearing visitors. | Add `<track kind="captions">`. | 1.2.2 |
| **No Visible Keyboard Focus** (`a11y.focus_not_visible`) *rendering* | Warning, Medium | Elements reached with the Tab key that look the same focused and unfocused (no outline, shadow, colour or position change), often caused by `outline:none`. Keyboard users cannot see where they are. | Keep or add a clear `:focus-visible` style, such as an outline, on links, buttons and form fields. | 2.4.7 |
| **Click Handlers Not Reachable by Keyboard** (`a11y.click_not_keyboard`) *rendering* | Warning, Medium | Elements such as `<div>` or `<span>` with mouse click handlers that cannot get keyboard focus, so keyboard and switch users cannot use them. Handlers delegated to the page root are not detected. | Use a `<button>` or `<a href>` instead, or add `tabindex="0"`, a role and key handlers. | 2.1.1 |
| **Iframes Without Title** (`a11y.iframe_title`) | Warning, Low | Iframes without a title are announced without context. | Add a descriptive `title` attribute. | 4.1.2 |
| **Duplicate Element IDs** (`a11y.duplicate_ids`) | Warning, Low | Repeated `id` values break label associations, ARIA references and in-page links. | Make every `id` unique. | 1.3.1 |
| **Positive Tabindex** (`a11y.positive_tabindex`) | Warning, Low | `tabindex` values above 0 override the natural keyboard order and confuse keyboard users. | Use `tabindex` 0 or -1 and order the DOM instead. | 2.4.3 |
| **Missing Main Landmark** (`a11y.missing_main`) | Opportunity, Low | No `<main>` element, so screen-reader users cannot jump straight to the content. | Wrap the primary content in `<main>`. | 2.4.1 |
| **Tables Without Header Cells** (`a11y.table_headers`) | Opportunity, Low | Data tables with no `<th>` cells are hard to understand with a screen reader. | Mark header cells with `<th>` (or `role=presentation` for layout tables). | 1.3.1 |

Checks from other categories are also used in the WCAG report because they are evidence of accessibility problems: image alt text checks (Images), image links without alt text and non-descriptive anchor text (Links), a missing page title (Page Titles), zoom disabled and viewport problems (Mobile), and meta refresh redirects (Redirects). See [the mapping table](#how-checks-map-to-wcag-22) below and the [Checks reference](Checks-Reference).

### How the browser-measured checks work

With rendering on, ShoutingToad measures these in the same browser visit that renders the page (see [JavaScript rendering](JavaScript-Rendering)):

- **Contrast:** for visible text elements, it reads the computed text colour, font size and weight and the stack of background colours behind the text, blends semi-transparent layers, and calculates the WCAG contrast ratio. Large text (24 px or more, or at least 18.66 px and bold) needs 3:1, other text 4.5:1. Elements inside scripts, SVG, hidden or disabled elements and `aria-hidden` content are ignored, and a failure only counts when the page script confirmed the background really is behind the text. Text over images or gradients is skipped rather than guessed.
- **Visible focus:** it presses **Tab** up to 15 times (stopping when focus leaves the page or wraps round) and compares each focused element with its unfocused look.
- **Click handlers:** it looks for elements with mouse click handlers that cannot receive keyboard focus.

### Seeing the details for a page

1. Click a check, for example **Low Text Contrast**, to list the affected pages. Select a page, then open the **Rendered** tab in the inspector.

   ![The Low Text Contrast check on the quotes crawl, with a page selected and the Rendered tab boxed](images/accessibility-and-wcag-report-02-low-contrast-check.png)

2. Scroll down in the Rendered tab to the accessibility part:

   ![Accessibility probe results in the Rendered tab](images/accessibility-and-wcag-report-03-contrast-in-rendered-tab.png)

   1. **Accessibility probes**: how many text elements were measured for contrast, how many are below the minimum, and how many elements were reached with the Tab key.
   2. **Low contrast text (WCAG 1.4.3)**: up to 10 failing colour pairs, worst first, as `ratio (needs minimum)  text colour on background  ×number of elements  "sample text"`. For example `1.92:1 (needs 4.5:1) #b3b3b3 on #f5f5f5 ×1 "Quotes by:"` is light grey text on an almost-white background at less than half the required contrast. Below it, when there are any, come **No visible keyboard focus (WCAG 2.4.7)** and **Click handlers not reachable by keyboard (WCAG 2.1.1)**, each with up to 10 elements.

## Creating the accessibility report

1. Crawl the site. For the most complete report, turn on **JavaScript rendering** first (**Configuration → Spider settings…**), otherwise contrast, visible focus and keyboard access are not measured and the report says so.
2. Click **Reports** in the menu bar, then **Accessibility (WCAG/EAA) report…**. The item is greyed out until there is crawl data.

   ![The Reports menu with Accessibility (WCAG/EAA) report highlighted](images/accessibility-and-wcag-report-04-reports-menu.png)

3. Your system's folder picker opens. Choose a folder and confirm.
4. ShoutingToad writes two files into that folder, **accessibility.html** and **accessibility.csv**, and shows **Saved accessibility.html and accessibility.csv to** *folder*. Existing files with the same names are replaced.

**Export → Everything to a folder…** also writes `accessibility.html` and `accessibility.csv`, together with the HTML audit report and all other CSV files (see [Saving, opening and exporting](Saving-Opening-and-Exporting)). The [command line](Command-Line) writes the same two files into its output folder on every `crawl` and `list` run, next to `report.html`.

## The accessibility.html report

Open `accessibility.html` in any browser. It is a single self-contained file (no internet connection needed) that you can email or print to PDF. These screenshots show the report for the quotes crawl, which was made with rendering on.

![Top of the accessibility report, with numbered parts](images/accessibility-and-wcag-report-05-report-top.png)

1. **Title and summary line**: the start URL, the date the report was created, and how many HTML pages were tested.
2. **The honest note**: *Automated testing covers only part of WCAG. Manual testing is required.*, followed by what automated testing cannot check (keyboard use, screen readers, zoom and reflow, content meaning, forms and errors, captions and media).
3. **EAA paragraph**: the EAA refers to the harmonised standard EN 301 549, whose web requirements are the WCAG Level A and AA success criteria. It states how many criteria the tool relates checks to (17 of 55; the other 38 are outside these checks and need manual testing) and how many of those have failures (**5 of the 16** in this example, made with an older version).
4. **Rendering note**: whether contrast (1.4.3), visible keyboard focus (2.4.7) and mouse-only click handlers (2.1.1) were measured in a real browser. Without rendering it says they were not measured and tells you to turn rendering on in Spider settings (or `--render`).

### Success criteria with automated checks

![The table of success criteria](images/accessibility-and-wcag-report-06-criteria-table.png)

One row per success criterion:

| Column | What it shows |
|---|---|
| **Success criterion** | The WCAG number and name, for example **1.4.3 Contrast (Minimum)**. |
| **Level** | A or AA. |
| **Result** | **Fails** (red) when at least one page fails a related check; **No failures found** (green) when the related checks found nothing; **Not tested** (grey) when no page was tested for it. Criteria whose checks all need rendering (1.4.3, 2.1.1, 2.4.7) are **Not tested** on a crawl without rendering. |
| **Pages tested** | Internal HTML pages the related checks ran on. For the three rendering-only criteria, only pages where the browser probes ran are counted. |
| **Passed** | Pages tested minus pages failing. |
| **Failed** | Pages failing at least one related check. |
| **Related checks** | The ShoutingToad checks mapped to this criterion, written as *Category: Name*, for example **Accessibility: Low Text Contrast** or **Mobile: Missing Viewport**. |

Under the table: *"No failures found" means the automated checks for that criterion found nothing on the pages tested. It does not mean the criterion is met.*

In the quotes example, **1.4.3 Contrast (Minimum)** fails on all 376 pages (the tag links use white text on light blue, 2.55:1), **1.4.10 Reflow** fails because the pages have no viewport meta tag, **2.4.1 Bypass Blocks** fails because there is no `<main>` landmark, and **1.3.1** and **4.1.2** fail on the two login pages, whose form fields have no labels.

### Affected URLs

Each failing criterion has a collapsible row. Click it to see up to 50 failing URLs, each with the checks it failed in brackets, for example *(Accessibility: Form Fields Without Labels)*. When more than 50 pages fail, the last line says **…and N more (see accessibility.csv)**.

![Affected URLs, with the first criterion opened](images/accessibility-and-wcag-report-07-affected-urls.png)

When nothing failed the section says **No failures were found by the automated checks.** The footer repeats that the report is not legal advice and not a conformance claim.

## The accessibility.csv file

The CSV has **one row per criterion and failing URL**; criteria without failures get one row with the last two columns empty. Open it in a spreadsheet to filter by criterion or URL, or to build a fix list.

| Column | What it contains |
|---|---|
| **Criterion** | WCAG number, for example `1.4.3`. |
| **Name** | Criterion name, for example `Contrast (Minimum)`. |
| **Level** | `A` or `AA`. |
| **Status** | `Fails`, `No failures found` or `Not tested`. |
| **Pages Tested** | Pages the related checks ran on. |
| **Pages Failing** | Pages failing at least one related check (repeated on every row of the criterion). |
| **Check IDs** | The related check IDs, separated by spaces. |
| **URL** | One failing page (empty when nothing failed). |
| **Failed Checks** | The check IDs this URL failed, separated by spaces. |

Real rows from the quotes crawl:

```
Criterion,Name,Level,Status,Pages Tested,Pages Failing,Check IDs,URL,Failed Checks
1.1.1,Non-text Content,A,No failures found,376,0,images.missing_alt_attribute images.generic_alt images.filename_alt links.image_link_no_alt,,
1.3.1,Info and Relationships,A,Fails,376,2,a11y.table_headers a11y.inputs_without_label a11y.duplicate_ids a11y.aria_hidden_body,https://quotes.toscrape.com/login,a11y.inputs_without_label
1.4.3,Contrast (Minimum),AA,Fails,376,376,a11y.low_contrast,https://quotes.toscrape.com/js/,a11y.low_contrast
```

## How checks map to WCAG 2.2

A failed check is **evidence of a problem** under a criterion; passing it does not mean the criterion is met. One check can relate to several criteria.

| Criterion | Level | Related checks |
|---|---|---|
| 1.1.1 Non-text Content | A | Missing Alt Attribute, Generic Alt Text, File Name Used as Alt Text, Image Links Without Alt Text |
| 1.2.2 Captions (Prerecorded) | A | Videos Without Captions |
| 1.3.1 Info and Relationships | A | Tables Without Header Cells, Form Fields Without Labels, Duplicate Element IDs, Body Hidden From Assistive Technology |
| 1.4.2 Audio Control | A | Autoplaying Media With Sound |
| 1.4.3 Contrast (Minimum) | AA | Low Text Contrast *(rendering)* |
| 1.4.4 Resize Text | AA | Zoom Disabled |
| 1.4.10 Reflow | AA | Missing Viewport, Viewport Not Device Width, Page Scrolls Sideways on a Phone *(`--phone`)* |
| 2.1.1 Keyboard | A | Click Handlers Not Reachable by Keyboard *(rendering)* |
| 2.2.1 Timing Adjustable | A | Meta Refresh Redirect, Meta Refresh Page Reload |
| 2.4.1 Bypass Blocks | A | Missing Main Landmark |
| 2.4.2 Page Titled | A | Page Titles: Missing (no `<title>`) |
| 2.4.3 Focus Order | A | Positive Tabindex |
| 2.4.4 Link Purpose (In Context) | A | Image Links Without Alt Text, Links Without Discernible Text, Non-Descriptive Anchor Text |
| 2.4.7 Focus Visible | AA | No Visible Keyboard Focus *(rendering)* |
| 2.5.8 Target Size (Minimum) | AA | Tap Targets Too Small on a Phone *(`--phone`)* |
| 3.1.1 Language of Page | A | Missing HTML Lang, Invalid HTML Lang |
| 4.1.2 Name, Role, Value | A | Form Fields Without Labels, Body Hidden From Assistive Technology, Links Without Discernible Text, Buttons Without Accessible Name, Iframes Without Title |

WCAG 2.2 has 55 Level A and AA success criteria (4.1.1 Parsing is obsolete in WCAG 2.2 and not counted). The 38 not listed, for example error identification in forms, consistent navigation, audio descriptions or text spacing, need checks a crawler cannot do reliably, or human judgement.

## The European Accessibility Act in short

- The EAA (Directive (EU) 2019/882) requires many products and services sold in the EU, including e-commerce, consumer banking, e-books, passenger transport services and electronic communications, to be accessible. It applies from 28 June 2025. Rules and exemptions (for example for micro-enterprises providing services) are set in each country's national law.
- For websites and apps, compliance is presumed when you meet the harmonised standard **EN 301 549**, whose web requirements are the **WCAG Level A and AA** success criteria.
- An automated report like this one is a **starting point**: use it to find and fix the barriers a crawler can detect across many pages, then test manually (keyboard, screen reader, zoom, forms) and, ideally, with disabled users. Ask a qualified expert for legal advice and for a conformance statement.

## Limitations

- **Only part of WCAG.** 17 of 55 Level A/AA criteria have related checks (`--axe` adds rules for a few more), and each is only partly covered: for example 1.1.1 checks that alt text exists and is not obviously generic, not that it describes the image well.
- **Rendering-only checks.** Contrast, visible focus and keyboard access to click handlers need [JavaScript rendering](JavaScript-Rendering). Contrast over images and gradients is not measured; only the first 15 Tab stops of each page are probed; handlers delegated to the page root are not detected.
- **One state per page.** Pages are tested as they load, without logging in, opening menus, filling in forms or interacting with widgets.
- **Crawled pages only.** Pages the crawler did not reach (behind logins, blocked by robots.txt, excluded by your settings) are not tested.

## Tips

- Fix site-wide templates first: one contrast fix in the stylesheet or a `lang` attribute in the layout often clears hundreds of pages at once.
- Re-crawl and [compare crawls](Comparing-Crawls) to prove progress, or add the checks to your [CI pipeline](CI-and-GitHub-Actions), for example with `--fail-on-check a11y.missing_lang`.
- Keep the report together with your manual test results; the CSV makes a good issue-tracker import.

## Next steps

- [JavaScript rendering](JavaScript-Rendering): needed for the contrast, focus and keyboard checks.
- [HTML audit report](HTML-Audit-Report) · [Issues panel](Issues-Panel) · [Checks reference](Checks-Reference)
