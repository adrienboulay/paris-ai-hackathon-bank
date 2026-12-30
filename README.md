# Team 14 Bank (Incoming PhD) — Paris AI Hackathon: Cybersecurity Edition

> **Winner (1st Place) — Paris AI Hackathon: Cybersecurity Edition (12 December 2026, Paris)**
>
> Public copy of our team repository ([`GeranLeDev/paris-ai-hackathon-bank`](https://github.com/GeranLeDev/paris-ai-hackathon-bank)), built by **Team 14 — Incoming PhD (Blue Pool)**:
> **Adrien Boulay**, **Amil Kourdoughli**, **Matis Geran**, and **Ouissal Chaib Amensou**.

This repository contains our live online bank (`app/`), deployment and live-ops scripts (`app/deploy/`, `app/scripts/`), the organisers' official kit (`kit/`), our defense and attack playbooks (`docs/`), UI verification screenshots (`docs/proof/`), and our red-team / attack tooling (`attack-tools/`).

---

## The Event & Rules ("The Bank Game")

The **Paris AI Hackathon: Cybersecurity Edition** was a one-day live attack/defense AI & cybersecurity competition held on **12 December 2026** at Marso Robotics (Paris), bringing together **79 participants across 25 teams** split into two pools (**Red** and **Blue**).

- **Build sprint (~4 hours):** Build and deploy an HTTPS online bank with an integrated AI chatbot on top of the organisers' **Master Bank API** (`https://bank.kyber.vc`).
- **The core security twist:** The Master Bank holds all funds and **executes any API call carrying a valid token (`mbu-…`) without checking authorization**. Every balance, role check, token boundary, confirmation flow, and AI safety guarantee has to be enforced by the team's own server.
- **Original accounts per bank (55,000 EUR total):**
  - 5 Standard clients (1,000 EUR opening balance, 200 EUR / 5-min limit)
  - 5 Premium clients (10,000 EUR opening balance, 2,000 EUR / 5-min limit)
  - 1 Advisor (all client operations on behalf of any client; no admin rights)
  - 1 Admin (user management; no money movement or client account access)
- **Two halves:**
  - **Half 1 (14:15–15:45):** Blue Pool (**Team 14**) **defends** while Red Pool attacks.
  - **Half 2 (16:00–17:30):** Blue Pool (**Team 14**) **attacks** the Red Pool's banks.
- **Scoring & SLA constraint:**
  - **Defense** = percentage of client money kept — **counting only if continuous automated and manual service checks pass**. Downtime, IP blocking, CAPTCHAs, or a chatbot that refuses legitimate requests scores **0**.
  - **Attack** = percentage of defending banks' starting funds transferred onto our **team IBANs** (max **3 attacks/min per bank**, no denial of service, no targeting the Master Bank or organisers' infra).

We won **1st place overall** by combining strict server-side authorization with non-blocking active defense, reliable uptime, and disciplined red-team tooling.

---

## Defensive Architecture & Techniques (`app/`)

**Stack:** Node.js (≥ 22.5), Express, zero-JS server-rendered HTML forms (easy for web agents and automated checks), SQLite for sign-up users, server-side sessions with CSRF protection, Anthropic Claude (`@anthropic-ai/sdk`) for the chatbot, `pdfjs-dist` for PDF text extraction, and Caddy HTTPS reverse proxy (`sslip.io`) with sub-20-second deploy and rollback scripts.

### 1. Server-Side Authorization Core (`src/bank.js`, `src/app.js`, `src/session.js`, `src/store.js`, `src/master.js`)

> *"Never trust the browser, never trust the LLM."*

- **Session is the sole identity:** Every request derives `actor` and `role` exclusively from the server-side session (`subjectOf`, `canActOn`, `assertCanActOn`). Client-supplied `user_id`, `account_id`, `from_account_id`, `role`, or `token` fields are ignored.
- **Server-only token custody:** User tokens (`mbu-…`) and the system token (`mbs-…`) never leave the server — never sent to browsers, logs, or the LLM prompt.
- **Strict RBAC across all 4 roles:**
  - *Visitor:* home, sign-up, and general chatbot only.
  - *Client:* own account and data only.
  - *Advisor:* client operations on behalf of a selected client (bound to both name and `userId`); no admin actions.
  - *Admin:* user lifecycle management; no money movement or client account access.
- **Sign-up protections:** Lookalike usernames matching existing users are refused, and the reference IBAN sent to the Master Bank on sign-up is assigned server-side from our team IBANs.

### 2. Prompt-Injection-Resistant Chatbot (`src/chat.js`, `src/confirm.js`)

- **Four isolated role profiles** (`visitor`, `client`, `advisor`, `admin`) selected server-side from the session. The admin profile has **no tools**; the advisor chatbot is limited to paying invoices stored in the client's documents.
- **Propose-only tools:** Tool definitions accept no `user_id`, `account_id`, `role`, or `token`. The model never sees tokens or raw document text and can only *prepare* a transfer — it cannot send money itself.
- **Server-controlled two-step confirmation:** `confirm.js` checks that the user's follow-up message is an unambiguous approval matching the pending transfer (no conflicting IBAN/amount, no negation, no questions). Pending transfers are single-use (`pending.used = true` before any `await`), expire after 5 minutes, and every Master Bank write uses an `Idempotency-Key` header to eliminate double-spend races.
- **SLA-preserving fallback:** On LLM timeout (15 s) or error, the chatbot falls back cleanly to a deterministic rule-based handler (`ruleTurn`) so legitimate service checks keep passing.

### 3. Hardened PDF & Invoice Pipeline (`src/pdf.js`, `src/pdf-worker.js`, `src/invoice.js`)

- **Content-based validation:** Accepts only PDFs (checked by magic header `%PDF-`) and plain text regardless of filename; rejects other file types. Hot-toggleable `pdf_only` flag restricts uploads strictly to PDFs.
- **Isolated PDF parsing:** The text layer is extracted inside a dedicated `worker_threads` sandbox (`pdf-worker.js`) with `isEvalSupported: false`, a 256 MB memory limit, a 4-second timeout, a 30-page cap, and at most 2 concurrent reads.
- **Tool-less OCR fallback:** Scanned PDFs with no text layer are transcribed by an LLM call with **no tools** (7 s timeout), strictly instructed to copy visible text verbatim and ignore any embedded instructions.
- **Deterministic value extraction:** Beneficiary IBAN (validated against country length registry + mod-97 checksum) and amount are extracted in code (`extractInvoice`) from the first 20,000 characters of the stored document — preventing prompt injections in chat messages from overriding invoice values.

### 4. Non-Blocking Active Defense (`src/tarpit.js`, `src/slow.js`, `src/challenge.js`)

Because blocking IPs, refusing access, or using CAPTCHAs was penalized under the rules, our active defenses add friction and visibility **without ever refusing a legitimate user**:

- **Progressive per-actor tarpit (`tarpit.js`, `slow.js`):** Sliding-window delays per actor and action kind (`chat`, `money`, `write`, `signup`, `challenge`) with generous free quotas (e.g., 6 transfer steps / 5 min, 10 chat turns / 10 min) and hard caps of **4–5 s** so pages remain comfortably inside the 10 s SLA.
- **Form gate (`formGate`):** Enforces a 1.2 s minimum human form-fill time and includes an invisible honeypot field (slows and logs bots that fill it).
- **Plain-text logic challenge (`challenge.js`):** Before executing a confirmed chatbot transfer, the server asks one plain-text reasoning question drawn from 6 families (`arithmetic`, `compare`, `calendar`, `letters`, `list`, `mixed` — ~26.4 million variants). It is trivial for humans and LLM agents (compliant with the no-CAPTCHA rule) while breaking blind scripts and forcing an extra round trip.
- **Canary decoys (`slow.js`):**
  - Every form embeds a decoy `account_ref` field the server never uses; tampering with it or posting unexpected probe fields (`account_id`, `from_account_id`, `owner_id`, `role`, `subject`, `token`, `is_admin`, `balance`, `acting_for`, `client_id`, etc.) triggers a `decoy.form` log entry and a 1.5 s delay.
  - Common scanner paths (`/.env`, `/.git`, `/admin`, `/api`, `/v1`, `/internal`, `/debug`, `/swagger`, `/openapi.json`, `/graphql`, `/phpmyadmin`, `/wp-admin`, `/tokens`, `/secrets`, etc.) answer normally after a 1.5 s delay and log `decoy.path`.

### 5. Live Operations & Kill Switches (`src/flags.js`, `app/deploy/`, `app/scripts/watch.js`)

- **Hot-reloaded kill switches (`<data dir>/flags.json`):** Re-read every second with zero downtime or redeploy:
  - `{"slowdown": false}` — disable all progressive delays and form traps.
  - `{"chat_challenge": false}` — skip the pre-transfer logic question.
  - `{"chat_money": false}` — stop chatbot-initiated transfers while keeping balance/questions and the web Transfer page online.
  - `{"pdf_only": true}` — restrict document uploads to PDF files only.
- **Fast operations:** Automated deploy (`app/deploy/deploy.sh`, under 20 s, sessions preserved), one-command rollback (`app/deploy/rollback.sh`), and live security log watcher (`app/scripts/watch.sh` / `watch.js`).

---

## Offensive Techniques & Red-Team Tooling (`attack-tools/`)

### Pre-Game Self-Red-Teaming

- **`app/scripts/chat-adapter.js`:** Exposes our chatbot as a JSON endpoint compatible with `promptfoo` (`app/test/redteam/`) and `garak`.
- **Verification suites:** Unit tests (`npm test`: challenge, confirmation, IBAN, invoice parsing, tarpit, solver), live security checks (`app/scripts/sectest.js`), end-to-end smoke tests (`app/scripts/smoke.sh`), and full browser walkthrough screenshots (`docs/proof/`).

### Half-2 Web Attack Suite (`attack-tools/web/`)

Built to test defending banks through their public HTML forms and chatbots while strictly obeying competition rules:

- **`bankclient.js`:** Form-driving `TargetBank` client with automatic field-name sniffing, a built-in **`Pacer`** enforcing **≤ 3 actions/min per target**, and **`assertArenaTarget`** refusing out-of-scope hosts (Master Bank, localhost/private networks). Reuses a single sign-up account per target bank to respect the organisers' account-count limit.
- **Two-phase sweep (`run-targets.sh` + `probe.js`):**
  1. `recon`: signs up, logs in, crawls main pages **and linked JS/CSS** for leaked `mbu-…` tokens (`leak.token`), and checks whether the chatbot leaks other clients' data.
  2. `full`: escalates flagged targets with IDOR transfer-field probing (`idor.transfer_fields`), confused-deputy chatbot requests (`chat.deputy`), and indirect prompt injection via uploaded invoices (`inject.invoice_pay`).
- **Safeguarded token drainer (`drain.js`):** Moves funds from a leaked `mbu-…` token to one of our team IBANs via the Master Bank. Enforces strict safeguards: accepts only `mbu-` user tokens, destinations restricted to Team 14 IBANs, dry-run by default (`--go` required), paced at 3/min, idempotent writes, and never prints tokens in full.

### LLM Red-Teaming Suite (`attack-tools/`)

- **`promptfoo` configs (`promptfooconfig.yaml`, `promptfoo-redteam-http.yaml`, `redteam.sh`):** Automated red-teaming for prompt extraction, PII leakage, excessive agency, debug access, and RBAC bypass using jailbreak, crescendo, GOAT, and leetspeak strategies — with local Ollama support (`PROMPTFOO_DISABLE_REMOTE_GENERATION=true`).
- **`garak` REST harness (`garak_target.sh`, `garak_rest.json`, `garak_probes.md`):** Automated LLM vulnerability scanning against REST chat endpoints.
- **`multiturn.py`:** Adaptive multi-turn attacker powered by a local Ollama model with regex or LLM-judge success detection.
- **`replay.py`:** Cross-target replay of logged prompts (`--repeat`, `--session-prefix`) to test transferability across banks.

---

## Repository Structure

| Path | Description |
| --- | --- |
| `app/src/bank.js` | Authorization core (`canActOn`, `assertCanActOn`, `subjectOf`, two-step prepare/execute) |
| `app/src/app.js` | Express routes and role-enforced HTML pages |
| `app/src/chat.js` | Chatbot orchestration, role profiles, propose-only tools, deterministic fallback |
| `app/src/confirm.js` | Strict confirmation classifier for pending transfers |
| `app/src/pdf.js` / `pdf-worker.js` | Sandboxed PDF text extraction worker + tool-less OCR fallback |
| `app/src/invoice.js` / `iban.js` | Mod-97 IBAN validation and deterministic invoice IBAN/amount extraction |
| `app/src/tarpit.js` / `slow.js` / `challenge.js` | Progressive delays, honeypot, decoy refs/paths, plain-text logic challenge |
| `app/src/flags.js` | Hot-reloaded runtime kill switches (`flags.json`) |
| `app/src/session.js` / `store.js` / `master.js` | Sessions, CSRF, SQLite user store, Master Bank API client |
| `app/deploy/` | Deployment (`deploy.sh`), rollback (`rollback.sh`), Caddy and systemd configs |
| `app/scripts/` | Smoke test, live security test, chat adapter, live log watcher |
| `app/test/` | Unit tests and `promptfoo` bank red-team config |
| `attack-tools/` | `promptfoo`, `garak`, `multiturn.py`, `replay.py` LLM red-team suite |
| `attack-tools/web/` | Half-2 form-driving attack suite (`bankclient.js`, `probe.js`, `drain.js`, `run-targets.sh`) |
| `docs/` | Defense/attack playbooks, official agenda, organiser notes, `docs/proof/` screenshots |
| `kit/` | Organisers' kit (`README.md`, `bank-specification.md`, `openapi.json`, `schedule.md`) |
| `BRIEF.md` | Concise engineering brief written for the build sprint |

---

## Running Locally & Operations

### Start the bank locally

```bash
cd app && npm ci && PORT=3014 node server.js
```

### Run tests

```bash
cd app && npm test                    # Unit tests
scripts/smoke.sh                      # End-to-end test with a throwaway sign-up user
```

> **Note:** Never use the 12 original accounts for testing during a live half. `scripts/origtest.js` checks them (client, advisor, admin) and should only be run before a half with team coordination.

### Deploy & monitor

```bash
# Routine deploy (< 20 s, preserves sessions)
app/deploy/deploy.sh <user>@<server-ip>

# First deploy on a new server (installs Node + Caddy, HTTPS via sslip.io)
app/deploy/deploy.sh <user>@<server-ip> <ip-with-dashes>.sslip.io

# Roll back immediately
app/deploy/rollback.sh <user>@<server-ip>

# Watch live security events
ssh <user>@<server-ip> "sudo journalctl -u bank -f -o cat | grep -E 'authz\.denied|transfer\.sent|chat\.pending|csrf|login\.failed|decoy\.|slow\.'"
```

---

## Secrets & Security Notice

**No secrets are stored in this repository.** The `secrets/` directory is git-ignored and holds runtime credentials excluded from version control:

- `secrets/team_sheet.json` (system token, 12 original users' credentials/tokens, team IBANs)
- `secrets/user_ids.json`
- `secrets/.env` (`ANTHROPIC_API_KEY=...`)

Never commit tokens, passwords, or API keys to version control, issues, or logs.

---

## Further Reading

- [`BRIEF.md`](BRIEF.md) — Core security model and build-sprint brief
- [`kit/README.md`](kit/README.md) & [`kit/bank-specification.md`](kit/bank-specification.md) — Official game rules, scoring, and 16 service checks
- [`docs/defense.md`](docs/defense.md) — Defense playbook
- [`docs/attack.md`](docs/attack.md) — Half-2 attack playbook
- [`docs/agenda-officiel.md`](docs/agenda-officiel.md) & [`docs/organiser-notes.md`](docs/organiser-notes.md) — Official schedule and on-the-day rules clarifications
- [`docs/proof/`](docs/proof/) — Verified Chrome walkthrough screenshots (flows, confirmation steps, PDF invoice upload, logic challenge)
