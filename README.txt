MIDNIGHT, WITH YOU — NEW YEAR'S SURPRISE

Upload these files to the root of your GitHub Pages repository:
- index.html
- video.html

Optional media files (same folder):
- countdown.mp3
- letter.mp3
- new-years-video.mp4

Countdown target: January 1, 2027 at 12:00 AM Philippine time (UTC+8).
Preview: add ?preview=jae to the index URL to reveal the letter and trigger fireworks.
The countdown track fades out as the letter track fades in. Browsers may block autoplay;
the page includes a click-to-start prompt.

To test the countdown transition temporarily, replace the target line in index.html with:
const target=new Date(Date.now()+10000).getTime();
Restore the original target before sharing.
