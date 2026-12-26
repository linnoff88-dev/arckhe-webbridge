# WebBridge

[![WebBridge: a single path for your agents to read the web](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-webbridge/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Your AI agents read the web through a single path, and a page that one has already read, the other gets ready from the cache, without
downloading it again. WebBridge is a program that runs on your computer, for people who use more than one AI agent for research. It
delivers the main text of a page and lists the pages a site publishes. This is version 1.0.0: it does not search the internet and
does not open a browser. It needs Python 3.10 or newer.

## 📖 User guide

Complete guide, with nothing technical: **https://linnoff88-dev.github.io/arckhe-webbridge/guia/en/**

Build from scratch: [PLAYBOOK.en.md](PLAYBOOK.en.md)

## Ask your AI

```text
Read the repository https://github.com/linnoff88-dev/arckhe-webbridge (the README and the code in webbridge/). Explain to me in plain
language what WebBridge does and what it does not do yet. Do not install or change anything before I say yes. Once I say yes: download the
kit into a folder of mine, install it in a separate environment, run the tests and show me that they passed. Then tell me how
to register WebBridge as an MCP server in each agent I use, and only change the configuration once I say yes. To check,
read the same page twice and show me that the second time came from the cache.
```

## How much it costs

WebBridge is free and uses no AI or paid service to read. You need a computer with internet access and, to have an
agent making requests, the subscription it already requires (check the price on the official website). The text the agent receives counts toward
its usage limit.

## What's in the kit

This kit lets your agents read the web through a single path and reuse what has already been read. For that, you get:

- **Page reading** (`web_read`, command `read`): the main text of a public address, in Markdown.
- **Page list** (`web_map`, command `map`): reads a site's sitemap, RSS or Atom.
- **Shared cache**: stores what has been read and warns you when the text is the same as that of another address.
- **Three entry points**: terminal (`webbridge`), local API (`webbridge serve`) and MCP (`webbridge mcp`).
- **Read counts** (`webbridge stats`): total, hits and average time per method.
- **Automated tests** (`tests/`), **playbook** ([PLAYBOOK.en.md](PLAYBOOK.en.md)) and the **original proposal**
  ([PDF](docs/INEMA_Alternativas_ao_Firecrawl.pdf)).

---

## Technical installation

Prerequisites: Python 3.10+, [uv](https://docs.astral.sh/uv/) and git. Tested on Linux with Python 3.13.

```bash
git clone https://github.com/linnoff88-dev/arckhe-webbridge
cd webbridge
uv venv .venv && uv pip install -p .venv -e .
.venv/bin/python -m unittest discover -s tests     # should end with OK
```

The command is located at `.venv/bin/webbridge`. Activate the environment (`source .venv/bin/activate`) to call just `webbridge`.

### Commands

```bash
webbridge read https://pt.wikipedia.org/wiki/Web_scraping          # Markdown of the page
webbridge read https://pt.wikipedia.org/wiki/Web_scraping --json   # with "cache", "idade_s", "duplicate_of"
webbridge read <URL> --max-age 0                                    # ignores the cache and downloads again
webbridge map https://arckhe --limit 20                         # pages from the sitemap or feed
webbridge stats                                                     # reads per method
webbridge serve --port 8787                                         # API on 127.0.0.1
webbridge mcp                                                       # MCP server over stdio
```

Local API (GET only):

```bash
curl "http://127.0.0.1:8787/v1/read?url=https%3A%2F%2Fpt.wikipedia.org%2Fwiki%2FWeb_scraping"
curl "http://127.0.0.1:8787/v1/map?url=https%3A%2F%2Farckhe.pro&limit=20"
curl "http://127.0.0.1:8787/v1/stats"
```

### Registering the MCP

Run it inside the project folder, so that `$PWD` becomes the full path:

```bash
claude mcp add --scope user webbridge -- "$PWD/.venv/bin/webbridge" mcp     # Claude Code
codex mcp add webbridge -- "$PWD/.venv/bin/webbridge" mcp                   # Codex
```

Another agent with MCP over stdio: command `<pasta>/.venv/bin/webbridge`, argument `mcp`. Exposed tools:
`web_read` (`url`, `max_age`) and `web_map` (`url`, `limit`).

**What has been tested:** the command line, the API and the MCP protocol in automated tests. WebBridge **has not yet been tested
inside** Claude Code, Codex or any other running agent.

### Files

| File | What it is for |
|---|---|
| `webbridge/__init__.py` | the package version |
| `webbridge/rede.py` | downloads the page: validates the IP, robots.txt, size and redirects |
| `webbridge/nucleo.py` | `web_read`, `web_map`, SQLite cache and fetch log |
| `webbridge/servidor.py` | local API and MCP server |
| `webbridge/__main__.py` | the command line |
| `tests/test_webbridge.py` | 15 tests, without depending on any real site |
| `pyproject.toml` | installation and the `webbridge` command |

### Under the hood

- The cache is stored in `~/.local/share/arckhe-webbridge/cache.db` (change the folder with `WEBBRIDGE_HOME`). It is valid for 1 hour by default.
- The cache key ignores the fragment (`#...`), the default port and tracking parameters (`utm_*`, `fbclid`, `gclid`).
- Only public HTTP(S) URLs, on ports 80 and 443, without username and password. Private networks are refused at every redirect.
- Limit of 4 MB per response and 20 seconds per download. Reading is HTML only: PDFs and other files are refused.
- The API only responds to `127.0.0.1`/`localhost` and refuses requests with `Origin` (pages open in the browser).

### Does not exist yet

`web_search` (SearXNG or Brave), `web_crawl`, `web_extract`, `web_compare`, `web_monitor`, `web_archive`, `web_research`,
`web_validate`, browser/JavaScript (Playwright, Crawl4AI), Scrapling and paid services (Tavily, Apify, Firecrawl).

## The process, from start to finish

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Download the kit | `git clone https://github.com/linnoff88-dev/arckhe-webbridge` | 🧠 you and the AI |
| 2 | Install | `uv venv .venv && uv pip install -p .venv -e .` | 🧠 you and the AI |
| 3 | Test | `.venv/bin/python -m unittest discover -s tests` | 🧠 you and the AI |
| 4 | Register in each agent | `claude mcp add ...` / `codex mcp add ...` | 🧠 you and the AI |
| 5 | Request a page | `web_read` tool | 🤖 the agent |
| 6 | Cache, robots.txt, download and cleanup | automatic inside `web_read` | ⚙️ the program |
| 7 | Check the usage | `webbridge stats` | 🧠 you |

There is no timer or permanent service: the agent opens `webbridge mcp` when it needs it.

## Where it came from

"ARCKHÉ AI WebBridge" proposal (25/12/2026), in [docs/](docs/INEMA_Alternativas_ao_Firecrawl.pdf). The reader with network protection comes
from [pagina-limpa](https://github.com/linnoff88-dev/pagina-limpa).
