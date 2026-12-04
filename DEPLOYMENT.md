# MANNA Interiors — Private Discovery Portal

A standalone static HTML experience for collecting the brand and website discovery brief. No framework, API keys, paid form service, or build step.

## Run and deploy
Open `index.html` in a modern browser for local testing.

To publish through Vercel:
1. Open Vercel → Add New → Project.
2. Import GitHub repository `JohnnyWalker08/Ai`.
3. Framework preset: **Other**.
4. Root directory: **./**.
5. Build command: **leave empty**. Output directory: **./** (project root).
6. Deploy, then test the generated URL in iPhone Safari.

The repository contains `index.html` at its root, so it can also be hosted on any basic static web host.

## Data and sharing
- Responses auto-save to the browser's `localStorage`.
- Attachments are saved in browser `IndexedDB`, up to 40 MB per file.
- **Download backup** creates a JSON file containing answers and attachment data.
- **Restore saved backup** allows moving an unfinished session to another device.
- **Download complete ZIP package** creates one ZIP containing `Answers.html`, `Answers.json`, and each uploaded file in an `attachments/` directory.
- **Open prepared email** uses a `mailto:` draft; the respondent **must attach the downloaded ZIP manually**. A static HTML page cannot directly attach or email files.
- Large attachment exports may exceed browser memory or email attachment size limits. A warning appears for ZIP packages above 25 MB; share large videos separately if email rejects the ZIP.

## Privacy
The static site does **not** transmit answers to a server or to the repository. Hosting the form publicly does not make responses publicly visible, but the form URL is not access-controlled. Share it only with intended recipients or put the deployment behind access protection if necessary.

Browser storage is not a durable substitute for backups. On iOS particularly, private browsing, eviction, site-data deletion, and switching browsers can remove or hide saved drafts. Encourage the respondent to download a backup after each session.

## Limitations / QA
JavaScript syntax has been checked after commit. Test full navigation, backup/restore, file uploads and exported report/email handoff on the respondent's actual phone before distributing the link. There is no backend, automatic email delivery, shared administrator dashboard, or cross-device synchronisation.
