# Contributing to Song shapes

Thanks for helping. Song shapes is a small, plain web app: one `index.html` with its own CSS and JavaScript, plus `sw.js`, `manifest.webmanifest` and `icons/`. There is no build step and no framework.

## Report a bug or ask for a feature

Open an issue in this repository. Please include:

- what you did and what you expected to happen,
- your device and browser (for example iPhone 15, Safari, or Mac, Chrome),
- whether you opened it in the browser or from a home screen icon,
- any message the app showed.

## Suggest a change

1. **Fork** this repository on GitHub.
2. Make a branch for your change, for example `fix-mic-on-android`.
3. Edit the files and try the app locally:
   ```
   python3 -m http.server 8000
   ```
   then open http://localhost:8000 (the microphone needs https or localhost).
4. If you changed `index.html`, `sw.js` or the icons, raise the cache name at the top of `sw.js` (for example `song-shapes-v6` to `song-shapes-v7`) so people get the new version.
5. Send a **pull request** that says what you changed and how you tested it, ideally on a phone and a computer.

## Please keep

- the credit **AlbusDHoang** (page header, README and LICENSE),
- the watermark **"Song shapes by A.D. Hoang"** in the bottom-left corner of the view, pictures and clips,
- plain HTML, CSS and JavaScript with no build step and no tracking,
- everything running in the browser: no uploads of anyone's sound and no calls to paid or AI services.

By sending a pull request you agree that your contribution is released under this project's MIT licence.
