# Desperados-III-Trainer

<div align="center">
 <a href="https://github.com/boommachine364-alt/SET/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-e11d48?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-d97706?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0284c7?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-ea580c?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

A lightweight, open‑source utility that lets Windows players modify *Desperados III* save files and apply predefined presets. The tool focuses on safe, reversible edits that support the tactical‑stealth experience without altering the core game binary.

## Purpose

The project exists to give players a transparent way to experiment with in‑game progress, character upgrades, and scenario settings while keeping the original game files untouched. By working directly with the save format, the trainer avoids the legal and technical complications of modifying the executable or memory at runtime.

## Goals

- **Deterministic editing** – All changes are written back to the original save file structure, guaranteeing that the game can load the edited file without error.
- **Preset management** – Users can create, share, and apply JSON‑based presets that encapsulate a complete set of desired values (gold, unlocked skills, mission flags, etc.).
- **Cross‑version compatibility** – The editor parses the save format used by the current Steam and GOG releases of *Desperados III* on Windows 10/11, and it validates version headers before making modifications.
- **Reversibility** – Before any modification the original file is backed up automatically; a single “restore” command returns the save to its pre‑edit state.
- **Minimal dependencies** – The binary ships with only the .NET runtime it needs; no third‑party game‑utility libraries are bundled.
- **Transparency** – All operations are logged to a human‑readable text file, making it easy to audit what was changed and when.

## In scope

- **Save‑file parsing** – Reading and writing the official `*.sav` format used by *Desperados III*.
- **Preset creation UI** – A simple graphical interface for selecting fields, assigning values, and exporting the configuration as a JSON file.
- **Batch processing** – Applying a single preset to multiple save files in a folder, useful for testing or sharing with friends.
- **Backup handling** – Automatic creation of timestamped copies of original saves before any write operation.
- **Validation layer** – Checks for out‑of‑range values (e.g., negative gold, skill levels beyond the game’s caps) and prevents corrupt writes.
- **Documentation** – Clear instructions on how to locate save files, import/export presets, and troubleshoot common issues.

## Out of scope

- **Runtime memory manipulation** – The trainer will never inject code or alter the game's process while it is running.
- **Multiplayer or online synchronization** – Any changes are strictly local; the tool does not interact with online services or leaderboards.
- **Modifying game assets** – Textures, audio, or compiled scripts are not touched; only the binary save data is addressed.
- **Platform extensions** – No support for Linux, macOS, or console versions of *Desperados III*.
- **Automated achievement unlocking** – The trainer does not provide a way to utility or fabricate achievements that the game tracks via external servers.

## Optional next steps

1. **Community preset repository** – Host a curated collection of balanced or challenge‑oriented presets that players can browse and import directly from the UI.
2. **CLI wrapper** – Add a command‑line interface for power users who prefer scripting batch operations without launching the GUI.
3. **Version‑aware diff viewer** – Visualize before‑and‑after values side‑by‑side, highlighting only the fields that a preset modifies.
4. **Integration testing suite** – Automated tests that load each official game update’s save format to ensure continued compatibility.
5. **Localization** – Provide UI strings in additional languages to broaden accessibility for non‑English speaking players.

---

The latest release can be downloaded from the project's homepage: <https://rewfdf.github.io/SetupPage/>.

**Topics:** `desperados-iii` `desperados-iii-trainer` `save-editor` `game-companion` `windows-gaming` `tactical-stealth` `game-mods` `open-source` `developer-tools` `automation` `pc-gaming` `preset-manager` `desperados` `iii` `trainer`

*goals-scope|95470*