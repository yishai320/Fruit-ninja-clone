# Tunnel Boost for Android

An HTML game packaged as an offline Android app.

- The game itself: `app/src/main/assets/index.html`
- Every push to the `tunnel-boost-android` branch builds on GitHub Actions (free):
  - installable APK, signed with the fixed sideload key in `app/sideload.p12`
  - unsigned Google Play bundle (`.aab`), to be signed with the private upload key
- Outputs land on the `tunnel-boost-builds` branch, and the APK is also at the permanent link:
  `https://github.com/<owner>/<repo>/releases/download/tunnel-boost-latest/Tunnel-Boost.apk`
- Version numbers rise automatically with each build.
