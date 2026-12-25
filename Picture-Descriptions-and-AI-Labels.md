Since 1.5.0. Two tools for the pictures of a site: one suggests descriptions for those that have none, the other shows which picture files say they were made with AI.

## Picture descriptions

Alt text tells people who cannot see a picture, and search engines, what is in it. The picture description writer finds the pictures that need one and asks a vision model for a suggestion.

In the app: open or run a crawl, then **Tools → Picture description writer**. Choose a service with **Change…**, set how many pictures to describe, and press **Write descriptions**. **Export CSV…** saves the list.

On the command line, with a saved crawl:

```
shouting-toad alt-text report/crawl.shoutingtoad --ai-url http://localhost:11434/v1 --model qwen3.5:4b
```

### Which pictures

- No alt attribute at all, or a generic word ("image") or a file name ("IMG_1.png") as alt text.
- `alt=""` is left alone: it marks a decorative picture on purpose.
- The pictures on most pages come first. `--max` sets how many (50 unless you change it).
- JPEG, PNG, WebP and GIF up to 5 MB.

### Which service

| Service | Cost | Where the pictures go |
|---|---|---|
| A vision model on your computer (Ollama, LM Studio): `--ai-url` and `--model` | Free | They stay with you |
| `--ai openai`, `--ai anthropic` or `--ai gemini`, with your own key in `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or `GEMINI_API_KEY` | The service charges you for each picture | To that service |

No service is chosen for you, and nothing is sent before you choose one. The model must be able to see pictures; a text-only model cannot do this.

**Read every suggestion before you use it.** A model can be wrong about what it sees, and it does not know why the picture is on the page. Nothing on your site is changed.

## AI labels

Some image tools write into the file that it was made or edited with AI. `--ai-labels` reads that:

```
shouting-toad crawl https://example.com --ai-labels --out report
```

In the app, tick **Read AI labels in pictures** in [Spider settings](Spider-Settings) before the crawl. The answer is in the **Images** tab, in the **AI Label** column of `images.csv`, and counted in the summary.

It reads the IPTC digital source type in the XMP data, and C2PA content credentials.

- **A picture without a label can still be made with AI.** Many tools write no label, and many websites remove it when they resize a picture.
- It shows what the file claims. The signature in the credentials is not verified.
- It downloads every picture, so a crawl takes longer. On our own site it took 32 seconds instead of 10.

Two uses: before a product feed goes out, and to see whether your website removes the labels.
