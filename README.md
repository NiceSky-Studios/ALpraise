# NiceAppraisal

**NiceAppraisal** is a native macOS appraisal assistant built for **Fisch** on Roblox. It reads appraisal outcomes on screen using Apple's Vision framework, supports **NPC Dialogue**, **Appraise Anywhere**, and **Treasure Appraise** workflows, and automatically stops or alerts you when a target mutation or size appears.

---

## Features

- **Real-Time Appraisal OCR:** Reads the `Appraised` and `Mutation Changed` lines on screen with multi-pass preprocessing, contrast/inversion fallbacks, color verification, and fuzzy name matching across mutations and attributes (*Shiny*, *Sparkling*, *Alpha*, and *Big/Giant/Small/Tiny*).
- **NPC, Appraise Anywhere & Treasure Appraise Modes:** Switch between **NPC Dialogue** mode (clicking the appraisal prompt/confirm area in dialogue), **Appraise Anywhere** mode (triggering appraisal with confirm and `Enter`), and **Treasure Appraise** mode (clicking grid slots sequentially from top-to-bottom without skipping, checking **Giant / Big / Small / Tiny** sizes, and clicking **Reappraise** when needed).
- **Customizable Regions, Coordinates & Live Snapshot:** Set the OCR capture region, hotbar fish slot box, NPC dialogue click area, **Appraise Anywhere** button coordinates, and **Treasure Appraise** grid/size/Reappraise targets directly from the app, complete with on-screen box highlights and a **Live Region Snapshot** preview.
- **Target Mutation & Size Filtering:** Search, filter by category, check or uncheck mutations and attributes, use quick presets (`4x+ Only`, `Select All`, `Clear`), and select target sizes for Treasure Appraise.
- **Status HUD & Bottom Navigation:** Monitor live `ACTIVE` / `IDLE` state, current status text, cycle count, active target count, configured region count, latest match, and version (`v1.4.1`) from a dedicated status HUD and bottom bar.
- **Global Hotkeys & Speed Presets:** Start or stop the macro (`F3`) and pick your fish box (`F4`), and switch between **Turbo**, **Fast**, and **Safe** timing presets.
- **Configurable Sounds, Safeguards & Config Backup:** Pick custom alert sounds (`Glass`, `Ping`, `Hero`, `Basso`, `Pop`, or `None`) for found targets and pauses/limits, enable dark-mutation pause protection, cycle limits, or auto-pause when Roblox is unfocused, export/import JSON configs, and check for updates in-app.

---

## Getting Started

1. Download the latest **NiceAppraisal** `.dmg` release.
2. Open the `.dmg` and drag **NiceAppraisal** into your **Applications** folder.
3. Launch **NiceAppraisal** from **Applications**.

---

## macOS Permissions

Because **NiceAppraisal** reads screen text and sends clicks/keystrokes to Roblox, macOS will ask for permission the first time those features are used:

- **Screen Recording:** Required so **NiceAppraisal** can capture your selected OCR region, render region snapshots, and read appraisal text.
- **Accessibility:** Required for global hotkeys and automated clicks/key presses.

If you change or re-enable permissions, go to **System Settings → Privacy & Security** under **Screen Recording** and **Accessibility**, toggle **NiceAppraisal**, and restart the app if prompted.

---

## How to Use

1. **Select Target Mutations or Sizes:** Check the mutations or attributes you want to roll for in the **Mutations** tab (use the search bar, category filter, or **4x+ Only** / **Select All** / **Clear** as needed), or choose your target sizes in **Regions & Setup** when using **Treasure Appraise**.
2. **Choose Your Mode & Speed:** Pick **NPC Dialogue**, **Appraise Anywhere**, or **Treasure Appraise** in **Regions & Setup**, and select **Turbo**, **Fast**, or **Safe** speed in the top bar.
3. **Set Regions & Coordinates:**
   - Set the **OCR Box** over the appraisal result text (`Appraised` / `Mutation Changed`).
   - Set the **Fish Box** (`F4` by default) over your target fish slot in the hotbar.
   - Configure your **NPC Dialogue** box, **Appraise Anywhere** coordinates (Appraise, Confirm, Cancel), or **Treasure Appraise** grid, **Reappraise** button, and **Size OCR** box as needed.
   - Use **Show Boxes**, **Test OCR**, or **Snap** in **Live Region Snapshot** to verify framing before starting.
4. **Start & Stop:** Press **F3** (or click **Start**) while in-game. **NiceAppraisal** stops automatically when a selected mutation or size is found, and plays your configured alert sound.

---

## Credits & Disclaimer

- Based on the **Auto Appraisal v1.1** workflow by **Yato** and **Lolzzn**, adapted for macOS using Apple's **Vision** framework.
- Provided as-is without warranty. Automating gameplay may be subject to game rules; use at your own risk.
