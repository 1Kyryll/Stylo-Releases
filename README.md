<p align="center">
  <img src="assets/stylo-banner.png" alt="Stylo" width="640" />
</p>

<h3 align="center">The writing assistant that finishes your thought.</h3>

<p align="center">
  Real-time ghost-text completions and quiet grammar help,<br/>
  in a calm native editor for people who still care about the sentence.
</p>

<p align="center">
  <a href="https://github.com/1Kyryll/Stylo-Releases/releases/latest"><b>⬇ Download the latest release</b></a>
</p>

---

## Downloads

This repository hosts the **official release binaries** for Stylo. The source code lives in a private repository — nothing to build here, just installers to download.

| Platform | File | Notes |
|---|---|---|
| **Windows** (10 / 11, x64) | `Stylo-Setup-<version>.exe` | NSIS installer |
| **Linux** (x64) | `Stylo-<version>.AppImage` | Runs on any modern distro |
| **macOS** | — | Coming soon (signed build on the way) |

Grab the file for your platform from the [latest release](https://github.com/1Kyryll/Stylo-Releases/releases/latest).

## Installing

**Windows** — run the installer. SmartScreen may warn that the app is unrecognized while our code-signing certificate is pending: click **More info → Run anyway**.

**Linux** — make the AppImage executable and run it:

```bash
chmod +x Stylo-*.AppImage
./Stylo-*.AppImage
```

## Updates

Stylo updates itself. The app checks this repository on launch and installs new versions automatically on quit — you never need to come back here.

The `latest.yml` / `latest-linux.yml` files attached to each release are the update feed; they're consumed by the app, not by humans.

## About

Stylo is a subscription product — one plan, three-day free trial, cancel anytime. Sign in inside the app with the same account you created on the website and your subscription follows you.

© Stylo. All rights reserved. The binaries in this repository are proprietary software; redistribution is not permitted.
