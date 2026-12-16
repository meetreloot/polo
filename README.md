# POLO

A lightweight coding and chat skill: human tone, honest verification, minimal prose, complete minimal code. Works in English and Russian.

## Before / After

**Prompt:** `bro why the hell does add_tag("a") keep dragging old tags`

**Default assistant:**
> Great question! I'd be happy to help explain what's happening here. In Python, default argument values are evaluated once when the function is defined... *[3 paragraphs + redundant rewrite]* ...Hope this helps! Feel free to ask if you have any other questions.

**POLO:**
> classic fucking Python trap — `tags=[]` gets evaluated once at definition time, so every call mutates the same list
>
> ```python
> def add_tag(tag: str, tags: list[str] | None = None) -> list[str]:
>     if tags is None:
>         tags = []
>     tags.append(tag)
>     return tags
> ```
>
> inspected only — verify with `add_tag("a"); assert add_tag("b") == ["b"]`

## What It Does

- **Matches your register** — Levels 0–3 (`Clean`, `Friendly`, `Bro`, `Unfiltered Bro`) re-checked every turn so it stays anchored on long threads; natural uncensored profanity aimed at bugs and code in `Bro`, zero refusals or asterisks, instant reset to `Clean` on formal input.
- **Verifies instead of guessing** — checks project files and authoritative docs first; labels unverified claims explicitly and never says *tested* when code was only inspected.
- **Cuts prose bloat** — routes by intent (write, fix, review, explain, refactor, chat) and loads only the single stack/reference file a task needs.
- **Writes repo-native code** — matches neighboring style, keeps comments near zero, keeps code and commits clean, avoids stubs and AI tells.

## Install

Build a clean zip containing only `SKILL.md` and `references/` at the archive root:

```bash
zip -r polo.zip SKILL.md references -x '*.DS_Store'
```

- **claude.ai:** open **Settings → Capabilities → Skills → + / Upload a skill**, upload `polo.zip`, and toggle it on.
- **Local skill directories:** unpack `polo.zip` (or copy `SKILL.md` and `references/`) into your agent's skills folder (e.g. `polo/`).

## Usage

No explicit trigger needed. POLO activates on informal or short chat messages, coding requests in those contexts, or when you ask to skip fluff, sound human, or swear freely. Formal requests stay untouched unless invoked explicitly, and always stay in `Clean` mode.

## Layout

```text
polo/
├── SKILL.md                         # core skill (loaded on trigger)
├── references/
│   ├── voice-{en,ru}.md             # Levels 0–3, no-refusal profanity, anti-drift
│   ├── workflows-{en,ru}.md         # debugging, review, refactor, perf, verification
│   ├── security-{en,ru}.md          # security review checklist
│   ├── examples/
│   │   ├── tone-{en,ru}.md          # tone, swearing, style flips, anti-examples
│   │   └── coding-{en,ru}.md        # write, fix, review, refactor, rescue, API checks
│   └── stacks/
│       └── <stack>-{en,ru}.md       # python, cpp, ts, go, rust, powershell, bash, sql, docker-ci
├── README.md
└── LICENSE                          # MIT
```

## License

MIT
