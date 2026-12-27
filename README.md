# GoodFutureDS

A dual-screen port of **Sonic CD (2011)** for the **Anbernic RG DS** (running BananaOS / PortMaster), built on top of the RSDKv3 Decompilation.

> **Note:** No copyrighted game assets are included in this release. You must provide your own legally obtained `Data.rsdk` file.

---

## How to Get `Data.rsdk`

You need a `Data.rsdk` file from a legally owned copy of **Sonic CD (2011)**:

* **PC (Steam):** If you own the delisted 2011 Steam release, copy `Data.rsdk` directly from your Steam installation folder (`.../steamapps/common/Sonic CD/`). You can also copy the `videos` folder if you want to try the intro/ending cutscenes (untested).
* **Android (Google Play):** Extract the APK from your device (it is a standard `.zip` archive) and grab `assets/Data.rsdk` (or `Data.rsdk.xmf` renamed to `Data.rsdk`, depending on the version).
* **iOS:** Extract `Data.rsdk` from your decrypted `.ipa` archive.
* **Sonic Origins:** *Not recommended out of the box*—Origins uses a newer RSDKv5U data format that requires extra extraction/conversion steps to work with RSDKv3.

### Installation

1. Extract `GoodFutureDS.zip` to your PortMaster `ports` directory.
2. Copy your `Data.rsdk` (and optionally the `videos` folder) into the `GoodFutureDS` folder next to the executable.
3. Launch **GoodFutureDS** from PortMaster.

---

## What Works

* **Dual-Screen Standard Stages:** Full 320×480 vertical gameplay spanning both 4:3 panels with dynamic vertical camera panning.
* **Proper Sprite & Tile Layering:** Loops, shields, foreground tiles, and Sonic all render in their intended order with no vanishing or flicker.
* **Dual-Screen Special Stages:** Sky, horizon, and HUD (`UFO / TIME / RINGS`) fill the top screen; the Mode 7 track, Sonic, UFOs, and shadows render together on the bottom screen.
* **Full Playthrough:** Beatable from start to finish (including Time Stones).

---

## Known Issues / Jank

* **Main Menu & Pause Menu:** Designed for a single 240p screen, so menu layouts and overlays can look off or span awkwardly across the split.
* **Hinge Gap:** The vertical hinge-gap offset in standard stages is slightly too small for the RG DS's physical bezel, so tall objects/terrain crossing between screens may look slightly compressed across the gap.
* **Time Warp Ghosting:** During Past/Future Time Travel transitions, the bottom screen still shows white/sprite-trail ghosting beneath the 240p warp tunnel. Purely cosmetic—gameplay resumes normally once the warp finishes.
* **Intro & Ending Videos (Untested):** Cutscene playback hasn't been tested on hardware yet, so no guarantees that *Sonic Boom* will keep you running faster.

---

## Credits

* **Sonic CD** — SEGA & Sonic Team
* **Retro Engine (RSDKv3) & Sonic CD (2011 Remaster)** — Christian "Taxman" Whitehead
* **RSDKv3 Decompilation** — Rubberduckycooly, RMGRich, and the [RSDKModding](https://github.com/RSDKModding/RSDKv3-Decompilation) contributors
* **GoodFutureDS Dual-Screen Port** — u/angruss (WillowWillOwe)
* **SDL2, PortMaster, & BananaOS** — Respective maintainers and the RG DS community
