# NiceAppraisal

**NiceAppraisal** is a native macOS appraisal assistant built for **Fisch** on Roblox. It reads appraisal outcomes on screen using Apple's Vision framework, supports both **NPC Dialogue** and **Appraise Anywhere** workflows, and automatically stops or alerts you when a target mutation appears.

---

## Features

- **Real-Time Appraisal OCR:** Reads the `Appraised` and `Mutation Changed` lines on screen with multi-pass preprocessing, color verification, and fuzzy name matching across mutations and attributes (*Shiny*, *Sparkling*, and *Big/Giant*).
- **NPC & Appraise Anywhere Modes:** Switch seamlessly between **NPC Dialogue** mode (clicking the appraisal prompt/confirm area in dialogue) and **Appraise Anywhere** mode (triggering appraisal with confirm and `Enter`).
- **Customizable Regions & Coordinates:** Set the OCR capture region, hotbar fish slot box, NPC dialogue click area, and **Appraise Anywhere** button coordinates directly from the app.
- **Target Mutation Filtering:** Search, check, or uncheck mutations and attributes, view multipliers and pool odds, and reload custom mutation lists at any time.
- **Global Hotkeys:** Start or stop the macro and configure your fish box using customizable hotkeys (`F3` and `F4` by default).
- **Dark Mutation Safeguard:** Pauses and notifies you if a mutation changes into dark text on a dark background that cannot be reliably read, letting you inspect your fish before resuming.

---

## Getting Started

1. Download the latest **NiceAppraisal** `.dmg` release from the **Releases** page.
2. Open the `.dmg` and drag **NiceAppraisal** into your **Applications** folder.
3. Launch **NiceAppraisal** from **Applications**.

---

## macOS Permissions

Because **NiceAppraisal** reads screen text and sends clicks/keystrokes to Roblox, macOS will ask for permission the first time those features are used:

- **Screen Recording:** Required so **NiceAppraisal** can capture your selected OCR region and read appraisal text.
- **Accessibility:** Required for global hotkeys and automated clicks/key presses.

If you change or re-enable permissions, go to **System Settings → Privacy & Security** under **Screen Recording** and **Accessibility**, toggle **NiceAppraisal**, and restart the app if prompted.

---

## How to Use

1. **Select Target Mutations:** Check the mutations or attributes you want to roll for in the **Target Mutations** list (use the search bar or **Check All** / **Uncheck** as needed).
2. **Choose Your Mode:** Toggle **Appraise Anywhere** on or off in the sidebar depending on whether you are appraising anywhere or talking to an NPC.
3. **Set Regions & Coordinates:**
   - Set the **OCR Box** over the appraisal result text (`Appraised` / `Mutation Changed`).
   - Set the **Fish Box** (`F4` by default) over your target fish slot in the hotbar.
   - Configure your **Appraise Anywhere** coordinates or **NPC Dialogue** click area as needed.
4. **Start & Stop:** Press your Start/Stop hotkey (`F3` by default) or use the app controls while in-game. **NiceAppraisal** stops automatically when a selected mutation is found.

---

## Credits & Disclaimer

- Based on the **Auto Appraisal v1.1** workflow by **Yato** and **Lolzzn**, adapted for macOS using Apple's **Vision** framework.
- Provided as-is without warranty. Automating gameplay may be subject to game rules; use at your own risk.
