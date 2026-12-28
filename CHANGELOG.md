# Changelog

All notable changes to `hop/auth` are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions are git tags.

## [Unreleased]

## [0.3.0] - 2026-12-28

### Changed

- **API limits**: the limit belongs to the account. All keys of an account share 60 requests a minute and 600 an hour in each app, and 30 writes a minute and 300 an hour. Before, each key had 100 requests an hour, so more keys meant more room. The numbers are in the new `hop-auth.api` config (`HOP_API_PER_MINUTE`, `HOP_API_PER_HOUR`, `HOP_API_WRITES_PER_MINUTE`, `HOP_API_WRITES_PER_HOUR`).
- **API limits**: `api_tokens.rate_limit` is an extra hourly cap for that one key. The old default of 100 now means the key has none. The `hop-auth.api_rate_limit` config key is gone.
- **API limits**: a refused request (401, 403 or 429) no longer uses up the allowance.
- **API scopes**: `pixel:write` includes the new `pixel:upload`. A key without scopes, or with `*`, no longer covers `pixel:*` scopes; they have to be named.

### Added

- **API answers**: `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset`, and the same as `X-RateLimit-*`, on every answer to a valid key.
- **API keys**: requests with a missing, unknown or expired key are counted per IP address and get a 429 after 30 in a minute. A valid key from the same address is not affected.
- **API keys**: keys an app makes for itself. `ApiToken::generate()` takes `service`, stored in the `service` column of `api_tokens`, and such keys have an allowance of their own. The package also works while the column is missing.
- **API keys**: `ApiToken::activeKeys($userId)`, the keys that count towards the most an account may have (`HOP_API_MAX_KEYS`, 10).
- **API scopes**: `pixel:upload`, for programs that only upload. `hop.token` takes several scopes, separated by commas, and needs one of them.

### Fixed

- **API limits**: requests that arrive at the same time can no longer pass the limit together. The counters of the `file` and `database` cache stores were checked and raised without a lock.
- **Sign-out from the hub**: `session.revoked` no longer ends a sign-in that is newer than the event. The hub repeats an event for hours when an app is down, and a late one signed people out again.
- **Sign-out from the hub**: an app that shares its database with the hub no longer ends the hub's own sessions. After a change of password or e-mail the window in which it was done was signed out as well. The hub marks its sessions with `SessionRevoker::OWNER_KEY`.
- README (and its 8 translations): the hub repeats an event for about eight hours, not sixteen.

## [0.2.0] - 2026-11-11

### Added

- `pay.hel.ink` (PayHop) in the default `trusted_hosts`, so the chained logout passes on to PayHop. A test checks that the default list holds every host of the family manifest (`tests/fixtures/hop-apps.json`).
- Silent account re-check. A session the hub has not vouched for in the last `hop-auth.recheck.max_age` seconds (default 300) is confirmed with one `prompt=none` round trip on the next page load (`GET`, not XHR or JSON, not a prefetch). Same account: nothing visible. Another account: the session switches to it. `login_required`: signed out here, landing on the page as a guest (no sign-in page for a public page). Safeguards: no redirect and no sign-out unless the hub health URL (`/up`) answers 2xx within `recheck.probe_timeout` (the verdict is cached `recheck.probe_ttl` seconds; a 502 or a timeout leaves the session trusted), at most one attempt per `recheck.cooldown` seconds, any other hub error keeps the session and waits `recheck.retry_after` seconds, and the `state` is checked. No migration: the timestamps live in the session. New `hop.recheck` middleware for public pages that show the account; `hop.auth` does the check itself. New config `recheck.*` and env `HOP_RECHECK`, `HOP_RECHECK_MAX_AGE`.

### Fixed

- A session in an app kept the old account after the person switched accounts at the hub, because `hop.auth` let every signed-in user through without asking the hub (the gap the re-check closes).

## [0.1.5] - 2026-11-10

### Added

- `file.hel.ink` (FileHop) in the default `trusted_hosts`, so the chained logout passes on to FileHop. A family on its own domain sets `HOP_TRUSTED_HOSTS` as before.
- Receiver for the hub's account events (`POST /hop/events`): the `hop.event` middleware (signature of the hub with the app's secret or previous secret, timestamp window, each nonce once, one bare 401 for every refusal), `EventController` (event id once only, 200 for a type the app does not know, 500 and a retry when a handler fails), the `HopEvents::on()` / `forget()` hooks, and `SessionRevoker`, which deletes the sessions of an account (database and file drivers) and rotates its `remember_token`. Built in: `session.revoked` and `account.deleted` end the sessions of that account. The route is off until `hop-auth.routes.events` is set; an app with its own route can use the controller directly. New config keys `events.hub_app`, `events.max_age`, `events.seen_ttl`, `routes.events`.

### Fixed

- The sign-in start, callback and chained-logout routes no longer answer 500 when `next` or `ticket` arrives as an array (`/auth/sso?next[]=x`, `/auth/sso/callback?ticket[]=x`, `/auth/sso/logout?next[]=x`). A non-string value counts as absent: start goes on without a `next`, the callback answers 400, the logout goes home.

### Changed

- Rewrote the README: removed the `hop.signed` middleware, which this package never contained, corrected the redirect target of `hop.auth`, and documented every config key, the sign-in round trip, the API token errors and scopes. Corrected the product page the same way.
- Added this changelog.

## [0.1.2] - 2026-11-02

### Security

- The chained logout (`/auth/sso/logout?next=`) no longer follows every host under the hub's parent domain. It follows only an exact, trusted host: `hop-auth.trusted_hosts` (`HOP_TRUSTED_HOSTS`), the hub, this app and the app URLs in `config/hop.php`. Wildcards are gone, so `evil.hel.ink` is not trusted because `hel.ink` is. URLs with whitespace or control characters are refused too, and `http` is accepted for localhost only.

### Fixed

- The API token rate limit counts atomically: the counter is incremented before it is compared, so parallel requests cannot slip under the limit.
- A token with no usable `rate_limit` (empty or not above zero) gets the configured default (`hop-auth.api_rate_limit`, 100) instead of being locked out.
- `retry_after` and the `Retry-After` header report the real seconds left in the window.

### Added

- `HOP_TRUSTED_HOSTS` and the `trusted_hosts` and `api_rate_limit` config keys.

## [0.1.1] - 2026-11-02

### Security

- The chained logout accepts only `https` URLs without user info or backslashes, and `safePath()` refuses control characters and backslashes in the `next` page of a sign-in.

Between 0.1.1 and 0.1.2 the repository also gained dual-secret rotation for ticket verification (`HOP_SSO_SECRET_PREV`), `SECURITY.md`, issue templates, a static checks workflow, the canonical HOP family table with a CI check, and the product page.

## [0.1.0] - 2026-10-28

### Added

- First version of the shared package: SSO ticket verification, the `hop.auth` and `hop.token` middleware aliases, the `ApiToken` model and the chained logout. This version was not tagged.
