# Build to Hyrox

A 16-week training and meal plan app. Install it on your phone and it runs like a normal app: its own icon, full screen, works offline, and the back button works.

## Put it online (GitHub Pages, free)

1. Unzip `build-to-hyrox.zip` on your computer.
2. On github.com, create a new **public** repository, for example `build-to-hyrox`.
3. Click **Add file → Upload files**. Drag in everything from the unzipped folder, including the `icons` folder. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, then branch **main** and folder **/ (root)**. Click **Save**.
5. Wait a minute or two. The page shows your link, for example `https://yourname.github.io/build-to-hyrox/`.

## Install it on your Samsung

1. Open the link in **Chrome** or **Samsung Internet**.
2. Chrome: tap ⋮ then **Install app** (or **Add to home screen**). Samsung Internet: tap ☰ then **Add page to → Home screen**.
3. Open it from the new icon and go to **Progress → Your numbers** to enter your 1RMs.

## Your data

- Everything is saved on your phone only, never on GitHub.
- Use **Progress → Backup → Download backup** every few weeks, and **Restore** to bring it back on a new phone.
- Clearing your browser data or uninstalling the app deletes what's on the phone, so keep a recent backup.

## Updating the app later

1. Upload the new `index.html` over the old one.
2. In `sw.js`, change `bth-v1` to `bth-v2` (then `bth-v3` next time, and so on) and upload that too.
3. Open the app twice: the first time picks up the update, the second time shows it.
