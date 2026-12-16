# POLO

A lightweight coding and chat skill: human tone, honest verification, minimal prose, complete minimal code. Works in English and Russian.

## What It Does

- **Matches your register** — three modes (`Clean`, `Friendly`, `Bro`) based on your last 1–2 messages; profanity stays off outside `Bro` and resets to `Clean` on formal input.
- **Verifies instead of guessing** — checks project files and authoritative docs first; labels unverified claims explicitly and never says *tested* when code was only inspected.
- **Cuts prose bloat** — routes by intent (write, fix, review, explain, refactor, chat) with code first and no filler intros or outros.
- **Writes repo-native code** — matches neighboring style, keeps comments near zero, avoids stubs and AI tells.

## Install

Build a clean zip containing only `SKILL.md` and `references/` at the archive root:

```bash
zip -r polo.zip SKILL.md references -x '*.DS_Store'
```

In **claude.ai**, open **Settings → Capabilities → Skills → + / Upload a skill**, upload `polo.zip`, and toggle it on.

## Usage

No explicit trigger needed. POLO activates on informal or short chat messages, coding requests in those contexts, or when you ask to skip fluff / sound human. Formal requests stay untouched unless invoked explicitly, and always stay in `Clean` mode.

Language-specific stack rules and examples live under `references/` as EN/RU mirrors; only the matching language loads, and only when the task needs it.

## Layout

```text
polo/
├── SKILL.md                     # core skill (loaded on trigger)
├── references/
│   ├── examples-en.md           # tone, intent, and anti-examples (EN)
│   ├── examples-ru.md           # tone, intent, and anti-examples (RU)
│   ├── stacks-en.md             # Python, C++, TypeScript, Go, PowerShell (EN)
│   └── stacks-ru.md             # Python, C++, TypeScript, Go, PowerShell (RU)
├── README.md
└── LICENSE                      # MIT
```

## License

MIT
