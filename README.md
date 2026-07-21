# spaghetti-skills 🍝

**Stop your vibe-coded project from collapsing into spaghetti after v1.**

Made by **Neel Kanani** — follow me on X: [@neelkanani_](https://x.com/neelkanani_)

## Why

Vibe-coded projects ship v1 fast, then deadlock. Without structure, the model can't
find the relevant code anymore, burns tokens re-reading everything, and starts
"drifting" — duplicating helpers, patching one call site out of three, breaking
things it can't see.

That's not the LLM getting dumber. It's the codebase outgrowing what fits in a
context window. **Structure is the compression scheme that keeps your project inside
what an LLM can reason about** — and this skill makes Claude build that structure in
from the first prompt.

```mermaid
flowchart TD
    A["💡 Prompt: build my app"] --> B{Structure?}

    B -- "vibe coding raw" --> C["🚀 v1 ships fast<br/>(everything fits in context)"]
    C --> D["🍝 v2: logic tangled across files<br/>god files, duplicated helpers"]
    D --> E["🔥 LLM reads half the repo per change<br/>tokens maxed · 'drift' · secrets inlined"]
    E --> F["☠️ Deadlock — afraid to touch anything"]

    B -- "with spaghetti-skills" --> G["📁 v1 ships structured<br/>features · services · config"]
    G --> H["✅ v2, v5, v10: model reads only<br/>the feature it's changing"]
    H --> I["🔁 Cheap edits · no drift ·<br/>secrets in .env, never in code"]
```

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

## Install

**One command (works with Claude Code, Cursor, Codex & more):**

```bash
npx skills add neelkanani/spaghetti-skills
```

**Or as a Claude Code plugin:**

```
/plugin marketplace add neelkanani/spaghetti-skills
/plugin install spaghetti-skills@spaghetti-skills
```

That's it. No configuration. Claude applies it automatically whenever it scaffolds a
project, adds a feature, refactors, or is about to write a credential into code.

## License

MIT
