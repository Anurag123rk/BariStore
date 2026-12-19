<p align="center"><img src="baristore/logo.png" width="112" alt="BariStore"></p>

<h1 align="center">BariStore</h1>

<p align="center"><b>An app store for iPhone and iPad that needs no computer.</b><br>
Install, refresh and update sideloaded apps with a free Apple ID.</p>

<p align="center"><a href="https://barismd.github.io/BariStore/">Website</a> ·
<a href="#install">Install</a> ·
<a href="docs/shortcut.md">Shortcuts</a> ·
<a href="docs/how-it-works.md">How it works</a></p>

<p align="center"><a href="https://buymeacoffee.com/barismd"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" height="34" alt="Buy me a coffee"></a>
<a href="https://github.com/sponsors/barismd"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" height="34" alt="Sponsor on GitHub"></a><br>
<sub>BariStore is free. If it helps you, you can support it here.</sub></p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/featured.jpg"><img src="docs/readme/featured.jpg" width="24%" alt="Apps from your sources"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/lc-apps.jpg"><img src="docs/readme/lc-apps.jpg" width="24%" alt="LiveContainer's apps with JIT, in one tap"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/lc-app.jpg"><img src="docs/readme/lc-app.jpg" width="24%" alt="A JIT script and a Shortcut for each"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/scripts.jpg"><img src="docs/readme/scripts.jpg" width="24%" alt="Import StikDebug's scripts"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/app.jpg"><img src="docs/readme/app.jpg" width="24%" alt="Install, or send to LiveContainer"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/signer.jpg"><img src="docs/readme/signer.jpg" width="24%" alt="An Apple ID or a certificate"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/my-apps.jpg"><img src="docs/readme/my-apps.jpg" width="24%" alt="Refresh all in seconds"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/dark/news.jpg"><img src="docs/readme/news.jpg" width="24%" alt="News from your sources"></picture>
</p>

## This fork: refresh on mobile data

This fork of [barismd/BariStore](https://github.com/barismd/BariStore) adds one command:

```sh
baristore refresh --mobiledata
```

Off Wi-Fi it refreshes on mobile data with no question, and runs two Shortcuts that turn Airplane Mode on (for the
step on the device) and off (at the end). On Wi-Fi it refreshes as `baristore refresh` does. `baristore update`
takes this fork, so an update of the original does not remove it.

### Set up on a new iPhone

1. **Apps:** get [a-Shell mini](https://apps.apple.com/app/id1543537943) and
   [Clash Mi](https://apps.apple.com/app/id6744321968) from the App Store.
2. **Loopback VPN:** in Clash Mi, **Add Profile Link**:
   `https://barismd.github.io/BariStore/loopback.yaml`, choose it, connect.
3. **Install this fork:** open a-Shell mini and paste:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/Anurag123rk/BariStore/main/docs/install.sh | sh
   ```

4. **Set up BariStore:** on Wi-Fi, type `baristore` and follow the store: pairing (allow Local Network), your
   Apple ID, your apps. Then type `quit`.
5. **Check:** `baristore --help` lists `refresh --mobiledata`.
6. **Two helper Shortcuts** (Shortcuts app › +), named exactly so, capitals and spaces included:
   - `BariStore Airplane On`: **Set Airplane Mode** On → **Set VPN** Connect, Clash Mi → **Wait** 3 seconds →
     **Open App** a-Shell mini
   - `BariStore Airplane Off`: **Set Airplane Mode** Off → **Open App** a-Shell mini
7. **The refresh Shortcut** (name it as you like, e.g. Refresh BariStore):
   1. **Set Airplane Mode** Off
   2. **Set VPN** Connect, Clash Mi
   3. **Open URLs**: `ashellmini://baristore%20refresh%20--mobiledata`
8. **By itself (optional):** Shortcuts › Automation › + › Time of Day, Daily, **Run Immediately** › Run Shortcut:
   Refresh BariStore.

Before it runs, a-Shell mini must have no command running (not the store: type `quit`, or swipe a-Shell mini
away), or the command waits behind it. The first time, iOS may ask to open a-Shell mini and Shortcuts: allow it.
It answers in a-Shell mini, e.g. "1 app refreshed, valid for 7 days."; `baristore log` says more. If the helper
Shortcuts misbehave, `baristore refresh --mobiledata --manual` waits for you to turn Airplane Mode on and off.
In a-Shell (not mini) the link is `ashell://baristore%20refresh%20--mobiledata` and the helpers open a-Shell.

## Install

On an iPhone or iPad with iOS 27 or newer:

1. Get [a-Shell](https://apps.apple.com/app/id1473805438) or
   [a-Shell mini](https://apps.apple.com/app/id1543537943), and
   [Clash Mi](https://apps.apple.com/app/id6744321968), from the App Store.
2. Make Clash Mi a loopback VPN: on the [website](https://barismd.github.io/BariStore/#loopback), tap
   **Add to Clash Mi**, then **Add**; choose it and connect.
   <details><summary>Add manually</summary>

   In Clash Mi, **Add Profile Link**:

   ```
   https://barismd.github.io/BariStore/loopback.yaml
   ```

   LocalDevVPN, or another loopback VPN you already have, works too.
   </details>

3. Paste this line into a-Shell:

   ```sh
   curl -fsSL https://barismd.github.io/BariStore/install.sh | sh
   ```

4. Type `baristore`. The store opens and guides you through the rest.

Coming from Open Minis or rootshell? [Switching to a-Shell](docs/switching.md).

## Use

| Command | |
|---|---|
| `baristore` | Opens the store. |
| `baristore refresh` | Refreshes all apps, without opening the store. |
| `baristore refresh --mobiledata` | The same off Wi-Fi, on mobile data (this fork: [above](#this-fork-refresh-on-mobile-data)). |
| `baristore openjit APP` | Opens an app with JIT (`APP`: its identifier, as My Apps shows it). |
| `baristore openjit lc APP` | Opens an app inside LiveContainer with JIT (`APP`: its identifier, as My Apps › In LiveContainer shows it). |
| `baristore update` | Updates BariStore. |
| `baristore log` | Prints the log, to share when something goes wrong. |

Keep a-Shell open while BariStore works: iOS stops it in the background.
[Shortcuts](docs/shortcut.md) make it one tap: BariStore on the Home Screen, Refresh all (every day by itself, if
you like) and Open an app with JIT.

## What it does

- **No computer, no second device:** pairing, signing and installing happen on the iPhone or iPad itself.
- **All 3 app slots stay yours:** BariStore runs inside a-Shell or a-Shell mini.
- **Refresh in seconds:** only the profiles are renewed, nothing is signed or sent again. A refresh never changes
  an app's version; its one-line answer says how long the apps last.
- **Off Wi-Fi too:** on mobile data BariStore talks to Apple and downloads there, then asks for Airplane Mode for
  the step on the device; JIT works in Airplane Mode as it is. Every task can be cancelled.
- **Swipe like iOS:** back from anywhere on a page; at a tab's home the screen's left edge asks whether to quit.
- **JIT with one tap** for emulators and other JIT apps, inside LiveContainer too: My Apps › In LiveContainer
  lists LiveContainer's apps with their updates, and opens one with JIT at once.
- **JIT scripts:** each app gets the script it needs, as StikDebug's; import your own .js in Options › JIT scripts.
- **Sources, news and updates:** BariStore's own source (LiveContainer, SideStore, AltStore and more, made again
  every hour) and yours, their news, any IPA from Files or a link, Update all, beta tracks per app. Import up to
  500 sources at once (a TXT or JSON list), export them, drag them into your order, turn one off without
  removing it.
- **Links:** an `ashell://` link opens a source, an app, an IPA or a certificate in BariStore; make one on the
  [link page](https://barismd.github.io/BariStore/links.html).
- **Your App IDs, your icons:** reuse or type App IDs, one App ID for an app and its extensions (or drop them),
  Increased Memory Limit, any picture as an app's icon.
- **LiveContainer:** send an app or an IPA straight into it; LiveContainer2 and LiveContainer3 run more apps at
  once.
- **iPhone and iPad with one Apple ID:** export the certificate on one (a .bscert, which AirDrop hands to Files, not
  to Settings), import it on the other.
- **Certificates:** sign with a .p12 and its profile, beside your Apple ID or instead of it: Install asks which.
  Apps keep their own identifier there, so their notifications come; profiles of your own for their extensions.
- **Works with the other tools:** SideStore, AltStore, LiveContainer and StikDebug get the pairing file or the
  certificate.
- **In your language:** the store and the website speak English, Spanish, Portuguese, French, Turkish, Russian,
  Arabic, Chinese (Simplified and Traditional) and Japanese.
- **Help from the store:** report a problem or suggest something in Options › Help: it opens on GitHub, with the
  log if you want.

More: [BariStore Shortcuts](docs/shortcut.md) · [How it works](docs/how-it-works.md) ·
[Pairing in a-Shell](docs/pairing.md) · [About users on Minis & rootshell](docs/switching.md)

MIT licence ([LICENSE](LICENSE)). Not affiliated with Apple.
