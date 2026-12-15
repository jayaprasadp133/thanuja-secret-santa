# ThanujaSai Secret Santa — Local Project

## Files
- `index.html` — page structure and content
- `styles.css` — visual styling and animations
- `script.js` — game logic, gift checkpoints, progress saving, and interactions

## Run locally
1. Keep all three files in the same folder.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox, or Safari).
3. Interact with the page to enable browser audio.

No build step, package installation, or external library is required.

## Before sharing
Open `script.js` and find the `gifts` array. Replace the placeholder building, floor, desk ID, campus/location, and sample coordinates with the real gift details. The third gift clue tells ThanujaSai to check her bag, so place that gift there.

## Progress reset
The site saves progress in the browser's local storage. To reset the experience on the same browser/device, open the browser developer console and run:

```js
localStorage.removeItem('thanujaSecretSantaProgress_v2');
location.reload();
```

Progress is local to that browser and does not sync between devices.
