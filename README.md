# Pip's ABC Garden

A playful phonics app for children aged about 4. They trace letters, find letters by their sound, match pictures to first sounds, build and read three-letter words, and draw. Pip the bird reads everything aloud, and every right answer grows a flower in the garden.

It's a single web page that installs on a tablet like an app and works offline.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Tells the tablet the app's name and icon so it can be installed |
| `sw.js` | Keeps a copy on the tablet so it works without Wi-Fi |
| `icons/` | App icons |

## 1. Put it on GitHub (free hosting with GitHub Pages)

**In the browser (no tools needed)**

1. Sign in at https://github.com and click **New repository**. Call it `abc-garden`, make it **Public**, and click **Create repository**.
2. On the new repository's page, click **uploading an existing file**.
3. Drag in `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the whole `icons` folder. Click **Commit changes**.
4. Go to **Settings › Pages**. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
5. After a minute or two the page shows your address, something like `https://your-name.github.io/abc-garden/`.

**Or with git**, from this folder:

```powershell
git init
git add .
git commit -m "Pip's ABC Garden"
git branch -M main
git remote add origin https://github.com/YOUR-NAME/abc-garden.git
git push -u origin main
```

Then turn on Pages as in step 4.

## 2. Install it on the tablet

Open your `github.io` address on the tablet, then:

- **iPad (Safari):** tap **Share** (the square with an arrow), then **Add to Home Screen**, then **Add**.
- **Android tablet (Chrome):** tap the **⋮** menu, then **Install app** (or **Add to Home screen**).
- **Amazon Fire tablet:** the Silk browser can't install apps. Install Chrome from the Appstore if it's available, or keep a bookmark.

Open it once while online so it saves a copy for offline use. After that it opens full-screen from the home screen like any other app.

## 3. Set it up (grown-ups)

Tap the sliders button at the top right of the home screen.

- **Pip says letters as:** *Sounds* (b says "buh") or *Names* (b says "bee"). Sounds is the default.
- **Pip's voice:** pick the most natural voice on the tablet. Voices marked ★ sound the most human.
  - iPad: get better voices in **Settings › Accessibility › Spoken Content › Voices › English**. Download one marked *Enhanced* or *Premium*, then pick it in the app.
  - Android: **Settings › Accessibility › Text-to-speech** lets you download Google's higher-quality voices.
- **Letter sounds in your voice (recommended):** computer voices can't say phonics sounds cleanly. Tap a letter, say its sound straight away ("b", not "bee"), and tap again to stop. Pip will use your recording from then on. Recordings stay on that tablet only.

## Privacy

- **Voice recordings never leave the tablet.** They're saved in the tablet browser's own storage (IndexedDB), not uploaded anywhere and not part of this repository. Deleting the app or clearing the browser's site data removes them.
- Stars and settings are also stored only on the tablet.
- The page has a Content Security Policy that only lets it talk to its own site. Its one outside request is for the Google Fonts lettering. It has no analytics, no tracking and no accounts.
- Pip's computer voice is the tablet's own text-to-speech. Voices labelled "Online" or "Natural" may be produced by the voice provider (such as Microsoft or Google), which means Pip's prompt text ("Find the letter that says b") is sent to them. Your recordings never are.

## Updating the app

Change the files, upload them to GitHub again, and open `sw.js` and change `abc-garden-v2` to `abc-garden-v3` (and so on). That tells tablets to fetch the new version. Close and reopen the app on the tablet to see it.

Stars, settings and recordings are kept on the tablet and survive updates.
