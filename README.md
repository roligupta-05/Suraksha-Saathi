# Suraksha Saathi — AI Phishing Message Detection for Mobile Users

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local%20browser%20mode-blue)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JS%20%7C%20Python%20%7C%20scikit--learn-indigo)

**Suraksha Saathi** is a privacy-first cybersecurity web application and offline NLP baseline built to help mobile users detect suspicious SMS, WhatsApp, and chat messages before clicking malicious links or sharing sensitive credentials.

- **Live Demo:** `<your-deployment-url>`
- **Repository:** [github.com/roligupta-05/suraksha-saathi](https://github.com/roligupta-05/suraksha-saathi)

---

## Account access

The app displays its login/register screen before the safety tools. GitHub Pages is static hosting, so accounts are stored only in the current browser. Passwords are salted and hashed with Web Crypto PBKDF2, and the active session uses session storage.

The supplied `icons/auth.html` page is now the first entry page. Registration and login use its local browser account store; successful login redirects to `index.html`, where the safety tools are displayed. The app recognizes the supplied page's `ss_auth_session` session key.

This local account gate is suitable for a portfolio/demo deployment. It is **not** production multi-user authentication. Real accounts, password recovery, account lockout, and server-side security require a backend or identity provider.

## 1. Problem Statement

Mobile users routinely receive fraudulent messages disguised as urgent bank alerts, KYC renewals, UPI cashback offers, electricity bill warnings, or courier updates. Many attackers combine:
- **Social engineering phrasing** (panic, deadlines, account suspension threats)
- **Obfuscated links** (URL shorteners, raw IP addresses, suspicious TLDs, lookalike domains)
- **Regional / Hinglish patterns** that bypass simple English-only spam filters

**Suraksha Saathi** addresses this with an instant, plain-language risk check that requires zero sign-up and keeps user messages strictly on-device.

---

## 2. How It Works (Dual-Layer Architecture)

```text
User Message / URL
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│ Layer 1: Live Browser Engine (index.html)                │
│  • 100% client-side (zero server uploads)                │
│  • Rule-based + heuristic NLP & URL signal scoring       │
│  • Outputs 0–100 risk score, verdict & human explanation │
│  • Exports structured JSON scan report                   │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│ Layer 2: Offline ML Pipeline (ml/train_model.py)         │
│  • Word n-grams (1,2) + Char n-grams (3,5) via TF-IDF    │
│  • Class-balanced Logistic Regression classifier         │
│  • Prints Precision, Recall, F1 & Confusion Matrix       │
│  • Saves reusable model artifact (phish_model.joblib)    │
└──────────────────────────────────────────────────────────┘

Live demo:  `http://localhost:5501`.
