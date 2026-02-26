# WAA-Anti — WhatsApp Automation Desktop App

> **Production-grade Windows Electron app** that automates a single low-risk WhatsApp action: download the latest image from a configured group and resend it with caption **"gm"** — once per 24 hours, with built-in Test Mode and anti-ban safeguards.

---

## ⚠️ Disclaimer

Automating WhatsApp is against [WhatsApp's Terms of Service](https://www.whatsapp.com/legal/terms-of-service). This tool is for educational purposes. Use at your own risk. The app includes anti-ban safeguards but cannot guarantee protection from account restrictions.

---

## 📁 Project Structure

```
waa-anti/
├── package.json              # Dependencies + electron-builder config
├── README.md                 # This file
├── assets/
│   └── icon.png              # App icon (placeholder)
├── src/
│   ├── main.js               # Electron main process + IPC
│   ├── preload.js            # Context bridge (secure IPC)
│   ├── services/
│   │   ├── Logger.js          # Winston JSON logger + rotation
│   │   ├── SessionManager.js  # LocalAuth + encrypted config
│   │   ├── WhatsAppService.js # whatsapp-web.js wrapper
│   │   ├── MediaHandler.js    # Download/validate/hash media
│   │   ├── AntiSpamGuard.js   # Rate limit + dedup + skip rules
│   │   ├── SchedulerService.js# Daily cron + random delay
│   │   └── TestModeService.js # Simulation layer
│   └── ui/
│       ├── index.html         # App window layout
│       ├── styles.css         # Dark-mode glassmorphism theme
│       └── renderer.js        # UI logic + event handlers
└── data/                      # Auto-created at runtime
    ├── logs/                  # JSON log files (rotated)
    ├── session/               # Session metadata
    ├── wwebjs_auth/           # LocalAuth browser data
    ├── temp/                  # Downloaded media (cleaned up)
    ├── config.json(.enc)      # Encrypted app config
    ├── antispam-state.json    # Rate limit state
    └── session-state.json     # Client ID + rotation state
```

**All data is stored under `./data/` within this project folder** — completely isolated from any other WhatsApp projects on your machine.

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** ≥ 18 LTS ([download](https://nodejs.org/))
- **Windows** 10 or 11 (x64)
- A **WhatsApp account** with an active phone

### Install & Run (Dev Mode)

```bash
cd waa-anti
npm install
npm run dev
```

### First-Time Setup

1. App opens → click **"Connect"**
2. A QR code appears → scan with WhatsApp (Settings → Linked Devices → Link a Device)
3. Wait for "Connected" status
4. Select your target group from the dropdown
5. **Test Mode is ON by default** — click "Run Now" to test without sending

### Package for Distribution

```bash
# Build both portable .exe and NSIS installer
npm run build

# Build only portable .exe
npm run build:portable

# Build only NSIS installer
npm run build:nsis
```

Artifacts appear in `./dist/`.

> **Note**: Puppeteer ships a bundled Chromium (~150 MB). The build output will be large. The `asarUnpack` config in `package.json` ensures whatsapp-web.js and puppeteer can access native binaries correctly.
> Ref: [electron-builder asar docs](https://www.electron.build/configuration/configuration#Configuration-asar)

---

## 🧪 Test Plan (Manual)

| # | Test Case | Steps | Expected Result | Success Criteria |
|---|-----------|-------|-----------------|------------------|
| 1 | **First-time QR setup** | Install → `npm run dev` → click Connect | QR appears, scan succeeds, "Connected" shows | Badge turns green, groups load |
| 2 | **Session persistence** | Close app → reopen → check status | No QR scan needed, auto-reconnects | Status shows "Connected" without QR |
| 3 | **Test Mode run** | Test Mode ON → select group → Run Now | Image fetched & logged but NOT sent | Log shows `[TEST MODE] Would send...` |
| 4 | **One-shot real send** | Test Mode ON → "Allow One Real Send" → Run Now | Image IS sent this once, then reverts to simulation | Log shows success, next run is simulated |
| 5 | **Production run** | Test Mode OFF → Run Now | Image sent with caption "gm" | Log shows `✓ Image sent`, anti-spam timer starts |
| 6 | **Rate limit** | Run twice within 24h | Second run blocked | Log shows `Rate limit: already sent in last 24h` |
| 7 | **Duplicate media** | Run after sending same image | Skipped | Log shows `Duplicate media` |
| 8 | **Session invalidation** | Delete `./data/wwebjs_auth/` → reopen | QR scan flow begins cleanly | App shows QR, user can re-auth |
| 9 | **Network loss** | Disconnect wifi during send | Error shown in UI, log details the failure | UI shows human-readable error |
| 10 | **Chromium mismatch** | Force-delete bundled Chromium | App retries with fallback args, or shows clear error | Error message guides user to reinstall |

---

## 🔧 Troubleshooting (Top 10 Known Issues)

### 1. LocalAuth Session Not Restored / QR Every Time

**UI Message**: "Initializing..." then QR appears unexpectedly

**Cause**: LocalAuth session data corrupted or not written before app closed.

**Fix**:
- Ensure you wait for "Connected" status before closing the app
- If persistent, delete `./data/wwebjs_auth/` and re-scan
- The app auto-rotates `clientId` after 3 failed restores

> Ref: [whatsapp-web.js #3498](https://github.com/pedroslopez/whatsapp-web.js/issues/3498) — LocalAuth session persistence issues

### 2. Client Stuck on Loading Screen

**UI Message**: "stuck_on_loading: Session may be corrupted"

**Cause**: LocalAuth restored but WhatsApp Web won't fully load (known multi-device sync issue).

**Fix**:
- App auto-handles this: destroys client, rotates clientId, triggers fresh QR
- If it persists, manually clear session via the "Clear Session" button

> Ref: [whatsapp-web.js #2937](https://github.com/pedroslopez/whatsapp-web.js/issues/2937) — Loading screen stuck

### 3. Puppeteer Target Closed / Chromium Crash

**UI Message**: "error: Protocol error... Target closed"

**Cause**: Chromium binary mismatch or insufficient resources.

**Fix**:
- App auto-retries with fallback Puppeteer args (`--no-sandbox`, `--disable-gpu`, etc.)
- If persistent: `npm install` again to re-download matching Chromium
- Check if antivirus is blocking Chromium

> Ref: [Puppeteer troubleshooting](https://pptr.dev/troubleshooting) — Target closed errors
> Ref: [Puppeteer Chromium args](https://github.com/nicecoder/puppeteer-extra/issues/1)

### 4. QR Code Expires Before Scan

**UI Message**: "timeout: QR scan timeout"

**Cause**: QR codes expire after ~20 seconds. After `qrMaxRetries` (5) attempts, init times out.

**Fix**: Click "Connect" again and scan immediately when QR appears.

### 5. "No Image Found in Last 50 Messages"

**UI Message**: "no_image: No image found in last 50 messages"

**Cause**: The configured group has no image messages in its recent history.

**Fix**: Ensure the group has at least one image in the last 50 messages.

### 6. `npm install` Fails — Python/Build Tools Required

**Cause**: Some native dependencies require compilation.

**Fix**:
```bash
npm install --global windows-build-tools
# OR install Visual Studio Build Tools manually
```

> Ref: [Node.js Windows build tools](https://github.com/nicecoder/windows-build-tools)

### 7. electron-builder Build Fails — Native Module Rebuild

**Cause**: Native modules (e.g., from puppeteer) need to be rebuilt for Electron's Node.js version.

**Fix**:
```bash
npx electron-rebuild
```

> Ref: [electron-builder native deps](https://www.electron.build/cli)

### 8. "safeStorage unavailable" Warning

**Cause**: Electron's safeStorage API requires the app to be properly initialized. On some systems, DPAPI may be restricted.

**Fix**: Config will be saved as plain JSON (still local, not transmitted). This is a cosmetic warning. The data is never sent externally.

> Ref: [Electron safeStorage docs](https://www.electronjs.org/docs/latest/api/safe-storage)

### 9. Rate Limit Blocking Sends

**UI Message**: "Rate limit: already sent in last 24h"

**Cause**: AntiSpamGuard enforces one send per 24 hours.

**Fix**: Wait 24h, or click "Reset Limits" (in anti-spam section) for testing. Note: frequent resets increase ban risk.

### 10. App Won't Start — Another Instance Running

**Cause**: Single-instance lock detects an existing process.

**Fix**: Check Task Manager for existing `WAA-Anti` or `electron` processes and end them.

---

## 🔒 Security

### What Is Encrypted

| Data | Encryption | Details |
|------|-----------|---------|
| `config.json` (group ID, settings) | Electron safeStorage (DPAPI on Windows) | Encrypted at rest via OS keystore |
| WhatsApp session (browser data) | Not separately encrypted | Stored in LocalAuth folder, protected by OS user permissions |
| Logs | Not encrypted | JSON files, contain operational info only — no credentials |
| Anti-spam state | Not encrypted | Timestamps and hashes only |

### What Is NOT Stored

- ❌ WhatsApp phone number — never extracted or stored
- ❌ WhatsApp password/keys — managed by LocalAuth internally
- ❌ Message content — only media hashes for dedup
- ❌ Nothing transmitted externally — all data stays local

### How to Rotate / Clear Session

1. Click **"Clear Session"** in the app
2. Or manually delete `./data/wwebjs_auth/` folder
3. Restart the app → scan QR again

> Ref: [Electron security checklist](https://www.electronjs.org/docs/latest/tutorial/security)
> Ref: [Electron safeStorage API](https://www.electronjs.org/docs/latest/api/safe-storage)

---

## 🏗️ Build & Packaging Details

### electron-builder Configuration

The `build` section in `package.json` configures:

- **`win.target`**: Both `nsis` (installer) and `portable` (.exe) for x64
- **`asar: true`**: Code is packed for faster loading
- **`asarUnpack`**: `whatsapp-web.js` and `puppeteer*` are unpacked (they need filesystem access for browser binaries)
- **`nsis.oneClick: false`**: Allows user to choose install directory
- **`portable.artifactName`**: Clean naming for portable exe

> Ref: [electron-builder NSIS config](https://www.electron.build/nsis)
> Ref: [electron-builder portable config](https://www.electron.build/portable)
> Ref: [electron-builder asar](https://www.electron.build/configuration/configuration#Configuration-asar)

### Known Build Caveats

1. Build output is large (~200+ MB) due to bundled Chromium
2. Puppeteer's Chromium binary must be in `asarUnpack` or it won't find it at runtime
3. On CI/CD, set `PUPPETEER_SKIP_DOWNLOAD=1` and manage Chromium separately

---

## 🔍 Smoke Test Commands

Run these after `npm install` to verify the setup:

```bash
# 1. Syntax check all source files
npm run check-syntax

# 2. Launch in dev mode (will show window)
npm run dev

# 3. Build portable .exe (requires full setup)
npm run build:portable
```

---

## 📦 Pinned Dependency Versions

| Package | Version | Source |
|---------|---------|--------|
| whatsapp-web.js | ^1.34.6 | [npmjs.com](https://www.npmjs.com/package/whatsapp-web.js) |
| electron | ^33.0.0 | [electronjs.org](https://www.electronjs.org/releases/stable) |
| electron-builder | ^26.8.1 | [npmjs.com](https://www.npmjs.com/package/electron-builder) |
| winston | ^3.19.0 | [npmjs.com](https://www.npmjs.com/package/winston) |
| winston-daily-rotate-file | ^5.0.0 | [npmjs.com](https://www.npmjs.com/package/winston-daily-rotate-file) |
| node-cron | ^3.0.3 | [npmjs.com](https://www.npmjs.com/package/node-cron) |
| qrcode-terminal | ^0.12.0 | [npmjs.com](https://www.npmjs.com/package/qrcode-terminal) |

---

## License

MIT — Use at your own risk. Not affiliated with WhatsApp or Meta.
