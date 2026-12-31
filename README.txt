JARVIS MOBILE v1.0
==================

What this version includes
- Mobile-first browser interface.
- Reuses the existing JAGUAR task and reminder storage keys.
- Local memory notes saved in this browser.
- Basic voice input/output where the browser supports it.
- Task/reminder actions proposed from chat and require approval.
- Export/import backup.
- PWA manifest and service worker for install/offline app shell when served over HTTPS.

Important current limitations
- The cloud AI brain is NOT connected yet. This version is a local-first foundation, not a full reasoning assistant.
- No wake word or background microphone.
- Reminders only run while the app is open.
- Local browser data does not sync automatically between phone and laptop.
- Speech recognition may need internet and browser support.

Open locally
1. Extract this folder.
2. Open index.html in Chrome.
3. Tasks, reminders and memory are stored in that browser.

Install on Android
For PWA installation, the app must be served from HTTPS (or localhost).
A simple free option is GitHub Pages:
1. Create a GitHub repository named jarvis-mobile.
2. Upload all four files in this folder to the repository root.
3. In repository Settings > Pages, deploy from the main branch / root.
4. Open the published HTTPS address in Chrome on Android.
5. Chrome menu > Add to Home screen / Install app.

Existing JAGUAR data
The app reads the old localStorage keys jaguar_tasks and jaguar_reminders, so opening it in the SAME browser profile preserves those existing records. If moving to another browser/device, export a backup from JAGUAR first and import it in JARVIS.

Next build step
Connect a cloud AI provider through a small protected backend or a provider-supported secure flow. Do not paste an API key into a public HTML file or publish it to GitHub.
