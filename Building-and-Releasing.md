# 📦 Building and Releasing

`build.sh` has four modes. Everything builds a universal app (Apple silicon and Intel) plus the `brio-probe` CLI.

| Command | Signed with | Use it for |
| --- | --- | --- |
| `./build.sh` | Ad-hoc | Running on your own Mac |
| `./build.sh --sandbox` | Ad-hoc, App Sandbox on | Checking the app still works under App Store rules |
| `./build.sh --release` | Developer ID, hardened runtime | A notarized download for GitHub Releases |
| `./build.sh --appstore` | Apple Distribution | The `.pkg` you upload to the Mac App Store |

```mermaid
flowchart LR
    SRC["Sources/*.m"] --> B["build.sh"]
    B -->|default| L["Local app<br/>ad-hoc"]
    B -->|--sandbox| S["Sandboxed app<br/>App Store test"]
    B -->|--release| R["Developer ID app"] --> N["notarize.sh"] --> GH["📦 GitHub Release zip"]
    B -->|--appstore| P["Signed .pkg"] --> T["Transporter"] --> AS["🛒 App Store Connect"]
```

Each build strips extended attributes (such as the quarantine flag on downloaded files) from the app before signing, because the App Store rejects them.

### Build options

| Variable | Effect |
| --- | --- |
| `BUILD_NUMBER` | Sets `CFBundleVersion`. Every App Store upload needs a higher number than the last |
| `BUNDLE_ID` | Overrides the bundle ID from `Info.plist` |
| `DEVELOPER_ID` | Signing identity for `--release` (found automatically if unset) |
| `DISTRIBUTION_ID` | Signing identity for `--appstore` (found automatically if unset) |
| `INSTALLER_ID` | Installer identity for `--appstore` (found automatically if unset) |
| `PROVISIONING_PROFILE` | Profile path for `--appstore` (default `./StudioCamControls_AppStore.provisionprofile`) |

---

## What you need from Apple

All of this needs a paid Apple Developer Program membership.

| Item | Needed for | Where to get it |
| --- | --- | --- |
| **App ID** `com.altonbr.studiocamcontrols` | App Store | developer.apple.com → Certificates, IDs & Profiles → Identifiers |
| **Apple Distribution** certificate | App Store | Xcode → Settings → Accounts → Manage Certificates → **+** |
| **Mac Installer Distribution** certificate | App Store | Same place. Shows up in your keychain as "3rd Party Mac Developer Installer" |
| **Mac App Store Connect** provisioning profile | App Store | developer.apple.com → Profiles. Save in the repo folder as `StudioCamControls_AppStore.provisionprofile` (git-ignored) |
| **Developer ID Application** certificate | Notarized download | Xcode → Settings → Accounts → Manage Certificates → **+** |
| App-specific password | Notarized download | account.apple.com → Sign-In and Security |

> [!TIP]
> Create certificates in Xcode rather than on the website. Xcode generates the private key on your Mac and puts it in your keychain in one step.

Check what your Mac can sign with:

```sh
security find-identity -v -p codesigning   # Apple Distribution, Developer ID
security find-identity -v | grep -i installer   # Mac Installer Distribution
```

---

## Mac App Store

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant Mac as build.sh --appstore
    participant T as Transporter
    participant ASC as App Store Connect
    participant AR as App Review
    You->>Mac: BUILD_NUMBER=N ./build.sh --appstore
    Mac->>Mac: Check profile matches bundle ID
    Mac->>Mac: Embed profile, sign app, sign .pkg
    You->>T: Drag in build/Studio-Cam-Controls-<version>-<N>.pkg
    T->>ASC: Validate and upload
    ASC-->>You: Email when processing finishes
    You->>ASC: Select build on the version page, Add for Review
    ASC->>AR: Submit
    AR-->>You: Approved or rejected
```

1. Build:
   ```sh
   BUILD_NUMBER=3 ./build.sh --appstore
   ```
2. Open **Transporter**, sign in, drag in the `.pkg` from `build/`, and click **Deliver**.
3. Wait for the "finished processing" email (usually 5–30 minutes).
4. In App Store Connect, select the build on the version page and click **Add for Review**.

### Before the first submission

App Store Connect also needs:

- [ ] At least one screenshot: 2880×1800, 2560×1600, 1440×900, or 1280×800, showing the app in use
- [ ] Description, keywords, support URL, and privacy policy URL
- [ ] App Privacy answers published ("Data Not Collected")
- [ ] Age rating questionnaire and content rights
- [ ] Price and availability
- [ ] App Review contact details and notes. The reviewer needs to know the app requires a Logitech Brio 100

### The App Store build

| Piece | Value |
| --- | --- |
| Bundle ID | `com.altonbr.studiocamcontrols` |
| Entitlements | App Sandbox, camera, USB (`Entitlements/StudioCamControls-AppStore.entitlements`) |
| Privacy manifest | `Assets/PrivacyInfo.xcprivacy`: no tracking, no collected data, `UserDefaults` for the app's own settings |
| Category | Video (`LSApplicationCategoryType`) |
| Encryption | `ITSAppUsesNonExemptEncryption = NO`, so uploads skip the export-compliance question |

---

## Notarized download (GitHub Releases)

One-time setup:

```sh
xcrun notarytool store-credentials brio-notary \
  --apple-id "you@example.com" --team-id "4MFRV337P4" --password "app-specific-password"
```

Each release:

```sh
./build.sh --release
./notarize.sh
```

`notarize.sh` uploads the app to Apple's notary service, staples the ticket, checks it with Gatekeeper, and writes `build/Studio-Cam-Controls-<version>.zip`. Attach that zip to a GitHub Release. It opens on any Mac without the "unidentified developer" warning.

---

## Signing and upload errors

| Message | Cause | Fix |
| --- | --- | --- |
| "No Apple Distribution certificate found" | The certificate or its private key isn't on this Mac | Run `security find-identity -v -p codesigning`. If it's missing, add **Apple Distribution** in Xcode |
| "No Mac Installer Distribution certificate found" | The installer certificate is missing | Xcode → Manage Certificates → **+** → **Mac Installer Distribution** |
| `CSSMERR_TP_NOT_TRUSTED` next to a certificate | Apple's intermediate certificate is missing | Download and open [AppleWWDRCAG3.cer](https://www.apple.com/certificateauthority/AppleWWDRCAG3.cer) |
| "The profile is for X, but the app is Y" | The profile was made for a different App ID | Make a new Mac App Store Connect profile for `com.altonbr.studiocamcontrols` |
| Transporter: `com.apple.quarantine` … (91109) | A downloaded file carried the quarantine flag | Update `build.sh` (it now strips it), or run `xattr -cr "build/Studio Cam Controls.app"` and rebuild |
| Transporter: build number already used | That `CFBundleVersion` was uploaded before | Rebuild with a higher `BUILD_NUMBER` |

---

⬅️ [Architecture](Architecture) · [Troubleshooting](Troubleshooting) ➡️
