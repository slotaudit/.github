# SlotAudit

[SlotAudit](https://slotaudit.com) counts slot rounds in the studios' free demos and publishes every counted round as open data: 40 studies, 2,842,000 rounds. I am Matze Karajanov, I run it, and no casino or studio pays for a number. The site with the charts and the answers is https://slotaudit.com. This is where the files are.

## What do players say, and what did I count?

[![A dot for each of 500 runs of 100 spins on Gates of Olympus. The usual run left 62 of the 100 that went in, and 132 runs ended ahead.](https://raw.githubusercontent.com/slotaudit/.github/main/profile/100-spins-on-gates-of-olympus.png)](https://slotaudit.com/studies/gates-of-olympus-standard-v-ante-v-bonus-buy)

Gates of Olympus states 96.50%, and over all 50,000 spins I counted 96.61%. Yet the usual run of 100 spins left 62 of the 100. A few big rounds carry that average, and most runs do not have one. [The study](https://slotaudit.com/studies/gates-of-olympus-standard-v-ante-v-bonus-buy) · [the rounds](https://github.com/slotaudit/slotaudit-data/tree/main/studies/gates-of-olympus-standard-v-ante-v-bonus-buy/)

| You have heard | I counted | On slotaudit.com |
|---|---|---|
| "It has to be due." | After ten dead spins or more in a row the next spin paid something 16.8 times in 100. Any other spin on the same slots: 16.7. Luck alone gives a gap like that. | [How a slot draws its spins](https://slotaudit.com/guides/how-does-a-slot-rng-work) |
| "Two scatters. So close." | One scatter short came 88,096 times, the bonus 8,579 times. It came no sooner after a near miss. | [Two scatters and no bonus](https://slotaudit.com/guides/why-do-you-keep-getting-two-scatters) |
| "At least I won something." | 51 of every 100 payouts were smaller than the spin that brought them. | [Losses that look like wins](https://slotaudit.com/data/losses-disguised-as-wins) |
| "The bonus is free money." | I put a bonus of 100 on my counted spins, at 1 a spin. At 35 times wagering 10 in 100 were cleared, at 10 times 23. In all the others the money was gone first. | [The chance of clearing a bonus](https://slotaudit.com/guides/chance-of-clearing-a-casino-bonus) |
| "It is the same slot everywhere." | One casino states 96.21% for Book of Dead, another 84%. That is what they print themselves, not a count of mine. | [Book of Dead, casino by casino](https://slotaudit.com/games/book-of-dead) |

## Why does one person count slots?

Because of the replies to a post. I had let Gates of Olympus 1000 run for 142,467 spins, with a demo, a script and too much coffee, and put the charts on Reddit. Nobody asked for a star rating. They asked how long a dry stretch gets, whether a bonus buy ever pays for itself and how fast a hundred euros is gone. [Those questions became the site](https://slotaudit.com/about).

## How do I read a round?

One paid click is one round, with every tumble, free spin and payout it sets off. The balance before it, minus the bet, plus the win, has to equal the balance after it, to the cent. A round that cannot pass that test stays out, and the study says how many did. How many rounds I count is fixed before the first spin: at least 50,000 for each way of spinning and 1,000 for each bonus buy.

Software presses the button, in the studio's own demo and in play money. An AI model, Claude, did most of the work on the code, the texts and the checks. What gets counted and what gets published is up to me. And a demo is the studio's version of the game: a casino can run the same slot at a lower RTP, and no demo shows you that. [How I count](https://slotaudit.com/methodology)

## What did I get wrong?

Enough to need a page for it. On 25 December 2026 I corrected 542 slot pages that gave a figure under the name of the wrong company. The day before it was eight rounds in the open files that show one free spin too many. [Every correction stands there with its date](https://slotaudit.com/corrections). Found another? That page tells you where to send it.

## Who pays for this?

No casino and no studio. I pay for the site myself. It has no casino links that pay, takes no commission when you open an account somewhere, and sells no number, verdict or place. I also own iGaming.stream, which sells data about casino streamers to companies, casinos among them. They have no say here, and none of them sees a figure before you do. [The whole answer](https://slotaudit.com/editorial-policy#money)

## Which figures are counted, and which are only stated?

| Kind | What it is | What it is not |
|---|---|---|
| **Counted by SlotAudit** | Every counted round of a study in the studio's official demo, with the returns and their 95% ranges | One sample in demo credits: not proof of a game's true return, not a statement about any casino |
| **Stated by the studio** | The RTP, its versions, max win, volatility and bonus buy price a studio publishes for its own slot, with the date I read it | The studio's own claim, not a measurement |
| **Stated by the casino** | The RTP and the withdrawal times a licensed casino prints on its own public pages, read twice without an account | Not a measurement of what its slots pay or how fast its money comes |

## What is where?

| Repository | What you can do with it |
|---|---|
| [slotaudit-data](https://github.com/slotaudit/slotaudit-data) | Take every counted round, the RTP and withdrawal times casinos state, and notebooks that run in your browser; CC BY 4.0 |
| [chat-command](https://github.com/slotaudit/chat-command) | Put `!rtp` in a Kick, Twitch or YouTube chat: the line to paste per bot |
| [slotauditr](https://github.com/slotaudit/slotauditr) | Load the rounds in R and replay them as sessions |
| [slotaudit-mcp](https://github.com/slotaudit/slotaudit-mcp) | Let an AI assistant answer from the open data, with the page and the date; read-only |
| [rtp-changelog](https://github.com/slotaudit/rtp-changelog) | See what changed in what casinos state: one file per casino, one commit per reading |
| [open-rtp-spec](https://github.com/slotaudit/open-rtp-spec) | Publish the RTP version you run, if you are a casino. No operator does it yet in this format |

Without downloading anything: filter the tables or write SQL at https://data.slotaudit.com. All studies: https://slotaudit.com/studies. What casinos state, country by country: https://slotaudit.com/casinos.

## How do you cite it?

Name SlotAudit and link the page the figure comes from. The whole collection: Matze Karajanov, *SlotAudit data*, SlotAudit, 2026. https://doi.org/10.5281/zenodo.25420147 (every version). Each repository has a `CITATION.cff`. Author: Matze Karajanov, ORCID https://orcid.org/0009-0004-4790-4717.

Counted rounds and the casino tables: CC BY 4.0. Code: MIT. The figures a studio states about its own slot are the studio's; quote them with the slot page linked.
