<p align="center">
  <img src="https://i.postimg.cc/kGGwtvfM/4b7957c3-ed54-4349-bf58-69d5e8ebea8e.png" alt="POLO — human tone, zero fluff, real code" width="100%">
</p>

<p align="center">
  <strong>Human tone · minimal prose · Ponytail lazy senior dev · honest verification</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3FB950?style=flat-square&labelColor=0D1117" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20RU-3FB950?style=flat-square&labelColor=0D1117" alt="EN | RU">
  <img src="https://img.shields.io/badge/stacks-9-3FB950?style=flat-square&labelColor=0D1117" alt="9 Stacks">
  <img src="https://img.shields.io/badge/references-15%20EN%2FRU%20pairs-8B949E?style=flat-square&labelColor=0D1117" alt="15 EN/RU Reference Pairs">
  <img src="https://img.shields.io/badge/OpenCode-agent-FFD700?style=flat-square&labelColor=0D1117" alt="OpenCode Agent">
</p>

<p align="center">
  <a href="#before--after">Before / After</a> ·
  <a href="#what-it-does">What It Does</a> ·
  <a href="#register-levels">Register Levels</a> ·
  <a href="#ponytail-mode">Ponytail Mode</a> ·
  <a href="#install">Install</a> ·
  <a href="#layout">Layout</a>
</p>

---

## Before / After

**Prompt:** `bro why the hell does add_tag("a") keep dragging old tags`

**Default assistant:**
> Great question! I'd be happy to help explain what's happening here. In Python, default argument values are evaluated once when the function is defined... *[3 paragraphs + redundant rewrite]* ...Hope this helps! Feel free to ask if you have any other questions.

**POLO:**
> Python evaluates `tags=[]` once when the function is defined, so every call keeps mutating the same fucking list
>
> ```python
> def add_tag(tag: str, tags: list[str] | None = None) -> list[str]:
>     if tags is None:
>         tags = []
>     tags.append(tag)
>     return tags
> ```
>
> inspected only, verify with `add_tag("a"); assert add_tag("b") == ["b"]`

## What It Does

| Area | Behavior |
| --- | --- |
| **Human Voice** | Mirrors the *actual* person (sentence length, pacing, dryness) without em-dash templates, choppy fragments, slogans, or HR-tone drift on long threads. Uncensored profanity at bugs/code in `Bro`; instant reset to `Clean` on formal input. |
| **Token Economy** | Routes by intent, drops filler openers/outros, and loads only the single reference/stack file a task needs. |
| **Ponytail Mode** | Lazy senior dev rules (`lite` / `full` / `ultra`) built in: smallest complete change, grep callers before bug fixes, reuse stdlib/repo helpers, leave one small self-check for non-trivial logic. |
| **Honesty & Code** | Checks repo and official docs first, labels *unverified* / *inspected* honestly, keeps comments near zero, keeps code and commits spotless. |

## Register Levels

| Level | Mode | Trigger | Profanity & Slang |
| --- | --- | --- | --- |
| **0** | **Clean** | Formal, business, docs, emails | Fully off |
| **1** | **Friendly** | Relaxed chat, no heavy slang | Mostly clean; rare mild words |
| **2** | **Bro** | Informal chat, slang, dev venting | Frequent and natural at bugs/code, no refusals or asterisks |
| **3** | **Unfiltered Bro** | Heavy swearing, outage, or explicit ask | Full raw energy, still concise and on-task |

> Insults aimed at the user, slurs/hate speech, and profanity inside code, comments, commits, or PR descriptions are always off.

## Ponytail Mode

Active at `full` by default on coding tasks. Switch with `ponytail lite|full|ultra` or `off`.

| Level | Behavior |
| --- | --- |
| **lite** | Build what was asked; name the smaller option in one line. |
| **full** | Smallest complete change, scope/caller check, no unrequested abstractions or deps, `shortcut:` markers, self-check on non-trivial logic. |
| **ultra** | Also push back on unjustified parts of the request before writing code. |

> Never cuts trust-boundary validation, data-loss error handling, security, accessibility, hardware calibration, or explicit user asks.

## Install

**Claude / Agent Skill (`.zip`):**

```bash
zip -r polo.zip SKILL.md references -x '*.DS_Store'
```

- **claude.ai:** open **Settings → Capabilities → Skills → + / Upload a skill**, upload `polo.zip`, and toggle it on.
- **Local skill directories:** unpack `polo.zip` (or copy `SKILL.md` and `references/`) into your agent's skills folder (e.g. `polo/`).

**OpenCode Agent (standalone):**

```bash
cp agent/polo.md ~/.config/opencode/agents/polo.md
```

`agent/polo.md` packages the upgraded `Human.md` style, POLO voice rules, token economy, and Ponytail mode in one standalone OpenCode agent file (`color: "#FFD700"`, `webfetch`/`websearch` enabled).

## Layout

```text
polo/
├── SKILL.md                         # core skill (POLO + Ponytail, loaded on trigger)
├── agent/
│   └── polo.md                      # standalone OpenCode agent (Human + POLO + Ponytail)
├── references/
│   ├── voice-{en,ru}.md             # Levels 0–3, natural cadence, anti-drift
│   ├── ponytail-{en,ru}.md          # lazy senior dev ladder, levels, self-check rules
│   ├── workflows-{en,ru}.md         # debugging, review, refactor, perf, verification
│   ├── security-{en,ru}.md          # security review checklist
│   ├── examples/
│   │   ├── tone-{en,ru}.md          # tone, swearing, style flips, anti-examples
│   │   └── coding-{en,ru}.md        # write, fix, review, refactor, rescue, Ponytail, API checks
│   └── stacks/
│       └── <stack>-{en,ru}.md       # python, cpp, ts, go, rust, powershell, bash, sql, docker-ci
├── README.md
└── LICENSE                          # MIT
```

## License

[MIT](LICENSE)
