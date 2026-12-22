# Karan Manoharan

Senior AI engineer and founder of [Pubmaxxing](https://pubmaxxing.com), based in London. I build agents that do the work. First principles, full AI psychosis.

**Website: [karanszn.com](https://karanszn.com)** - fly through London, step into the Pubmaxxing room and see what I am building.

## What I am building

**[Pubmaxxing](https://pubmaxxing.com)** maps what a drink costs in London and across the UK. Find pubs near you, compare listed prices, plan a crawl on a 3-D map and share it with friends. Pub Pal helps you decide where to go, and Rounds keeps track of whose round it is.

New in December 2026:

- **UK prices:** more than 579,000 listed drink prices, from pints and wine to tea and coffee.
- **Happy hours:** find deals by area and time, and save the one you want.
- **Claude and ChatGPT:** [connect Pubmaxxing](https://pubmaxxing.com/connect) and ask for the cheapest Guinness near a station, or a crawl on a budget.
- **Works without signal:** save a short list of pubs to your phone before you go out.
- **Compare a round:** price the same round at two pubs on one street and share the result.

### Recent projects

- [karanszn.com](https://karanszn.com) ([code](https://github.com/karanmrn/karan-site)) is my personal site: a 3-D tour of London with rooms for Pubmaxxing, my machine setup, open source and contributions.
- [Fleet Deck](https://github.com/karanmrn/fleet-deck) is a local ledger and dashboard of every AI agent, model, token and cost on your machine. Run `npx fleet-deck`. Everything stays on your machine.
- [Evie](https://github.com/karanmrn/Evie) is a local-first macOS companion for voice, context and long-term recall. It saves and finds decision notes, reads a screen region and answers with local models. Early preview.
- [Cut36](https://github.com/karanmrn/Cut36) is a desktop studio that directs a short film from a brief, built for the 36 Labs x fal No Slop Allowed hackathon. It connects to Claude as an extension.
- [WorldKnowledge](https://github.com/karanmrn/WorldKnowledge) is my public knowledge base of AI, mathematics and computing, with reading paths, sources and experiments.
- [Pubmaxxing WebMCP](https://github.com/karanmrn/pubmaxx-webmcp) is the Pubmaxxing Agent Night Board, built for the WebMCP Challenge.

### Tools for AI coding agents

- [kstack](https://github.com/karanmrn/kstack) is a lean, curated agent skills pack. It brings together skills from Addy Osmani, pstack, tstack, [rstack](https://github.com/michaelshimeles/rstack), Matt Pocock and Kun Chen, plus my own workflow skills such as [hill-climb](https://github.com/karanmrn/kstack/tree/master/skills/hill-climb). See the [optional skills](https://github.com/karanmrn/kstack/blob/master/INSTALL.md#optional-skills). kstack code and docs are MIT licensed, and third-party skills keep their own licences.
- [Mac Studio setup](https://github.com/karanmrn/mac-studio-setup) sets up a Mac in one command: terminal, agents, Firstmate, runners and dotfiles.
- [Mac terminal and agent setup](https://github.com/karanmrn/karan-herdr-shortcut-setup) brings together WezTerm, Ghostty, herdr, starship and agent configuration. See the [layout preview](https://github.com/karanmrn/karan-herdr-shortcut-setup/blob/main/docs/setup-layout.png) and the [install with an agent](https://github.com/karanmrn/karan-herdr-shortcut-setup/blob/main/INSTALL-WITH-AN-AGENT.md) guide. Both setup repos install the shared agent guides described below, so every Mac starts with the same rules.
- [Firstmate fork](https://github.com/karanmrn/firstmate) is my fork of the agent crew orchestration project, kept in step with upstream. It ran my fleet until December 2026.

## How I work with agents

I run a crew of coding agents (Claude Code, Codex, Grok, opencode, Hermes and others) across several Macs. I now run the daily work from T3 Code, after months of supervising the crew with Firstmate. Every agent reads the same three short guides at the start of a session:

- **SOUL.md** says who the agent is: an engineer who owns outcomes, proves every claim and never merges, deploys or migrates without my word.
- **VOICE.md** says how to talk to me: outcome first, plain British English, short sentences, full links.
- **USER.md** says what my shorthand means. For example, "ship it" means merge once green with no deploy, and "check" means look and report only.

I built them from a review of my own prompt history: where agents misread me, and what I had to repeat. In a test, Codex answered questions about my phrases correctly from these files alone.

## Open-source contributions

Pull requests I have opened in other people's projects. Each count links to the list of pull requests.

<!-- generated:contributions:start -->
| Project | What it is | Merged | Open |
| --- | --- | ---: | ---: |
| [kunchenguid/no-mistakes](https://github.com/kunchenguid/no-mistakes) | git push no-mistakes | [2](https://github.com/kunchenguid/no-mistakes/pulls?q=is%3Apr+author%3Akaranmrn+is%3Amerged) | 0 |
| [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate) | Talk to one agent. Ship with a crew. | [1](https://github.com/kunchenguid/firstmate/pulls?q=is%3Apr+author%3Akaranmrn+is%3Amerged) | [7](https://github.com/kunchenguid/firstmate/pulls?q=is%3Apr+author%3Akaranmrn+is%3Aopen) |
| [kunchenguid/grok-ship](https://github.com/kunchenguid/grok-ship) | Turn your Grok Bot into a software factory. | 0 | [1](https://github.com/kunchenguid/grok-ship/pulls?q=is%3Apr+author%3Akaranmrn+is%3Aopen) |
<!-- generated:contributions:end -->

Recent pull requests:

- no-mistakes: [continue an incomplete review in the same run](https://github.com/kunchenguid/no-mistakes/pull/1490) (merged) and [limit prompt size and check that tests finish](https://github.com/kunchenguid/no-mistakes/pull/1449) (merged).
- Firstmate: [macOS process tests](https://github.com/kunchenguid/firstmate/pull/8217) (merged), [Herdr event socket paths](https://github.com/kunchenguid/firstmate/pull/8198), [workspace mover socket paths](https://github.com/kunchenguid/firstmate/pull/8197), [watch source IDs](https://github.com/kunchenguid/firstmate/pull/8218), [Codex session locks](https://github.com/kunchenguid/firstmate/pull/8224), [T3 Code tools and models](https://github.com/kunchenguid/firstmate/pull/8235), [held backlog refusals](https://github.com/kunchenguid/firstmate/pull/8917) and [merge request handoff](https://github.com/kunchenguid/firstmate/pull/8918) (open).
- grok-ship: [strict YAML parsing fix](https://github.com/kunchenguid/grok-ship/pull/6) (open).

## Activity

The green grid under this README is GitHub's own record of the days I was active. The table gives the same record as numbers.

<!-- generated:activity:start -->
| What | Number |
| --- | ---: |
| Contributions since 21 December 2025 | 12,627 |
| Active days since 21 December 2025 | 200 of 367 |
| Current streak | 174 days |
| Longest streak | 174 days |
| Active days since 2017 | 297 |
| Contributions since 2017 | 12,986 |

Since 21 December 2025: 6,381 commits, 4,859 pull requests, 40 reviews and 820 issues.

<sub>Updated 22 December 2026 (UTC) from the GitHub GraphQL API. A streak is a run of days with at least one public contribution. The total above the graph can differ slightly from this table.</sub>
<!-- generated:activity:end -->

## Elsewhere

[Website](https://karanszn.com) · [X @karansznx](https://x.com/karansznx) · [LinkedIn](https://linkedin.com/in/karanmanoharan23)
