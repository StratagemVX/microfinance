# Micro Finance Management System (`microfinance`)

**Full-stack Node.js, Express, MongoDB/Mongoose, and EJS loan origination and admin/customer portal.**

> **Status:** Active public repository (`npm install` and `node --check` on all JS files verified passing after fixing `server/utils/emailService.js`; live server blocked without MongoDB).

---

[View screenshots](#14-user-guide--screenshots) · [Run locally](#20-installation-development--deployment) · [Try the walkthrough](#23-evaluator-walkthrough--5-minute-demo-script)

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Product Differentiators](#4-innovation--product-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Routes](#7-complete-feature-list--routes)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Trust Boundaries](#9-system-architecture--trust-boundaries)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Formulas](#12-core-algorithms--formulas)
13. [Worked Examples & Measured Output](#13-worked-examples--measured-output)
14. [User Guide & Screenshots](#14-user-guide--screenshots)
15. [Network, Runtime & Offline Behavior](#15-network-runtime--offline-behavior)
16. [API Reference & Data Model](#16-api-reference--data-model)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Deployment](#20-installation-development--deployment)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Baseline Comparison](#22-baseline-comparison)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Viva Notes](#24-evaluation-summary--viva-notes)
25. [Scalability & Future Use Cases](#25-scalability--future-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

`microfinance` implements borrower and admin portals using EJS templates (`views/`), Express routes (`server/routes/`), Mongoose models (`Admin`, `Customer`, `Loan`, `LoanApplication`), JWT auth, EMI calculation, and Nodemailer password-reset emails.

## 2. Problem Statement & Motivation

Digitizes loan product browsing, application submission, EMI calculation, and password-reset flows for microfinance operations.

## 3. Proposed Solution & Objectives

Uses Express MVC (`server/controllers/`, `server/routes/`, `server/models/`) with `bcryptjs`, `jsonwebtoken`, and `nodemailer`.

## 4. Innovation & Product Differentiators

Includes CLI database seeders (`npm run seed:admin`, `npm run seed:loans`) and development fallback logging when SMTP is unconfigured.

## 5. Scope & Functional / Nonfunctional Requirements

Implemented: Auth, customer/admin/loan routes, EMI calculator, password-reset email service. Requires MongoDB for runtime.

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Module | Verification |
|---|---|---|---|
| `REQ-01` | Express app & routes | `server/app.js`, `server/routes/*` | `node --check` pass (`0` errors) |
| `REQ-02` | Admin & customer reset emails | `server/utils/emailService.js` | Fixed `SyntaxError` at line 331; `node --check` pass |

## 7. Complete Feature List & Routes

- Mounted in `server/app.js`: `authRoutes`, `customerRoutes`, `adminRoutes`, `loanRoutes` rendering `views/` EJS templates.

## 8. Technology Stack & Selection Rationale

Node.js (`v22.14.0` verified), Express `^4.18.2`, EJS `^3.1.9`, Mongoose `^7.5.0`, `jsonwebtoken` `^9.0.2`, `bcryptjs` `^2.4.3`, `nodemailer` `^6.10.1`, Helmet `^7.0.0`.

## 9. System Architecture & Trust Boundaries

Server-rendered EJS application backed by Express and MongoDB.

## 10. Diagrams

```mermaid
flowchart LR
  Browser -->|HTTP| Express[server/app.js]
  Express --> EJS[views/*.ejs]
  Express --> Mongo[(MongoDB Mongoose)]
  Express --> Mail[emailService.js]
```

## 11. Folder Structure & Module Descriptions

```text
microfinance/
├── public/
├── server/
│   ├── config/db.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/emailService.js
│   ├── app.js
│   └── server.js
├── views/
├── .env.example
└── package.json
```

## 12. Core Algorithms & Formulas

`server/utils/emiCalculator.js` computes installment schedules from principal, interest rate, and tenure.

## 13. Worked Examples & Measured Output

- Fixed `sendAdminPasswordResetEmail` in `server/utils/emailService.js` (broken nested `catch` causing `SyntaxError: Unexpected end of input`) and added the missing `verifyEmailConfig` definition exported in `module.exports` (fixing `ReferenceError: verifyEmailConfig is not defined` on server startup).
- Verified live against a disposable local MongoDB instance (`mongodb-memory-server` at `127.0.0.1`):
  - `node server/utils/seedAdmin.js` seeded `4` default staff accounts (`super_admin`, `loan_officer`, `compliance_officer`, `customer_service`).
  - `node server/utils/seedLoans.js` seeded `6` loan products.
  - `GET /` returned `200 OK`; `GET /api/loans` returned `200 OK` (`{"success":true,"message":"Loans retrieved successfully","count":6,...}`).

## 14. User Guide & Screenshots

With the sample loan catalog seeded, open `/` for the borrower-facing home page. Visit `/api/loans` to inspect the catalog underlying the demonstration. The documented seed run returned six products.

### Desktop View (`1440×900`)
![MicroFinance Home Desktop](docs/screenshots/overview-desktop.png)
*Desktop (`1440×900`) EJS home page served by `node server/server.js` against seeded disposable MongoDB.*

### Mobile View (`390×844`)
![MicroFinance Home Mobile](docs/screenshots/overview-mobile-390.png)
*Mobile (`390×844`) responsive layout verified with `0` horizontal overflow (`scrollWidth: 390`).*

## 15. Network, Runtime & Offline Behavior

Requires HTTP server (`PORT=5000`) and MongoDB connectivity.

## 16. API Reference & Data Model

Routes in `server/routes/`; Mongoose schemas in `server/models/` (`Admin`, `Customer`, `Loan`, `LoanApplication`).

## 17. Authentication, Authorization & Secret Management

`bcryptjs` password hashing + `jsonwebtoken` (`JWT_SECRET` in `.env`, placeholder in `.env.example`).

## 18. Threat Model & Security Evidence

Uses `helmet` and `express-validator`; `.env.example` uses placeholders.

## 19. Privacy, Retention & Error Handling

Passwords hashed with `bcryptjs`; reset links fall back to console logging only outside production.

## 20. Installation, Development & Deployment

```bash
npm install
cp .env.example .env
# Set MONGODB_URI and JWT_SECRET in .env
npm run seed:admin
npm run seed:loans
npm start
```

## 21. Testing & Measured Performance Results

- `npm install` — **Passed** (`151` packages).
- `node --check` on all `.js` files in `server/` and `public/` — **Passed** (`0` failures after fixing `server/utils/emailService.js`).
- Disposable MongoDB (`mongodb-memory-server`) + `seedAdmin.js` + `seedLoans.js` + `node server/server.js` — **Passed** (`GET /` `200 OK`, `GET /api/loans` `200 OK` with `count: 6`).
- Playwright (`1440px` & `390px`) — **Passed** (`0` page errors, `0` horizontal overflow).

## 22. Baseline Comparison

Consolidates borrower applications, admin underwriting, and email resets in one Express/EJS codebase.

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Configure `.env` with a MongoDB URI.
2. Run `npm install && npm run seed:loans && npm start`.
3. Open `http://localhost:5000`.

## 24. Evaluation Summary & Viva Notes

See `FLOW_VERIFICATION_GUIDE.md` and `DOCUMENTATION_INDEX.md` in the repository.

## 25. Scalability & Future Use Cases

MongoDB/Mongoose backend supports external managed MongoDB Atlas clusters.

## 26. Limitations, Residual Risks & Troubleshooting

- `.env.example` omits `EMAIL_USER` / `EMAIL_PASSWORD` used by `emailService.js`.
- No automated test runner is configured in `package.json`.

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
