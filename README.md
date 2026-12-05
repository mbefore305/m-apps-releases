# m-apps-releases

Public update channel for the M apps. The app source code stays in private repos.

Each app has one release here, tagged with its channel key (e.g. `sleep-timer`). It holds:

- `latest.json` – `{ versionCode, versionName, apkUrl, changelog }`
- the current APK

On every build of `main`, the app's CI runs `.github/publish-update.sh <key> <apk>`
(secret `RELEASES_TOKEN`: fine-grained token with *Contents: read and write* on this repo only).
The apps read
`https://github.com/mbefore305/m-apps-releases/releases/download/<key>/latest.json`,
compare `versionCode` and offer the update.
