# Secrets and configuration

## What counts as a secret

API keys, OAuth client secrets, tokens, passwords, database connection strings with
credentials, private keys/certs, webhook signing secrets, encryption keys, session
secrets. If leaking it would let a stranger act as the app or read its data, it's a
secret.

Not secrets (but still config, not inline literals): public URLs, publishable keys
(e.g. Stripe `pk_`, Firebase web config), feature flags, timeouts, model names.

## The single config module

Every project gets exactly one module that touches the environment. Everything else
imports from it. This gives one place to validate, one place to swap in a secret
manager later, and typo-proof access.

TypeScript (zod):
```ts
// src/config/index.ts
import { z } from 'zod'

const schema = z.object({
  DATABASE_URL: z.string().url(),
  STRIPE_SECRET_KEY: z.string().startsWith('sk_'),
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
})

export const config = schema.parse(process.env)  // crashes at boot if misconfigured
```

Python (pydantic-settings):
```python
# app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    stripe_secret_key: str
    port: int = 8000

    class Config:
        env_file = ".env"

settings = Settings()  # validated at import time
```

Fail-fast at boot is the point: a missing variable should crash startup with a clear
message, not surface as `undefined` three layers deep at 2am.

## .env hygiene — do all of these when adding the first env var

1. Create `.env` (real values, local only).
2. Verify `.env` is in `.gitignore` — check the file, don't assume. Also ignore
   `.env.local`, `.env.*.local`.
3. Create committed `.env.example` mirroring every variable:
   ```
   # Postgres connection string (get from Neon/Supabase dashboard)
   DATABASE_URL=postgres://user:password@localhost:5432/app
   # Stripe secret key — Dashboard > Developers > API keys (use test key sk_test_...)
   STRIPE_SECRET_KEY=sk_test_xxx
   PORT=3000
   ```
4. Every future variable is added to BOTH `.env` and `.env.example` in the same change.

If a real secret was already committed: rotating the secret is the fix — removing it
from the latest commit does not remove it from git history. Tell the user explicitly.

## Frontend caveat

Anything shipped to the browser is public. `VITE_*` / `NEXT_PUBLIC_*` variables are
NOT secret storage — they're config injection. A true secret (OpenAI key, DB URL)
must never get one of these prefixes; route such calls through a backend endpoint.

## Secret managers (when past .env)

Use when: deploying to cloud, more than one developer, or secrets need rotation.
The config module is the only file that changes:

- **AWS**: Secrets Manager / SSM Parameter Store — fetch at boot, or inject into env
  via ECS task definition / Lambda config.
- **GCP**: Secret Manager — inject via Cloud Run `--set-secrets`.
- **Vercel/Netlify/Railway/Fly**: dashboard env vars are the secret manager; never
  commit a production value to get around it.
- **Self-hosted/teams**: Doppler or Vault; both can render a local `.env` for dev.

## Patterns that indicate a hardcoded secret (self-check before finishing)

Scan your own diff for:
- String literals matching: `sk_live_`, `sk_test_`, `AKIA[0-9A-Z]{16}`, `ghp_`,
  `github_pat_`, `xoxb-`, `AIza[0-9A-Za-z_-]{35}`, `-----BEGIN ... PRIVATE KEY-----`,
  `eyJhbGciOi` (signed JWTs), `postgres://` or `mysql://` with an `:password@` part.
- Assignments where the name says secret and the value is a literal:
  `apiKey = "..."`, `password: '...'`, `Authorization: "Bearer <literal>"`.
- Secrets in: committed config (JSON/YAML), Dockerfiles (`ENV STRIPE_KEY=...`),
  docker-compose files, test fixtures, log statements, code comments, README examples
  (use `sk_test_xxx`-style placeholders).

Finding any of these in code you wrote means the task is not done — move the value to
env/config and replace the literal.
