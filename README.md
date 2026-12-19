# Song shapes: a sound visualizer

By **AlbusDHoang**.

A single-page web app that draws sound as a slowly turning 3D cloud, in the style of bioacoustics
reels of bird song. Everything is in `index.html` (plain HTML, CSS and JavaScript, no build step,
no libraries; the only outside request is the Jost font from Google Fonts, with a system-font fallback).

## What it shows

- **3D cloud.** Every 16 ms of sound that is loud enough becomes a point.
  - Position: three sound features. The default view is pitch (across), how fast the pitch is
    moving (up) and loudness (depth). Settings has two other views ("Loops" and "Tone colour")
    and lets you pick any three features.
  - Colour: spectral centroid, the "centre of brightness" of the sound (colour bar on the left).
  - New points light up with a halo (and a ripple where a phrase starts), then fade to a soft
    resting glow once their sound has passed. Settings sets how fast they fade, or turns this off.
  - Size: loudness. Points inside one phrase are joined by thin lines and glide into each other,
    so a phrase draws a curve. The newest point glows and shows its pitch.
  - The view rescales itself so the cloud fills the box. Drag to turn, pinch or scroll to zoom,
    double-tap to reset.
- **Spectrogram** (bottom left): frequency over time, with the spectral centroid as a red line.
- **Chromagram** (bottom right): energy in each of the 12 pitch classes (C to B) over time.

## Sound sources

- **Play demo**: a thrush-like song made in the browser (no recording needed).
- **Microphone**: live input. Echo cancellation, noise suppression and auto gain are turned off so
  bird song is not filtered. The microphone needs the page to be served over `https://` (or
  `http://localhost`).
- **Open audio**: MP3, M4A, WAV, AAC and most formats the browser can decode, including the sound
  of a video file.

## Replaying the microphone

While the microphone is on, Song shapes keeps the sound in the browser's memory (up to the last 5 minutes; nothing is uploaded). Tap Microphone again to stop, then tap Replay to hear it and watch the shape draw again in step with the sound. Save sound downloads that take as a WAV file.

## Naming the work

The big title over the shape is the name of the work. It starts as the file name, "Live" for the microphone, or the demo's name; tap it (or use Settings > Name of the work) to type your own. A name typed before you start a recording or open a file is kept for it. Saved pictures, clips and sound files use that name in their file names.

## Saving

- **Picture**: PNG of the 3D view, caption and both strips.
- **Record clip**: video of the same view with the sound (MP4 on Safari, WebM on Chrome and
  Firefox). Press it, play or listen, then press **Stop recording**.

## Settings

Caption, sound type (bird song 0.5 to 10 kHz, voice and music 60 Hz to 4 kHz, or everything),
view and axes, how long points are kept, sensitivity (how quiet a sound can be and still be drawn),
slow turning, value labels, and the box with axis names.

## Running it

- Open `index.html` in a desktop browser: demo and files work straight away. Chrome also allows the
  microphone on `file://` after a prompt; Safari does not.
- For the microphone on an iPhone, the file has to be served over HTTPS, for example GitHub Pages,
  Netlify Drop or any web host. Then on the iPhone: open the link in Safari, tap **Microphone**, allow
  access. Tip: Share > Add to Home Screen gives it a full-screen icon.
- Local test server: `python3 -m http.server 8000` in this folder, then open
  `http://localhost:8000` on the same computer.

## iPhone notes

- Sound starts only after a tap (Safari rule), so nothing plays until you press a button.
- The page asks Safari to play sound even with the silent switch on (iOS 16.4 and later).
- The phone's built-in microphone is weak above about 8 kHz; an external mic helps for high-pitched
  birds.

## How the analysis works

Each step takes the latest 2048 samples, applies a Hann window and an FFT, then computes:
loudness (RMS in dB), dominant pitch (spectral peak with parabolic interpolation), pitch movement
(semitones per step, smoothed), spectral centroid, spread, flatness (noisiness) and a 12-bin chroma.
A point is drawn when the band level is a set number of dB (the sensitivity) above a noise floor
that the app tracks on its own, so steady background noise is ignored.

## Use it as an app

Song shapes is an installable web app. On iPhone, open the GitHub Pages link in Safari, tap Share, then Add to Home Screen. It then opens full screen from its own icon and works without a connection. On Android or a computer, Chrome shows an Install app button in the toolbar.

Files: `manifest.webmanifest` (name, icons, colors), `sw.js` (saves the app for offline use) and `icons/`.

## Runs on its own

Song shapes is a plain web page: all sound analysis and drawing happen in your browser. It calls no AI service and needs no account, so hosting it on GitHub Pages costs nothing to run.

## Credit

Every view, picture and clip carries the watermark "Song shapes by A.D. Hoang" in the bottom-left corner.

Song shapes was created by AlbusDHoang. Copyright © 2026 AlbusDHoang.

## Licence and contributing

Song shapes is open source under the [MIT licence](LICENSE): anyone may use, change and share it, as long as the copyright notice and licence stay with it. Bug reports and improvements are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md) for how to suggest a change.
