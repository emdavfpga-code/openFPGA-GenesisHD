# Genesis HD for Analogue Pocket

**EmDav · GenesisHD62 · 0.6.2 experimental · 640 × 448**

[Compare and build the three Comix Zone samples](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Samples62.html) · [FPGA source and package inputs](GenesisHD62-Source.zip) · [Releases](https://github.com/emdavfpga-code/openFPGA-GenesisHD/releases)

Install the 0.6.2 core by merging Cores and Platforms from its release ZIP into the SD root. For a development installation, those two folders are also under package in the source ZIP. Keep a backup of existing files. Use your own unmodified, extracted 2 MiB USA ROM with the browser builder. No game ROM is included. The builder verifies the input and output locally.

| Sample | Art direction |
|---|---|
| [Midnight Ink](MidnightInk.ghsample) | Dark graphic novel |
| [Sunlit Ruins](SunlitRuins.ghsample) | Sunlit watercolor |
| [Deep Focus](DeepFocus.ghsample) | Cinematic depth of field |

Place the resulting **.cz3** in **Assets/genesis/common/ComixScore62/** and open it with **EmDav.GenesisHD62**. Keep that file private because it contains the game. Tap **Select** to compare views. The sewer and score fixes apply to all three packs. Both modes suppress some old pipe and water overlays. The latest fixes have simulation coverage and still need hardware confirmation.

## Pocket screenshots

Captured December 27, 2026 before the sewer and score updates. The fight frames differ slightly in timing. Click any image for the full capture.

### Title screen

| Original | Midnight Ink |
|---|---|
| [![Original](TitleOriginal.png)](TitleOriginal.png) | [![Midnight Ink](TitleMidnightInk.png)](TitleMidnightInk.png) | 

| Sunlit Ruins | Deep Focus |
|---|---|
| [![Sunlit Ruins](TitleSunlitRuins.png)](TitleSunlitRuins.png) | [![Deep Focus](TitleDeepFocus.png)](TitleDeepFocus.png) | 


### Panel 1 · The lab

| Original | Midnight Ink |
|---|---|
| [![Original](LabOriginal.png)](LabOriginal.png) | [![Midnight Ink](LabMidnightInk.png)](LabMidnightInk.png) | 

| Sunlit Ruins | Deep Focus |
|---|---|
| [![Sunlit Ruins](LabSunlitRuins.png)](LabSunlitRuins.png) | [![Deep Focus](LabDeepFocus.png)](LabDeepFocus.png) | 


### Panel 2 · Statue of Liberty

| Original | Midnight Ink |
|---|---|
| [![Original](LibertyOriginal.png)](LibertyOriginal.png) | [![Midnight Ink](LibertyMidnightInk.png)](LibertyMidnightInk.png) | 

| Sunlit Ruins | Deep Focus |
|---|---|
| [![Sunlit Ruins](LibertySunlitRuins.png)](LibertySunlitRuins.png) | [![Deep Focus](LibertyDeepFocus.png)](LibertyDeepFocus.png) | 


## Earlier release · GenesisHD5

The Studio below targets the separate 0.5.0 release. Use the builder above for the three 0.6.2 samples.

**EmDav · v0.5.0 · Experimental**

Build a graphics pack once, then change the artwork without recompiling the FPGA. Tap **Select** during play to switch between the original graphics and the HD view at 800 × 560.

[Project page](https://emdavfpga-code.github.io/openFPGA-GenesisHD/) · [Open HD Studio](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Studio.html) · [Artist guide](Guide.md)

## Install

1. Extract [GenesisHD5-Core.zip](https://github.com/emdavfpga-code/openFPGA-GenesisHD/raw/refs/heads/main/GenesisHD5-Core.zip) at the root of a Pocket card with the Genesis platform installed.
2. Open HD Studio in a desktop browser. Choose your own matching raw ROM and an artist's .ghp file. Click **Build Pocket file**.
3. Put the resulting .ghd in `Assets/genesis/common`. Choose Genesis → EmDav.GenesisHD5 and open the file.

The editor processes files locally. A .ghp contains graphics data and matching information. A .ghd contains the game and must stay private. This repository includes no games or commercial game artwork.

## Create

- Paint sprites with a 2× PNG guide and up to 16 colors per sprite bank.
- Add rain, ripples, fireflies, pulses or custom transparent PNG loops to screen regions. Restrict a region to a video plane and a palette index.
- Attach up to four particle triggers to visible sprite rows. Adjust placement, brightness and duration. Use the same core for every pack.

## Scope

This is a test release for standard linear Genesis ROMs up to 4 MiB. It does not promise compatibility with every cartridge, PAL, special chips, save states or sleep. The editor can open GHP1 packs. GHP2 effects require GenesisHD5. Identical sprite rows share artwork. Background regions are screen-relative and can appear in multiple stages. Physical Pocket testing is pending.

[FPGA source, build notes and synthetic tests](GenesisHD5-Source.zip) · [Offline editor](Studio.html) · [Report a problem](https://github.com/emdavfpga-code/openFPGA-GenesisHD/issues)

Based on the [OpenGateware Genesis port](https://github.com/opengateware/openFPGA-Genesis) and fpgagen. See [credits](CREDITS.txt) and the component notices in the source archive. This independent project is unaffiliated with Sega or Analogue.
