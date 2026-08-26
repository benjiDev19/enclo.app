# Enclo

Your AI memory capsule: a local-first place to save AI chats, links, notes, and videos so they can be found again in seconds.

Live site: [https://getenclo.web.app](https://getenclo.web.app)

![Enclo landing page screenshot](public/hero-screenshot.png)

## Download the latest version

| Platform | Download | Requires |
| --- | --- | --- |
| **Android** | [Enclo-android.apk](https://github.com/benjiDev19/enclo.app/releases/latest/download/Enclo-android.apk) | Android 8.0+ |
| **Windows** | [Enclo-windows-setup.exe](https://github.com/benjiDev19/enclo.app/releases/latest/download/Enclo-windows-setup.exe) · [portable .zip](https://github.com/benjiDev19/enclo.app/releases/latest/download/Enclo-windows-portable.zip) | Windows 10/11 |
| **macOS** (Apple silicon + Intel) | [Enclo-macos.dmg](https://github.com/benjiDev19/enclo.app/releases/latest/download/Enclo-macos.dmg) | macOS 11 Big Sur or later |
| **Linux** (x86-64) | [Enclo-linux-x64.tar.gz](https://github.com/benjiDev19/enclo.app/releases/latest/download/Enclo-linux-x64.tar.gz) | GTK 3 + SQLite |
| **iOS** | Coming soon | — |

These links always resolve to the newest release, so they are safe to
bookmark or link from anywhere. Every version is published under
[Releases](https://github.com/benjiDev19/enclo.app/releases).

### First launch

The builds are not code-signed yet, so each system asks once:

- **Windows** — SmartScreen: **More info → Run anyway**
- **macOS** — right-click the app → **Open** → **Open**
- **Android** — allow **Install unknown apps** for your browser or file manager
- **Linux** — unpack, then `./install.sh` to add it to your menu, or `./enclo` to run in place

## Overview

Enclo is a private, searchable archive for the useful things people collect while working with AI. The landing page introduces the product, its privacy-first positioning, supported platforms, Stremit API integration, and early-access flow.

This repository contains the static marketing site for Enclo. It is built as plain HTML, CSS, and JavaScript, then deployed with Firebase Hosting.

## Highlights

- Save AI conversations from ChatGPT, Claude, Gemini, Perplexity, Copilot, and other tools.
- Store links, notes, and downloaded video references in one searchable capsule.
- Use Deep Search, auto-tagging, and summarization with a Stremit API key.
- Keep core data local-first and private by default.
- Share capsule items peer-to-peer with CloShare.
- Ship desktop and mobile builds for Android, Windows, macOS, and Linux, with iOS listed as coming soon.

## Tech Stack

- Static HTML, CSS, and vanilla JavaScript
- Firebase Hosting
- Responsive single-page layout
- Inline SVG illustrations and local image assets

## Project Structure

```text
.
|-- public/
|   |-- enclo-icon.svg
|   |-- hero-screenshot.png
|   `-- index.html
|-- .firebaserc
|-- firebase.json
`-- README.md
```

## Getting Started

Because this is a static site, you can open `public/index.html` directly in a browser.

For a local server preview, use any static file server. For example:

```bash
npx serve public
```

Or with the Firebase CLI:

```bash
firebase emulators:start --only hosting
```

## Deployment

The site is configured for Firebase Hosting with `public` as the deploy directory.

```bash
firebase deploy --only hosting
```

The Firebase project configured in `.firebaserc` is:

```text
getchatvault
```

## Firebase Hosting Notes

The current hosting configuration:

- Serves all static files from `public/`
- Rewrites all routes to `/index.html`
- Adds basic security headers
- Caches HTML, CSS, and JavaScript assets for one hour

## Brand

Enclo is positioned as:

> Your AI conversations, never lost again.

Core message:

> Save AI chats, links, notes, and videos. Find anything in seconds. Free, private, local-first.

## License

No license has been added yet. Add one before accepting external contributions.
