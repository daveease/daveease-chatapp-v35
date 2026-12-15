# DaveEase ChatApp V3.5 — Frontend Launch Pack

A responsive, 3D-styled static frontend preview for GitHub Pages. It is intentionally frontend-only so it can be published from a GitHub repository without a server.

## Files
- `index.html` — app shell and page structure
- `styles.css` — responsive layout, 3D CSS hero, themes and mobile styles
- `app.js` — local demo conversations, browser-local message storage, search, filters and chat creation
- `assets/logo.svg` — app icon

## Publish on GitHub Pages (Android)
1. Download and extract `DaveEase-ChatApp-V3.5-Frontend.zip` on your phone.
2. Open your GitHub repository. Use **Add file → Upload files**.
3. Upload the contents of this folder (upload `index.html`, `styles.css`, `app.js`, `README.md`, and the `assets` folder). Keep the folder structure intact.
4. Commit the files to the `main` branch in the repository root.
5. Open **Settings → Pages**. Choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for the `pages build and deployment` workflow to show a green check. Open **Settings → Pages → Visit site**.

## Honest feature status
This package is a static frontend preview. The chat list and conversations are sample data; new chats and sent messages are stored only in the current browser using localStorage. There is no real sign-in, remote delivery, multi-device sync, server database, push notifications, end-to-end encrypted messaging, real voice/video calling, or production moderation. Do not use it for private or sensitive conversations.

GitHub Pages cannot run the Node.js/Socket.IO backend. The earlier DaveEase v100.7.1 engineering archive is a separate full-stack project and requires Node.js, PostgreSQL, Redis, HTTPS, SMTP, TURN and private media storage configured on a backend host. Do not upload `.env` secrets to GitHub.

## Planned releases
V3.5 frontend foundation; V3.6 identity and profiles; V3.7 realtime one-to-one/group chat; V3.8 media and voice notes; V3.9 presence, receipts and notifications; V4.0 WebRTC calls; later releases for communities, status, search, moderation, backups, accessibility and security hardening. Features must be implemented and tested before being described as live.
