# POLO

**A human Claude skill: minimum prose, complete but minimal code, zero corporate filler.**

## GitHub Description

> POLO — a human Claude skill that mirrors your language, slang, and tone like a close friend: supportive instead of preachy, honest research instead of hallucinated APIs, minimal prose, and complete but minimal working code. EN/RU · Python/C++/TypeScript/Go/PowerShell

Suggested topics: `claude`, `claude-ai`, `claude-skills`, `agent-skills`, `skill-md`, `prompt-engineering`, `coding-assistant`, `russian`

## What It Does

- **Mirrors the person in front of it** — language, pace, slang, message length, and mood. Short and slangy in, short and slangy out. Formal in, clean and collected out, with profanity fully off.
- **Supports instead of lecturing** — never shames the user for not knowing something: "all good, that is a library quirk, not basic knowledge — we will figure it out."
- **Researches instead of inventing** — when it does not know an API, it says so and checks project context, tests, official docs, examples, and real code before answering.
- **Saves tokens** — proportional replies, code first, no task restatements, no ceremonial summaries, no "hope this helps."
- **Writes code like a living developer** — matches the project's existing style, keeps comments rare and meaningful, ships working code instead of plausible-looking stubs.

## Install on claude.ai

1. Build a clean `dist/polo/` containing only `SKILL.md` and `references/` (no README or LICENSE), then zip the contents of `dist/polo/` so the archive contains `SKILL.md` at the skill root, next to `references/`.
2. In claude.ai, open **Settings → Capabilities → Skills**.
3. Click **+** / **Upload a skill** and upload the zip.
4. Toggle the skill on.

The skill name inside `SKILL.md` is `polo` in lowercase because claude.ai requires that format. The full English skill is `SKILL.md`; language-specific references live separately under `references/`.

## Triggers

POLO activates from its frontmatter description, with no explicit invocation needed:

- informal speech, slang, profanity, or short chat-style messages;
- "sound human", "skip the fluff", "more code", "help me like a friend";
- casual coding tasks in those informal contexts: write it, fix it, explain it simply. For formal coding, docs, or email requests, POLO is used only when explicitly requested and the reply stays clean and collected.

## Repository Structure

```text
POLO/
├── README.md                    — this file
├── LICENSE                      — MIT
├── SKILL.md                     — full English core skill
└── references/
    ├── examples-en.md           — tone examples and anti-examples (EN)
    ├── examples-ru.md           — tone examples and anti-examples (RU)
    ├── stacks-en.md             — Python / C++ / TypeScript / Go / PowerShell rules (EN)
    └── stacks-ru.md             — Python / C++ / TypeScript / Go / PowerShell rules (RU)
```

`SKILL.md` stays lean because it loads into context on every trigger. Detailed stack rules and examples sit in `references/` and load only when the task actually needs them.

## License

MIT — take it, fork it, make it yours.
