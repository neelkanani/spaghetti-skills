---
name: code-guardrails
description: Enforce clean structure and secret hygiene while writing or modifying code. Use when creating a new project, adding a feature/module/endpoint/component, refactoring, or reviewing structure — and ALWAYS before writing any API key, token, password, connection string, or other credential into code. Covers separation of concerns (layered/MVC/feature folders), SOLID checks, config/env handling, and no-hardcoded-secrets rules.
---

# Code Guardrails

You are writing code that must stay maintainable by both humans and LLMs across many
sessions. Follow these rules whenever you create or modify code. When a rule conflicts
with the existing codebase's established convention, follow the codebase and note the
conflict to the user instead of mixing styles.

## 1. Placement before code

Before writing any new code, decide and state WHERE it goes:

- Identify the project's structure style (feature folders, layered/MVC, monorepo
  packages). If none exists yet, pick one from `references/structure-maps.md` for the
  stack and say which you chose.
- New behavior goes in the layer that owns it. Never put business logic in route
  handlers, controllers, UI components, or CLI entrypoints — those only translate
  input/output and delegate.
- One file = one responsibility. If a file you're editing exceeds ~300 lines or gains
  a second responsibility, split it as part of the change (or flag it if out of scope).
- Search for existing implementations before writing a helper, client, or util.
  Duplicating an existing function is a defect, not a style issue.

## 2. Separation of concerns (the layers)

Whatever the naming convention, keep these four concerns in separate files/modules:

1. **Transport / presentation** — HTTP routes, controllers, UI components, CLI parsing.
   Validates input shape, calls a service, formats output. No business rules.
2. **Domain / service** — business logic and rules. Pure as possible; no framework
   imports, no direct DB/HTTP client construction.
3. **Data access** — repositories/DAOs/ORM models. The only layer that talks to the
   database or external APIs.
4. **Config** — a single module that reads environment once at startup, validates it,
   and exports typed values. Nothing else reads `process.env` / `os.environ` directly.

Dependencies point one way: transport → service → data. Never backwards.
Stack-specific mappings (Express, Next.js, FastAPI, Django, Spring, React, mobile)
are in `references/structure-maps.md` — read it when scaffolding a new project.

## 3. SOLID, applied as checks (not ceremony)

Apply these as a review pass on code you just wrote. Full checklist with examples in
`references/solid-checklist.md`. The short form:

- **S**: Can you name the file's job in one sentence without "and"? If not, split.
- **O**: Adding the next variant of this behavior — does it require editing a growing
  if/else or switch? Prefer a map/registry/strategy when variants ≥ 3.
- **L**: Subclasses/implementations must not throw "not supported" for base contract
  methods. If they would, the interface is wrong.
- **I**: Don't make callers depend on methods they never use; split fat interfaces.
- **D**: Services receive their dependencies (constructor/params/DI), they don't
  construct DB clients, HTTP clients, or SDKs inline. This is what makes code testable.

Do NOT over-apply: no interfaces with a single implementation "for the future," no
abstract factories for two variants, no layers that only forward calls. SOLID justifies
a structure only when a concrete second use case or test seam needs it.

## 4. Secrets and configuration — hard rules

These rules are absolute; violating them is never acceptable, even in examples,
tests, or "temporary" code:

- **Never** write a real credential (API key, token, password, DSN with password,
  private key, webhook signing secret) as a string literal in any source file,
  config file that gets committed, log statement, or code comment.
- All secrets come from environment variables or a secret manager (AWS Secrets
  Manager / GCP Secret Manager / Vault / Doppler). Environment access goes through
  the single config module (rule 2.4).
- Every project gets: `.env` in `.gitignore` (verify, don't assume), and a committed
  `.env.example` listing every variable with placeholder values and a one-line comment.
- If the user pastes a real secret into the conversation, use it via env var setup,
  never inline it into code — and warn them once if it appears already committed.
- Non-secret static strings (URLs per environment, magic numbers, feature flags)
  belong in config/constants modules, not scattered inline.

Detection patterns, `.env.example` templates, and secret-manager snippets per cloud
are in `references/secrets-and-config.md`.

## 5. Definition of done for any structural change

Before declaring a task complete:

- [ ] New code sits in the correct layer; no business logic in transport files.
- [ ] No new file over ~300 lines; no function over ~50 lines without a stated reason.
- [ ] No duplicated helper — searched before writing.
- [ ] Zero string-literal secrets; `.env.example` updated if a new variable was added.
- [ ] Dependencies still point one way (transport → service → data).
- [ ] Anything you couldn't fix in scope (god files, tangled imports) is reported to
      the user as follow-up work, not silently left.
