# PhoneHarness Releases (Public Android Distribution)

Official binary release mirror for **PhoneHarness** — the install-once Android runtime for AI-built offline Mini-Apps and 120Hz mobile HTML documents.

- **Showcase & Get-Started Guide:** https://reedmollins.com/antigravity-mobile/
- **Latest Direct-Download Sideload APK:** https://github.com/amallomar/phoneharness-releases/releases/latest/download/phoneharness-sideload.apk

---

## What Is Inside Each Release?

Every published release is compiled from the dedicated public distribution target (`com.reedmollins.phoneharness.sideload`) and verified by automated binary policy gates before upload:

1. **Zero Personal Credentials or Private Code:** Built with an isolated signing key and dedicated OAuth client (`drive.file` non-sensitive scope only). Contains zero hardcoded API keys, emails, or personal infrastructure.
2. **Drive-First + Zero-Sign-In File Picker:** Optionally connect Google Drive to sync your own dedicated `PhoneHarness/` folder, or use Android's native File Picker to open `.html` reports and `.zip` Mini-Apps with zero sign-in.
3. **1-Time Sideload Support:** The direct-download Sideload Edition (`com.reedmollins.phoneharness.sideload`) runs offline HTML5/JS/CSS Mini-Apps **and** includes the optional local `.apk` installer for when you later build standalone native Kotlin apps.
4. **R8 Shrunk & Signed:** Every APK is minified with R8 and accompanied by a `*-receipt.json` containing the verified SHA-256 checksum and signing certificate digest.

---

## Install on Android (60 Seconds)

1. Download **`phoneharness-sideload.apk`** from the [Latest Release](https://github.com/amallomar/phoneharness-releases/releases/latest).
2. Tap the downloaded APK on your Android phone (Android 9+ / API 28+). If prompted, allow your browser/files app to install unknown apps.
3. Open **PhoneHarness**, tap **"Copy the get-started prompt"**, paste it into your AI coding agent (Antigravity, Claude Code, Codex, Cursor, etc.), and open your first HTML dashboard or Mini-App ZIP right on your phone.

---

## Verify Checksum (Optional)

Every release includes a JSON receipt (`phoneharness-vX.Y.Z-cN-receipt.json`) with the exact SHA-256 digest:

```bash
sha256sum phoneharness-sideload.apk
```
