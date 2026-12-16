<p align="center">
  <img src="https://i.postimg.cc/kGGwtvfM/4b7957c3-ed54-4349-bf58-69d5e8ebea8e.png" alt="POLO — human tone, zero fluff, real code" width="100%">
</p>

<p align="center">
  <strong>Human tone · honest verification · minimal prose · complete minimal code</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3FB950?style=flat-square&labelColor=0D1117" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20RU-3FB950?style=flat-square&labelColor=0D1117" alt="EN | RU">
  <img src="https://img.shields.io/badge/stacks-9-3FB950?style=flat-square&labelColor=0D1117" alt="9 Stacks">
  <img src="https://img.shields.io/badge/references-14%20EN%2FRU%20pairs-8B949E?style=flat-square&labelColor=0D1117" alt="14 EN/RU Reference Pairs">
</p>

<p align="center">
  <a href="#before--after">Before / After</a> ·
  <a href="#what-it-does">What It Does</a> ·
  <a href="#register-levels">Register Levels</a> ·
  <a href="#install">Install</a> ·
  <a href="#layout">Layout</a>
</p>

---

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

| Area | Behavior |
| --- | --- |
| **Register** | Mirrors your last 1–2 messages with zero HR-tone drift on long threads. Uncensored profanity aimed at bugs and code in `Bro`; instant reset to `Clean` on formal input. |
| **Honesty** | Checks project files and authoritative docs first; labels unverified claims plainly and never says *tested* when code was only inspected. |
| **Token Economy** | Routes by intent (write, fix, review, explain, refactor, chat) and loads only the single reference/stack file the task needs. |
| **Code Quality** | Matches repo style, keeps comments near zero, keeps code and commits spotless, avoids stubs and AI tells. |

## Register Levels

| Level | Mode | Trigger | Profanity & Slang |
| --- | --- | --- | --- |
| **0** | **Clean** | Formal, business, docs, emails | Fully off |
| **1** | **Friendly** | Relaxed chat, no heavy slang | Mostly clean; rare mild words |
| **2** | **Bro** | Informal chat, slang, dev venting | Frequent and natural at bugs/code — no refusals or asterisks |
| **3** | **Unfiltered Bro** | Heavy swearing, outage, or explicit ask | Full raw energy, still concise and on-task |

> Insults aimed at the user, slurs/hate speech, and profanity inside code, comments, commits, or PR descriptions are always off.

## Install

Package only `SKILL.md` and `references/` at the archive root:

```bash
zip -r polo.zip SKILL.md references -x '*.DS_Store'
```

- **claude.ai:** open **Settings → Capabilities → Skills → + / Upload a skill**, upload `polo.zip`, and toggle it on.
- **Local skill directories:** unpack `polo.zip` (or copy `SKILL.md` and `references/`) into your agent's skills folder (e.g. `polo/`).

No explicit trigger needed — POLO activates on informal or short chat messages, coding tasks in those contexts, or when you ask to skip fluff, sound human, or swear freely. Formal requests stay untouched unless invoked explicitly, and always stay in `Clean` mode.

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

[MIT](LICENSE)
