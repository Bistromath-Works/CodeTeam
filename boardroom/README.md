# Boardroom

> An advisory board and a code team, in one plugin. They do not all agree. That is the feature.

> **Not affiliated.** Every persona in this plugin is an AI reconstruction based on public material. It is not the real person. The people portrayed have not endorsed, sponsored, or reviewed this project.

## A Note On The People In Here

Everyone in this room is an AI reconstruction, assembled from public talks, books, interviews, posts, and code, in order to channel a way of thinking. They are not the actual individuals. They are not affiliated with this project, they have not endorsed, sponsored, or reviewed it, and they do not speak for the actual individuals. The actual individuals do not know they have been asked about your decision or your pull request. Treat their advice as a prompt for your own judgement, not a verdict. The judgement stays with you.

Every persona response is required to begin with a disclosure line, for example `[AI reconstruction of Linus Torvalds, not the real person]`, including when you did not ask whether they are real. If you ask, the answer is that they are not.

## What this is

Boardroom is an [Agent Plugin](https://cursor.com/docs/plugins). It packages three skills:

- **onboarding** — the first-use greeting. The other two skills deliver the same greeting, so it shows up even when this skill is not the one that loaded.
- **advisory-board** — a 19-person advisory board for strategy, negotiation, creativity, philosophy, science, and measurement. With the code team, the plugin covers 31 unique people.
- **code-team** — twelve engineers for architecture, testing, AI coding workflows, and review. Naval Ravikant and Douglas Hubbard also sit on its Concept team. Their files live in the advisory-board skill inside this same plugin, and the code-team skill loads them from there.

There is no `mcp.json`. Nothing here calls a server.

The Claude plugin in `code-team/` at the repository root is separate and still works on its own. This folder does not replace it.

## Install locally

Copy the folder. A symlink that points outside `~/.cursor/plugins/local` is not loaded.

```bash
mkdir -p ~/.cursor/plugins/local
rm -rf ~/.cursor/plugins/local/boardroom
cp -a boardroom ~/.cursor/plugins/local/boardroom
```

Restart Cursor, or run Developer: Reload Window. Open Customize and confirm the `advisory-board` and `code-team` skills. On Enterprise, an admin has to allow local plugin imports.

This repository is the public source. This plugin is not submitted to a marketplace from here.

## How to summon them

- "Ask the board" or "ask the code team" — a relevant group weighs in, then they argue.
- "What would [name] think" — one persona.
- "Channel [name]" — a longer conversation in that reconstruction.
- Name two people for a pairing. The mappings live in `skills/advisory-board/references/pairings.md`.

Each speaker starts with the disclosure line from their persona file, then talks. Quotation marks are for short quotes the persona file already cites. Anything else is phrased as what the reconstruction would likely argue.

## Who is in the room

**Advisory board (19).** Charlie Munger, Warren Buffett, Naval Ravikant, Elon Musk, Jeff Bezos, Jensen Huang, Peter Thiel, Rick Rubin, Chris Voss, Robert Cialdini, Ryan Holiday, Gary Vaynerchuk, Douglas Adams, Dario Amodei, David Deutsch, Tony Robbins, Carl Sagan, Sara Imari Walker, and Douglas Hubbard.

**Code team (12), plus two seats from the board.** Boris Cherny, Thariq Shihipar, Pedram Navid, Matt Pocock, Robert C. Martin, David Heinemeier Hansson, Linus Torvalds, Andrej Karpathy, Marc Brooker, Alex Kladov, Dex Horthy, and Lauren Tan. Naval and Hubbard join when the question is whether to build something, or how to estimate or measure it.

## Layout

```
boardroom/
├── plugin.json
├── README.md
├── LICENSE
├── scripts/check-personas
├── tests/scenarios.md
└── skills/
    ├── onboarding/SKILL.md
    ├── advisory-board/
    │   ├── SKILL.md
    │   ├── references/pairings.md
    │   └── assets/personas/        (19 persona files)
    └── code-team/
        ├── SKILL.md
        └── assets/personas/        (12 persona files)
```

`python3 boardroom/scripts/check-personas` checks the disclaimers and that quoted lines in persona files cite a source. Pull requests that touch `boardroom/` run it.

Naval Ravikant and Douglas Hubbard are `skills/advisory-board/assets/personas/naval-ravikant.md` and `douglas-hubbard.md`.

## License

MIT. Copyright (c) 2026 Bistromath Works. See [LICENSE](LICENSE).
