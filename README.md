# Micro Finance Management System (`microfinance`)

A full-stack Node.js, Express, MongoDB/Mongoose, and EJS web application for microfinance loan management, customer/admin authentication, EMI calculation, and password-reset email workflows.

> **Status:** Express + EJS + Mongoose application (`server/server.js`). Requires a MongoDB instance (`MONGODB_URI`) for runtime persistence.

---

## Table of Contents

- [Overview](#overview)
- [Implemented Features](#implemented-features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Setup & Configuration](#setup--configuration)
- [Fixes Applied in This Audit](#fixes-applied-in-this-audit)
- [Verification & Blockers](#verification--blockers)
- [Attribution](#attribution)

---

## Overview

`microfinance` implements a role-separated customer and admin portal using server-rendered EJS views (`views/`), REST/form routes (`server/routes/`), Mongoose models (`server/models/`), JWT/cookie authentication (`server/middleware/`), an EMI calculator utility (`server/utils/emiCalculator.js`), and Nodemailer password-reset emails (`server/utils/emailService.js`).

---

## Implemented Features

- **Authentication & Roles (`server/routes/authRoutes.js`, `server/middleware/`):** Separate `Admin` and `Customer` models with `bcryptjs` password hashing and `jsonwebtoken` auth.
- **Loan Catalog & Applications (`server/routes/loanRoutes.js`, `server/controllers/loanController.js`):** Loan products (`Loan.js`), customer applications (`LoanApplication.js`), and EMI calculation (`emiCalculator.js`).
- **Admin & Customer Dashboards (`server/routes/adminRoutes.js`, `server/routes/customerRoutes.js`):** Admin review/management and customer application tracking rendered via EJS (`views/`).
- **Password Reset Emails (`server/utils/emailService.js`):** Customer and admin password-reset emails via Nodemailer (with development console fallback when SMTP is not configured).
- **Database Seeding:** `npm run seed:admin` and `npm run seed:loans`.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js (verified syntax on `v22.14.0`) |
| Backend | Express `^4.18.2`, Helmet `^7.0.0`, CORS `^2.8.5`, `express-validator` `^7.0.0` |
| Templating | EJS `^3.1.9` |
| Database | MongoDB via Mongoose `^7.5.0` |
| Auth & Email | `jsonwebtoken` `^9.0.2`, `bcryptjs` `^2.4.3`, `nodemailer` `^6.10.1` |

---

## Project Structure

```text
microfinance/
├── public/                     # Static CSS, client-side JS, and assets
├── server/
│   ├── config/db.js            # MongoDB connection
│   ├── controllers/            # adminController, authController, customerController, loanController
│   ├── middleware/             # authMiddleware, errorMiddleware, roleMiddleware
│   ├── models/                 # Admin, Customer, Loan, LoanApplication
│   ├── routes/                 # adminRoutes, authRoutes, customerRoutes, loanRoutes
│   ├── utils/                  # emailService, emiCalculator, notificationMessages, seeders, urlUtils
│   ├── app.js                  # Express app configuration
│   └── server.js               # HTTP server entry point
├── views/                      # EJS templates
├── .env.example                # Sample environment variables
├── package.json                # Dependencies and npm scripts
└── README.md                   # Project documentation
```

---

## Setup & Configuration

```bash
npm install
cp .env.example .env
# Edit .env with your MONGODB_URI, JWT_SECRET, APP_BASE_URL, and optional SMTP credentials
npm run seed:admin
npm run seed:loans
npm start
```

Default port in `.env.example`: `PORT=5000` (`http://localhost:5000`).

---

## Fixes Applied in This Audit

- **`server/utils/emailService.js`:** Fixed a `SyntaxError: Unexpected end of input` in `sendAdminPasswordResetEmail` caused by a broken nested `catch` block containing `...existing code...` placeholders and a missing closing brace.

---

## Verification & Blockers

- `npm install` — **Passed** (151 packages installed).
- `node --check` on all `.js` files in `server/` and `public/` — **Passed** (`0` syntax errors after fixing `server/utils/emailService.js`).
- Live server startup and route smoke tests — **Blocked** in this environment because no MongoDB instance (`MONGODB_URI`) is running.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **License:** MIT (`package.json`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
