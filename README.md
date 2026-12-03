# ALpraise (macOS)

Native macOS appraisal macro for **Fisch** on Roblox (`v1.0.0`), built with SwiftUI, Vision OCR, CoreGraphics input events, and Carbon global hotkeys.

## Modes
- **NPC Dialogue**: Equips slot 2, presses `E` near the Appraiser NPC, selects the fish slot, detects yellow price text in the NPC dialogue region, and confirms appraisal.
- **Gamepass**: Uses configured Appraise, Confirm, and Cancel screen coordinates along with slot 2 selection and Return/click confirmation.
- **Treasure Appraise**: Scans a configurable grid (default `3×7`), reads size multipliers via Vision OCR (`≤ 0.50x` redoes the slot, matching target sizes such as `Giant` stop the macro, and passes without `Giant` click **Reappraise** when required).

## Setup & Permissions
1. Build and package with `./build.sh` to generate `build/ALpraise.app` and `ALpraise-macOS.dmg`.
2. Drag **ALpraise.app** into `/Applications` and launch it.
3. Grant **Screen Recording** and **Accessibility** permissions in **System Settings → Privacy & Security**, then click **Refresh / Request** if needed.
4. Open **Regions** to capture your OCR box, fish slot, NPC dialogue box (or Gamepass/Treasure coordinates), and open **Mutations** to pick target mutations, sizes, or attributes.

## Default Hotkeys
- **Start / Stop**: `F3`
- **Fish Slot**: `F4`
- **Test Scan**: `F5`

All hotkeys can be rebound in **Tuning** (`ESC` cancels capture).

## Configuration & Updates
- Preferences, regions, hotkeys, and selected targets are saved to `~/Library/Application Support/ALpraise/config.json` and can be exported/imported as JSON.
- Update checks query `https://api.github.com/repos/NiceSky-Studios/ALpraise/releases/latest` and can download/install `.dmg` or `.zip` releases from `NiceSky-Studios/ALpraise`.
