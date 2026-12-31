NEW YEAR'S SURPRISE WEBSITE

Files:
- index.html: countdown and letter
- video.html: separate personal video page
- countdown.mp3: optional countdown music (add your own licensed audio)
- letter.mp3: optional letter music (add your own licensed audio)
- new-years-video.mp4: your personal video (add this when ready)

Countdown target: January 1, 2027 at 12:00 AM Philippine time (UTC+8).
Preview: add ?preview=jae to the index URL to reveal the letter immediately.

Upload index.html and video.html to your GitHub Pages repository root.
Add the optional music files and your personal video to the same folder.
Autoplay with sound may be blocked by browsers; the page includes a click-to-start fallback.

To test the countdown transition, temporarily replace the target line in index.html with:
const target = Date.now() + 10000;
Restore the original target after testing.
