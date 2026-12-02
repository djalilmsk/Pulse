# <img align="absmiddle" src="Artwork/PulseMark.svg" width="23" height="28" alt=""> Pulse

A small macOS dashboard and menu-bar companion for the subscription accounts you use in T3 Code.

![Pulse dashboard with sample Codex and Antigravity limits](docs/dashboard.png)

[Download Pulse](https://github.com/djalilmsk/Pulse/releases/latest) · macOS 14 or later · Apple silicon

- Compare session and weekly quotas across accounts, with reset times and availability per provider.
- Open the compact menu-bar summary or the full dashboard. Choose the provider order and whether Pulse appears in the Dock.
- Use banked Codex reset credits from account details, with confirmation before redemption.

## How it works

Pulse discovers enabled T3 Code accounts, including Codex, Claude, Cursor, OpenCode, Muse Code, Pi, Antigravity, and Grok. Other configured providers can also appear. Pulse displays the quota windows T3 Code publishes in its local cache. Accounts without quota data show unavailable readings. Pulse uses the installed `codex` and `agy` CLIs for direct quota refreshes. It also tries `muse usage --json` for the default local Muse Code account, with T3 Code as a fallback. For other enabled providers, Pulse asks the running local T3 Code server to refresh at startup, every five minutes, and on manual refresh. This path requires the T3 CLI and a running local T3 Code server. Pulse can still display cached readings when the server is unavailable.

For Antigravity profiles with their own T3 Code sign-in file, Pulse runs `agy --print /usage --output-format json` with a temporary copy of that sign-in. If any enabled profile has neither a sign-in file nor cached quota, Pulse checks the default macOS Keychain sign-in once. Pulse makes provider requests through the installed CLIs. This is an unofficial integration, and provider or CLI changes can affect availability.

The Tokens and API cost views request the selected period’s usage summary from the running T3 Code server, including its provider totals, distinct session counts, and pricing. When the server is unavailable, Pulse combines T3 Code’s local usage cache with recorded token history from Antigravity and OpenCode when the cache lacks that provider. Antigravity history includes local desktop, CLI, and T3-managed profiles. Other configured providers appear in the filter and show an empty state if Pulse has no token records for them.

## Build

With Xcode Command Line Tools installed, run `./scripts/build.sh` and open `dist/Pulse.app`. The build downloads and verifies the pinned Sparkle framework on first use.

## Updates

With automatic update checks enabled, Pulse checks the signed release feed at launch and every minute while running. When it finds an update, **New update** appears next to the Pulse logo in the dashboard. Use **Check for Updates…** in the Pulse menu to check immediately. Install the first updater-enabled release manually if you're using an older version.

For each release, increment both version fields in `Resources/Info.plist` and run `./scripts/build.sh --release`. Upload the generated DMG, ZIP, and `appcast.xml` together to the matching stable GitHub release, such as `v1.11.0`. The DMG build uses Python 3 and installs `dmgbuild` in a local virtual environment on first use. Pulse reads the appcast from the latest stable release. Keep the ZIP and appcast as generated so their signatures remain valid.

Release builds use ad-hoc signing. Sparkle verifies the signed feed and ZIP using the public key bundled with Pulse. Release packaging uses the matching private key in the release Mac's Keychain under the Sparkle account `org.pulse.updates`. Keep a secure backup of that key for future releases.

Provider marks are included with the [T3 Code MIT notice](Resources/T3-Tools-MIT.txt). Bricolage Grotesque is distributed under the [SIL Open Font License](Resources/BricolageGrotesque-OFL.txt).
