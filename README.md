# GenesisHD62 · Universal HD core for Analogue Pocket

**Create and share HD packs for any Sega Genesis game.** Install the core once. Each game uses its own pack, so artists can redraw sprites, animate backgrounds and add particle effects without recompiling the FPGA. Tap **Select** during play to compare the original graphics with the HD version.

[Download the core · v0.6.2](https://github.com/emdavfpga-code/openFPGA-GenesisHD/releases/download/v0.6.2/EmDav.GenesisHD62_0.6.2_2026-12-28.zip) · [Open HD Studio](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Studio.html) · [Artist guide](Guide.md) · [Project website](https://emdavfpga-code.github.io/openFPGA-GenesisHD/)

**Comix Zone is one example.** You can [compare three styles](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Samples62.html) or start with a different game in HD Studio.

## Play or create a pack

1. Back up your microSD card. Extract the [release ZIP](https://github.com/emdavfpga-code/openFPGA-GenesisHD/releases/tag/v0.6.2) to the card root, merging the **Cores** and **Platforms** folders.
2. Open [HD Studio](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Studio.html) and select your own unmodified Genesis ROM. Choose **Use a pack** for a matching `.ghp` file or **Create a pack** to make your own.
3. Choose **Build Pocket file**. Copy the resulting `.ghd` to `Assets/genesis/common/` on the card.
4. On Pocket, open **Genesis → EmDav.GenesisHD62**, select the file and tap **Select** to switch views at 640 × 448.

The browser processes files locally. Share only authorized artwork in your `.ghp` pack. Keep built `.ghd` and `.cz3` files private because they contain the game. No ROMs are included.

### Compatibility

This experimental release supports game-specific artwork through a common pack format. HD Studio accepts standard linear ROMs up to 4 MiB. Each pack needs the matching ROM revision. Compatibility varies, especially with PAL titles and special cartridge hardware. Identical sprite rows can share replacements, and screen-relative effects may recur across stages.

## Example project · Comix Zone

These three packs demonstrate different art directions on the same core. For this example, open the [Comix Zone sample builder](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Samples62.html) with a downloaded `.ghsample` and your own extracted 2 MiB Comix Zone (USA) ROM. The sample builder checks both input and output locally.

| Sample | Art direction |
|---|---|
| [Midnight Ink](MidnightInk.ghsample) | Dark graphic novel |
| [Sunlit Ruins](SunlitRuins.ghsample) | Sunlit watercolor |
| [Deep Focus](DeepFocus.ghsample) | Cinematic depth of field |

Place the resulting **.cz3** in **Assets/genesis/common/ComixScore62/** and open it with **EmDav.GenesisHD62**. Keep that file private because it contains the game. Tap **Select** to compare views. The sewer and score fixes apply to all three packs. Both modes suppress some old pipe and water overlays. The latest fixes have simulation coverage and still need hardware confirmation.

## Comix Zone · Pocket screenshots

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

## Source and earlier releases

[GenesisHD62 source and package inputs](GenesisHD62-Source.zip) · [Release notes](https://github.com/emdavfpga-code/openFPGA-GenesisHD/releases/tag/v0.6.2) · [Report a problem](https://github.com/emdavfpga-code/openFPGA-GenesisHD/issues)

The earlier **GenesisHD5 v0.5.0** build targets 800 × 560. [Legacy core](GenesisHD5-Core.zip) · [Legacy source and tests](GenesisHD5-Source.zip)

Based on the [OpenGateware Genesis port](https://github.com/opengateware/openFPGA-Genesis) and fpgagen. See [credits](CREDITS.txt) and the component notices in the source archive. This independent project is unaffiliated with Sega or Analogue.
