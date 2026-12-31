# Suraksha Saathi — AI Phishing Message Detection for Mobile Users

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local%20browser%20mode-blue)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8)
![Stack](https://img.shields.io/badge/stack-HTML5%20%7C%20CSS3%20%7C%20JavaScript%20%7C%20PWA-indigo)

**Suraksha Saathi** is a privacy-first Progressive Web App (PWA) designed to help mobile users detect suspicious SMS, WhatsApp, and chat messages—including urgent bank/KYC, UPI, and Hinglish scam patterns—before clicking harmful links or sharing sensitive credentials.

- **Live Demo:** `<your-deployment-url>`
- **Repository:** [github.com/roligupta-05/suraksha-saathi](https://github.com/roligupta-05/suraksha-saathi)

---

## 1. Problem Statement

Mobile users routinely face fraudulent messages disguised as urgent bank alerts, KYC expiry notices, UPI cashback lures, electricity bill warnings, or parcel delivery updates. These attacks commonly combine:
- **Social engineering** (panic, deadlines, account suspension threats)
- **Obfuscated links** (URL shorteners, raw IP addresses, suspicious TLDs, lookalike domains)
- **Regional / Hinglish phrasing** that often slips past basic English-only filters

**Suraksha Saathi** gives everyday users a calm, fast, and easy-to-understand risk check that requires zero server uploads and keeps all message analysis strictly on-device.

---

## 2. Key Features

- **100% Local-First Analysis:** Messages and URLs are analyzed directly inside the browser—nothing is sent to an external server or stored remotely.
- **0–100 Risk Gauge & Clear Verdict:** Classifies messages into *Safe*, *Suspicious*, or *High Risk* with plain-English explanations anyone can follow.
- **Visual URL Inspector:** Breaks down embedded links to highlight risky cues (shorteners, raw IPs, insecure `http://`, lookalike domains) before tapping.
- **One-Click Scam Presets:** Test common real-world phishing patterns (including KYC/UPI alerts and legitimate messages) immediately.
- **Recovery Checklist:** Calm, step-by-step action plan for users who may have clicked a suspicious link or shared details.
- **Downloadable JSON Report:** Export scan summaries locally as `suraksha-saathi-report.json` for documentation or sharing.
- **Progressive Web App (PWA):** Includes a web app manifest (`manifest.webmanifest`), custom SVG icons, and a service worker (`sw.js`) for installable, offline-capable use.

---

## 3. Account Access & Authentication Flow

Because GitHub Pages and Netlify serve static files without a backend server, **Suraksha Saathi** includes a client-side account gate for demo and portfolio use:

- **Entry & Redirect:** `index.html` checks for an active session (`ss_auth_session`). If no session is found, visitors are redirected to `icons/auth.html`. After signing in, users are redirected back to `index.html`.
- **Storage & Hashing:** User accounts are stored locally in the current browser; passwords are salted and hashed using the Web Crypto API (**PBKDF2**), and active sessions are managed in `sessionStorage`.
- **Important Disclaimer:** This local account gate is designed for demonstration and coursework—it is **not** production multi-user authentication. Real-world accounts, password recovery, account lockout, and server-side security require a dedicated backend and identity provider.

---

## 4. How Detection Works

The browser engine scores pasted messages and URLs across multiple heuristic NLP and link-safety layers:

1. **Urgency & Threat Language** — Detects high-pressure wording (*urgent*, *blocked*, *suspended*, *final notice*, *turant*).
2. **Credential & Payment Harvesting** — Flags requests for *OTP*, *PIN*, *CVV*, *KYC*, *UPI*, or account verification.
3. **Link Shorteners & Obfuscation** — Identifies shortened URLs, raw IPv4 links, and unusual TLDs.
4. **Domain & Protocol Signals** — Checks for insecure `http://` links, excessive hyphens, and brand-impersonation cues.
5. **Financial Lures** — Spots unexpected prize, refund, lottery, or cashback claims.

---

## 5. Project Structure

```text
Suraksha Saathi/
├── .github/                  # GitHub Actions workflows
├── .vscode/
│   └── settings.json         # Workspace editor settings
├── icons/
│   ├── auth.html             # Login & registration gate
│   ├── icon-192.svg          # PWA app icon (192×192)
│   └── icon-512.svg          # PWA app icon (512×512)
├── .gitignore                # Git ignore rules
├── index.html                # Main phishing scanner & safety dashboard
├── manifest.webmanifest      # PWA manifest configuration
├── README.md                 # Project documentation
└── sw.js                     # Service worker for caching & offline support