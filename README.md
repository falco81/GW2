# arcdps addons – Dear ImGui 1.92.7 compatibility fixes

Fixes for two arcdps extensions that stopped working properly with **arcdps from November 2026 onwards**.

Starting with that version, arcdps uses Dear ImGui 1.92.7. Extensions built against the old Dear ImGui 1.80 still load, but arcdps disables their windows and writes this line to `arcdps.log`:

```
warning: ignoring ui callbacks for "...", imgui version mismatch: 18000 != 19270, is this up-to-date?
```

| Addon | Problem | Fix | Folder |
|---|---|---|---|
| [arcdps clears](#arcdps-clears) | Clears window and settings don't open | Source fork rebuilt against Dear ImGui 1.92.7 (version 1.0.1) | [`clears/`](clears/) |
| [Fastload](#fastload-wrapper) | Settings panel doesn't open | Wrapper DLL that loads the unmodified original Fastload and redraws its settings panel | [`fastload-wrapper/`](fastload-wrapper/) |

Both use the same small Rust bindings to Dear ImGui 1.92.7 (a C shim compiled together with the unmodified 1.92.7 sources). Before drawing anything, both check that arcdps's ImGui context has the expected layout. If it doesn't, they log an error and stay hidden instead of risking a crash.

This project is not affiliated with GW2 Scratch, the author of Fastload, deltaconnected or ArenaNet.

---

## arcdps clears

An unofficial fork of [gw2scratch/arcdps-clears](https://github.com/gw2scratch/arcdps-clears) that makes the addon work with arcdps from November 2026 onwards. With clears 1.0, arcdps logs:

```
warning: ignoring ui callbacks for "...\arcdps_clears.dll", imgui version mismatch: 18000 != 19270, is this up-to-date?
```

The Clears window and its settings then no longer open. This fork (version **1.0.1**) is built against Dear ImGui 1.92.7, and the addon works as before.

All credit for the addon goes to the original authors at [GW2 Scratch](https://gw2scratch.com/tools/arcdps-clears). This fork only changes the ImGui and arcdps integration. Features, settings and behaviour are unchanged.

### About the addon

A plugin for arcdps which adds a window for quickly checking your current weekly clears in the game.

This plugin uses the official Guild Wars 2 API to get the clear data, you will need an [API key](https://wiki.guildwars2.com/wiki/API:API_key) (with access to *account* and *progression*).

The plugin uses no actual arcdps combat data, so it is the same as your typical overlay program – no need to worry about breaking any rules.

#### Features

- Shows raid clears for your account(s) within the game.
- Shows raid clears of friends if they also use the addon.
- Offers multiple table styles and many other configuration options.

#### Currently not supported

- non-raid content (no dungeons or world bosses)
- weekly CM achievement – currently impossible due to [API limitations](https://github.com/gw2-api/issues/issues/2)

### Installation

Requires [arcdps](https://www.deltaconnected.com/arcdps/) (November 2026 build or newer).

1. Close the game.
2. Download `arcdps_clears.dll` from the Releases page of this repository.
3. Put it into your Guild Wars 2 directory, next to arcdps (`d3d11.dll`), replacing the old `arcdps_clears.dll`.
4. Start the game and open the Clears window from the arcdps options (`Alt+Shift+T`) or with the `C` key.

Your settings and API keys (`addons/arcdps/settings_clears.json`) are kept.

If you used [arcdps-legacy-loader](https://github.com/cheahjs/arcdps-legacy-loader) as a workaround, remove `arcdps_clears.dll` from `addons/arcdps/legacy/` so the addon is not loaded twice.

The [user guide](https://guides.gw2scratch.com/clears/) for the original addon applies to this version as well.

### What changed

- **ImGui bindings.** `imgui-rs` 0.8 (Dear ImGui 1.80) was replaced with small bindings to Dear ImGui 1.92.7 in [`imgui/`](clears/imgui/). They consist of a C shim compiled together with the unmodified 1.92.7 sources and a safe Rust API that mirrors the imgui-rs 0.8 calls the addon uses. The UI code therefore needed almost no changes.
- **arcdps bindings.** A copy of [gw2scratch/arcdps_bindings](https://github.com/gw2scratch/arcdps_bindings) was vendored in [`arcdps/`](clears/arcdps/) and updated for the current handshake: it reports `imguivers` 19270, uses the 7-argument `get_init_addr`, and declares all callbacks `extern "C"`.
- **Safety check.** Before drawing anything, the addon checks that the ImGui context from arcdps has the expected 1.92.7 memory layout. If it doesn't, the addon writes an error to `arcdps.log` and stays hidden instead of risking a crash.
- **Test builds.** A `mock-api` feature serves canned raid data instead of the GW2 API (test builds only).

See [CHANGELOG.md](clears/CHANGELOG.md) for details.

### Translations

You can make a custom translation for the text and the short boss names, should they not be to your liking.

To do so, create an `arcdps_lang_clears.json` file in the `addons/arcdps` directory (next to `arcdps.log`, `settings_clears.json` and others).
You should use the [default translation](clears/translations/arcdps_lang_clears.json) as a base.

### Building

The addon is a Rust `cdylib`. The C++ part (Dear ImGui and the shim) is compiled by the build script through the `cc` crate. Rename the resulting `clears.dll` to `arcdps_clears.dll`.

**Windows (MSVC)**

```
cargo build --release
```

**Cross-compiling from Linux** (requires mingw-w64)

```
cargo build --release --target x86_64-pc-windows-gnu
```

Use `x86_64-w64-mingw32-gcc` as the linker and `x86_64-w64-mingw32-g++` as the C++ compiler, for example via `CARGO_TARGET_X86_64_PC_WINDOWS_GNU_LINKER` and `CXX_x86_64_pc_windows_gnu`.

**Test options**

- `--features mock-api` – canned raid data instead of the live GW2 API.
- `CLEARS_IMGUI_ASSERTS=1` (environment variable) – keeps Dear ImGui assertions enabled.

`cargo test` runs the unit tests on the host.

### Credits and license

- arcdps clears © GW2 Scratch, MIT License – see [LICENSE](clears/LICENSE).
- Dear ImGui © Omar Cornut, MIT License – see [imgui/third_party/imgui/LICENSE.txt](clears/imgui/third_party/imgui/LICENSE.txt).
- arcdps by deltaconnected.


---

## Fastload wrapper

A compatibility wrapper that brings back the settings panel of the arcdps **Fastload** extension on arcdps from November 2026 onwards. Fastload is built against Dear ImGui 1.80, so arcdps still loads it but disables its UI and logs:

```
warning: ignoring ui callbacks for "...\arcdps_fastload.dll", imgui version mismatch: 18000 != 19270, is this up-to-date?
```

Fastload's hooks keep working, but its settings can no longer be opened. This wrapper fixes that without modifying Fastload itself:

- **The original runs unchanged.** The wrapper loads your original Fastload DLL (renamed to `fastload_core.dll`) and runs its initialisation. Fastload's hooks run exactly as before: skipping the loading wait, cinematic and dialogue skip, hiding models and effects, overriding confirmations.
- **No more warning.** The wrapper reports Dear ImGui 19270 to arcdps.
- **The settings panel is back.** The wrapper redraws Fastload's settings panel with Dear ImGui 1.92.7 (arcdps options → *Extensions* → *Fastload*). Changes apply immediately and are saved with Fastload's own code to `addons/arcdps/arcdps_fastload.ini`.
- **arcdps's ImGui context is left alone.** Fastload gets a private placeholder ImGui context. Without the wrapper, Fastload on the new arcdps modifies a field inside arcdps's 1.92.7 context that it believes is its 1.80 allocation counter.

> **This repository does not contain Fastload.** You need your own copy of the original `arcdps_fastload.dll`. Fastload modifies the running game client, so use it at your own risk.

### Supported Fastload build

The settings panel reads and writes Fastload's settings at fixed addresses inside the DLL, so it supports exactly one build:

| | |
|---|---|
| File | `arcdps_fastload.dll` |
| SHA-256 | `91ed4ba1bfb6c2b74a39ee453ac96150046f2d66443405b1f855d703033acd16` |

The wrapper checks this hash at startup. With any other build, Fastload is still loaded and works, but the panel only shows a note to edit the ini file instead.

### Installation

1. Close the game.
2. Move the original `Guild Wars 2\arcdps_fastload.dll` to `Guild Wars 2\addons\arcdps\` and rename it to **`fastload_core.dll`**.
3. Put the wrapper's `arcdps_fastload.dll` (from the Releases page) into `Guild Wars 2\`, where the original was.
4. Start the game. The settings are in the arcdps options (`Alt+Shift+T`) → *Extensions* → *Fastload*.

The wrapper also finds `fastload_core.dll` when it sits next to the wrapper itself. Don't leave a copy of the original Fastload in arcdps's load path or in `addons/arcdps/legacy/` (legacy loader), otherwise Fastload is loaded twice.

If the core can't be found, the panel says so and the wrapper logs the reason to `arcdps.log` (lines start with `Fastload wrapper:`).

### Settings panel

The panel follows the original layout and behaviour:

- Enabled
- Cinematic Skip, Cinematic Timeout (ms) (minimum 50)
- Dialogue Skip
- Override Item Delete Confirmation, Include drag-and-drop delete
- Override Item Salvage Confirmation
- Hide Clones & Phantasms, Hide All Friendly Players, Hide Player Backpieces, Hide Player Weapons, Hide Player Armour & Outfits (only shown when enabled in the ini, as in the original), Hide Obnoxious Effects (Beta), Hide Skin Effects
- Hide Questwidget (requires map reload). This applies the same 2-byte code patch as the original, and only if the expected bytes are found at the address Fastload located.
- Do not show legendary gear in Armoury
- Map ID (information)
- Kill Gw2 Process when Unloading (Multiboxing)
- Force Language

#### Not available

These parts of Fastload draw their own windows with Dear ImGui 1.80, so they can't be shown on the new arcdps:

- Character Select window
- Combat Settings indicator
- Precise Health Percentage overlay

Their ini values are kept unchanged. If you need these overlays, use [arcdps-legacy-loader](https://github.com/cheahjs/arcdps-legacy-loader) with the original Fastload instead of this wrapper.

### How it works

1. arcdps calls the wrapper's `get_init_addr`. The wrapper sets up its own Dear ImGui 1.92.7 UI on arcdps's context, after checking that the context has the expected memory layout.
2. The wrapper loads `fastload_core.dll` and calls its `get_init_addr` with the real swapchain and allocator, but with a private placeholder ImGui context and ImGui version 18000.
3. In `mod_init` the wrapper calls Fastload's `mod_init`. Fastload reads its ini and starts the background thread that finds and hooks the game functions. The wrapper reports itself to arcdps as *Fastload* (same signature) with `imguivers` 19270. It forwards Fastload's `wnd_nofilter` callback and never calls Fastload's ImGui callbacks.
4. The panel changes Fastload's settings directly in memory and calls Fastload's own ini writer, the same way the original panel does.
5. On unload, Fastload's release function runs as usual. It saves the ini and, if enabled, ends the game process.

### Building

The wrapper is a Rust `cdylib`. Dear ImGui 1.92.7 and a small C shim are compiled by the build script of the bundled [`imgui/`](fastload-wrapper/imgui/) crate.

**Windows (MSVC)**

```
cargo build --release
```

**Cross-compiling from Linux** (requires mingw-w64)

```
cargo build --release --target x86_64-pc-windows-gnu
```

Use `x86_64-w64-mingw32-gcc` as the linker and `x86_64-w64-mingw32-g++` as the C++ compiler, for example via `CARGO_TARGET_X86_64_PC_WINDOWS_GNU_LINKER` and `CXX_x86_64_pc_windows_gnu`.

The output is `arcdps_fastload.dll`.

### Credits and license

- Fastload by its original author. Not included and not affiliated.
- Dear ImGui © Omar Cornut, MIT License – see [imgui/third_party/imgui/LICENSE.txt](fastload-wrapper/imgui/third_party/imgui/LICENSE.txt).
- The ImGui bindings in `imgui/` are shared with the arcdps clears 1.0.1 compatibility fork.
- arcdps by deltaconnected.
