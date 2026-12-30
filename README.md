# Level Up 2027

A mobile-friendly personal dashboard for Android and other modern browsers.

## Features
- Daily habit checklist and reflections
- Health activity, walking, workout and weight logs
- Social-confidence and connection tracker
- Investing learning syllabus and session log
- Travel savings, destination bucket list and trip log
- Monthly reviews, backup export and restore
- Offline app shell through a service worker

## Run locally
Open `index.html` in a browser to preview. Some PWA features (installation/offline caching) require HTTPS or localhost.

## Put it on your Android phone
A Progressive Web App must be served from a secure HTTPS website to install reliably.

### Easiest route: GitHub Pages
1. Sign in to GitHub and create a new public repository, for example `level-up-2027`.
2. Upload all four app files and this README to the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the published HTTPS address in Chrome on your Android.
6. Tap **Install app** if shown, or Chrome's three-dot menu → **Add to Home screen** / **Install app**.

Alternative: upload the folder to a static HTTPS host such as Netlify.

## Your data and privacy
Your tracker data is stored in the browser's local storage on that device. It is not sent to a server by this app. Clearing browser data or changing browser/device can remove access to it. Use **Review → Export backup** regularly, and import the JSON backup on a replacement device/browser.

## Notes
- The initial habit date follows your device's current date. The app is designed for 2027 but can be used for habit-building before then.
- This is a personal productivity tracker, not medical or financial advice.
- No account, analytics, advertising, or external tracking is included.
