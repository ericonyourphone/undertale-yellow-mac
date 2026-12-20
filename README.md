# Undertale Yellow — Mac Edition

A macOS wrapper for **Undertale Yellow** v1.1, the free fan-made prequel to Undertale by [Team Mago](https://www.reddit.com/r/Undertale/comments/18hbl1q/undertale_yellow_is_out/).

This bundles the Windows game with [Wine](https://www.winehq.org/) and [DXVK](https://github.com/Gcenx/DXVK-macOS) into a self-contained Mac app — no extra software needed. Launches in fullscreen.

## Download

Go to the [**Releases**](../../releases) page and download `Undertale-Yellow-Mac.zip`.

## Setup

1. **Unzip** the download (double-click the `.zip`).
2. **Drag** `Undertale Yellow.app` into your Applications folder (or anywhere you like).
3. **First launch:** macOS will block the app because it isn't signed by Apple. To allow it:
   - Try to open the app — you'll get a warning.
   - Open **System Settings → Privacy & Security**.
   - Scroll down and click **"Open Anyway"** next to the Undertale Yellow message.
   - Confirm when prompted. After this, it opens normally every time.
4. **First run** takes about a minute while Wine sets up. You'll see a notification. After that, launches are fast.

## Requirements

- **macOS 11 (Big Sur) or later** on an Apple Silicon (M1/M2/M3/M4) or Intel Mac.
- **Rosetta 2** on Apple Silicon — if it's not installed, the app will offer to install it for you.

## Save Files

Your saves are stored at:
```
~/Library/Application Support/Undertale Yellow Mac/wineprefix/drive_c/users/<your username>/AppData/Local/Undertale_Yellow/
```

## Troubleshooting

If something goes wrong, check the log at:
```
~/Library/Application Support/Undertale Yellow Mac/launcher.log
```

## How It Works

macOS only supports OpenGL 4.1, but the game's DirectX 11 renderer needs OpenGL 4.3+ under Wine's default translation layer (wined3d). This causes a black screen with audio still playing.

The fix: [DXVK-macOS](https://github.com/Gcenx/DXVK-macOS) translates DirectX 11 → Vulkan, and Wine's bundled [MoltenVK](https://github.com/KhronosGroup/MoltenVK) translates Vulkan → Metal. This bypasses OpenGL entirely and renders correctly on Apple Silicon and Intel Macs.

## Credits

- **Undertale Yellow** by [Team Mago](https://gamejolt.com/games/UndertaleYellow/136925) — a free fan game.
- **Wine 11.0** by [WineHQ](https://www.winehq.org/) — macOS builds by [Gcenx](https://github.com/Gcenx/wine-builds).
- **DXVK-macOS** v1.10.3 by [Gcenx](https://github.com/Gcenx/DXVK-macOS) — D3D11-to-Vulkan translation for macOS.
- Mac wrapper assembled with [Claude Code](https://claude.com/claude-code).
