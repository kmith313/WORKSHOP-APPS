# Setting up ON-DUTY

The app starts in **demo mode**: data stays on that one phone or computer. To share it with all users, do these steps once.

## 1. Backend (Google Sheet)
1. Create a new sheet at https://sheets.new and name it `ON-DUTY Data`. Do not share it with anyone.
2. Open **Extensions → Apps Script**.
3. Delete the existing code, paste all of `Code.gs`, and save.
4. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Authorize it and copy the URL ending in `/exec`.

If your office account (puvvnl.in) does not offer "Anyone", use a personal Gmail account.

## 2. App (GitHub Pages)
1. In `index.html`, paste your URL into `const API_URL = '';`.
2. Create a repository (for example `ON-DUTY`) and upload `index.html`, `manifest.json`, `sw.js`, `icon-192.png` and `icon-512.png`.
3. Go to **Settings → Pages → Deploy from a branch → main**. Your link appears shortly.

## 3. Admin: first-time setup
1. Open the link, choose **Admin**, then **Set up a new Profit Center**.
2. Enter the Profit Center and division name, and create your admin password.
3. To bring over your Workshop Apps: **Settings → apps.json import**.
4. Send the link to your employees. They choose **Employee**, enter the Profit Center, and see every app you add.

## Good to know
- Anyone who knows a Profit Center can see its app list. Only the password allows changes. Do not put secret links here unless they have their own login.
- Whoever sets up a Profit Center first becomes its admin. Set yours up early, or list them in `ALLOWED_CODES` in `Code.gs`.
- Forgot a password: fill in `RESET_CODE` and `RESET_PASSWORD` in `Code.gs`, run `resetPassword`, then clear both.
- After changing `Code.gs`: **Deploy → Manage deployments → Edit → New version**.

## 4. Laptop: open blocked sites inside tabs (Chrome or Edge)
1. Unzip `ON-DUTY-extension.zip` into a folder you will keep.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and choose that folder.
4. Open your ON-DUTY link (the GitHub Pages `https://` link, not a file on your laptop).
5. Click the extension icon once, from the puzzle-piece menu. The badge shows **ON**.

Click the icon again to turn it off.

- It removes the frame block, including the site's Content Security Policy, only for pages framed in the ON-DUTY tab. Add only sites you trust.
- Some sites may still fail to log in inside a tab, because the browser limits cookies in frames.
