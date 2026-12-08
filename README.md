# Digital Ritual Android

A lightweight Android WebView app for the Digital Ritual Wylo community.

- App name: Digital Ritual
- Package: `com.digitalritual.community`
- Start page: `https://digitalritualxxxxxx1.wylo.space/channel/getting-started`
- Build: GitHub Actions workflow at `.github/workflows/build-android.yml`

After the project is uploaded to the `main` branch, GitHub Actions builds a debug APK. Open the repository's **Actions** tab, select the latest successful **Build Digital Ritual Android APK** run, and download the **Digital-Ritual-APK** artifact.

Note: This app loads the Wylo website inside Android WebView. Some identity providers may restrict sign-in inside embedded browsers; test login and registration on the target device.
