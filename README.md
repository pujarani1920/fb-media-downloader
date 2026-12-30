# FB Media Downloader — iPhone web app

## What it does
- iPhone-friendly web app interface
- Import photos/videos using the iOS file picker
- Store imported files locally in IndexedDB
- SHA-256 duplicate detection
- Save/share imported files using the iOS share sheet or browser download
- Save Facebook post URLs as references
- Batch-add up to 20 links
- PWA manifest, icons and service worker for HTTPS hosting

## Important limitations
A Facebook post URL is not a direct media URL. This app does not scrape Facebook, bypass login/privacy controls, use cookies, defeat DRM, or extract protected media. Links are stored as references and opened by the user. Direct media links may still be blocked by the host's browser/CORS or access policy; the app does not promise every link can be downloaded.

## Run locally for preview
Open `index.html` in a modern browser. Some PWA features (service worker/offline installation) require HTTPS or localhost.

## Install on iPhone
To install as a Home Screen web app, these files must be hosted on an HTTPS website:
1. Upload the contents of this folder to an HTTPS static host.
2. Open the HTTPS URL in Safari on the iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch from the Home Screen.

Opening the HTML directly from Files is only a preview and is not a full installed PWA. I cannot publish it to a hosting account without access/authorization to that hosting service.

## Privacy
No analytics, account login, Facebook credentials, cloud database or remote backend. Media is stored in the browser's local IndexedDB and may be removed if Safari website data is cleared. Keep a separate backup of important originals.
