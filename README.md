Act as a Senior Rust & Windows Systems Engineer. Build a complete, production-ready native Windows desktop application and installer named **WinTV** inside the exact directory:
`F:\ABC_ CLAUDE PROYECTS\WinTV`

### Project Overview & Identity
- **App Name:** WinTV
- **Author / Signature:** Ale Tellez (`https://github.com/ale-ratalife`)
- **Official Repository:** `https://github.com/ale-ratalife/WinTV`
- **Architecture:** Lightweight native Rust wrapper (`eframe`/`egui` + `windows` Win32 API crate, zero WebView/Electron bloat) that embeds and manages an Android TV runtime inside the main window, styled as a clean, dark-mode TV-in-an-app experience.
- **Code Style Rules:** Zero source code comments anywhere in the project. Use external vector icons (SVG/Lucide-style) only—no emojis anywhere in the UI or code.

### Core Requirements

1. **Custom Install & Directory Isolation**
   - The app must support custom installation paths so the user can choose which disk/folder stores the heavy Android TV runtime (SDK, AVD image, platform-tools, cache).
   - Store all configuration in a local `config.json` (using `rfd` for folder picking) and pass `ANDROID_SDK_HOME` and `ANDROID_AVD_HOME` dynamically to isolate all runtime files on the chosen drive.

2. **Default Launcher Integration (Out of the Box)**
   - Automatically bundle/fetch and install **`https://github.com/techgenius1/tvOS-Launcher`** as the default Home launcher on first setup/install.
   - Set it as the default Android TV home activity via ADB (`cmd package set-home-activity` / disabling the stock launcher if needed) so the user boots directly into tvOS-Launcher without manual setup.

3. **Window Embedding & Right-Side Icon-Only Toolbar (BlueStacks-style)**
   - Embed the Android TV window cleanly inside the main WinTV window using Win32 `SetParent` and stripping titlebar/borders (`WS_CAPTION`, `WS_THICKFRAME`).
   - Add a sleek, narrow vertical toolbar on the **right side** containing **only vector icons (no text labels)** with subtle hover tooltips:
     - Volume Up (`keyevent 24`)
     - Volume Down (`keyevent 25`)
     - Mute (`keyevent 164`)
     - Back (`keyevent 4`)
     - Home (`keyevent 3`)
     - Menu / Recent Apps (`keyevent 82` / `187`)
     - Power / Sleep (`keyevent 26`)
     - Install Third-Party APK (opens native `.apk` file picker via `rfd` and runs `adb install -r`)
     - Screenshot (`adb exec-out screencap -p`)
     - Settings (gear icon opening the WinTV configuration modal)

4. **Settings Modal**
   - Toggle **ADB** on/off, display current ADB address/port, and provide a quick button to open an `adb shell` console.
   - Toggle **Dev Tools** (show/hide real-time emulator stdout/stderr and filtered `logcat` viewer).
   - Network mode selector (`bridge` via TAP-Windows adapter named `WinTV-TAP` so Android TV gets its own real IP on the local network like a physical TV, or `nat` fallback).
   - Performance controls (RAM allocation, CPU cores, resolution preset).
   - Current install path display with option to relocate/reconfigure.

5. **Silent, Plug-and-Play Input & Gamepad Support**
   - Full keyboard and mouse pass-through to the Android TV view.
   - Automatic, silent hot-plug detection for **Xbox and PlayStation controllers** (both wired USB and wireless Bluetooth/dongle) using `gilrs` (or XInput/HID polling).
   - **No popups, toasts, or connection alerts.** When a controller is connected, seamlessly map D-Pad, left stick, A/Cross (Select/Enter), B/Circle (Back), Start/Options (Menu), Home/Guide (Home), and bumpers/triggers to Android TV navigation/keyevents in the background.

6. **Networking (Own Local IP)**
   - Configure the emulator backend to support bridged networking (`TAP-Windows` / `virtio-net-pci`) so WinTV can obtain its own IP address from the local router and behave like a real smart TV on the LAN (discoverable for casting, local servers, and network ADB). Provide clear automatic fallback to standard NAT if the TAP adapter is not yet present.

7. **App Icon & Branding**
   - Inside `F:\ABC_ CLAUDE PROYECTS\WinTV\icon`, there is an existing `logo.png`.
   - Automatically convert `icon\logo.png` into a multi-resolution `wintv.ico` during build (or via build script/tooling) and embed it as the executable icon via `winres`, window icon, and installer shortcut icon.
   - Include author metadata (`Ale Tellez - https://github.com/ale-ratalife`) and repository URL (`https://github.com/ale-ratalife/WinTV`) in `Cargo.toml`, Windows executable version resources, and an About section inside Settings.

8. **Release Build & Windows Installer**
   - Compile the Rust app in **release** mode (`cargo build --release`).
   - Create an **NSIS installer script** (`installer/wintv.nsi`) and build the final Windows installer executable (e.g., `target\release\WinTV-Setup.exe`) that:
     - Allows custom directory/drive selection (`Page directory`).
     - Bundles the release binary and generated `wintv.ico`.
     - Creates a **Desktop shortcut** (`WinTV`) and Start Menu shortcut using `wintv.ico`.
     - Includes proper publisher/version metadata signed by Ale Tellez (`https://github.com/ale-ratalife`).

### Execution Plan
1. Inspect `F:\ABC_ CLAUDE PROYECTS\WinTV` and verify `icon\logo.png`.
2. Scaffold the Rust workspace (`Cargo.toml`, `build.rs`, `src/` modules: `main.rs`, `config.rs`, `emulator.rs`, `adb.rs`, `gamepad.rs`, `win32_embed.rs`, `ui.rs`).
3. Implement automatic `tvOS-Launcher` provisioning/default-home setup.
4. Implement silent background gamepad polling (`gilrs`) mapped to Android TV keyevents.
5. Implement the APK sideload button using `rfd` + `adb install -r`.
6. Build `wintv.ico` from `icon\logo.png`, run `cargo build --release`, and generate the final NSIS installer executable in the release output directory.
7. Verify zero compilation errors and report the exact paths to the release binary and installer.
