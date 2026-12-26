<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-for-dark.png">
    <img src="docs/logo-for-light.png" alt="AstraGlass. Your intelligent glass cockpit for Star Citizen" width="440">
  </picture>
</p>

AstraGlass turns a second touchscreen on your Windows PC into a ship and character panel for Star Citizen. It reads the game's own telemetry, shows what matters for what you are doing, and sends the actions you touch back to the game. It does not inject keys, run macros or modify the game.

Version 1.0 · Developed by **Skullsplitter** · Free for non-commercial Star Citizen gameplay. An unofficial fan project, not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries.

## Download

**[Download AstraGlass for Windows 64-bit](https://github.com/Skullsplitter-Dev/AstraGlass-Releases/releases/latest)** · [User Guide (PDF)](AstraGlass-User-Guide.pdf)

Free to use. No account or payment required to download from the public release page. This is the official distribution and support repository; the application source is private. Choose the Windows ZIP under **Assets**, not the automatically generated repository source archives, which contain documentation and notices only.

## Demonstration

<p align="center">
  <img src="docs/AstraGlass-demo.webp" alt="A flight on the AstraGlass panel: sitting down, take-off, quantum jump, combat page, landing and on foot" width="960">
</p>

A flight in a Drake Corsair, in eight steps: sitting down, take-off, quantum jump, combat page, landing, a descent warning, touchdown and on foot. [Watch it as an MP4](docs/AstraGlass-demo.mp4).

> The video and screenshots show the app's real interface replaying a recording of a real flight. The list of game actions is an example, as a recording does not include it.

## Highlights

- **Follows what you are doing.** Sit in the pilot seat and it opens Flight; stand up and it opens On foot; turret, mining, salvage and quantum travel have their own views. You can also fix it to one page.
- **One-touch controls.** Buttons use the actions the game publishes. Switches show the current state and what a touch will do, and risky ones must be held.
- **Warnings you can hear.** Missile, shield face down, hull, fuel, low health and oxygen, out of air, helmet off and more, each with its own setting. Spoken in English if the PC has an English voice, with beeps otherwise.
- **Help with landing.** Height, descent rate, time to ground and gear state come up as you approach, with a reminder if the gear is left down after take-off.
- **Your ship in 3D.** A hologram with the four shield faces, turned to your heading.
- **Your character.** A body figure coloured by health, a heartbeat, vitals, and the gear you are wearing.
- **Tools.** A mining scan decoder, a refinery timer, your own pages, and recording with replay.

## Screenshots

| Flight | Combat |
|:---:|:---:|
| [![Flight page](docs/screens/flight.webp)](docs/screens/flight.webp) | [![Combat page](docs/screens/combat.webp)](docs/screens/combat.webp) |
| **Navigation** | **Systems** |
| [![Navigation page](docs/screens/nav.webp)](docs/screens/nav.webp) | [![Systems page](docs/screens/systems.webp)](docs/screens/systems.webp) |
| **Landing** | **On foot** |
| [![Flight page with the landing panel](docs/screens/landing.webp)](docs/screens/landing.webp) | [![On foot page](docs/screens/onfoot.webp)](docs/screens/onfoot.webp) |
| **Cockpit** | **Operations** |
| [![Cockpit page](docs/screens/cockpit.webp)](docs/screens/cockpit.webp) | [![Operations page, mining](docs/screens/ops.webp)](docs/screens/ops.webp) |
| **Social** | **All actions** |
| [![Social page](docs/screens/social.webp)](docs/screens/social.webp) | [![Actions page](docs/screens/actions.webp)](docs/screens/actions.webp) |

## Pages

| Page | What it is for |
|---|---|
| **Cockpit** | Large readings and key controls, with tiles you can change |
| **Flight** | Gear, VTOL, doors, flight assists, warning lamps, ship hologram, fuel and boost |
| **Nav** | Quantum travel and quantum fuel, plus either your tracked contract and CrimeStat or details of your quantum destination |
| **Systems** | Power, warning lights, flight control, hull, doors, shields and fuel |
| **Combat** | Shield faces, weapons, countermeasures, threats and altitude |
| **On foot** | Health and vitals, gear, contract and events, and everyday actions |
| **Social** | Emotes, with your character and surroundings |
| **Ops** | Mining, salvage, landing, cargo and medical workspaces |
| **My pages** | Pages you build from any reading or control |
| **More** | All actions, session log, diagnostics, data inspector, settings, reload, hide and quit |

### Reading the panel

- A **raised** key can be touched. A **flat** panel only informs.
- **Yellow** on a switch or reading means the state is unknown. (On the body figure and health gauge, yellow is a health level.)
- A **striped** key, such as Power or Exit seat, must be held.
- **≈** marks an estimate.

## Requirements

- Windows 11, 64-bit, with the Microsoft Edge WebView2 Runtime (normally already installed).
- A second screen with touch. The layout is designed for 1920 × 1080.
- Star Citizen with **Game Telemetry** and **Game Telemetry Actions** switched on, and the telemetry passphrase. The built-in schema is SDK `sc-5.0.4` (Alpha 5.0).

## Install

1. Download `AstraGlass-1.0-win-x64.zip` from the official [Releases page](https://github.com/Skullsplitter-Dev/AstraGlass-Releases/releases/latest).
2. Extract the entire archive into a new folder.
3. Open `AstraGlass.exe`. No separate .NET SDK or runtime installation is needed; Microsoft Edge WebView2 Runtime must be installed.

The executable is unsigned. The ZIP includes `SHA256SUMS.txt` to verify its contents. Do not disable system security. The app does not require administrator rights.

## First run

1. In Star Citizen, switch on Game Telemetry and Game Telemetry Actions. The passphrase is under Options, Comms, FOIP, VR & Head Tracking.
2. In AstraGlass, open **More › Settings › Game link**, paste the passphrase and tap **Save**.
3. Under **This screen**, choose your touchscreen.
4. To try it without the game, set **Data source** to **Demo**. Then set it to **Star Citizen** and enter the universe.

Good to know:

- Performance figures need the game's telemetry debug information switched on.
- Gear comes from the game's `Game.log`. If it is not found, set **Game link › Game folder**.
- The game sends only the selected weapon group. Put all weapons in group 1 once so the panel can learn them.
- **More › Hide panel** hides it; touch the round button in the corner to bring it back.

## Privacy and data

- AstraGlass talks to the game on your PC (`127.0.0.1:2942`) and serves its panel at `http://127.0.0.1:47830/`.
- It reads `Game.log` for gear and air warnings. It writes nothing to the game's files.
- With the 3D hologram on, it downloads the ship list and each ship's model from [FleetYards.net](https://fleetyards.net) the first time you board that ship. Your telemetry is not sent. You can switch the hologram off under **Settings › Display**.
- Settings, models and recordings stay in `%APPDATA%\AstraGlass`; page layouts in `%LOCALAPPDATA%\AstraGlass`. The passphrase is encrypted for your Windows account.
- Recording is off unless you turn it on. Recordings hold raw telemetry, including information about your character, so look before you share one.

### Tablets and phones (optional, off by default)

Turn on **Settings › Devices and recording › Allow tablets and phones**, restart, and pair with the code shown. Actions from other devices need a separate opt-in. The connection is **not encrypted** unless you supply a certificate (`ASTRAGLASS_LAN_CERT` and `ASTRAGLASS_LAN_CERT_PASSWORD`, set before starting). Use it only on a network you trust, and never forward the port to the internet.

## Limitations

- The panel shows only what the game publishes, and the game decides which actions are available. An accepted command does not prove that the action happened; some door locks may not change.
- Heading is shown only near a surface or in atmosphere. The game does not publish pitch or roll.
- Estimates, landing thresholds and the High G level are first guesses.
- Gear, helmet and out-of-air features read an undocumented log format, so a game patch can break them.
- Mining scan values come from a community list, not from the game.

## Support and feedback

Use [GitHub Issues](https://github.com/Skullsplitter-Dev/AstraGlass-Releases/issues) to report bugs or suggest improvements. Include your AstraGlass version, Star Citizen build and steps to reproduce the issue; please do not post telemetry passphrases, personal data or unredacted recordings or game logs.

See the [change log](CHANGELOG.md) for release history and [security policy](SECURITY.md) for security reports. AstraGlass is freeware; see the [licence notice](LICENSE.txt).

## Credits and licences

- [three.js](https://threejs.org) and [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT), [Draco](https://github.com/google/draco) (Apache 2.0)
- Body drawing from react-native-body-highlighter (MIT)
- Scan signature table from [SC Signature](https://github.com/loggood22/sc-signature) (MIT)
- Item names from [scunpacked-data](https://github.com/StarCitizenWiki/scunpacked-data). Place details are from Alpha 5.0.0 data: [sc-unpacked-data](https://github.com/Azharran/sc-unpacked-data), with places it lacks from [sc-gamedata-dumps](https://github.com/voidput/sc-gamedata-dumps), [UEX](https://uexcorp.space) and [StarMap](https://starmap.space). The names belong to Cloud Imperium Games. The one-line descriptions of stars, planets and moons are our own. Only the named settlements on Nyx I are listed; its other generated sites show no details
- Community wire-format notes: Wild Knight Squadron sc-telemetry (MIT)
- Barlow, Inter and Saira Semi Condensed fonts (SIL Open Font License)
- Ship models from [FleetYards.net](https://fleetyards.net)

Full notices: [vendor licences](LICENSES-third-party.txt), [font licences](font-licences). The Star Citizen SDK schema is © Roberts Space Industries and used under the [Star Citizen Developer Terms and Licence](LICENSE-StarCitizen-Developer-Terms.txt), which limit these tools to free, non-commercial use.

This product includes software developed by Cloud Imperium Games. AstraGlass is not endorsed or supported by Roberts Space Industries or Cloud Imperium Games.
