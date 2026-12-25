# SlotAudit

[SlotAudit](https://slotaudit.com) counts slot rounds in the studios' free demos and publishes every counted round as open data: 25 studies, 2,031,000 rounds. It also publishes what studios and licensed casinos state about their return to player (RTP), each figure with its source and date. The site is https://slotaudit.com, run by Matze Karajanov; this organisation holds its open data and the tools to read it. Casinos and studios never pay SlotAudit for a number, a verdict or a place.

## Three kinds of figure, never mixed

| Kind | What it is | What it is not |
|---|---|---|
| **Stated by the studio** | The RTP, its versions, max win, volatility and bonus buy price a studio publishes for its own slot, read on the studio's page with the date | The studio's own claim, not a measurement |
| **Counted by SlotAudit** | Every counted round of a study in the studio's official demo, at least 50,000 per spin mode and 1,000 per bonus buy; the returns with 95% ranges | One sample in demo credits, not proof of a game's true return, not a statement about any casino |
| **Stated by the casino** | The RTP a licensed casino prints on its own public game page, read without an account, with the date and the page | Not a measurement of what a casino's game pays |

## Repositories

| Repository | What it holds |
|---|---|
| [slotaudit-data](https://github.com/slotaudit/slotaudit-data) | Every counted round of every published study (CSV), the figures each study page shows, and the casino table; CC BY 4.0 |
| [rtp-changelog](https://github.com/slotaudit/rtp-changelog) | The dated record of what casinos state, one JSON file per casino; each new reading is one commit |
| [slotaudit-mcp](https://github.com/slotaudit/slotaudit-mcp) | A read-only MCP server that answers from the open data, always with the source page and date |
| [slotauditr](https://github.com/slotaudit/slotauditr) | An R package to load the rounds and replay them as sessions |
| [open-rtp-spec](https://github.com/slotaudit/open-rtp-spec) | A draft format in which a casino could publish the RTP version it runs per game (no operator publishes it today) |
| [chat-command](https://github.com/slotaudit/chat-command) | The `!rtp` command for Kick, Twitch and YouTube chats: the line to paste per bot |

## On slotaudit.com

- Studies, with charts and plain answers: https://slotaudit.com/studies
- What casinos state, and what changed between readings: https://slotaudit.com/casinos/monitor
- Every file, with its licence and the once-an-hour fetching rule: https://slotaudit.com/data
- Query the data in your browser: https://data.slotaudit.com (read-only; filter the tables or write SQL)
- How everything is counted and read: https://slotaudit.com/methodology

## How to cite

Name SlotAudit and link the page the figure comes from, for example: Matze Karajanov, "Gates of Olympus: 50,000 standard spins v 50,000 ante spins v 1,000 bonus buys", SlotAudit, 2026-12-17. https://slotaudit.com/studies/gates-of-olympus-standard-v-ante-v-bonus-buy. The whole collection: Matze Karajanov, *SlotAudit data*, SlotAudit, 2026. https://doi.org/10.5281/zenodo.25420147 (every version). Each repository has a `CITATION.cff`. Author: Matze Karajanov, ORCID https://orcid.org/0009-0004-4790-4717.

## Licence

Study rounds and casino figures: CC BY 4.0. Code: MIT. The figures a studio states about its own slot are the studio's; quote them with the slot page linked.
