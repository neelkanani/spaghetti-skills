# spaghetti-skills 🍝

**Stop your vibe-coded project from collapsing into spaghetti after v1.**

A Claude Code skill that makes Claude structure code properly *while it writes it* —
so your project stays understandable (by you and by the LLM) at release 2, 5, and 10.

## Install

```
/plugin marketplace add neelkanani/spaghetti-skills
/plugin install spaghetti-skills@spaghetti-skills
```

That's it. No configuration. Claude applies it automatically whenever it scaffolds a
project, adds a feature, refactors, or is about to write a credential into code.

## What it does

- 📁 **Puts code where it belongs** — feature folders, thin routes/components,
  business logic in services, data access isolated. Per-stack maps for Express,
  Next.js, FastAPI, Django, React, and CLIs.
- 🧱 **Separation of concerns, one-way dependencies** — transport → service → data,
  config in one place.
- ✂️ **SOLID without the ceremony** — applied as concrete checks, with explicit
  anti-over-engineering rules so you don't get abstract-factory soup.
- 🔐 **Never hardcodes secrets** — everything through `.env` / secret manager via a
  single validated config module, `.env.example` always kept in sync, and a
  leak-pattern self-check on every diff.
- 🚨 **Reports structural debt** it can't fix in scope instead of silently leaving it.

## Why

Vibe-coded projects ship v1 fast, then deadlock: without structure the model can't
find the relevant code anymore, burns tokens re-reading everything, and "drifts."
Structure is what keeps a codebase inside what an LLM can reason about.
This skill builds that structure in from the first prompt.

## Manual install (without the plugin system)

```bash
git clone https://github.com/neelkanani/spaghetti-skills ~/.claude/skills/spaghetti-skills-repo
ln -s ~/.claude/skills/spaghetti-skills-repo/skills/code-guardrails ~/.claude/skills/code-guardrails
```

---

Made by **Neel Kanani** — follow me on X: [@neelkanani_](https://x.com/neelkanani_)

## License

MIT
