# 🔐 SecureShare

**Zero-Knowledge, End-to-End Encrypted Text and File Sharing**

SecureShare is a privacy-focused platform for securely sharing sensitive text and files over the internet. It uses client-side encryption to ensure that only the intended recipient can access the original content.

Encryption and decryption happen entirely in the browser. The server stores encrypted data but never receives the plaintext or the decryption key.

> 🛡️ **Core principle:** Your data belongs to you. SecureShare's server stores the ciphertext, not your secrets.

---

## 📑 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Security Architecture](#security-architecture)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Security Guarantees and Limitations](#security-guarantees-and-limitations)

---

## 🌐 Overview

Sharing confidential information through ordinary messaging platforms, emails, or documents can expose sensitive data to unintended parties.

SecureShare addresses this problem through browser-based encryption and privacy-oriented sharing controls.

Users can:
- 🔒 Create encrypted text messages and file shares.
- 🔑 Protect shared content with an additional password.
- ⏳ Set expiration periods or enable burn-after-read.
- 🛡️ Choose protection levels based on content sensitivity.
- 👀 Monitor access activity.
- 🚫 Revoke access to shared content.
- 📩 Verify recipient identity through one-time tokens.

SecureShare also introduces a duress-password mechanism that allows a separate decoy message to be displayed when a designated password is entered.

---

## ✨ Key Features

### 🔐 1. Client-Side Encryption

- AES-256-GCM encryption.
- PBKDF2-based password protection with 250,000 iterations.
- Decryption keys are stored in the URL fragment.
- Plaintext is never sent to the backend.
- Encrypted file attachments up to 10 MB.

### 📤 2. Flexible Sharing Controls

| Feature | Description |
|---|---|
| 🔥 Burn After Read | Automatically self-destructs content after its first view. |
| ⏳ Expiration | Configure expiry from 10 minutes to one week, or never. |
| 🔑 Password Protection | Add an additional password for accessing shared content. |
| 💬 Comments | Supports encrypted discussion threads. |
| ⚡ Session Caching | Avoids unnecessary re-fetching after refresh. |

### 🛡️ 3. Sensitivity-Based Protection

SecureShare provides three protection modes:

| Mode | Purpose |
|---|---|
| 🟢 Non-sensitive | Standard sharing with relaxed defaults. |
| 🟡 Sensitive | Requires password protection and suggests shorter expiry periods. |
| 🔴 Very Sensitive | Enables dual-ciphertext duress protection. |

**Duress Password Protection**

The Very Sensitive mode creates two independent encrypted payloads:

- A real message encrypted using a real password-derived key.
- A decoy message encrypted using a separate password-derived key.

During decryption, the browser attempts the real password first and then the decoy password. Both successful paths display the same viewer interface.

The server stores both ciphertexts without a semantic indicator identifying which one contains the real message.

### 📊 4. Password Strength Analysis

A live password strength meter evaluates passwords while users type.

Strength levels:
- Weak
- Fair
- Strong
- Very Strong

The analysis considers password length, character variety, repeated characters, sequential patterns, common passwords, and estimated entropy.

All analysis happens locally in the browser.

### 🧠 5. Intelligent Sensitivity Suggestions

A local rule-based analyzer examines content and suggests an appropriate protection mode.

It detects patterns such as:
- API keys and JWTs.
- Private keys.
- Database connection strings.
- Credit card numbers and SSNs.
- High-entropy tokens.
- Password-related patterns.
- Security-related keywords.
- Email addresses and phone numbers.

No cloud AI or external analysis service is used. Users retain complete control over the final protection mode.

### 👁️ 6. Access Monitoring and Recipient Verification

- Records access events with anonymous timestamps.
- Supports one-time recipient identity verification tokens.
- Generates verification links through a `mailto:` workflow.
- Associates verified recipient emails with access log entries.

Access records distinguish between verified and unidentified viewers.

### 🚨 7. Emergency Revocation

Creators receive a one-time owner token when creating a paste.

Using the management interface, creators can:
- View access activity.
- Check revocation status.
- Revoke a shared paste.

Revoked pastes return an HTTP `410 Gone` response.

**Important:** Revocation prevents future retrieval from the server. It cannot erase content that a recipient has already decrypted or copied.

### 📱 8. Secure Sharing Options

- **QR Code:** Generate and download a QR code containing the complete share URL.
- **Email:** Open a prefilled email using a `mailto:` link.
- **Multilingual Interface:** Supports 22 languages, including English, Hindi, Arabic, Chinese, Japanese, and Korean.

### 🔍 9. Server Transparency

The transparency panel displays the actual payload stored by the backend, including ciphertext, IV, salt, and metadata.

It helps users understand exactly what information the server can access and what remains encrypted.

---

## 🏗️ Security Architecture

SecureShare follows a zero-knowledge architecture in which encryption and decryption take place entirely on the client side.

```text
                 CLIENT (BROWSER)
              ┌─────────────────────┐
 Plaintext ──►│                     │
              │   AES-256-GCM       │
 Password ───►│   Encryption        │
              │                     │
 URL Key ────►│   PBKDF2 Key        │
              │   Derivation        │
              └──────────┬──────────┘
                         │
                         │ Encrypted payload
                         ▼
                 BACKEND SERVER
              ┌─────────────────────┐
              │ Ciphertext          │
              │ IV                  │
              │ Salt                │
              │ Expiry Metadata     │
              │ Access Information  │
              └─────────────────────┘
```

### 🔄 How It Works

1. The user enters text or uploads a file.
2. The browser generates the encryption key using the URL key and optional password.
3. The content is encrypted using AES-256-GCM.
4. Only the encrypted payload and required metadata are sent to the backend.
5. The decryption key remains in the URL fragment (`#`).
6. The recipient's browser retrieves the encrypted payload and decrypts it locally.

**Why use a URL fragment?**

Browsers do not include URL fragments in HTTP requests. Therefore, the decryption key stored after `#` is not transmitted as part of the HTTP request to the server.

---

## 🧰 Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, TypeScript |
| Backend | Node.js, Express |
| Database | SQLite (`node:sqlite`) |
| Encryption | Web Crypto API, AES-256-GCM |
| Key Derivation | PBKDF2 |
| QR Generation | qrcode library |
| Content Rendering | Markdown/code rendering |
| Development | Vite, npm |
| Deployment | Docker Compose |

---

## 🚀 Getting Started

### 📋 Prerequisites

Make sure the following are installed:

- Node.js 22.5 or later.
- npm.
- Docker and Docker Compose (optional).

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/pabbisettynikhitha2007-ctrl/PrivateBin-draft.git
cd PrivateBin-draft
```

### 2️⃣ Start the Backend

```bash
cd backend
npm install
npm start
```

The backend runs at:

`http://localhost:4000`

### 3️⃣ Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at:

`http://localhost:5173`

### 4️⃣ Run Using Docker

Alternatively, start the application using Docker Compose:

```bash
docker compose up --build
```

### 🔗 Local Endpoints

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:4000/api |

---

## 🔌 API Reference

The following endpoints support paste creation, retrieval, access monitoring, and management.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/paste` | Create an encrypted paste. |
| GET | `/api/paste/:id` | Retrieve an encrypted paste. |
| POST | `/api/paste/:id/access-log` | Record an access event. |
| GET | `/api/paste/:id/status` | Retrieve access logs and revocation status. |
| POST | `/api/paste/:id/revoke` | Revoke an existing paste. |
| POST | `/api/paste/:id/verify-identity` | Generate a one-time identity verification token. |
| GET | `/api/paste/:id/verify/:token` | Verify recipient identity. |

### Additional API Details

- Paste creation supports sensitivity modes and optional decoy ciphertext fields.
- Paste retrieval returns `410 Gone` for revoked pastes.
- Management status requests require the owner token.
- Revocation requests authenticate the owner token.
- Identity verification uses one-time tokens.

---

## 📂 Project Structure

```text
SecureShare/
│
├── frontend/
│   └── src/
│       ├── App.tsx
│       ├── CreatePage.tsx
│       ├── ViewPage.tsx
│       ├── ManagePage.tsx
│       ├── TransparencyView.tsx
│       ├── PasswordStrengthMeter.tsx
│       ├── crypto.ts
│       ├── api.ts
│       ├── passwordStrength.ts
│       ├── sensitivityAnalyzer.ts
│       ├── qrUtils.ts
│       ├── render.tsx
│       ├── LanguageSelector.tsx
│       └── i18n/
│           └── locales/
│
└── backend/
    └── server.js
```

### 📌 Important Modules

| Module | Responsibility |
|---|---|
| `crypto.ts` | Client-side encryption and decryption. |
| `CreatePage.tsx` | Paste creation and protection settings. |
| `ViewPage.tsx` | Content retrieval and decryption. |
| `ManagePage.tsx` | Owner controls and revocation. |
| `TransparencyView.tsx` | Displays the actual server-side payload. |
| `passwordStrength.ts` | Password strength analysis. |
| `sensitivityAnalyzer.ts` | Local content sensitivity detection. |
| `qrUtils.ts` | Client-side QR code generation. |
| `server.js` | Backend API and database operations. |

---

## 🔒 Security Guarantees and Limitations

### ✅ Security Guarantees

- Plaintext is not transmitted to the backend.
- Decryption keys are kept in the URL fragment.
- Passwords are used locally for key derivation.
- Plaintext is not intentionally stored in server logs.
- Duress password selection takes place on the client.
- Owner token comparison uses timing-safe verification.
- QR code generation happens locally.

### ⚠️ Known Limitations

Security depends on the integrity of the client-side application and the environment in which it runs.

- **Revocation:** Previously decrypted content cannot be remotely erased.
- **Anonymous access:** Anonymous logs record timestamps without IP tracking or fingerprinting.
- **Identity verification:** Confirms that a recipient clicked the verification link; it does not prove that they decrypted the content.
- **Duress mode:** Provides a decoy-password workflow, but should not be treated as a guarantee against coercion or a compromised client.
- **Owner token:** The management URL must be saved. Losing the token can mean losing management access.
- **Browser security:** A compromised browser or device may expose plaintext or keys.

---

<p align="center">
  <strong>🔐 SecureShare</strong><br/>
  <i>Share privately. Stay in control.</i>
</p>
