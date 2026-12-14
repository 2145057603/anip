# AniPulse releases

Public release repository for binaries and update notes. Tag a release with `vMAJOR.MINOR`.

GitHub Actions joins the phone APK parts, verifies both SHA-256 values and creates a GitHub Release. Use `AniPulse-Phone.apk` for ARM phones and `AniPulse-MuMu.apk` for x86_64 MuMu. Install version 0.10 manually once before enabling in-app updates, then grant Android permission to install unknown apps. Keep the signing key unchanged for future releases.
