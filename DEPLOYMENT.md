# MANNA Interiors — Discovery Portal

A standalone, static HTML discovery form. No framework, backend, upload handling or build step.

## Vercel deployment
Import `JohnnyWalker08/Ai` in Vercel as a new project, select framework **Other**, leave the build command unset and publish the project root containing `index.html`.

## How she uses it
1. Open the website and answer questions across eight chapters.
2. Answers autosave in browser localStorage.
3. Use **Download backup** to save an editable JSON copy and **Restore saved backup** to continue on the same or another device.
4. On the review page, use **Download completed HTML report** to download all written answers.
5. Attach the downloaded HTML report to the prepared email, or send the HTML file via WhatsApp.
6. Send any photos, videos, logos, brochures or other media separately through WhatsApp. **There are no media-upload controls.**

## Important limitations
- Static hosting doesn't submit answers to a server or automatically send an email. The respondent needs to attach and send the exported report.
- Browser storage can be cleared/evicted, especially on iOS. Download backups regularly and avoid Private Browsing.
- Hosting the form on a public URL does not provide access control. The answers stay on the respondent's browser until shared, but distribute the URL carefully.
- JavaScript syntax was checked; verify mobile navigation, autosave, backup/restore, download and email/WhatsApp sharing in an actual browser before sending to the respondent.
