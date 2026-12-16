# Study dashboard (phone app)

A copy of your study dashboard that installs as an app and works offline.
Your progress is saved on the phone only. It does not sync with the Claude version.

## Put it online (free, about 5 minutes, with GitHub Pages)

1. Sign in at github.com (or make a free account).
2. Make a new repository, for example `study-dashboard`, and set it to **Public**.
   (GitHub Pages is free only for public repositories. Your progress is never uploaded, it stays on your phone.)
3. Choose **Add file > Upload files** and drag in everything from this folder:
   `index.html`, `manifest.webmanifest`, `sw.js`, `paper.jpg`, `paper-top.jpg`, and the `fonts` and `icons` folders.
   Press **Commit changes**.
4. Open **Settings > Pages**. Under "Branch", pick `main` and `/ (root)`, then press **Save**.
5. After a minute, the page shows your link, like `https://yourname.github.io/study-dashboard/`.

## Install it on your Android phone

1. Open the link in Chrome.
2. Tap **⋮ > Install app** (or **Add to Home screen**).
3. Open it from the new "Study" icon. It runs full screen and works without internet.

## Updating

When you change a file, upload it again to the repository. The app picks up the new version the next time it opens with internet.
