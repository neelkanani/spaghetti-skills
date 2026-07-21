# SOLID checklist with examples

Run these checks on code just written or modified. Each check has a concrete smell
and the minimal fix — apply the fix only when the smell is actually present.

## S — Single Responsibility

**Check:** describe the file's job in one sentence. If the sentence needs "and",
split the file.

Smell:
```ts
// user.service.ts — creates users AND sends emails AND logs analytics
async function registerUser(input) {
  const user = await db.user.create(...)
  await sendgrid.send({...})          // second responsibility
  await mixpanel.track({...})         // third
}
```
Fix: service orchestrates, each concern has its own module:
```ts
async function registerUser(input, { mailer, analytics }) {
  const user = await userRepo.create(input)
  await mailer.sendWelcome(user)
  await analytics.userRegistered(user)
  return user
}
```

## O — Open/Closed

**Check:** will the next variant require editing an ever-growing if/else or switch?
When variants ≥ 3, use a registry/map/strategy so new variants are ADDED, not edited in.

Smell:
```ts
if (provider === 'stripe') {...} else if (provider === 'paypal') {...} else if ...
```
Fix:
```ts
const providers: Record<string, PaymentProvider> = { stripe, paypal, razorpay }
const provider = providers[name] ?? throwUnknown(name)
```
Do NOT apply this at 2 variants — a plain if/else is clearer until the third arrives.

## L — Liskov Substitution

**Check:** does any implementation throw "not supported" / return dummy values for a
method its interface promises? If yes, the interface is too fat or the hierarchy wrong.

Smell: `class ReadOnlyRepo implements Repo { save() { throw new Error('read-only') } }`
Fix: split into `ReadableRepo` and `WritableRepo`; implement only what's true.

## I — Interface Segregation

**Check:** do callers depend on an object with 10 methods but use 2? Accept the
narrow shape instead — especially in function parameters.

Smell: `function exportReport(db: EntireDatabaseClient)`
Fix: `function exportReport(orders: { listBetween(a: Date, b: Date): Promise<Order[]> })`
This alone makes the function testable with a 3-line fake.

## D — Dependency Inversion

**Check:** does business logic construct its own infrastructure (`new S3Client()`,
`axios.create()`, `new PrismaClient()`) inline? Move construction to the composition
root (app startup) and pass it in.

Smell:
```ts
async function chargeCustomer(id: string) {
  const stripe = new Stripe(process.env.STRIPE_KEY)   // also violates secrets rule
  ...
}
```
Fix: build the Stripe client once in `lib/` from config; the service receives it.

## Anti-over-engineering rules (equally important)

- No interface with exactly one implementation unless a test currently fakes it.
- No factory for a class you could `new` at the composition root.
- No generic "BaseService" / "AbstractManager" without ≥ 2 real subclasses.
- Three similar lines don't need an abstraction; three similar FILES do.
- If applying a principle adds a file but removes no coupling, don't.
