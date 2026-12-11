# Self-built iOS app with your own Firebase project

`.github/workflows/ios_testflight.yml` builds the `netknights` flavor with your
own Firebase project and bundle ID, signs it, and uploads it to your own App
Store Connect account for TestFlight internal testing. It runs by hand from the
Actions tab and on the 1st of every month, so a build never reaches TestFlight's
90-day expiry.

Nothing personal is committed. The bundle ID, team ID, Apple keys and
`GoogleService-Info.plist` are repository secrets, written onto the runner only
for the build.

## How signing works

The job uses [fastlane match](https://docs.fastlane.tools/actions/match/) with a
separate **private** repository as encrypted storage:

- The first run creates one Apple Distribution certificate and an App Store
  provisioning profile, encrypts them with `MATCH_PASSWORD` and pushes them to
  the private repo.
- Later runs reuse that certificate, so runs never pile up certificates against
  Apple's limit. Profiles are renewed automatically when they expire.
- The certificate itself expires after a year. When it does, revoke it in the
  developer portal, delete the `certs` and `profiles` folders in the private
  repo, and run the workflow again.

## One-time Apple setup

1. **App ID:** in the developer portal, Certificates, Identifiers & Profiles,
   register an App ID with your bundle ID and tick **Push Notifications**.
2. **App record:** in App Store Connect, create a new iOS app with that bundle
   ID. The name has to be unique on the App Store, so it can't be
   "privacyIDEA Authenticator".
3. **API key:** in App Store Connect, Users and Access, Integrations, create a
   **Team** key with the **Admin** role (match needs it to create the
   distribution certificate). Note the Key ID and Issuer ID and download the
   `.p8` file, which Apple offers only once.
4. **TestFlight:** add an internal testing group with yourself in it and turn on
   automatic distribution. Each uploaded build asks the export compliance
   (encryption) question in App Store Connect before testers can install it,
   unless `ITSAppUsesNonExemptEncryption` is set in `ios/Runner/Info.plist`.

## One-time GitHub setup

1. Create an empty **private** repository for match (for example `ios-signing`).
2. Make an SSH key just for it and add the public half as a deploy key on that
   repo with **write access**:
   `ssh-keygen -t ed25519 -N "" -C match -f match_deploy`
3. On this fork, enable Actions (forks start with workflows disabled), including
   the scheduled workflow.
4. Add the repository secrets below under Settings, Secrets and variables,
   Actions.

| Secret | What goes in it |
| --- | --- |
| `IOS_BUNDLE_ID` | Your bundle ID, exactly as in Firebase and the App ID |
| `APPLE_TEAM_ID` | Your 10-character Team ID (developer portal, Membership) |
| `ASC_KEY_ID` | The API key's Key ID |
| `ASC_ISSUER_ID` | The Issuer ID shown above the keys list |
| `ASC_KEY_P8_BASE64` | `base64 -w0 AuthKey_XXXXXXXXXX.p8` |
| `MATCH_GIT_URL` | SSH URL of the private repo, e.g. `git@github.com:you/ios-signing.git` |
| `MATCH_GIT_PRIVATE_KEY` | Contents of the private key file `match_deploy` |
| `MATCH_PASSWORD` | A long random passphrase; match encrypts the certificate with it. Keep a copy. |
| `GOOGLE_SERVICE_INFO_PLIST_BASE64` | `base64 -w0 GoogleService-Info.plist` (the iOS app's file from Firebase) |

On macOS, use `base64 -i FILE` in place of `base64 -w0 FILE`.

## Notes

- GitHub turns off scheduled workflows in a public repo after 60 days without
  repository activity and sends an email; re-enable it from the Actions tab.
- The tracked `ios/config/*/GoogleService-Info.plist` files are upstream's. The
  workflow overwrites the `netknights` one on the runner only; don't commit a
  local swap.
- The server address isn't built into the app. It comes from the enrollment QR
  code, as with the App Store app.
