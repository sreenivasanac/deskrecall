# DeskRecall: notes for coding agents and reviewers

A macOS menu bar app that saves a window layout per display setup and restores it across Mission Control Spaces. Swift and AppKit, with one SwiftUI window; macOS 14 or later.

## Layout

- `Sources/DeskRecall/`: `Config` (names, thresholds, settings keys), `Displays` (identity and pairing), `Spaces` (private API), `Windows` (Accessibility), `Profiles` (saved layouts), `Jev` (the optional decision model), `Arranger` (pick the profile, match, move), `App` (menu and actions), `ProfilesWindow`, `SettingsView`, `Panes`, `Updates` (Sparkle), `Diagnostics`, `Uninstall`.
- `scripts/build-app.sh`: builds, signs and installs the app bundle; `RELEASE=1` writes the notarized archive and `site/appcast.xml`.
- `scripts/live-test.py`, `scripts/run-cli.sh`: tests against the installed app.
- `site/`: the website.

## Commands

```bash
scripts/build-app.sh
uv run python scripts/live-test.py              # every case the connected displays allow
uv run python scripts/live-test.py frame dock   # only the named cases
```

`--selfcheck` covers the pure logic. The live tests need TextEdit closed and put the user's profiles and settings back afterwards.

## Rules to hold in review

- Test through the installed app bundle, not the `.build` binary: the Accessibility grant belongs to the bundle.
- Never read the keychain secret at launch or to draw UI; use `Jev.hasKey`, which queries attributes only and raises no prompt.
- Anything that runs unattended (launch, a display change) must not raise a dialog or a permission prompt, and must not guess an uncertain window: it leaves that window alone.
- The private SkyLight, CoreDisplay and `_AX` calls are deliberate; they stay inside `Spaces`, `Displays` and `Windows`, and every use handles the call failing.
- Sparkle is the only dependency. Do not add another without a reason stated in the change.
- Names, thresholds and settings keys live in `Config`, not inline.
- The release asset is named `DeskRecall.zip`; the site and the README link to it.
