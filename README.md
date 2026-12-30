# Nest Chat

A WhatsApp-style chat app where people find each other with a **10-character Nest ID** instead of a phone number. It runs as an installable app on phones and Windows, and the hosted version keeps working even when your PC is off.

**Live app:** <https://nest-chat.nest-chat.workers.dev> — open it, create an account, and share your Nest ID.

- **No phone number, no email** — sign up with a display name and password.
- **Private Nest ID** like `K7RM2XQP9A` (no look-alike `0 O 1 I`).
- **Friends by request** — look someone up by ID, they accept or decline.
- **End-to-End Encryption (E2EE)** — new messages use a hybrid post-quantum suite: X25519 + ML-KEM-1024 (FIPS 203) key establishment combined in the X-Wing shape, HKDF-SHA-512 derivation, AES-256-GCM content encryption, and Ed25519 + ML-DSA-87 (FIPS 204) + RSA-4096-PSS authentication. Every device has five independent key pairs; registration is proved with an RSA-4096-PSS signature over the full public bundle, and the server stores only public keys, opaque per-device envelopes and ciphertext. Identity pinning, key-change review, safety numbers and revocation are enforced client-side and server-side. Group text uses an epoch secret wrapped to every member device and an independent per-sender chain; it is not MLS and is not claimed to be. Olm and Megolm are removed from the active path and from the dependency list; old messages stay readable through one isolated, lazy, read-only legacy reader and no ciphertext, key or session was deleted. Encrypted backup stores one passphrase-encrypted blob (PBKDF2-SHA256 at 600,000 iterations, AES-GCM-256) the server cannot read. Detailed design, limits and non-claims: [`docs/E2EE_ARCHITECTURE.md`](docs/E2EE_ARCHITECTURE.md) and [`docs/E2EE_MIGRATION_REPORT.md`](docs/E2EE_MIGRATION_REPORT.md).
- **Persistent, reliable chats** — every message shows Sending, Sent, Delivered or Read; a send that fails stays visible and can be retried (retries never duplicate). Messages sent while offline are queued in the browser's IndexedDB (ciphertext for encrypted chats), survive a reload or a closed tab, and are delivered once the connection returns. History is stored in SQLite, the newest page loads first, and older messages load on scroll. Unread badges, read ticks and safety verification numbers included. A reply quotes the original in the conversation, reactions allow one per account and sync to every device, and a message can be pinned per conversation; pins and replies are authorized server-side and never carry plaintext.
- **Audio and video calls** — peer-to-peer WebRTC straight from the chat, with live filters and voice effects.
- **Voice notes** — tap the mic to record, end-to-end encrypt, send, and play back inside the chat.
- **Listen together (YouTube & Spotify)** — drop any YouTube link (watch, shorts, youtu.be) or Spotify track link to listen in real-time sync with your friend, or pick procedural synth tracks.
- **In-chat games** — Tic-Tac-Toe, Connect Four and Rock-Paper-Scissors, validated by the server.
- **Installable** — Android, iPhone/iPad, Windows, macOS and Linux via the browser's install option.
- **Dark navy / black** theme, friends panel on the left, your ID pinned in the top-left.

---

## Hosted mode (recommended — no server to maintain)

The backend in `worker/` runs on **Cloudflare Workers + Durable Objects** with SQLite storage. The free plan is enough for a group of friends, needs **no credit card**, and gives you a free `https://….workers.dev` HTTPS address. Your PC can be switched off.

Accounts, sessions, friend requests and the user directory live in one SQLite-backed `Nest` Durable Object. Each direct or group conversation has its own `Conversation` Durable Object for ordering, idempotency, history and delivery, and each signed-in user has a `UserHub` Durable Object for sockets, presence and a bounded offline backlog. There is no separate database to provision.

### Deploy once

1. Create a free account at <https://dash.cloudflare.com/sign-up>.
2. In this folder, install and log in:

   ```bash
   npm install
   npx wrangler login
   ```

3. Deploy:

   ```bash
   npm run deploy
   ```

4. Wrangler prints your public URL, for example:

   ```text
   https://nest-chat.<your-name>.workers.dev
   ```

5. Open that URL on your phone and PC, create an account, and share your Nest ID with friends.

That's it. The app stays online while Cloudflare runs it; you don't keep anything switched on.

### Provision the owner console (once)

Administrator access is a per-account flag, never a username. To create the first administrator:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
npx wrangler secret put ADMIN_BOOTSTRAP_TOKEN   # paste the token
npx wrangler deploy
```

Sign in to the account that should own the console, open **Settings → Claim owner access**, and enter the bootstrap token plus that account's password. This works exactly once; afterwards the secret is inert and can be rotated or removed. A user who happens to pick the name `raziq` gets no special access.

> **Free plan notes:** Workers Free includes 100,000 requests/day and SQLite-backed Durable Objects. A small friend group stays comfortably inside that. If you ever outgrow it, Cloudflare Workers Paid starts at $5/month.

### Custom domain (optional)

In the Cloudflare dashboard go to **Workers & Pages → nest-chat → Settings → Domains & Routes** and add a domain you own. Cloudflare issues the HTTPS certificate automatically.

---

## Install it like an app

Open your deployed URL first, sign in once, then install:

| Device | How |
| --- | --- |
| **Android** (Chrome) | Menu **⋮ → Install app** (or **Add to Home screen**) |
| **iPhone / iPad** (Safari) | **Share → Add to Home Screen** |
| **Windows** (Edge or Chrome) | Install icon in the address bar, or **⋯ → Apps → Install this site as an app** |
| **macOS** (Chrome/Edge) | **⋯ → Cast, save and share → Install page as app** |

The installed app opens in its own window with no browser bars, keeps you signed in, and has an app icon. The **install** button inside the app (next to the bell) also triggers the prompt where the browser supports it.

---

## Calls

Calls are peer-to-peer WebRTC. Camera and microphone require a **secure context**, which you get automatically from the hosted HTTPS URL (`localhost` also counts while developing).

Inside a call, the **voice effect** chips (Robot, Deep, Chip, Alien) process your microphone locally with the Web Audio API before it is sent. In video calls the **filter** chips (Warm, Cool, Mono, Vintage, Neon, Dream) draw your camera into a canvas and send the filtered frames. Nothing extra is uploaded and the other person sees/hears the result live.

Most home networks connect directly through STUN. For strict carrier-grade NATs or corporate networks, add a TURN relay. The recommended setup uses a coturn-compatible shared secret so every signed-in account gets a short-lived, user-bound credential instead of one permanent password:

| Variable | Example | Notes |
| --- | --- | --- |
| `TURN_URLS` | `turn:turn.example.com:3478?transport=udp,turns:turn.example.com:5349` | Only `turn:` and `turns:` URLs are accepted |
| `TURN_SECRET` | `a-random-secret-at-least-16-chars` | Preferred; issues expiring HMAC credentials |
| `TURN_TTL_SECONDS` | `3600` | Optional; clamped to 60–86400, default 3600 |
| `TURN_USERNAME` | `nest` | Static fallback only |
| `TURN_CREDENTIAL` | `a-long-secret` | Static fallback only; does not expire |

With `TURN_SECRET`, `/api/config` returns a username of the form `<unix-expiry>:<sanitized-user>` and the matching `base64(HMAC-SHA1(secret, username))` credential. A missing or weak secret fails closed rather than silently serving unusable credentials. Static credentials remain supported for existing deployments, but they are not time-limited and are not recommended for new ones.

```bash
npx wrangler secret put TURN_URLS
npx wrangler secret put TURN_SECRET
npx wrangler secret put TURN_TTL_SECONDS
npx wrangler deploy
```

For local runs, set the same names as environment variables before `npm start`. Any TURN provider that supports coturn REST credentials works (for example Metered or a self-hosted coturn); without TURN, calls still work on most networks.

---

## Run locally / self-host

Requires **Node.js 22.5+** (uses the built-in `node:sqlite`).

```bash
npm install
npm start
```

Open <http://localhost:3000>. Data is stored in `data/nest.db`.

| Command | What it does |
| --- | --- |
| `npm start` | Local server on port 3000 |
| `npm run dev` | Local server with auto-restart |
| `npm run deploy` | Deploy production to Cloudflare (`wrangler deploy --env=`; see `docs/DEPLOYMENT.md`) |
| `npm run deploy:staging` | Deploy the separate staging Worker (`--env staging`, own DOs/R2/secrets) |
| `npm run preview` | Preview the production Worker config locally with Wrangler (needs a working `workerd` runtime) |
| `npm test` | All Node suites (36 commands; per-suite totals are printed by the run). Covers hybrid E2EE, retired crypto, security, key transparency, device trust, messaging, authorization, reliability, media, privacy, search, push, accounts, diagnostics/bug reports and the Phase 3 hot-path guards. |
| `npm run test:hybrid` | Hybrid E2EE protocol: registration proof, 1:1 delivery, tamper/replay/downgrade, identity change, groups, attachments, voice, backup, non-extractable key storage with legacy migration, 24-hour session rotation, one directory fetch per send (65 assertions) |
| `npm run test:retired` | Legacy history is still delivered; a new Olm or Megolm send is refused (15 assertions) |
| `npm run bench:crypto` | Reproducible benchmark of every primitive; see `docs/CRYPTO_BENCHMARKS.md` |
| `npm run test:authz` | Negative authorization suite on its own (IDOR, group admin, media, receipts) |
| `npm run test:convprefs` | Conversation preferences: pin, mute, archive and manual unread (66 assertions) |
| `npm run test:privacy` | Server-enforced online, last-seen, read-receipt and typing preferences (39 assertions) |
| `npm run test:saved` | Saved messages: opaque ids only, authorization and cleanup (41 assertions) |
| `npm run test:account` | Sessions, real session activity, login history, new-address alerts, device naming, accurate metadata export, durable deletion with retry/resume (132 assertions) |
| `npm run test:push` | Push protocol suite: encrypts a payload, decrypts it with the subscriber key, verifies the VAPID JWT signature |
| `npm run test:search` | Client-side search matcher, filters, paging and static UI wiring |
| `npm run test:diagnostics` | Release version sync, `GET /api/version`, health version, `schema_migrations` baseline, bug-report validation/rate-limit/screenshot cap, diagnostics allowlist, admin-only access, account-deletion purge (60 assertions) |
| `npm run test:backup` | Client-encrypted backup: opaque owner-only blob, metadata-only status with its own limits, versioned format (v2 + v1 read), wrong passphrase/corrupt/unsupported refusal, confirmation required, restore never overwrites live state, a brand-new device reads group text without cloning a device identity (73 assertions) |
| `npm run test:media:backfill` | Batched SQLite → object-storage migration, purge gating, retry and orphan detection |
| `npm run test:e2e` | 29 Playwright tests per project (19 e2e + 5 functional QA + 5 UI/PWA QA) on Chromium, Firefox, WebKit and a mobile Chromium viewport. The full Chromium project passed 30/30 including one temporary debug spec that was removed; the 29 tracked tests pass. The other engines passed the four critical E2EE/trust tests (4/4 each); their full suites were not run here. Headless WebKit has no fake capture device, so its audio-call test is the documented skip |
| `npm run test:load` | WebSocket load test at 100/500/1000 clients with measured latency and throughput (`docs/PERFORMANCE.md`) |
| `npm run test:worker` | 16 transport tests against `wrangler dev` (tickets, revocation, body/frame limits) |
| `npm run dev:worker` | Start the local `workerd` runtime for the integration suites (sets a repository-local temp directory, which this machine needs) |
| `npm run test:integration` | Both live-runtime suites against `dev:worker`: transport 16 + conversation shards 22 |
| `npm run test:hub` | Hub replay buffer: bounded ring, oldest-entry eviction, gap accounting and the `resync` notice (22) |
| `npm run test:scale` | Scalability guards: group snapshot shape and query budget, conversation log indexes, no-op read fan-out, rate-limited outbox pruning (26) |
| `npm run test:shards` | 19 conversation-shard tests against `wrangler dev` (direct and group ordering, idempotency, offline drain, cursor pagination, history merge, device-scope rejection, isolation); start `wrangler dev` first |
| `npm run scan:secrets` | Scan every file a release would ship for credentials |
| `npm run release:check` | Validate the tree: no tracked databases, no forbidden files, no secrets |
| `npm run release:build` | Build a clean `dist/nest-chat-<version>/` and `.tar.gz` with a SHA-256 manifest |
| CI | `.github/workflows/ci.yml`: syntax checks, all Node suites, secret scan and release check on Node 22; browser job is non-blocking until a hosted run is verified |
| `node scripts/smoke.mjs` | End-to-end backend smoke test (accounts, friends, messages, calls, voice notes, music, games) |
| `SMOKE_BASE=https://… node scripts/smoke.mjs` | Run the same test against a deployed Worker (PowerShell: `$env:SMOKE_BASE='https://…'; node scripts/smoke.mjs`) |
| `node scripts/make-icons.mjs` | Regenerate the PWA icons |

What actually works, and what does not, is listed per feature in
[`docs/FEATURE_MATRIX.md`](docs/FEATURE_MATRIX.md). Start with
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md),
[`docs/E2EE_ARCHITECTURE.md`](docs/E2EE_ARCHITECTURE.md),
[`docs/SECURITY_LIMITATIONS.md`](docs/SECURITY_LIMITATIONS.md),
[`docs/KEY_TRANSPARENCY.md`](docs/KEY_TRANSPARENCY.md),
[`docs/SPRINT_PERFECTION_REPORT.md`](docs/SPRINT_PERFECTION_REPORT.md),
[`docs/REPOSITORY_CLEANUP_REPORT.md`](docs/REPOSITORY_CLEANUP_REPORT.md),
[`docs/TEST_REPORT.md`](docs/TEST_REPORT.md),
[`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md),
[`docs/FRIEND_TESTING_RELEASE.md`](docs/FRIEND_TESTING_RELEASE.md),
[`docs/KNOWN_ISSUES.md`](docs/KNOWN_ISSUES.md) and the
[`docs/README.md`](docs/README.md) index. The backup threat model and measured
KDF review are in [`docs/BACKUP_SECURITY.md`](docs/BACKUP_SECURITY.md), the
cryptographic operation map is in [`docs/CRYPTO_INVENTORY.md`](docs/CRYPTO_INVENTORY.md),
measured load numbers are in [`docs/PERFORMANCE.md`](docs/PERFORMANCE.md), and
the scalability changes and remaining costs are in
[`docs/SCALABILITY.md`](docs/SCALABILITY.md). Older phase reports and research
are kept in [`docs/archive/`](docs/archive/); raw measurement files are in
[`docs/measurements/`](docs/measurements/).

**Reset everything locally:** stop the server, delete `data/`, start again.

To test two accounts on one PC, use <http://localhost:3000> and <http://127.0.0.1:3000> — different origins keep separate sessions.

To self-host on a machine that is always on, run `npm start` behind HTTPS (for example Caddy or nginx with a certificate), set `PORT` and `DATA_DIR` if needed, and keep the process alive with a service manager. `HOST=127.0.0.1` binds to loopback only. If (and only if) the server is reached exclusively through a reverse proxy, set `TRUST_PROXY=1` so rate limits use the forwarded client address; without it, `X-Forwarded-For` is ignored and the socket address is used.

### Health, metrics and logs

- `GET /api/health` is a public liveness check. It does not touch the database.
- `GET /api/health/ready` checks `SELECT 1` and returns `503` with `database: "error"` when the store is unavailable.
- `GET /api/metrics` requires a signed-in account and is then restricted to an administrator or a deployment with `METRICS_TOKEN` set to at least 16 characters (sent as `X-Metrics-Token`). It returns bounded in-process counters, latency summaries and gauges; it is not a hosted metrics backend and resets when the process restarts.
- API responses carry `X-Request-Id`, and structured JSON logs go to stdout. `LOG_LEVEL` controls verbosity. Log metadata is redacted for message content, tokens, passwords and credentials; message bodies are never logged.

These endpoints are deliberately small operational foundations, not a replacement for a managed logging/metrics service.

---

## Gemini assistant

The side-panel assistant is the real Google Gemini API, called from the server so the key never reaches a browser. Answers stream token by token, support Markdown and code blocks, accept up to three images, and let the user pick a model (2.5 Flash, 2.5 Pro, 2.5 Flash Lite, 2.0 Flash). It only ever receives what is typed or attached in that panel — never the encrypted chat transcript.

Create a key at <https://aistudio.google.com/apikey>, then either set an environment variable or write it to `.env` (already gitignored):

```bash
GEMINI_API_KEY=your-key-here
# npm start
```

On Cloudflare, store it as a Worker secret instead:

```bash
npx wrangler secret put GEMINI_API_KEY
```

Optional settings: `GEMINI_MODEL` (default `gemini-2.5-flash`), `GEMINI_API_BASE` (point at a proxy), and `WORKERS_AI_MODEL` for the no-key fallback. `GET /api/ai/status` reports whether a key is configured; without one the panel says so instead of failing silently.

---

## How it fits together

```text
public/              frontend app shell, PWA and browser E2EE glue
  index.html         screens and layout
  app.js             UI, state, WebRTC calls, voice notes, games, effects
  net.js             WebSocket client (reconnect, heartbeats, watchdog)
  outbox.js          durable IndexedDB outbox for offline messages
  hybrid-e2ee.js     browser wrapper around the shared hybrid engine
  legacy-reader.js   lazy read-only reader for retired Olm history
  sw.js              service worker (offline app shell)
shared/core.mjs      business logic + SQL shared by both backends
shared/crypto/       hybrid suite/engine/envelopes, device auth, transparency, client keys
shared/storage/      media storage adapter helpers
shared/realtime/     WebSocket origin validation
shared/notifications/ Web Push (VAPID + RFC 8291)
shared/calls/        TURN credential helpers
shared/games.mjs     game rules and move validation
shared/lifecycle.mjs account deletion state machine
shared/observability.mjs logging, request ids and bounded metrics
server.mjs           local Node server: HTTP + WebSocket + node:sqlite
worker/              Cloudflare Worker, Nest directory, Conversation and UserHub DOs
scripts/             tests, benchmarks, load tools, smoke, release and secret scan
tests/               Playwright e2e, functional QA and UI/PWA specs
docs/                current design/operations docs (archive/ = historical reports)
data/                local SQLite database (git-ignored)
```

`shared/core.mjs` owns registration, PBKDF2 password hashing, Nest ID generation, friend requests, messages, groups, presence, media metadata and call signalling. The transport layers supply SQL, `sendTo`, `isOnline` and configuration, so local and hosted behaviour stay identical. The Worker keeps the Durable Object integration in `worker/`: `Nest` for directory/auth, `Conversation` for message logs and `UserHub` for sockets, presence and backlog. Encryption code stays under `shared/crypto/` and is not mixed into the messaging/transport files.

### API and live events

| Endpoint | Purpose |
| --- | --- |
| `POST /api/register` | Create account, returns bearer token |
| `POST /api/login` | Sign in |
| `POST /api/logout` | Revoke current token and close that device's socket |
| `POST /api/ws/ticket` | Single-use 60-second WebSocket ticket |
| `GET /api/me` | User, friends, pending requests, active games |
| `GET /api/config` | ICE/STUN/TURN servers |
| `GET /api/lookup/:id` | Find a user by Nest ID |
| `POST /api/friends/request` | Send a friend request |
| `POST /api/friends/accept` / `decline` | Resolve a request |
| `DELETE /api/friends/:id` | Remove a friend |
| `GET /api/messages/:friendId` | Chat history; newest 50 by default, `?before=<id>` for older, `?after=<id>` to catch up (also marks incoming read) |
| `POST /api/messages/:friendId/read` | Mark chat read |
| `POST /api/messages/:friendId/voice` | Upload a voice note (raw audio body, max 1.5 MB) |
| `GET /api/audio/:messageId` | Stream a voice note to its sender or recipient |

WebSocket (`/ws?ticket=…`, obtained from `POST /api/ws/ticket`) events: `ready`, `message:new`, `message:read`, `message:delivered`, `message:deleted`, `chat:read`, `typing`, `presence:update`, `request:new`, `request:sent`, `friends:update`, `friend:added`, `call:incoming`, `call:ringing`, `call:accepted`, `call:rejected`, `call:unavailable`, `call:ended`, `webrtc:signal`, `time:sync`, `music:play`, `music:pause`, `music:stop`, `game:invite`, `game:sent`, `game:start`, `game:update`, `game:declined`, `game:ended`, `game:unavailable`.

---

## Updating a deployed app

After changing any file in `public/`, bump `VERSION` at the top of `public/sw.js` (for example `nest-v2` → `nest-v3`), then run `npm run deploy` again. The new service worker fetches fresh copies of every app file and replaces the old cache, so installed apps pick up the update on their next launch.

---

## Good to know

- **Push notifications** use VAPID Web Push from `UserHub` when no live socket accepted the event. The payload carries only a kind and thread id, never plaintext. Live push-provider delivery was not verified; see `docs/KNOWN_ISSUES.md` and `docs/SECURITY_LIMITATIONS.md`.
- **Calls are not recorded or relayed** by the server — only the connection setup passes through it.
- **Voice notes** are stored as small audio blobs in the same database and are only served to the two people in the chat. Keep them under a minute; the limit is 1.5 MB.
- **Listen together** generates music on each device with the Web Audio API, so there are no licensed files to host and no streaming bandwidth. Both sides line up on a server timestamp, and either person can play, pause or change the track.
- **Games** are turn-based and authoritative: the server validates every move and hides Rock-Paper-Scissors picks until both players have chosen.
- **Passwords** are hashed with PBKDF2-SHA-256 and a per-user salt. Session bearer tokens are stored only as SHA-256 digests. Changing a password, an owner reset or a suspension revokes every session and closes every open socket for that account.
- **Sockets never carry long-lived tokens.** The browser trades its bearer token for a single-use ticket before connecting, and each event is re-authorized against the live session.
- **Private keys stay on the device.** They are sealed in IndexedDB with a non-extractable WebCrypto key handle, not a stored password or raw key. This is not hardware backing: read `docs/E2EE_ARCHITECTURE.md` for the limits.
- **Encryption is per-conversation.** 1:1 text uses the hybrid suite when both people have published hybrid device keys; group text uses a hybrid epoch key once every member device supports it. Attachments and voice notes are encrypted in the browser with a per-file AES-256-GCM key delivered inside the E2EE payload. Without a key the UI warns that messages are plaintext. Settings → Encrypted backup stores a client-encrypted backup of the session ratchets, group epoch secrets, locally decrypted messages and verified identities; the server cannot read it and the device's own private keys are not included. Signed key-transparency records and client-side verification are implemented as a linear log; there is no Merkle tree, witness or inclusion proof yet, so compare safety numbers for sensitive conversations. See `docs/KEY_TRANSPARENCY.md`, `docs/E2EE_ARCHITECTURE.md`, `docs/SECURITY_LIMITATIONS.md` and `docs/KNOWN_ISSUES.md`.
- **Old messages after a device change:** a new device generates a new key and cannot decrypt history encrypted to the old one. That is a known limitation of the design, not a bug.
- **Deleting a friend** removes the friendship but keeps the stored message history in the database.
- **Backups:** hosted data lives in Cloudflare's Durable Object storage. For a manual copy, use the Cloudflare dashboard's SQLite export tooling; locally, copy `data/nest.db` while the server is stopped.
