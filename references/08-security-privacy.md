# Security and privacy

## Sign-in

- Passwords and PINs: PBKDF2-SHA256 (100,000+ iterations) or Argon2id, per-user salt.
- PIN lookup: HMAC(pin, server pepper) so the database alone cannot be searched. Refuse PIN sign-in on any deployed server without the pepper.
- Trusted devices: a signed device cookie after a full sign-in. PIN failures from untrusted devices share a per-business limit (for example 10 an hour) that never locks out trusted tablets. Manager PINs 6 digits.
- Rate limits per IP, per account and per business. Count only wrong passwords, so nobody can lock a colleague out (SEC-15), and never key a limit on an id the caller chooses (SEC-14).
- Cookies: staff HttpOnly, Secure, SameSite=Strict; guests SameSite=Lax (90 days); platform admin separate cookie, 8 hours, behind SSO with two-factor before live.
- Every state-changing call needs a custom header (blocks cross-site form posts).

### Guest sign-in codes (texted)

- 6 digits from a secure random source, stored only as a hash scoped to the business and phone, single use, 10 minutes. A new code cancels the old one. Rate limit per phone and per IP.
- The text ends with a last line `@yourdomain #123456`, using the host the guest is on (each restaurant's custom domain included). Android Chrome fills the code with no tap, iPhone offers it with one tap, and neither offers it on a look-alike site. Skip the line for local hosts.
- The text log keeps a masked copy (`your code is ••••••`), never the code.
- The screen: one input drawn as boxes (paste and autofill keep working), sent on the last digit, with checking, wrong and right states. Never ask a guest to read a code to staff.

## Authorization

Tenant filter on every query. Role check on every route. Module check on every route. Object-level checks: an order id from another tenant returns 404, not 403.

### Role walls for help guides and assistants

An in-app assistant is a second door into every screen, so it gets the same walls as the routes.

- **Three guides, three audiences.** The business's staff app (owner, manager, staff, kitchen), the driver app, and the platform team behind the product. Each how-to is tagged with the lowest staff role that can do it, or the platform permission it needs. A business user's sign-in opens nothing on the platform, guide and assistant included (test it).
- **No steps above the asker's role.** If a server asks how to change opening hours, the answer names who can do it and gives no steps. The Help screen lists only the asker's own how-tos.
- **Figures follow location locks.** A manager locked to one location gets that location's numbers even when the browser names no location, and a 403 for any other.
- **Scoped platform roles stay scoped.** A sales rep's assistant sees only their own businesses and leads, the same rule as their screens. Support can search the business guide to help an owner (how-to text only, no business data).
- **Keep guides current by test.** A test fails when a staff app, driver app or platform screen has no how-to, so the assistant never says a real feature does not exist. A rule in the repo's agent instructions covers new buttons on existing screens.

## Secrets

Platform secret store only. Encrypt third-party tokens and sensitive identifiers at rest (AES-GCM with a key from secrets). Never rotate that key without a migration. Hash gift codes, one-time codes, API keys and session tokens.

## Web

HSTS, Content-Security-Policy with no inline or third-party scripts, `frame-ancestors 'none'` (or `'self'` on the few pages the app frames itself), Permissions-Policy, escape all output, CSV formula-injection guard on exports (one writer for every download, BOF-06). If inline scripts need a nonce, add it where the server writes the script, never to the finished page (SEC-13).

## Audit

Voids, discounts, comps, refunds, price and settings changes, staff edits, timesheet edits, support access, "show full numbers": who, when, before, after, reason.

## Privacy

- Collect what the order needs. Guests' phone numbers hidden from dispatch; text logs mask numbers.
- Deletion on request (loyalty, accounts); ledgers keep amounts without identity.
- Driver location: only to the guest whose order they carry, only while fresh; delete pings after 7 days.
- You are the businesses' processor for guest data: write processing terms and a breach plan.
- Laws to check per region: NZ Privacy Act 2020 and Unsolicited Electronic Messages Act; Canada PIPEDA, CASL, provincial health privacy (PHIPA in Ontario) for clinics.

## Before real money

Independent penetration test, live keys swapped deliberately, mocks and dev routes off, WAF rate limits on sign-in and order routes, provider certifications, backups with a tested restore. Full list: `templates/go-live-checklist.md`.

## Ship-safe five (keep them closed by test)

The five holes that sink quickly built apps. Each one is a check in the test suite, so a later change cannot quietly reopen it (Mainpoint: `test/shipsafe.test.js`).
1. **Open data.** Every query on a business's data filters by `tenant_id` (or Row Level Security is on for every table, if the database offers it). A guest or staff member only ever sees their own business's rows.
2. **Public file storage.** No public buckets. Uploaded photos and ID documents stay private; hand out signed links that expire (about 60 seconds) or serve them through an authenticated route.
3. **Login checked only in the browser.** One server-side gate before every signed-in route returns 401 without a valid session; the only routes above it are sign-in flows (login, PIN, forgot, reset). Hiding a page in the front end is not a check.
4. **Secret keys in the front end.** Nothing the browser downloads holds a secret key (Stripe `sk_`, webhook `whsec_`, cloud keys, model API keys). Scan every shipped file for key patterns; keep secrets in the platform secret store, never in config files committed to the repo.
5. **No rate limit on paid endpoints.** Every route that calls a model, sends a text or places a call has a per-tenant (or per-IP) limit plus a monthly spend cap, so one bot cannot run up the bill overnight. The test lists every AI route and fails when one has no limit.

## Five doors anyone can try from a browser

Probe the live address for each; every one should be a 404 or a sealed cookie:
- `/.env` (or `.dev.vars`): serve only a dedicated public folder, so config and secrets files are never in it.
- Source maps (`*.js.map`): don't ship them, or the whole source reads like you wrote it for the visitor.
- `/.git/config`: the repo must never be inside the served folder (the full history, secrets included, downloads from it).
- Open tables: covered by ship-safe 1.
- Login cookie: `HttpOnly` (no script can read it), `Secure`, `SameSite=Strict` (Lax for guest sign-in that arrives from links).

## API mistakes to rule out (the other ten)

Beyond the ship-safe five, check each of these before go-live:
- **Trusting the front end.** Hiding the admin button is not security. Every route checks who the user is and what their role allows (`requireRole`), whatever the screen shows.
- **Broken access control.** Check three things on every request: who is asking, which action, on which record. Watch fields as well as routes: a manager must not be able to set `role = owner`, and nobody can change prices or totals through an order call.
- **Business logic abuse.** Validate the whole journey, not each call: points only after an order is paid (once, guarded by a flag), rewards only after the step they reward, a refund only up to what was paid.
- **Trusting external APIs.** Verify every webhook (signature or HMAC, or a shared secret with a constant-time compare) and drop duplicates by event id. Re-read the payment status from the provider before marking an order paid.
- **SSRF.** The server never fetches a URL the user typed. Outbound calls go to fixed provider hosts only; if a feature needs a user URL (import a menu from a link), allow-list the hosts and block private ranges.
- **Sensitive data.** Mask phone numbers and card details in lists; return only the fields a screen needs.
- **Input validation.** Clean and cap every field on the server (length, type, range, enum).
- **Rate limiting.** See the ship-safe five.
- **API inventory.** Know every live route; retire old ones, and keep dev and demo routes off in production.
- **Configuration.** HSTS, a strict Content-Security-Policy, `frame-ancestors 'none'` (`'self'` only on pages the app frames itself), `nosniff`, a tight Permissions-Policy, and CORS `*` only on public routes that carry no cookies. When you tighten the policy, keep `'self'` in `frame-src` on the page that frames and in `frame-ancestors` on the page being framed, and open those screens in an end-to-end test (SEC-12).

## Lessons from a pre-launch penetration test

A full outside test before launch found the same shape again and again: a rule enforced on the main path and missed on a side door. Check each of these:
- **Sessions follow credentials.** Any password change, unlink, deleted login or closed account ends every session switched through linked accounts (SEC-11).
- **Locks cover reports and chain-wide changes.** One list of money reads and all-location changes, walked by a test (TEN-18).
- **Support and demo use allowlists**, never blocklists, and support never handles money, gift cards or passwords (TEN-19).
- **Domains are proven, not typed.** A TXT token per claim, re-checked on a schedule (TEN-17).
- **Every public texting form shares one guard** with atomic budgets (MSG-10); call limits are atomic and stop only the AI (AI-14).
- **AI that changes settings prepares a card a person presses**, tied to its business and refused once out of date (AI-15).
- **Approvals cover one exact action.** A manager's approval for a gift card sale names the amount and type and expires (GL-11).
- **Platform roles are scoped on every screen**, not just the main list (TEN-20).
- **Rewards wait for real money**, not a card hold (PAY-20).
- **No borrowed keys.** A webhook secret never comes from the request (INT-11), and a device secret never sits in a web address (DEV-12).
- **Your domain mails only the person on the order** (ORD-25).
