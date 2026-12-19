<p align="center"><img src="icons/htoe.png" width="128" alt="HTOe"></p>

# HTOe — HTO Ecosystem

All of Mystic_J's Falcon BMS tools in one place: **HTO Live Traffic**, **HTO Live Weather**, **HTO Live Map**, **Live Σquadron** and **Strategos** (the last two *applicable to all BMS theaters*).

HTOe shows every tool as a card with its current version and its user manual, downloads it for you, opens it with one click, and tells you loudly — **MASTER CAUTION** — when a new version is out, together with what's new.

## How to use

1. Download `HTOe_v<version>.exe` from [Releases](https://github.com/Mystic16th/HTO-Ecosystem/releases/latest).
2. Put it in a folder of its own, for example `D:\HTO`. Everything HTOe downloads stays in that folder, one sub-folder per tool. No installation, no admin rights.
3. Run it. Press **DOWNLOAD** on the tools you want, then **OPEN** (or click the card).
4. When a card shows **MASTER CAUTION**, press **DOWNLOAD** to get the new version. Your tool settings are kept.

HTO Live Traffic writes its files (e.g. `Live_Traffic.tac`) next to its own exe, inside `HTO Live Traffic\` in your HTOe folder.

HTO Live Map is a website: **OPEN** opens it in your browser.

## HTO Theater updates

From HTOe v1.0.5 the **HTO Theater** card keeps the HTO theater itself up to date (HTO v1.0.5 or newer, installed in Falcon BMS 4.38). HTOe finds your BMS folder by itself; if it can't, press **Set BMS folder** and paste it.

When a theater update is out, the card shows **MASTER CAUTION**. Close BMS and the BMS Launcher, then press **UPDATE**. HTOe keeps a copy of every file it replaces: if something goes wrong it puts them back, and **Undo last update** brings back the previous version. If an update replaces a theater file you had changed yourself, your copy is kept in `HTOe_data\theater\changed`. You still start HTO from the BMS Launcher, as always.

The full HTO installer is in the HTO post on the BMS Forum.

## Good to know

- HTOe downloads only from the tools' own GitHub releases and checks every file before using it.
- Windows SmartScreen may warn the first time you run a new exe: choose *More info → Run anyway*.
- You can still run any tool on its own, as before; it then tells you about new versions by itself.

Created by Mystic_J.
