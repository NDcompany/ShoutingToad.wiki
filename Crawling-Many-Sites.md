This page is about long runs from the [command line](Command-Line): a list of thousands of URLs, or many different sites. It describes version 1.1.1 and newer.

## A good starting command

```text
shouting-toad list urls.txt --out run1 --threads 16 --delay 1000 --no-external --no-resources --format ndjson
```

- `--delay` is the pause between requests to the **same host**, so many threads stay polite as long as the list covers many sites.
- `--no-external` and `--no-resources` skip the links, images, CSS and scripts on each page.
- `--format ndjson` writes `pages.ndjson` while the run goes on, one JSON object per URL. See the [field list](https://github.com/NDcompany/ShoutingToad/blob/main/docs/ndjson.md).

## When a run stops

Run the same command again with `--resume` and the same `--out` folder. URLs already in `pages.ndjson` are skipped.

### Many "Invalid argument (os error 22)" or "Too many open files" errors

Version 1.1.1 and older could run out of open files after about 1,000 sites on Linux (fewer on macOS), and every URL after that failed at once. Update to 1.2.0, or run `ulimit -n 10240` in the same terminal before the crawl. Crawl the failed URLs again: they were never checked. That includes "Name or service not known" in the same run, which may not be a dead domain.

## Fetch the important pages of each site

```text
shouting-toad list homepages.txt --per-site-pages 3 --out run2
```

This follows links on each homepage to its price, booking, contact and similar pages, in several languages. Choose your own words with `--page-match`.

## What went wrong, per host

`hosts.csv` has one row per host. The main reasons are kept apart, so a problem on your side doesn't look like a web full of dead sites:

| In the reports | Meaning |
|---|---|
| Rate limited | The site asked us to slow down, and still did after the waits and the retry. Not checked, not broken |
| Bot check | A firewall answered instead of the page. Visitors usually get through |
| Local or temporary DNS failure | Your own network or DNS server failed. These are tried again at the end |
| No such domain | The domain does not exist |
| Timeout, "not tried" | An external host timed out six times in a row, so its other links were skipped |

If more than 3% of the URLs failed on your side, the run ends with exit code 3. Change the limit with `--max-local-errors`.

## Data you can collect

| File | How to get it |
|---|---|
| `tech.csv`: platforms, analytics and widgets | On by default; `--no-tech` turns it off |
| `schema.csv`: business details from JSON-LD | On by default |
| `robots.csv`: each host's robots.txt rules | On by default |
| `hosts.csv` with DNS records and a hosting guess | `--dns-records` |
| `contacts.csv`: role emails, social profiles, company IDs | `--contacts` |

A file is only written when there is something to put in it. `--exports hosts,tech` writes only the files you name.

## Keep the pages, ask questions later

```text
shouting-toad list urls.txt --save-html pages --out run3
shouting-toad reextract pages --extract "(GTM-[A-Z0-9]{4,9})" --out gtm.csv
shouting-toad list urls.txt --from-store pages --out run3-again
```

The second and third commands read the saved pages, so the sites are not visited again.

## Check a sample by hand

```text
shouting-toad sample run3/crawl.shoutingtoad --where "Status Code=404" -n 20 --recheck --out sample.csv
```

`sample` picks the same rows every time for the same `--seed`. `--recheck` fetches each URL again and shows what changed.
