# Codex Pet Meter

<p align="center">
  <img src="AppIcon.png" width="180" alt="Codex Pet Meter mascot icon">
</p>

Codex Pet Meter is a small, independent macOS menu bar app that keeps your current Codex usage visible throughout the day.

Designed and published by **Yianni Tsafonias Studios**.

The menu bar shows the percentage remaining in the active five-hour window. Open the menu to see the five-hour reset time, weekly allowance, today's token count, and last refresh time.

## Requirements

- macOS 13 Ventura or newer
- The Codex Mac app installed and signed in
- Apple silicon or Intel Mac

This displays Codex subscription usage. It does not display OpenAI API billing or API project usage.

## Install

1. Download `Codex-Pet-Meter-1.0.0-macOS-universal.zip` from the latest GitHub release and unzip it.
2. Move `Codex Pet Meter.app` to Applications.
3. Open the app. The meter appears in the menu bar.
4. Turn on **Launch at Login** from the meter menu if desired.

### If macOS says "Not Opened"

This beta is not Apple-notarized yet. After attempting to open it:

1. Click **Done** on the warning.
2. Open **System Settings > Privacy & Security**.
3. Scroll to Security and click **Open Anyway** beside Codex Pet Meter.
4. Confirm by clicking **Open**.

macOS saves that approval, so future launches work normally. A future Developer ID-signed and notarized release will not require this step.

## Privacy

Codex Pet Meter reads usage locally from the signed-in Codex app. It has no analytics, no external server, and does not require an OpenAI API key. See [PRIVACY.md](PRIVACY.md).

## Compatibility

Version 1.0.0 is a beta. It uses the local interface shipped with the Codex Mac app, so a future Codex update may require a matching meter update.

## Build

Run:

```sh
./Scripts/build-release.sh
```

The release ZIP and SHA-256 checksum are written to `dist/`.

For a signed build, set `DEVELOPER_ID_APPLICATION` to the full name of a Developer ID Application certificate. Set `NOTARY_PROFILE` to an existing `notarytool` keychain profile to notarize and staple the app during the build.

## Trademark

This project is not affiliated with or endorsed by OpenAI. Codex and OpenAI are trademarks of OpenAI.

## Copyright

Copyright (c) 2026 Yianni Tsafonias Studios. All rights reserved.
