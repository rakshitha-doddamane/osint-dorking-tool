# DORK//FILE

**Natural language → search-operator query construction for OSINT research.**

DORK//FILE takes a plain-English description of what you're trying to find and translates it into a precise, ready-to-run search query using advanced search operators (`site:`, `filetype:`, `intitle:`, `inurl:`, `-exclude`, exact phrases, and more) — for Google, Bing, or DuckDuckGo.

Instead of memorizing dork syntax, describe your target in your own words and get back a constructed query, a short explanation of the operators used, alternative phrasings, and a one-click link to run the search.

## Why

Search dorking is a core OSINT and recon technique, but operator syntax has a learning curve and varies slightly by search engine. This tool lowers that barrier — useful for security research, CTF practice, and OSINT training — while staying scoped to legitimate, publicly available information discovery.

## Features

- **Plain-English input** — describe your target, no operator syntax required
- **Multi-engine support** — generates Google, Bing, or DuckDuckGo syntax
- **Explanation included** — every query comes with a one-line breakdown of why those operators were chosen
- **Alternative variants** — get 1–2 alternate phrasings per query
- **One-click actions** — copy the query or open it directly in the search engine
- **Built-in scope guardrails** — declines to construct queries aimed at clearly illegal targets (e.g. private account intrusion, known-illegal content)

## How it works

1. You describe what you're looking for in the input box (e.g. *"find exposed .env files on GitHub with API keys"*)
2. The description is sent to Claude (Anthropic's LLM) with a system prompt instructing it to return a structured JSON response containing the constructed query, explanation, and variants
3. The interface renders each result as a "case file" — the query, its explanation, and quick actions to copy or search

## Tech stack

- Vanilla HTML, CSS, and JavaScript — no build step, no dependencies
- [Claude API](https://docs.claude.com) (`claude-sonnet-4-6`) for natural language → query translation
- IBM Plex Mono / IBM Plex Sans for typography

## Usage

Open `osint-dorking-tool.html` in any modern browser. No installation or server required.

> **Note:** the tool calls the Anthropic API directly from the browser. If you're running this outside of an environment that already proxies that request (e.g. Claude's artifact runtime), you'll need to point the `fetch` call at your own backend or API key setup — see `osint-dorking-tool.html` for the request shape.

## Screenshot

<!-- Add a screenshot of the tool in action here -->
`![DORK//FILE screenshot](screenshot.png)`

## Disclaimer

This tool is intended **for authorized research and educational OSINT practice only.** Always ensure you have permission to search for information about a target, and comply with the terms of service of any search engine and applicable law. The tool includes a basic content filter, but responsible use is the user's responsibility.

## Author

Built by [Rakshitha D H](https://www.linkedin.com/in/rakshithadh/) — cybersecurity graduate, OSINT enthusiast.
More on [Medium](https://medium.com/@rkraksha).

## License

MIT
