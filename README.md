# Genesis HD for Analogue Pocket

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
