# Liberian Legal Reference Library (LLRL)

Starter Android project for an offline-first Liberian legal research library.

## Important legal-content status
This is an early application framework, not a finished legal database. All included law documents are placeholders. No statutory text is represented as verified or current law. Before legal use, verify each official text, amendments, commencement dates and current status. Keep original text separate from explanatory notes and record source URLs and verification dates.

## Build
GitHub Actions builds a debug APK on pushes to `main` and via manual dispatch. Open the repository's Actions tab, select `Build Android APK`, and inspect the latest run. Download the artifact named `Liberian-Legal-Reference-Library-debug`.

The workflow uses JDK 17 and Gradle 8.9. It does not require Android Studio on your computer.
