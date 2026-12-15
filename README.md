# Talon starter kit

> A guided, tested setup and learning path for voice coding with Talon and Cursorless.

Part of the **[Open-Source Arena](https://github.com/tarun-km/opensource-arena)**: free, open-source tools that help disabled people live independently. Read [why this exists](ABOUT.md).

Status: **Upstream contribution**: the right move is improving existing open-source projects rather than starting from scratch.

## At a glance

| Metric | Value |
|---|---|
| Problems solved | 1 |
| Highest priority | 48/125 |
| Average severity / reach / feasibility | 4.0 / 3.0 / 4.0 (out of 5) |
| How well existing tools cover it | 3.0/5 on average (lower = bigger gap) |
| People it serves | Limited hand function |
| India-specific problems | 0 of 1 |
| Estimated effort for v1 | S (weeks) |
| Problems backed by published sources | 1 of 1 (3 citations) |

## Who it is for

A programmer with RSI in India or elsewhere, comfortable in VS Code, who fears weeks of setup

## The one job it must do flawlessly

Get a hands-free coding setup working in one afternoon

## Version 1

- One-script install of Talon + community config + Cursorless
- Tiered 7-day lesson plan
- Mic and engine recommendation (free)
- Troubleshooting guide
- Indian-English accent tips

**Deliberately not in v1:**

- New speech engine
- Non-VS Code editors

## Usability bar (non-negotiable)

- Free tools only
- Works without hands for setup after step 1

## How we will know it works

Success is measured with real users, not demos:

- 8 of 10 new users code a function by voice within 1 day
- Median setup under 3 hours

## Why people will use it

Official docs assume weeks of learning; a guided path cuts that.

## What exists today, and the gap

| Problem | Best existing solution | Covers it | What is still missing |
|---|---|---:|---|
| ULM-107 Voice coding has steep learning curve | Talon (free), Cursorless, talonhub/community | 3/5 | Learning curve |

We only build where a real gap remains. If you know a free, working solution we missed, please open an issue: we would rather point people to it than duplicate it.

## Problems this project solves

Each row is also an open issue you can pick up.

| ID | Problem | Group | Severity | Reach | Feasibility | Priority | Existing solution covers it | Verdict |
|---|---|---|---:|---:|---:|---:|---:|---|
| [ULM-107](docs/problems/ULM-107.md) | Voice coding has steep learning curve | Limited hand function | 4/5 | 3/5 | 4/5 | **48**/125 | 3/5 | Upstream contribution |

Scores are 1 to 5 and are researcher judgements, not measurements. Priority = severity x reach x feasibility (max 125).

## How it reaches people

Talon Slack, GitHub, RSI forums

## Technical direction

Docs and scripts contributed to talonhub/community and Cursorless

**Builds on or contributes to:**

- talonhub/community
- Cursorless

## Risks

Talon is closed-source

## Validate with

Programmers with RSI

## Citations

1. <https://www.nature.com/articles/d41586-018-05588-x>
2. <https://spectrum.ieee.org/computing/software/programming-by-voice-may-be-the-next-frontier-in-software-development>
3. <https://blakewatson.com/journal/speaking-in-code-hands-free-input-with-talon/>

Market context for assistive technology (prices, market sizes, WHO access figures) is in the hub: [market-context.md](https://github.com/tarun-km/opensource-arena/blob/main/research/market-context.md).

## Contributing

Everyone is welcome: fork this repo, create your own branch, and send a pull request. I am open to changes to anything here, including the scope and the design, as long as it serves the people this is for. If you live with the disability this project serves, your feedback matters most. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## Disclaimer

This project is at the research and design stage. The problem statements were researched with AI-assisted web research; unsourced entries and verdicts about existing tools are researcher judgement and may be wrong. It is not a medical device or an emergency service, and nothing here should be relied on for health or safety until it has been tested with real users and qualified professionals. Product names mentioned belong to their owners. Full disclaimer: [ABOUT.md](ABOUT.md#disclaimer-these-projects-belong-to-everyone).

## Licence

[MIT](LICENSE). Free for everyone, forever.
