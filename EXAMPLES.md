# Examples

Two worked runs of the auto-docs protocol. The first generates docs for a service that has none. The second refreshes docs that went stale after a refactor.

---

## 1. Documenting an undocumented service

**Scenario**: A small Express service, `notify-api`, has shipped to production with no README and no API docs. A new contributor cannot tell what it does or how to run it. You run `/auto-docs`.

### Step 1: analyze structure

The protocol reads the repo before writing anything:

```text
notify-api/
  package.json        → type: Node, start: "node src/server.js", test: "vitest"
  src/server.js       → Express app, mounts routes from src/routes/
  src/routes/send.js  → POST /notify, POST /notify/batch
  src/routes/status.js→ GET /notify/:id
  src/lib/queue.js    → internal, not exported
  .env.example        → REDIS_URL, SENDGRID_KEY, PORT
```

Detected: Node service, three HTTP routes, three environment variables, one internal module (`queue.js`) that the public routes depend on but that callers never touch directly.

### Step 2: generate the README

The protocol writes the four-question README from what it read, not from invention:

```markdown
# notify-api

Queues and delivers transactional notifications over email. Accepts a
notification request, enqueues it in Redis, and delivers it through SendGrid.

## Install

Requires Node 20+ and a reachable Redis instance.

    npm install
    cp .env.example .env   # fill in REDIS_URL and SENDGRID_KEY
    npm start

## Usage

    curl -X POST http://localhost:3000/notify \
      -H 'Content-Type: application/json' \
      -d '{"to":"a@example.com","template":"welcome"}'

Returns a notification id; poll GET /notify/:id for delivery status.

## API

See API.md for the full route reference.
```

### Step 3: generate the API reference

One entry per route, signatures and shapes drawn from the route handlers:

```markdown
### POST /notify

Enqueue a single notification.

Body:
- `to` (string, required): recipient email
- `template` (string, required): template id
- `data` (object, optional): template variables

Returns `202` with `{ "id": "ntf_..." }`. Returns `400` if `to` or
`template` is missing.

### GET /notify/:id

Fetch delivery status for a queued notification.

Returns `200` with `{ "id", "status", "deliveredAt" }`. Status is one of
`queued`, `sent`, `failed`. Returns `404` if the id is unknown.
```

`queue.js` is left out: it is internal, and no public route's documented contract requires the caller to know its shape.

### Step 4: setup docs and environment table

Because install needs Redis and two secrets, the protocol writes an environment table:

```markdown
| Variable      | Controls                      | Required | Example                  |
|---------------|-------------------------------|----------|--------------------------|
| `REDIS_URL`   | queue backend connection      | yes      | `redis://localhost:6379` |
| `SENDGRID_KEY`| email delivery credential     | yes      | `SG.xxxx` (never commit) |
| `PORT`        | HTTP listen port              | no       | `3000`                   |
```

### Result

A new contributor now goes from clone to a working `POST /notify` in one read. Nothing in the docs was invented; every line traces to a file the protocol read.

---

## 2. Updating stale docs after a refactor

**Scenario**: `notify-api` is refactored. The batch route moves from `POST /notify/batch` to `POST /notify/bulk`, a new `priority` field is added to the send body, and the `PORT` variable is replaced by `LISTEN_ADDR`. The README and API.md still describe the old shape. You re-run `/auto-docs`.

### Step 1: diff the code surface against the docs

The protocol does not rewrite from scratch. It compares what the docs claim against what the code now exposes:

```text
Route   POST /notify/batch   documented, no longer in src/routes/  → stale
Route   POST /notify/bulk    in src/routes/send.js, not documented → missing
Field   priority             in send handler, not in API.md        → missing
Env     PORT                 documented, removed from .env.example → stale
Env     LISTEN_ADDR          in .env.example, not documented       → missing
Route   POST /notify         unchanged                             → leave as-is
Route   GET /notify/:id      unchanged                             → leave as-is
```

### Step 2: regenerate only what drifted

The unchanged routes are left exactly as they were. The protocol edits the three drifted areas:

- Renames the batch entry to `POST /notify/bulk` and updates its description.
- Adds `priority` (number, optional) to the `POST /notify` body documentation.
- Replaces the `PORT` row in the environment table with `LISTEN_ADDR`.

```markdown
### POST /notify/bulk

Enqueue many notifications in one request. Body is an array of the
POST /notify shape, max 500 entries.
```

```markdown
Body:
- `to` (string, required): recipient email
- `template` (string, required): template id
- `data` (object, optional): template variables
- `priority` (number, optional): 1 (highest) to 5 (lowest), default 3
```

### Step 3: flag orphaned references

The protocol reports a doc reference it could not reconcile:

```text
CONTRIBUTING.md line 40 references `npm run batch-test`, which no longer
exists in package.json scripts. Flagged for human review, not auto-removed.
```

It flags rather than deletes, because a missing script might be a docs error or a code regression, and that judgment belongs to a human.

### Result

The docs match the refactored code. The hand-written intro and the two unchanged routes were untouched. The drift was closed in a targeted edit, and the one ambiguous reference was surfaced for a human to decide.

---

## A note on cadence

The first run pays for itself by replacing a missing or wrong README. The larger payoff is every run after: re-running the protocol after each surface-changing refactor keeps the docs from rotting in the first place. Docs that regenerate from the code do not drift, because the code is the source and the docs are the projection.

## Further reading

- [`dx-audit-skills`](https://github.com/HermeticOrmus/dx-audit-skills): assess documentation and onboarding friction before and after generating.
- [`claude-md-overhaul-skills`](https://github.com/HermeticOrmus/claude-md-overhaul-skills): audit and improve the `CLAUDE.md` memory layer itself.
