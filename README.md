# Jung in Plain Language: The Self, the Shadow and God

A page-turning 3D book in the browser, in English and Spanish. 43 chapters.

## Read it

Open `index.html` in a browser, or serve this folder from any static web host. There is no build step, and it works offline (some read-aloud voices need the internet).

## What it does

- **Turn pages** with the arrows on screen, the arrow keys, the mouse wheel, a click or a swipe.
- **Read aloud** with the voices on your device. Voices marked ★ sound the most natural; Microsoft Edge has the best free ones. Pausing and playing again continues from the same sentence.
- **Recorded voice** for Chapter 1 in English. It is a real audio file, so it keeps playing when the phone locks or you switch apps. Other chapters use the device voices.
- **Save your place** in each language, on that device and browser.
- **Switch language** with the English / Español button. The book stays on the same chapter.
- **Change the text size** with A− and A+.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The book reader |
| `book-data.js` | The full text in both languages |
| `audio/` | Recorded chapters and the list of them (`audio-data.js`) |
| `vendor/three.min.js` | three.js 0.160.0 (MIT license, see `vendor/three-LICENSE.txt`) |
