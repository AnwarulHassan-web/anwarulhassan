ANWAR UL HASSAN — RESPONSIVE LIGHT PORTFOLIO (video fix)

Files:
- index.html
- assets/character-intro.mp4  (H.264 + AAC, 10 s)
- assets/poster.jpg           (preview frame shown before play)
- assets/theme-reference.webp

What was fixed:
- Removed hover-to-play / mouse-leave-pause logic that fought with tap and click.
- Removed the extra click handler that double-toggled playback with the native controls.
- Tap or click the play button, the video, or "Watch intro" to play. Sound is on by default; the speaker button mutes it.
- If the browser blocks sound, the video falls back to muted playback instead of failing.
- Added a poster image, preload and an on-page error message if the file is missing.

GitHub Pages: upload index.html and the whole assets folder to the repo root, commit and push.
Open the site through the https:// link, not from a phone's file manager.
