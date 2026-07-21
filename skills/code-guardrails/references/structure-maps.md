# Structure maps per stack

Pick the map for the stack in use. If the project already has a structure, follow it —
these maps are for new projects or projects with no discernible structure yet.
In every map the rule is the same: transport → service → data, config isolated,
features kept together.

## Node.js / Express (or Fastify, Koa)

```
src/
  config/
    index.ts          # reads + validates env ONCE, exports typed config
  features/
    <feature>/         # e.g. auth, billing, orders
      <feature>.routes.ts      # transport: parse req, call service, send res
      <feature>.service.ts     # business logic, no express imports
      <feature>.repo.ts        # DB/external API access only
      <feature>.schema.ts      # validation schemas (zod/joi) + types
      <feature>.test.ts
  lib/                # shared clients built from config (db, http, logger)
  app.ts              # wires routes, middleware
  server.ts           # starts listening (kept separate for testability)
```

## Next.js (App Router)

```
src/
  app/                # routes ONLY — thin pages/route handlers that call services
  features/<feature>/
    components/       # feature-specific UI
    actions.ts        # server actions: validate → call service
    service.ts        # business logic (no react, no next imports)
    queries.ts        # data access (drizzle/prisma calls live here)
  components/ui/      # shared presentational components
  lib/                # db client, auth helper, utils
  config.ts           # env validation (e.g. zod) — only file touching process.env
```
Key rule: `app/` files stay under ~50 lines; they compose, never implement.

## Python / FastAPI

```
app/
  config.py           # pydantic Settings — only place reading os.environ
  features/<feature>/
    router.py         # endpoints: parse, delegate, respond
    service.py        # business logic, framework-free
    repository.py     # DB queries (sqlalchemy) / external calls
    schemas.py        # pydantic request/response models
  db.py               # engine/session setup from config
  main.py             # app factory, include_routers
```

## Django

Django already imposes structure — respect it, with two additions:
- One app per domain area (not one giant app). Business logic goes in
  `services.py` per app, NOT in views or models beyond simple properties.
- Views stay thin: validate via forms/serializers → call service → render/return.

## React SPA (Vite)

```
src/
  features/<feature>/
    components/       # UI for this feature
    hooks/            # feature state + effects
    api.ts            # server calls for this feature
    types.ts
  components/ui/      # shared dumb components (buttons, modals)
  lib/api-client.ts   # single fetch/axios instance built from config
  config.ts           # import.meta.env access — only here
```
MVC does not map literally to React. The equivalent separation: components render
(view), hooks decide (controller), api/queries fetch (model). A component that
fetches, transforms, and renders is the violation to catch.

## Generic / CLI / scripts

Even a small tool separates: `cli.ts` (argument parsing only) → `core/` (logic,
importable and testable without the CLI) → `config`. If the "script" is one file
over ~200 lines doing parsing + logic + IO, split it.

## Growth triggers (when to restructure)

- 3+ route/view files importing the same helper → move it to `lib/`.
- A service imported by another feature's service → extract shared domain module.
- `utils.ts` over 150 lines → split by topic; `utils` is a holding pen, not a home.
- Any file named `helpers`, `misc`, or `common` growing weekly → same treatment.
