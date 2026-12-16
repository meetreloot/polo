# POLO

A lightweight coding and chat skill: human tone, honest verification, minimal prose, complete minimal code. Works in English and Russian.

## What It Does

- **Matches your register** — Levels 0–3 (`Clean`, `Friendly`, `Bro`, `Unfiltered Bro`) from your last 1–2 messages; natural uncensored profanity aimed at bugs and code in `Bro`, zero refusals or asterisks, instant reset to `Clean` on formal input.
- **Verifies instead of guessing** — checks project files and authoritative docs first; labels unverified claims explicitly and never says *tested* when code was only inspected.
- **Cuts prose bloat** — routes by intent (write, fix, review, explain, refactor, chat) with code first and no filler intros or outros.
- **Writes repo-native code** — matches neighboring style, keeps comments near zero, keeps code/commits clean, avoids stubs and AI tells.

## Install

Build a clean zip containing only `SKILL.md` and `references/` at the archive root:

```bash
zip -r polo.zip SKILL.md references -x '*.DS_Store'
```

In **claude.ai**, open **Settings → Capabilities → Skills → + / Upload a skill**, upload `polo.zip`, and toggle it on.

## Usage

No explicit trigger needed. POLO activates on informal or short chat messages, coding requests in those contexts, or when you ask to skip fluff / sound human. Formal requests stay untouched unless invoked explicitly, and always stay in `Clean` mode.

Language-specific voice rules, examples, stacks, and workflows live under `references/` as EN/RU mirrors; only the matching language loads, and only when the task needs it.

## Layout

```text
polo/
├── SKILL.md                     # core skill (loaded on trigger)
├── references/
│   ├── voice-en.md              # register levels, no-refusal profanity, vocab (EN)
│   ├── voice-ru.md              # register levels, no-refusal profanity, vocab (RU)
│   ├── examples-en.md           # 20 tone, intent, and anti-examples (EN)
│   ├── examples-ru.md           # 20 tone, intent, and anti-examples (RU)
│   ├── stacks-en.md             # Python, C++, TS, Go, PowerShell, Bash, SQL (EN)
│   ├── stacks-ru.md             # Python, C++, TS, Go, PowerShell, Bash, SQL (RU)
│   ├── workflows-en.md          # debugging, review, refactor, perf, git hygiene (EN)
│   └── workflows-ru.md          # debugging, review, refactor, perf, git hygiene (RU)
├── README.md
└── LICENSE                      # MIT
```

## License

MIT
