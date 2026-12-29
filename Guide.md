# Genesis HD Studio • artist guide

GenesisHD62 is a universal HD core for Analogue Pocket. Use [HD Studio](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Studio.html) to make a pack for any Sega Genesis game without recompiling the core. Each pack matches a specific ROM revision. The tool accepts standard linear ROMs up to 4 MiB. Compatibility varies.

The [Comix Zone samples](https://emdavfpga-code.github.io/openFPGA-GenesisHD/Samples62.html) are an example with their own builder. For your own game, start here.

## Try an effect without drawing a sprite

1. Select a raw .md, .bin or .gen file up to 4 MiB. Choose **Create a pack**. Skip the tile guide.
2. Under **Animated backgrounds**, choose Ripples. Set plane B, leave the index at −1, and drag across the lower part of the preview. Click **Add layer**.
3. Save the artist pack. Then build a Pocket file and copy it into Assets/genesis/common. Run EmDav.GenesisHD62. Tap Select to compare both views. If the water is on another plane, try Either plane.
4. To revise it, choose the same ROM, load the .ghp under **Use a pack** and click **Edit pack**. Remove or add effects and export again.

## PNG animation and filtering

The preview represents 320 × 224 native screen coordinates. One loop contains 16 steps. At 60 Hz, four refreshes per step give about 15 steps per second. All layers use one period. Use 1, 2, 4, 8 or 16 PNG frames with identical dimensions. Number the files in playback order. Alpha below 128 passes through the game. Other pixels replace the selected background. For a four-frame animation, the sequence repeats four times per loop.

Set X and Y for the top-left corner. The PNG dimensions set the rectangle size. It must fit inside the screen. A layer is applied to the visible background plane after sprite priority. The last nontransparent write wins before filtering. Avoid overlapping masks unless you want that behavior. The preview illustrates motion without emulating the game.

Plane A includes the window. B targets the second background. Either excludes the backdrop. The optional color index is the original palette address from 0 to 63, calculated as 16 times the palette bank plus the nibble. Screen masks do not follow the camera or know the stage. Limit areas and filter indices to reduce unwanted effects elsewhere.

## Sprite guide

For uncompressed tiles enter a decimal byte offset into the ROM. For compressed graphics capture a raw VDP VRAM dump while the pose is visible. Use your emulator's sprite viewer to find the pattern number and bank. Select the dump and enter 32 times the pattern number as the offset. Try Swap pairs if needed. Choose a tile count and render the guide. Tiles appear in memory order, 16 tiles across. A hardware sprite can be stored column-first.

Export the grayscale guide. Paint the PNG at its existing dimensions. Each source pixel occupies a 2 × 2 block. Fill all four subpixels for a change. Leave other areas unchanged or transparent. Import the PNG and click **Add edits**. Repeat for more poses and banks. One original row, source column and bank identify a replacement everywhere. The original sprite mask is preserved. The tool reports lookup conflicts and keeps the first entry if you accept. Save editable PNGs separately.

## Particle triggers

Click a visible pixel in the rendered guide near a foot, fist or other emitter position. Set its actual sprite bank. The guide supplies the eight-index row and zero-based column. You can also enter them manually. Use a distinctive row. Shared rows trigger on any matching sprite, including objects and interface elements.

Choose dust, sparks, embers or fragments. The offset is in native pixels and follows tile flips. Lifetime is 1–16 refreshes, brightness 1–7. A burst starts on the following frame at the first visible match. Repeat allows another burst after the lifetime if the pose persists. Up to four independent triggers are available. Bursts brighten background pixels and stay behind sprites. They respond to visible poses, including missed attacks. They do not read game physics.

## Safety and testing

The .ghp is tied to a ROM revision by SHA-256. Only share artwork and matching data you may distribute. Never attach ROMs, VRAM dumps, .ghd files or private captures to public issues. Report the game revision, core version, plane, trigger settings and the steps needed to reproduce the issue.
