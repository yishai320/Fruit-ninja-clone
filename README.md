# Dice Roller for Android

An HTML game packaged as an offline Android app.

- The game itself: `app/src/main/assets/index.html`
- Every push to the `dice-roller-android` branch builds on GitHub Actions (free):
  - installable APK, signed with the fixed sideload key in `app/sideload.p12`
  - unsigned Google Play bundle (`.aab`), to be signed with the private upload key
- Outputs land on the `dice-roller-builds` branch, and the APK is also at the permanent link:
  `https://github.com/<owner>/<repo>/releases/download/dice-roller-latest/Dice-Roller.apk`
- Version numbers rise automatically with each build.
