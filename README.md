# Hold'em Coach for Android

Learn Texas Hold'em against 4 bots with a live coach, a hand-rankings guide and practice drills. Play chips only, fully offline.

- The game itself is `app/src/main/assets/index.html`.
- Every push to `main` builds a test APK and a release bundle (`.aab`) with GitHub Actions. The files land on the `builds` branch and as a workflow artifact.
- The release bundle is unsigned. Sign it with your upload key before uploading to Google Play.
- `docs/privacy.html` is the privacy policy, served by GitHub Pages.

Before each new Play upload, raise `versionCode` in `app/build.gradle` by 1.
