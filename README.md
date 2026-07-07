# Afterlight — Digital Time Capsules

Afterlight is a single-page web app for sealing digital memories — messages,
photos, and notes — that stay locked until a date and time you choose. It's
built as one self-contained HTML file: no build step, no server, no
dependencies to install.

Demo Video : https://drive.google.com/file/d/1J1JJc6Tgo1-kLgdOx_VnbYw2n5YqweUX/view?usp=sharing

---

## Features

- **Create capsules** with a title, a written message, and up to 6 photos
  (auto-compressed in the browser before saving).
- **Scheduled unlock**, in two modes:
  - **Choose date & time** — pick any future date and time.
  - **Later today** — pick just a time; the capsule unlocks that same day.
- **Live countdown** on every capsule card, shown as a filling progress ring
  and a ticking `Nd Nh` / `Nh Nm` / `Nm Ns` readout, updated every second.
- **Private or public visibility**:
  - *Private* capsules are visible only to you.
  - *Public* capsules appear in a shared feed for anyone using the app —
    contents still stay hidden until the unlock date.
- **Password protection for private capsules** (required, not optional).
  The password is hashed (SHA-256, with a plain-JS fallback if the browser
  doesn't expose `crypto.subtle`) before it's stored — the plaintext password
  is never saved. Even after a private capsule's countdown finishes, you're
  asked for the password again before the content is revealed.
- **Manage capsules**: view unlocked content in a modal (message + photo
  grid), or delete a capsule permanently with a confirmation prompt.
- **Colorful, distinctive UI** — Fraunces/Inter/IBM Plex Mono type, a
  wax-seal-style medallion motif used for the hero and every capsule card,
  with each card cycling through a five-color accent palette.
- Fully responsive, keyboard-accessible (focus states, `Esc` to close
  modals), and respects `prefers-reduced-motion`.

---

## How it works

Afterlight is one HTML file (`afterlight.html`) containing all markup, CSS,
and JavaScript — open it directly in a browser, no installation required.

### Storage

The app auto-detects its environment and picks the right storage backend:

| Environment | Storage used | Behavior |
|---|---|---|
| Viewed inside Claude.ai's artifact panel | Claude's built-in key-value storage | Public capsules are genuinely shared across everyone viewing that artifact. Private capsules are scoped to you. |
| Opened as a standalone file, or hosted anywhere else | The browser's `localStorage` | Everything (including "public" capsules) persists only in that one browser — there's no real backend, so "public" behaves like a second personal list rather than a cross-user feed. |

No `localStorage` is ever used *inside* the Claude.ai artifact context (it
isn't supported there) — the app checks for Claude's storage API first and
only falls back to `localStorage` when that API isn't present.

### Data model

Each capsule is stored as JSON:

```json
{
  "id": "c1730987654abc12",
  "title": "A letter to my future self",
  "message": "...",
  "media": ["data:image/jpeg;base64,..."],
  "visibility": "private",
  "createdAt": "2026-07-07T10:00:00.000Z",
  "unlockAt": "2026-12-25T09:00:00.000Z",
  "passwordHash": "sha256:...  (or null for public capsules)"
}
```

Photos are downscaled (max 900px on the longest edge) and compressed to
JPEG before being embedded as base64, to stay well under storage size
limits — there's no separate file/blob storage involved.

---

## Using the app

1. **Seal a capsule** — fill in a title and message, optionally attach
   photos, choose when it unlocks (specific date, or later today), set
   Private or Public, and (if Private) set a password.
2. **My capsules** — every capsule you've created, sorted by unlock date,
   each showing a live countdown ring.
3. **Public capsules** — capsules anyone has marked public (see storage
   note above for what "public" means in your current environment).
4. **Opening a capsule** — click a card. Locked capsules show only the
   countdown. Unlocked private capsules prompt for the password before
   showing content; unlocked public capsules show content immediately.
5. **Deleting** — hover a card in "My capsules" and click **Delete**.

---

## Known limitations

- **No real multi-user backend.** Outside the Claude.ai artifact context,
  "public" capsules are only public within your own browser, not to other
  people. To make public capsules genuinely shared (and to sync private
  capsules across your own devices), this needs a real backend — the
  storage layer is isolated behind a small adapter (`storageAdapter`) in the
  script specifically so it can be swapped for API calls to something like
  Supabase/Postgres without touching the rest of the app.
- **Password protection is a soft gate, not real security.** The password
  hash is stored client-side and could theoretically be brute-forced
  offline by someone with access to the storage. It's meant to deter casual
  viewing, not to protect sensitive secrets.
- **Storage size.** Each stored value has a size ceiling, so very large or
  numerous photos per capsule may fail to save; images are compressed
  automatically to reduce the chance of this.

---

## Customizing

Everything lives in `afterlight.html`:

- **Colors/type** — CSS custom properties at the top of the `<style>` block
  (`--bg`, `--amber`, `--teal`, `--violet`, `--pink`, `--coral`, fonts).
- **Accent palette per card** — the `ACCENTS` array in the script.
- **Compression settings** — `compressImage()` (max dimension, JPEG quality).
- **Storage backend** — `storageAdapter` — replace with real API calls to
  add a proper multi-user backend.

---

## Tech stack

Vanilla HTML/CSS/JS. No frameworks, no build tools, no external services
except Google Fonts (Fraunces, Inter, IBM Plex Mono) loaded via CDN.
