# checkyourLINK

A **free, private, non-commercial** link analyzer that lets you inspect suspicious URLs safely before clicking them.

**Live site:** https://peter-stewart.com/projects/CheckYourLink.html

Paste any link (including shortened URLs or bare domains) to see a plain-English risk verdict (`Low Risk`, `Caution`, or `High Risk`), a safe sandboxed screenshot of where the link actually leads, recommended next steps, and an expandable **Technical Details** section for IT and security teams.

---

## How It Connects to the Backend

This repository holds the **static, single-file frontend** (`CheckYourLink.html` + `favicon.svg`). It stores no secrets, uses no build step, and runs no analysis in your browser — instead, it talks over HTTPS to the **checkyourspam.online** analysis backend.

```text
Visitor opens https://peter-stewart.com/projects/CheckYourLink.html
        │
        │  HTTPS JSON (strict CORS allowlist + optional Cloudflare Turnstile)
        ▼
https://checkyourspam.online/api/link-check
        │
        ▼
Cloudflare Tunnel  (no exposed host web ports)
        │
        ▼
FastAPI API  ──► validates URL & blocks private/internal IPs (SSRF protection)
             ──► verifies Turnstile token & enforces hashed-IP daily rate limits
             ──► returns cached report (30 min TTL) or enqueues job in Redis/ARQ
        │
        ▼
Background Worker & Isolated Sandbox
  ├── 1. Redirect unwrapping  ──► HTTP + meta-refresh hops (SSRF checked per hop)
  ├── 2. Domain & infra       ──► Punycode/IDN, lookalike brands, RDAP age, DNS, TLS
  ├── 3. Threat intelligence  ──► Google Safe Browsing, OpenPhish, URLhaus, AbuseIPDB
  ├── 4. Sandboxed screenshot ──► Non-root, read-only Playwright Chromium container
  └── 5. Scoring & AI review  ──► Deterministic 0–100 score + Gemini multimodal review
        │
        ▼
Frontend polls GET /api/link-check/{job_id} every 1.2s
  └── renders verdict, screenshot, plain-English summary & defanged technical details
```

### API Endpoints Used

| Endpoint | Purpose |
| :--- | :--- |
| `GET /api/link-check/config` | Returns service availability, per-IP daily limit, and whether Cloudflare Turnstile is active (plus public site key). |
| `GET /api/link-check/stats` | Returns anonymized completed link-check counts (`total_analyzed`, `high_risk`, `suspicious`, `likely_safe`). |
| `POST /api/link-check` | Accepts `{ url, turnstile_token }`, checks SSRF rules, Turnstile, and daily quota, and returns either a cached report (`200`) or a queued `job_id` (`202`). |
| `GET /api/link-check/{job_id}` | Returns live progress stages (`unwrapping`, `osint`, `rendering`, `ai`) and the finished report + screenshot (stored ephemerally in Redis for 10 minutes). |
| `POST /api/link-check/{job_id}/browse` | Optional: allocates a free isolated 10-minute Firefox session in Kasm Workspaces pre-opened to the scanned URL (capped by dedicated slot accounts). |

---

## What Gets Checked & Risk Scoring

Every scan combines deterministic security signals with multimodal AI review of the evidence and rendered screenshot:

- **Redirects & URL tricks:** Follows link shorteners and `<meta refresh>` redirects hop-by-hop; flags `@` authority tricks and raw IP-literal URLs.
- **Domain & transport:** Checks Punycode/IDN spoofing, lookalike brand impersonation, RDAP domain registration age, DNS (`MX`, `SPF`, `DMARC`), plain unencrypted `http://`, and TLS certificate errors.
- **Threat intelligence:** Queries locally synced **OpenPhish** and **URLhaus** feeds, **Google Safe Browsing v4**, and **AbuseIPDB v2** hosting-IP reputation.
- **Isolated page inspection:** Opens the destination inside a hardened, read-only Playwright Chromium container (downloads disabled, route-level SSRF blocking) to capture a safe screenshot and flag password login forms, cross-domain `<form action>` submissions, and known webhook exfiltration endpoints (such as Telegram bots or Discord webhooks).
- **AI visual & scam review:** Sends structured technical evidence and the screenshot to Gemini (with `store=False` and deterministic fallback if unavailable) to produce a calm, plain-English summary and next steps.

Scores run from **0 to 100**:

| Score | Verdict | Meaning |
| :---: | :--- | :--- |
| `0 – 25` | **Low Risk** | No major threat indicators found. |
| `26 – 59` | **Caution** | Suspicious indicators warrant independent verification. |
| `60 – 100` | **High Risk** | Strong phishing, malware, or scam indicators. |

*Confirmed hits on Google Safe Browsing, OpenPhish, or URLhaus always enforce a minimum score of **80** (`High Risk`).*

---

## Privacy & Safety Guarantees

- **Zero tracking:** No cookies, ads, or analytics scripts.
- **No clickable threats:** Scanned URLs, redirect hops, and IOCs are always displayed defanged (`hxxps://`, `[.]`) as plain text — never as clickable links. All API text is HTML-escaped before rendering.
- **Ephemeral results:** Completed scan reports and screenshots live only in Redis and expire automatically after 10 minutes (30 minutes for cached URL results).
- **No URLs in audit logs:** The backend's `link_audit_log` stores only a job ID, one-way SHA-256 hash of the client IP, timestamp, verdict, risk score, and processing duration.
- **SSRF protection:** Private, loopback, link-local, and internal network addresses are blocked both on initial submission and on every redirect hop.

---

## Files in This Repository

- `CheckYourLink.html` — Single-file static web app (Tailwind CSS via CDN, Inter & JetBrains Mono, dark theme matching `peter-stewart.com/projects/`).
- `favicon.svg` — Shield checkmark favicon (also inlined inside `CheckYourLink.html` so the page works standalone).
- `README.md` — Project overview and backend architecture documentation.

---

## Related Project

checkyourLINK runs on the same non-commercial analysis infrastructure as **checkyourSPAM** (`https://checkyourspam.online`) — a free email scam & phishing analyzer where you can forward suspicious emails and receive a full safety report with safe link screenshots.
