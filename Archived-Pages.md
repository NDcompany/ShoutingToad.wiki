ShoutingToad can work with pages that are no longer live: copies in the Internet Archive's Wayback Machine, records in Common Crawl, and WARC files you already have. These commands need version 1.1.1 or newer and run from the [command line](Command-Line).

## Which one to use

| You want to | Use |
|---|---|
| See which captures of a page exist | `wayback list` |
| See how a page or site changed from year to year | `wayback history` |
| Get the files of an old site back | `wayback download` |
| Run the SEO checks on old versions of pages | `list --wayback` |
| Audit pages from Common Crawl | `list --cc-index` |
| Audit a WARC file | `list --warc` |

## List the captures of a page

```text
shouting-toad wayback list https://example.com/pricing --changes-only --out captures.csv
```

`--changes-only` drops captures that are identical to the one before. Add `--match prefix` or `--match host` for more than one page, and `--from` and `--to` to limit the dates. Dates can be as short as a year: `--from 2018`.

## Summarise the history

```text
shouting-toad wayback history https://example.com --match host --out history.csv
```

This writes one row per URL and year: the number of captures, the status codes, how often the content changed, and a link to a capture. It reads only the archive's index, so it is much quicker than downloading pages.

## Download an old site

```text
shouting-toad wayback download https://example.com --at 2019 --dry-run
shouting-toad wayback download https://example.com --at 2019 --page-requisites --local --dir old-site
```

Run it with `--dry-run` first: it prints how many files would be downloaded and writes nothing. `--at` takes the newest capture up to that date for each URL, `--page-requisites` adds the images, CSS and scripts the pages use, and `--local` rewrites the links so you can browse the copy offline.

Links that a page builds with JavaScript are not found. If you want to keep the original files, leave `--local` out, copy the folder, and run `shouting-toad wayback relink <folder>` on the copy.

Big sites take hours. Press Ctrl+C whenever you like; the same command continues where it stopped.

## Audit old versions of pages

Put the URLs in a text file, one per line:

```text
shouting-toad list urls.txt --wayback 2020 --out audit-2020
shouting-toad list urls.txt --cc-index CC-MAIN-2023-50 --out audit-cc
shouting-toad list --warc crawl.warc.gz --out audit-warc
```

You get the same reports as a live crawl. External links, images, CSS and scripts are not checked, because an archive only holds some of them. A slow archive can also set off the response time checks, so ignore those findings here. Common Crawl's index is often overloaded: if a URL comes back with "Common Crawl server returned HTTP 504", run the command again later.

To audit a site you downloaded with `wayback download`, use `shouting-toad list urls.txt --from-store old-site`.

## Being polite to the archives

ShoutingToad reads archive.org one request at a time: 20 index requests and 60 captures a minute by default. When the archive answers "too many requests" it waits. After three of those in a row it stops with exit code 4, and you can run the command again later. Only download whole sites you have a reason to ask for.
