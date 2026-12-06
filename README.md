# 🎮 PS4 HEN Host

![PS4](https://img.shields.io/badge/PS4-6.00–11.02-blue)
![GoldHEN](https://img.shields.io/badge/GoldHEN-included-green)
![Vercel](https://img.shields.io/badge/Hosted_on-Vercel-black)

Self-hosted PS4 HEN activation page — **CSSFontFace WebKit exploit** for firmware **6.00–11.02**, with the **GoldHEN** payload included. Open the URL in your PS4 browser, jailbreak, done. After the first load the page is cached, so the PS4 can go offline.

## ✨ Features

- 🚀 One-click jailbreak from the PS4 browser
- 🎨 Custom dark PlayStation-style UI
- 📦 GoldHEN payload (`payload.bin`) included
- 🔧 Kernel exploit choice: **Lapse** (default, most stable) or **Netctrl**
- 📴 Works offline after the page is cached

## 🕹️ Supported Firmware

| Firmware | Kernel exploit |
| -------- | -------------- |
| 6.00 – 11.02 | Lapse (default) / Netctrl |

> Tested on **9.00** — one of the most stable HEN firmwares.

## 🚀 How to Use

1. **Deploy** this repo on [Vercel](https://vercel.com) (or any static host).
   Turn **Deployment Protection OFF** so the PS4 browser can open it without login.
2. **On your PS4:** Settings → Network → custom setup, set manual DNS
   `45.56.67.85` (update blocker) and disable automatic downloads.
3. **Clear** the PS4 browser history and website data.
4. **Open** the host URL in the PS4 browser.
5. **First load:** uncheck *Auto Jailbreak* so the page caches properly,
   refresh, then enable it. After caching, the host is only needed once —
   afterwards the PS4 can go offline.

## 📁 Structure

```
├── index.html
├── cache.manifest
├── includes/
│   ├── cat.jpg
│   ├── script.js
│   └── style.css
└── src/
    ├── lapse.js
    ├── loader.js
    ├── main.js
    ├── misc.js
    ├── netctrl.js
    ├── payload.bin
    ├── worker.js
    ├── workers.js
    └── ps4/
        ├── constants.js
        ├── kernel.js
        └── patches/   # kernel patches per firmware (incl. 900.bin)
```

## 👥 Credits

Built with ❤️ by:

- 👤 **Yusup Supyana (YZVKZV)** — [yzvkzv.page.gd](https://yzvkzv.page.gd/) · GitHub [@yzvkzv](https://github.com/yzvkzv)
- 🤖 **Muse** — AI collaborator

Based on [CSSFontFace-Exploit](https://github.com/ntfargo/CSSFontFace-Exploit) by ntfargo.

## ⚠️ Disclaimer

For personal and educational use on your own console only.
