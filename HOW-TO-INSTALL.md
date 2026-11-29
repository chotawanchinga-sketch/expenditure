# Putting Expenditure on your phone

A phone only installs an app like this from a secure (https) web address, so the
folder has to go online once. Your expenses are **never** uploaded. They stay on
your phone. Only the empty app goes online.

## 1. Put it online (free, about 5 minutes, done once)

**GitHub Pages**
1. On your computer, go to https://github.com/signup and make a free account
   (or sign in at https://github.com/login if you have one).
2. Go to https://github.com/new. Set **Repository name** to `expenditure`, choose **Public**
   and click **Create repository**.
3. On the next page, click the **uploading an existing file** link.
4. Open the `expenditure-app` folder, select everything inside it
   (`index.html`, `manifest.webmanifest`, `sw.js`, the `icons` folder, and this file) and drag
   it onto the upload page. Click **Commit changes**.
5. Go to **Settings → Pages**. Under *Build and deployment*, set Source to
   **Deploy from a branch**, Branch to **main** and **/ (root)**, then **Save**.
6. Wait 1–2 minutes and refresh that page. It shows your address:
   `https://YOUR-USERNAME.github.io/expenditure/`

The repository is public, so anyone can see the app's code. Your expenses are never in it.

(Netlify Drop also works if it loads for you.)

## 2. Install it on the phone

Open that address on your phone, then:

- **Android (Chrome):** tap ⋮ → **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** tap Share → **Add to Home Screen**.

The green "K" icon now sits on your home screen. It opens full-screen and works with no signal.

## 3. Bring over your old expenses

1. In the old dashboard on claude.ai, tap **Download list (Excel/CSV)**.
2. In the phone app, tap **Restore / import** and pick that CSV file.
3. Choose **OK** to replace the example rows with your list.

## Keep a backup

Everything is stored only on that phone. If you clear the browser's data or lose
the phone, the list goes with it. Tap **Save backup** now and then and keep the
file on Google Drive or WhatsApp it to yourself. **Restore / import** loads it back.

## Updating the app later

If the app is changed, upload the changed files to the repository again (Add file → Upload files).
First raise `VERSION` in `sw.js` (e.g. `expenditure-v2`) so phones pick up the new copy.
Your saved expenses are not affected.
