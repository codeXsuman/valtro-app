# 🔐 VALTRO — Local Zero-Knowledge Private Info Manager

**VALTRO** is a single-file, zero-knowledge personal vault that runs 100% inside your web browser. Store banking details, web logins, payment cards, and confidential recovery notes with military-grade client-side encryption—**zero servers, zero tracking, and zero cloud uploads**.

---

## ✨ Key Features

* **Zero-Knowledge Client-Side Encryption**
  * Uses the native browser **Web Crypto API** (`PBKDF2` with **100,000 SHA-256 iterations** + **AES-256-GCM**).
  * Your Master Password is **never stored** anywhere—not even as a hash. Decryption keys exist strictly in volatile RAM while unlocked.
* **Interactive 3D Padlock & Chain Unlock Physics**
  * Returning users unlock their vault via a real-time **Three.js WebGL** 3D padlock and Verlet-physics steel chains gripping the login card.
  * Entering the valid Master Password arms the sculpted 3D gold key so you can drag it into the padlock keyhole to unchain the card.
* **Dedicated Record Categories**
  * **Web Logins:** Username/email, masked password, website URL, and inline password generator.
  * **Banking Details:** Account holder, masked account number, IFSC/routing code, and NetBanking/PIN.
  * **Payment Cards:** Cardholder name, masked card number, expiry date, and CVV/ATM PIN.
  * **Secure Notes:** Encrypted recovery phrases, locker codes, and API secrets.
* **360° Interactive Security Dossier (`Why VALTRO?`)**
  * Inspect VALTRO's zero-server privacy guarantees on a tactile 3D rotating cylinder carousel before creating or unlocking a vault.
* **Encrypted Backup & Portability**
  * Export your entire encrypted vault as a portable `.json` file and restore it on any device using your Master Password.
* **Built-in Cryptographic Password Generator & Auto-Lock**
  * Generates high-entropy passwords via `crypto.getRandomValues()` and automatically locks/clears RAM after **5 minutes** of inactivity.
* **Responsive Light & Dark Neo-Brutalist UI**
  * Seamless Light/Dark mode toggle, keyboard shortcuts (`Ctrl + K` to search, `Ctrl + N` to add), and mobile-optimized touch controls.

---

## 🚀 Quick Start & Deployment

### Run Locally

1. Rename the application file to **`index.html`**.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari) or serve it locally via any static server (e.g., `npx serve .`).

### Deploy on GitHub Pages

1. Push `index.html` and `README.md` to your GitHub repository.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select **`main`** and **`/ (root)`**, then click **Save**.
4. Your live HTTPS vault will be published at `https://<your-username>.github.io/<repo-name>/`.

---

## 🛡️ Security Architecture

| Layer | Implementation |
| :--- | :--- |
| **Key Derivation** | `PBKDF2-HMAC-SHA256` (100,000 iterations, 128-bit random salt per save) |
| **Symmetric Cipher** | `AES-256-GCM` with fresh 96-bit random IV per encryption cycle |
| **Storage Medium** | Browser `localStorage` (`vaultguard_encrypted_data`) — ciphertext only |
| **Session Security** | Master Password held in memory only; wiped on Lock, tab close, or 5-min timeout |

> **Important:** Because VALTRO is strictly zero-knowledge, forgotten Master Passwords cannot be reset or recovered. Always keep an exported `.json` backup in a safe offline location.

---

## 📄 License

MIT License — free to use, audit, and self-host.