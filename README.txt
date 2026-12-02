# Anwar Ul Hassan — Portfolio

## Updated assets
- `index.html` — existing portfolio with the midnight navy and champagne-gold theme.
- `assets/intro-transparent.webm` — transparent VP9 WebM character video with original audio.
- `assets/intro.mp4` — original MP4 fallback for browsers without VP9-alpha support.

The supplied video had a solid black background. It has been keyed to transparency using a soft near-black matte and encoded as VP9 WebM with an alpha channel. The original audio is retained. The transparent clip is 540×960, 30 fps, approximately 10 seconds.

The character is integrated into the hero area without a black rectangular video background. Current Chromium-based browsers should display the transparent WebM. Browsers without VP9-alpha support fall back to the original MP4, which retains its black background.

## Deploy to GitHub Pages
Upload `index.html` and the complete `assets` folder to the root of your existing repository, then commit and push.
