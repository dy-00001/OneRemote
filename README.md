# One Remote – Fire TV + XIDU projector in one phone app

One Android app that replaces both remotes. It talks to the Fire TV stick **and** the
projector over Wi-Fi using ADB (the same debugging channel Android TV devices already have),
so no extra hardware is needed.

## What it does
- **▶ WATCH FIRE TV** – one tap: wakes the projector, switches it to HDMI, wakes the Fire TV and goes Home.
- Power buttons for each device, an HDMI/source button.
- D-pad / OK / Back / Home / Menu – a toggle chooses whether they drive the Fire TV or the projector menus.
- Play/Pause, rewind, fast-forward (Fire TV). Hold arrows/volume/seek to repeat.
- Volume and mute (projector speaker by default; switchable in Setup).
- Netflix / YouTube / Disney+ shortcuts and a text box to type into Fire TV search fields.

## Build the APK

### Option A – GitHub (no PC needed, works from a phone browser)
1. Create a free GitHub account and a new repository.
2. Upload every file in this folder (keep the folder structure, including `.github/workflows`).
3. Open the **Actions** tab → *Build APK* → wait ~5 min for the green tick.
4. Open the run → download **OneRemote-apk** (a zip) → unzip → install `app-release.apk`
   (allow “Install unknown apps” for your browser/file manager when asked).

### Option B – Android Studio (PC)
File → Open → this folder → Build → Build APK(s). APK lands in `app/build/outputs/apk/`.

### Option C – on the phone (AndroidIDE / Code Studio-type apps)
Open this folder as a Gradle project and run `assembleRelease`.

## First-time setup (5 minutes, once)
Phone, Fire TV and projector must be on the **same Wi-Fi**.

**Fire TV**
1. Settings → My Fire TV → About → click the device name 7× (unlocks Developer Options).
2. Settings → My Fire TV → Developer Options → **ADB Debugging ON**.
3. Settings → My Fire TV → About → Network → note the **IP address**.

**Projector** (its own Android menu)
1. Connect it to Wi-Fi.
2. Settings → About → tap **Build number** 7×.
3. Developer options → **USB debugging / ADB debugging ON** (and *Network ADB* if present).
4. Note its **IP address** (Settings → Network).

Then open One Remote → ⚙ Setup → enter both IPs → **Save & test**.
An “Allow USB debugging?” box appears on the big screen for each device the first time –
tick **Always allow** and press OK with the old remote. After that the old remotes can go in a drawer.

Tip: give both devices a fixed IP (DHCP reservation) in your router so the IPs never change.

## If “HDMI” doesn't switch the projector
Projectors differ. In ⚙ Setup change the *switch to HDMI* command to one of:
- `input keyevent 243` – HDMI 1 (default)
- `input keyevent 244` – HDMI 2
- `input keyevent 178` – opens the source menu (then pick with the arrows, target = Projector)

## Limits
- ADB can't turn on a device that is fully powered off (Wi-Fi off). From standby it usually works.
- If the projector has no Developer/ADB option, only the Fire TV part works – see the chat notes for alternatives (HDMI-CEC / IR).
