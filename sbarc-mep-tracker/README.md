# SBARC MEP & AC Progress Tracker

Daily MEP progress tracker for SBARC villas (clusters 05-01, 05-07, 05-08, 05-04).
It runs on GitHub Pages, works on PC and phone, and can be installed as an app.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `data.json` | All villa progress. The app reads and writes this file |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Let phones and PCs install it as an app and open it offline |

## Setup (one time, about 10 minutes)

1. **Create the repository.** On github.com, go to **New repository**, name it `sbarc-mep-tracker`, set it to **Public**, and click **Create**.
2. **Upload the files.** Click **Add file → Upload files**, drag in every file from this folder, then click **Commit changes**.
3. **Turn on GitHub Pages.** Go to **Settings → Pages**. Under Source choose **Deploy from a branch**, then **main** and **/(root)**, and click **Save**.
   After about a minute the app is live at `https://sbarc2026.github.io/sbarc-mep-tracker/`
4. **Create a token for saving.** Go to GitHub **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**, then:
   - Repository access: **Only select repositories → sbarc-mep-tracker**
   - Permissions: **Contents → Read and write**
   - Set an expiry date, then copy the token. It starts with `github_pat_`.
5. **Connect the app.** Open the app, tap **GitHub settings**, enter your name, paste the token, and tap **Save settings**.
   The status should read **"Live · you can save for everyone"**.

## Daily use

- Tap any cell to update it. On a phone, each villa is a card.
- Press **Save today**. This saves to GitHub, so everyone sees the update on PC and phone.
- Press **Download PDF** for the printable report.
- Press **Refresh** to load the latest data, for example after a colleague saves.

## Team members

- **To view only:** send them the link. No account is needed.
- **To update:** each person needs a GitHub account added as a collaborator (repository **Settings → Collaborators**) and their own token entered in **GitHub settings** on each device they use.

## Install as an app

- **Android (Chrome):** tap **Install app** in the header, or ⋮ → **Install app**.
- **iPhone (Safari):** tap Share → **Add to Home Screen**.
- **PC (Chrome or Edge):** tap **Install app**, or use the install icon in the address bar.

## Notes

- **Privacy:** GitHub Pages on a free account needs a **public** repository, so anyone with the link can see the progress data. To keep it private you need a paid GitHub plan (Pro or Team) with a private repository.
- **History:** every save is a commit, so GitHub keeps a full history of who changed what and when (the repo's **Commits** page).
- **Conflicts:** if two people save at the same time, the second person is told and the latest data loads, so nothing gets overwritten.
- **Token safety:** the token is stored only in that browser. Never paste it into `index.html` or any file in the repository.
