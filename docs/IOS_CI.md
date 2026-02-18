# iOS CI and Testing

## What the CI does
- Workflow file: `.github/workflows/ios-ci.yml`
- Job 1 (`unity-ios-export`): exports an iOS Xcode project from Unity.
- Job 2 (`xcode-ios-smoke-build`): compiles the generated Xcode project on macOS (unsigned, simulator SDK) to catch build regressions.

## GitHub secrets you need
Set these in your fork at: `Settings -> Secrets and variables -> Actions`

- `UNITY_LICENSE` (recommended), or:
- `UNITY_EMAIL`
- `UNITY_PASSWORD`
- `UNITY_SERIAL` (required for Pro/Plus serial-based activation)

If `UNITY_LICENSE` is present, the workflow will use it. Keep the others only if your activation method requires them.

## Run CI
- Open the `Actions` tab in your fork.
- Run the `iOS CI` workflow manually (`workflow_dispatch`) or open a PR.
- Download artifact `ios-xcode-project` if you want the generated Xcode project from CI.

## Local iOS testing (fastest path)
1. Install Unity `6000.3.8f1` with iOS Build Support.
2. Open this project in Unity.
3. `File -> Build Settings -> iOS -> Build` to export an Xcode project.
4. Open the exported project in Xcode.
5. For simulator smoke tests, build with simulator target.
6. For real device testing:
   - Set your Team in Xcode signing settings.
   - Use a unique bundle identifier.
   - Build/Run to connected device.

## Real device / TestFlight CI notes
- The provided workflow intentionally avoids signing and App Store upload.
- For full automated IPA/TestFlight delivery, add:
  - Apple signing certificates/profiles (or App Store Connect API key flow)
  - a macOS release job that archives + exports IPA with signing enabled.
