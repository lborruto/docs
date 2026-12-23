# Today I Learned

A collection of concise write-ups on small things I learn day to day. Powered by [Datasette](https://datasette.io/) and deployed automatically to [Fly.io](https://fly.io/) via GitHub Actions.

Search these TILs at https://docs.luca-borruto.com/

<!-- count starts -->13<!-- count ends --> TILs so far. <a href="https://docs.luca-borruto.com/tils/feed.atom">Atom feed here</a>.

<!-- index starts -->
## pc

* [FormD T1 V2.1 SFF Build](https://github.com/lborruto/docs/blob/main/pc/formd-t1-build.md) - 2026-02-07

## links

* [Useful Links](https://github.com/lborruto/docs/blob/main/links/useful-links.md) - 2026-02-08

## scraping

* [Bypassing AWS WAF with Proof-of-Work Token Generation](https://github.com/lborruto/docs/blob/main/scraping/bypassing-aws-waf.md) - 2026-04-09
* [Bypassing Cloudflare with curl_cffi and Cookie Management](https://github.com/lborruto/docs/blob/main/scraping/bypassing-cloudflare.md) - 2026-04-09
* [Proxy Strategies for Web Scraping](https://github.com/lborruto/docs/blob/main/scraping/proxy-strategies.md) - 2026-04-09
* [Bypassing Akamai Bot Manager with a Real Browser](https://github.com/lborruto/docs/blob/main/scraping/bypassing-akamai.md) - 2026-04-09

## addons

* [jackstream in Docker](https://github.com/lborruto/docs/blob/main/addons/jackstream-docker.md) - 2026-04-22

## smart-home

* [Kelvin: self-hosted control for Cozytouch radiators](https://github.com/lborruto/docs/blob/main/smart-home/kelvin.md) - 2026-10-30

## mods

* [Magmagat for Mob of the Dead (Plutonium T6)](https://github.com/lborruto/docs/blob/main/mods/magmagat-mob-of-the-dead.md) - 2026-10-30

## side-projects

* [CollectValue: real market prices for trading cards in France](https://github.com/lborruto/docs/blob/main/side-projects/collectvalue.md) - 2026-10-30
* [indexof: a plain file server for the home network](https://github.com/lborruto/docs/blob/main/side-projects/indexof.md) - 2026-10-31
* [mcp-leclerc-drive: filling a Leclerc Drive cart from Claude](https://github.com/lborruto/docs/blob/main/side-projects/mcp-leclerc-drive.md) - 2026-11-01
* [sims2-ds-hd: The Sims 2 DS played like a console game](https://github.com/lborruto/docs/blob/main/side-projects/sims2-ds-hd.md) - 2026-11-13
<!-- index ends -->

---

## How It Works

1. **Write** a Markdown file in a topic folder (e.g. `python/my-trick.md`).
2. **Push to `main`** -- GitHub Actions builds a SQLite database, updates this README, and deploys a Datasette instance to Fly.io.
3. **Browse** the live site with full-text search, topic browsing, Atom feeds, and a GraphQL API.

### Key Components

| File | Purpose |
|---|---|
| `build_database.py` | Scans `*/*.md` files, renders Markdown via GitHub API, stores in SQLite |
| `update_readme.py` | Regenerates README index from the database |
| `metadata.yaml` | Datasette configuration: title, feeds, search queries, plugins |
| `templates/` | Custom Datasette HTML templates |
| `plugins/` | Custom Datasette plugins |

---

## Setup

### Prerequisites

- A [Fly.io](https://fly.io/) account (free tier works)
- The [Fly CLI](https://fly.io/docs/hands-on/install-flyctl/) installed

### Deploy

1. Create a Fly app:
   ```bash
   fly apps create your-app-name
   ```
2. Get a deploy token:
   ```bash
   fly tokens create deploy -a your-app-name
   ```
3. Add these to your GitHub repo:
   - **Secret** `FLY_TOKEN` -- the deploy token from step 2
   - **Variable** `FLY_APP_NAME` -- your app name from step 1
   (Settings > Secrets and variables > Actions)
4. Push to `main` -- the workflow handles the rest.

### Custom Domain

To point `docs.yourdomain.com` at your Fly app:

1. Add a CNAME in your DNS: `docs` -> `your-app-name.fly.dev.`
2. Add the certificate in Fly:
   ```bash
   fly certs create docs.yourdomain.com -a your-app-name
   ```

---

## How to Write a TIL

Each TIL is a [GitHub-Flavored Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) file inside a topic folder:

```
topic-name/my-til-title.md
```

The folder name becomes the **topic**, the filename (minus `.md`) becomes the **slug**.

The only requirement is that the file starts with a `# Title` on the first line -- this is extracted as the TIL title. Everything after it is the body.

```markdown
# Title of Your TIL

Content goes here.
```

### Tips

- Keep TILs short and focused on a single concept.
- Use descriptive filenames with hyphens: `parsing-json-with-jq.md`.
- Use lowercase for topic folder names: `python/`, `github-actions/`, `docker/`.
- The first paragraph is used as the summary/preview on the website.
- Dates are extracted automatically from git history -- no need to add them manually.
