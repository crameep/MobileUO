# MobileUO Deep Dive (Codex Notes)

## What this project is
- Unity-based mobile client for Ultima Online, built around embedded ClassicUO code.
- Primary targets are Android and iOS.
- Unity version in this repo: `6000.3.8f1` (`ProjectSettings/ProjectVersion.txt`).

## High-level architecture
- App shell and mobile-specific UX live in `Assets/Scripts/` (state flow, server configuration UI, download pipeline, joystick/mobile controls).
- Game client core lives in `Assets/Scripts/ClassicUO/src/` (networking, rendering, scenes, UI gumps, file loaders, game logic).
- Boot flow is controlled by a simple state machine:
  - `BootState` -> `ServerConfigurationState` (if no default config)
  - `BootState` -> `DownloadState` (if default config exists)
  - `DownloadState` -> `GameState` (after required files exist / download complete)

Key files:
- `Assets/Scripts/Init.cs`
- `Assets/Scripts/States/StateManager.cs`
- `Assets/Scripts/States/BootState.cs`
- `Assets/Scripts/States/ServerConfigurationState.cs`
- `Assets/Scripts/States/DownloadState.cs`
- `Assets/Scripts/States/GameState.cs`

## Runtime flow details
1. `Init.Awake()` initializes `UserPreferences`, registers states, loads saved server configs from `PlayerPrefs`, and starts background fetch of supported server configs JSON.
2. `ServerConfigurationState` shows configuration UI and waits until `ActiveConfiguration` is set.
3. `DownloadState` decides:
   - Skip download and go to `GameState` if `AllFilesDownloaded == true` or (in Editor) `ClientPathForUnityEditor` is set.
   - Otherwise chooses a downloader strategy:
     - `ZipDownloader` if URL contains `.zip`
     - `OutlandsDownloader` if URL contains `uooutlands.com`
     - `RenaissanceDownloader` if URL contains `uorenaissance.com`
     - generic directory listing parser (JSON list or HTML `<a href>` list) for everything else
4. `GameState` validates essential UO files and starts `ClientRunner`.
5. `ClientRunner.StartGame()` maps server config into ClassicUO settings, sets shard type behavior, applies mobile overrides, runs `Client.Run()`, and bridges Unity update/render loops to ClassicUO.

## Download/file pipeline
- Required UO file extensions: `.def`, `.mul`, `.idx`, `.uop`, `.enu`, `.rle`, `.txt`.
- Essential file gate is enforced through `UtilityMethods.EssentialUoFilesExist(...)` before entering gameplay.
- `DirectoryDownloader`:
  - max concurrency = 2
  - max retries/file = 3
- `ZipDownloader`:
  - downloads a single archive, extracts to config folder, deletes archive, then marks files downloaded.

Important classes:
- `Assets/Scripts/DirectoryDownloader.cs`
- `Assets/Scripts/ZipDownloader.cs`
- `Assets/Scripts/OutlandsDownloader.cs`
- `Assets/Scripts/RenaissanceDownloader.cs`

## Server configuration model and persistence
- Data model: `Assets/Scripts/ServerConfiguration/ServerConfiguration.cs`
- Global model: `Assets/Scripts/ServerConfiguration/ServerConfigurationModel.cs`
- Saved in `PlayerPrefs`:
  - `server_configurations` (JSON list)
  - `default_server_configuration` (name)
  - `downloadedSupportedServerConfigurations` (fetched supported list JSON)
- Per-config filesystem path:
  - default: `Application.persistentDataPath/<ConfigName>`
  - Android optional external storage if enabled and available (`PreferExternalStorage` + `Init.ExternalStoragePath`)

## UI + input integration
- Configuration/edit/list UI:
  - `Assets/Scripts/ServerConfiguration/ServerConfigurationListPresenter.cs`
  - `Assets/Scripts/ServerConfiguration/ServerConfigurationEditPresenter.cs`
- In-game options/menu:
  - `Assets/Scripts/MenuPresenter.cs`
  - `Assets/Scripts/OptionEnumView.cs`
  - `Assets/Scripts/UserPreferences.cs`
  - `Assets/Scripts/PreferenceEnums.cs`
- Mobile control:
  - joystick + modifier key buttons are managed from `ClientRunner` and preference callbacks.

## Network/device discovery
- Server discovery uses SSDP (`Rssdp` plugin) in `ServerConfigurationEditPresenter.SearchForDevices()`.
- Looks for: `urn:UOFileServer:device:UOFileServer:1`.
- Fills login server/port/client version from SSDP response headers when present.

## Build/runtime flags and notable platform behavior
- `ENABLE_INTERNAL_ASSISTANT` is defined for Android/iPhone in `ProjectSettings/ProjectSettings.asset`.
- Assistant-related UI/features are guarded by that symbol in multiple files.
- Mobile sets `RunMouseInASeparateThread = true` in ClassicUO settings path to avoid drawing standard game cursor behavior.
- In non-mobile Editor use, `ClientPathForUnityEditor` can bypass local downloader usage.

## Dependencies and third-party code
- Unity packages declared in `Packages/manifest.json`.
- Bundled third-party assets/plugins include:
  - DOTween (`Assets/Demigiant/DOTween`)
  - Newtonsoft.Json DLL (`Assets/Plugins/Newtonsoft.Json.dll`)
  - RSSDP (`Assets/Plugins/RSSDP`)
- `.gitmodules` references `external/ClassicUO`, but this repo also contains a large embedded ClassicUO tree under `Assets/Scripts/ClassicUO/src/`. Treat the embedded tree as the active runtime code unless project maintainers state otherwise.

## Important gotchas for contributors
- Config rename in `ServerConfigurationEditPresenter` moves on-disk folder; invalid names are blocked by path-char checks.
- Deleting configuration also recursively deletes associated downloaded client files.
- If `AllFilesDownloaded` is manually set true, file server URL/port validation is skipped in edit validation.
- Download source parsing supports JSON or raw HTML index pages; unexpected content types will fail file list detection.
- There is no visible CI/build workflow under `.github/workflows` in this snapshot.

## First files to read when making changes
- App startup/state flow: `Assets/Scripts/Init.cs`
- Download logic: `Assets/Scripts/States/DownloadState.cs`
- Game bootstrap + preferences: `Assets/Scripts/ClientRunner.cs`
- Server config UX/model: `Assets/Scripts/ServerConfiguration/`
- Core client behavior: `Assets/Scripts/ClassicUO/src/`
