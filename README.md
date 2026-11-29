AFTERHOURS starter app
This is a real, installable Progressive Web App starter, not a ChatGPT-only mock-up.
What works now
Profile name, gender identity and pronouns
Profile photo upload (compressed before saving)
Custom collections
Spotify and Pinterest profile/board links (saved as links only)
Accent colour and app name
Local browser persistence and JSON export
Offline app shell after first load
Run it
A PWA needs to be served from localhost or HTTPS. Opening index.html directly as a file will not enable installation/offline features.
For a simple local test, install Node.js and run:
npx serve .
Then open the local address shown in the terminal.
To put it online, deploy this folder to an HTTPS static host such as GitHub Pages, Netlify or Vercel. Once deployed, open the URL in Chrome on Android, use the browser menu, and choose Install app or Add to Home screen (wording varies).
Spotify connection
Never put client secrets, passwords, or access tokens into frontend code or send them in a chat.
Spotify
Register an application in the Spotify Developer Dashboard and enable Web API and Web Playback SDK if you want in-app playback.
Deploy this app to GitHub Pages over HTTPS.
In Spotify Dashboard, add the exact app base URL as a Redirect URI. For example, if the app opens at https://YOURNAME.github.io/afterhours/, enter that exact URL including the trailing slash. If your GitHub Pages site is at the domain root, enter that root URL instead.
Copy the Spotify Client ID (never a client secret) into the Spotify Client ID field in AFTERHOURS.
The app uses Authorization Code with PKCE. It derives the redirect URI from the current app URL, so the registered URI must match it exactly.
Spotify Web Playback SDK playback requires Spotify Premium. Spotify may also apply development-mode eligibility and user allowlist restrictions to your developer app. Check the current Spotify developer dashboard and terms.
Official docs:
https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow
https://developer.spotify.com/documentation/web-playback-sdk
https://developer.spotify.com/documentation/web-playback-sdk/tutorials/getting-started
Pinterest
Register an app with Pinterest Developers.
Set the deployed HTTPS redirect URI.
Implement Pinterest Authorization Code OAuth on a backend server.
Keep the Pinterest client secret on the server, never in browser JavaScript.
Request only the required scopes, e.g. boards:read and pins:read for reading boards and pins.
Official docs:
https://developers.pinterest.com/docs/getting-started/set-up-authentication-and-authorization/
Storage limitations
This starter stores settings in the browser's localStorage. It persists across reloads on the same browser/device, but it is not cloud sync, not a user account, and can be cleared by browser data cleanup. For multi-device sync, create a backend with user accounts and a database (for example Supabase or Firebase), plus secure OAuth token storage.
Service worker
Register the service worker by adding this before </body> in index.html:
<script>if('serviceWorker' in navigator) navigator.serviceWorker.register('./sw.js');</script>
