# Call of Duty: World at War — Split-Screen & Dual Gamepad Mod (v1.0.0)

2-player **Top / Bottom Split-Screen** mod (**Campaign & Zombies**) for **Call of Duty: World at War v1.7.1263** (dual-instance local LAN setup integrated directly into the Co-op menu), with Xbox 360 / XInput gamepad support, button prompt icons, true pause, fullscreen cinematics, seamless mission transitions, and automatic English/Russian UI & subtitle detection.

> **Important compatibility note (Non-Steam only):** This mod was developed and tested exclusively on the **non-Steam offline v1.7.1263 build** (`CoDWaW.exe` / `CoDWaWLanFixed.exe`). **It has NOT been tested on the Steam version and will likely NOT work on Steam** due to executable / offset differences and DRM wrappers.
>
> **Language:** Automatically detects the game language (`loc_language`). Non-Russian installs (e.g. English) skip `subtitles_ru.txt` and use the game's native subtitles and English split-screen menu labels.

## Features (v1.0.0)
- **Split-Screen Lobby** integrated into **Co-op → Split-Screen** with **Game Settings** for all **15 Campaign missions** (including co-op adaptation for *Vendetta* & *Black Cats*) and **4 Zombies maps** (*Nacht der Untoten*, *Zombie Verrückt*, *Shi No Numa*, *Der Riese*).
- **Vanilla Solo Campaign:** All co-op script patches (*Vendetta*, *Black Cats*, loadout, utility) are strictly disabled in Solo (`MODE_NORMAL`).
- **2 Input Modes:** Keyboard + Mouse (P1) + 1 XInput gamepad (P2), **or** 2 XInput gamepads (aim assist & linear stick curves via `main/xbox_linear.cfg`).
- **Gamepad Prompt Icons** (`A`, `B`, `X`, `Y`, `LB`, `RB`, `LT`, `RT`, `RS`) in HUD prompts and lobby.
- **Custom Zombie Maps** auto-scanned from `mods\`.
- **Subtitles:**
  - Press **`F8`** during a split-screen match to toggle subtitles ON/OFF live (synced across both windows).
  - Respects the game's native **Options → Game Options → Subtitles** (`cg_subtitles`) setting so you can turn subtitles off completely.
  - On Russian installs (`loc_language == 6`), loads `subtitles_ru.txt`; on English/other installs, uses native localized subtitles.
- **Audio:** 48 kHz quality + dual 3D listener without echo between windows.
- **True Pause (`Esc` / `Start`)**, fullscreen loading cinematics and cutscenes, seamless campaign transitions, and working checkpoints.
- **Performance:** `dxvk.conf` (triple-buffered uncapped present), Win11 EcoQoS disabled, `ABOVE_NORMAL_PRIORITY_CLASS`, P-core affinity, cached XInput and memory checks.

## Requirements
- **Call of Duty: World at War v1.7.1263 — non-Steam offline build** (`CoDWaW.exe` / `CoDWaWLanFixed.exe`). **Steam version is not supported and likely incompatible.**
- Windows 10 / 11 (x64) and a **Vulkan-capable GPU** (for DXVK).
- 1 or 2 **Xbox 360 / XInput** controllers.

## Installation
1. Back up your existing `d3d9.dll` (if present) in the game folder.
2. Extract **`CoDWaW_SplitScreen_v1.0.0.zip`** directly into your **`Call of Duty World at War\`** folder (merge `main\` and `previews\`).
3. Launch `CoDWaW.exe` (or `CoDWaWLanFixed.exe`).
4. Go to **Co-op → Split-Screen** (**Совместная игра → Разделенный экран**).
5. Press **A** on Player 2's controller to join, pick a mission/map in **Game Settings**, and click **Start Match**.

## Controls & Troubleshooting
- **`F8`** (in match): toggle split-screen subtitles ON/OFF.
- **`Esc` / `Start`**: true pause.
- **Logs:** `splitscreen.log` (and `CoDWaW_d3d9.log`) in the game folder.
- **Uninstall:** Remove `splitscreen.dll`, `d3d9.dll` (or restore backup), `dxvk.conf`, `D3D9.ini`, `subtitles_ru.txt`, `main\xbox_linear.cfg`, and `previews\`.
- **Offline / LAN only:** Do not use on anti-cheat protected online servers.
- 
Found a bug or have a suggestion? Open an **Issue** in the `Issues` tab — screenshots and `splitscreen.log` are very helpful!

# Русская версия

Мод на сплит-скрин (2 игрока на одном ПК, **Кампания** и **Зомби**) для **Call of Duty: World at War v1.7.1263** (реализован через два локальных экземпляра игры по LAN с интеграцией в меню совместной игры).

> **Важно (не Steam):** мод разрабатывался и тестировался только на **не-Steam оффлайн-сборке v1.7.1263** (`CoDWaW.exe` / `CoDWaWLanFixed.exe`). **На Steam-версии не тестировался и, скорее всего, работать НЕ будет** (из-за других смещений исполняемого файла / DRM).

- **Язык определяется автоматически (`loc_language`):** на русской версии (`6`) используются русские названия и `subtitles_ru.txt`; на английской и других версиях `subtitles_ru.txt` пропускается, работают родные субтитры игры и английские подписи основных меню.
- **Одиночная кампания не затронута:** кооп-патчи «Вендетты», «Чёрных кошек», `_loadout.gsc`, `_utility.gsc` и моделей игрока отключены в режиме `MODE_NORMAL`.
- **Субтитры:** клавиша **`F8`** во время матча — вкл./выкл. субтитры (синхронизируется между окнами). Также учитывается штатная настройка **Настройки → Параметры игры → Субтитры** (`cg_subtitles`).
- **Установка:** распаковать архив в корень папки `Call of Duty World at War\` (предварительно сделав бэкап `d3d9.dll`, если был).
- **Лог:** `splitscreen.log` в папке с игрой.

## Credits & AI Disclosure
- Based on **T4M-Enhanced** and **DXVK**.
- Built with assistance from AI coding agents (Google Gemini / Antigravity).
- No original Call of Duty: World at War game files are included.
- Code license: MIT (`LICENSE`).
