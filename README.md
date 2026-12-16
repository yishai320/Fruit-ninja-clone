# Chronicle for Android

An HTML game packaged as an offline Android app.

- The game itself: `app/src/main/assets/index.html`
- Every push to the `chronicle-history-android` branch builds on GitHub Actions (free):
  - installable APK, signed with the fixed sideload key in `app/sideload.p12`
  - unsigned Google Play bundle (`.aab`), to be signed with the private upload key
- Outputs land on the `chronicle-history-builds` branch, and the APK is also at the permanent link:
  `https://github.com/<owner>/<repo>/releases/download/chronicle-history-latest/Chronicle.apk`
- Version numbers rise automatically with each build.
