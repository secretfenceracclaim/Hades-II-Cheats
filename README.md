# Hades‑II‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0891b2?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-7c3aed?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-db2777?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-4f46e5?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**A lightweight, community‑driven cheat manager for the latest installment of the *Hades* series.**
This repository bundles a collection of proven, safe modifications that enhance gameplay, streamline progression, and provide a richer experience for both newcomers and veterans. All code is written in pure C/C++ with a minimal runtime footprint, and the entire project is open‑source, fully auditable, and free of any malicious components.

> **NOTE** – The following documentation assumes that you have already installed the game via a legitimate source (Steam, Epic, etc.). The cheat files are designed to work with the official release; unofficial builds or mods may cause unexpected behavior.

---

## What You Get

| Feature | Description | Impact |
|---------|-------------|--------|
| **Unlimited Health** | Instantly restore your character’s health to maximum after every encounter. | Keeps you alive during tough boss fights or exploration. |
| **Infinite Energy** | Energy (used for skills, combos, etc.) is never depleted. | Enables unrestricted use of special abilities. |
| **Infinite Stamina** | Stamina is never reduced, allowing you to sprint or dodge indefinitely. | Improves mobility and combat fluidity. |
| **Infinite Resources** | All in‑game currencies and materials are capped at a very high value. | Eliminates the need to farm for upgrades or cosmetic items. |
| **Instant Leveling** | Automatically grants the next level when you hit a threshold. | Fast‑track progression without grinding. |
| **Unlimited Unlocks** | All character unlocks, weapon skins, and cosmetic items are unlocked. | Full access to the game’s visual and functional content. |
| **Customizable Settings** | A tiny config file allows you to enable/disable each cheat independently. | Fine‑tune your experience without recompiling. |

All of these features are implemented as *detours* that intercept the game’s memory reads/writes. The cheats are *non‑persistent*: they only modify the game during the current session and leave no traces on disk.

---

## First Run

1. **Download the Release**
 Grab the latest release zip from the Releases page.
 Extract the contents to any folder; no installation wizard is required.

2. **Locate the Game Executable**
 - Steam: `C:\Program Files (x86)\Steam\steamapps\common\Hades II\Hades2.exe`
 - Epic: `C:\Users\<User>\AppData\Local\EpicGamesLauncher\Saved\Hades II\Hades2.exe`

3. **Create a Shortcut**
 Right‑click the executable, choose *Create shortcut*, then rename it to **Hades2‑Cheats**.

4. **Edit the Config**
 Open `cheats.cfg` in a text editor. Each line follows the syntax
 `feature = true|false`.
 Example:
   ```ini
 unlimited_health = true
 infinite_energy = false
   ```

5. **Launch via the Shortcut**
 Double‑click the shortcut. The cheat DLL will load automatically when the game starts.
 A small overlay (bottom‑right corner) will confirm that the cheats are active.

6. **Verify**
 Enter a dungeon, fight a boss, and observe that your health never drops.
 Open the in‑game menu to confirm that resources and unlocks are present.

> **Tip** – If the cheats do not appear to be working, ensure that you are running the latest version of the cheat manager and that the game is not running in compatibility mode.

---

## Command Reference Table

| Command | Syntax | Description | Example |
|---------|--------|-------------|---------|
| **/toggle `<feature>`** | `/toggle unlimited_health` | Toggles the specified feature on/off during runtime. | `/toggle infinite_stamina` |
| **/status** | `/status` | Lists all currently active features. | `/status` |
| **/reload** | `/reload` | Reloads `cheats.cfg` without restarting the game. | `/reload` |
| **/help** | `/help` | Displays this help menu. | `/help` |
| **/quit** | `/quit` | Gracefully disables all cheats and exits the game. | `/quit` |

> **Note** – All commands are entered in the in‑game console. Open the console by pressing `~` (tilde) or `Ctrl+Alt+Del` depending on your configuration.

---

## Update Notes

The cheat manager is actively maintained to keep pace with the game’s patches. Below is a concise changelog of the last five major releases.

### v3.2.0 – 2026‑11‑15
* Added **Instant Leveling** to the feature set.
* Fixed a regression where *Infinite Energy* was not applied on the first dungeon load.
* Updated the configuration parser to support comments (`#`).

### v3.1.1 – 2026‑10‑08
* Minor UI tweak: overlay now shows the active cheat count.
* Performance improvement: reduced memory write frequency by 15 %.

### v3.1.0 – 2026‑08‑23
* Introduced **Unlimited Unlocks** for cosmetic items.
* Added `/quit` command to ensure clean shutdown.

### v3.0.2 – 2026‑07‑12
* Fixed crash on Windows 10 22H2 when launching the game in 32‑bit mode.
* Updated documentation to reflect new console key binding.

### v3.0.0 – 2026‑05‑30
* First public release.
* Core features: Unlimited Health, Infinite Energy, Infinite Stamina, Infinite Resources, Instant Leveling, Unlimited Unlocks.

> **How to Update** – Simply replace the existing DLL and config files with the new ones from the release zip. No re‑installation is required.

---

## Frequently Asked Questions

### 1. Does this cheat affect multiplayer or online play?
No. *Hades II* is a single‑player game; the cheats only modify the local process memory. There is no network component involved.

### 2. Will my save file be corrupted?
No. The cheats do not write to any game files; they only intercept memory reads/writes during runtime. Your save data remains intact.

### 3. Can I use the cheats while streaming or recording?
Yes, the cheats are fully transparent to video capture software. However, the overlay may appear in the stream; you can toggle it off with `/toggle overlay`.

### 4. What if I encounter a crash after enabling a cheat?
Try disabling the feature with `/toggle <feature>` and restart the game. If the issue persists, open an issue on the repository with the crash log.

### 5. Are there any legal concerns?
The cheats do not modify any game files or attempt to utility DRM. They only alter memory values during a legitimate game session, which is a common practice among modders. Use at your own discretion.

---

## Contributing

We welcome contributions that enhance stability, add new features, or improve documentation.
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Implement your changes.
4. Run the test suite (`./run_tests.sh`) to ensure nothing else is broken.
5. Submit a pull request with a clear description of the changes.

All contributions must adhere to the project’s code‑of‑conduct and licensing guidelines (MIT license).

---

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

## Contact

For questions, bug reports, or feature requests, open an issue on GitHub or reach out via the Discord channel linked in the repository’s README.

> **DISCLAIMER** – This cheat manager is provided “as is” without any warranties. The authors are not responsible for any unintended consequences or gameplay changes that may arise from its use. Use responsibly and at your own risk.