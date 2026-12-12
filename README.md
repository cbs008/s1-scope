# S-1 Scope

A single-file web oscilloscope (`index.html`) for the Roland S-1 Tweak plugged into an iPhone over USB-C.

## Why it needs hosting

Safari only gives a page the audio input when the page is served over **https**. Opening the file from the Files app, or from a plain `http://` address on your Wi-Fi, won't work. The Claude artifact preview can't use the microphone either, so it only runs the test tone.

## Ways to host it

Any static https host works, since it's one file with no build step:

- **Netlify Drop**: drag the `s1-scope` folder onto app.netlify.com/drop.
- **GitHub Pages**: put `index.html` in a repo and turn on Pages (on a free plan the repo has to be public).
- **Cloudflare Pages** or **Vercel**: upload the folder as a static site.

Then open the https link in Safari on the iPhone, and use Share › Add to Home Screen so it opens full screen.

## Using it

1. Start the S-1 in battery-only mode (hold C/EXIT while powering on).
2. Connect it with a USB-C data cable, no hub.
3. Tap **Start audio**, allow the microphone, and pick the S-1 under **Input**.
4. Turn on **Speaker passthrough** and raise the volume slowly.

Settings are remembered in the browser between visits.
