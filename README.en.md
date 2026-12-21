> [!WARNING]
> **EXPERIMENTAL MODEL.** An impact can tear the bumper mounts out of the chassis. Use at your own risk.

![MJX 20208 front bumper · PLA](media/hero.png)

# MJX 20208 · Front bumper with LED mount

[Русский](README.md) · **[Launch 3D viewer](https://jekeam.github.io/mjx-20208-bumper/)** · [Download v2.16](https://github.com/jekeam/mjx-20208-bumper/releases/tag/v2.16) · [Rotate the STL](PLA/P2011B_v2_16_PLA.stl) · [License](LICENSE.md)

This replacement for the P2011B bumper was modelled from measurements of a broken part. Reuse the original LED board, diffuser and hardware.

**PLA v2.16** · The front opening now measures 30.27 mm for the 30.07 mm diffuser. The clip recesses and cable exit behind the lip are unchanged. Physical fit is unverified. Print the [fit sample](PLA/A1_V2_16_PLA_Fit_Support.3mf) first and avoid forcing the clips. Photos and stills show the earlier version.

<p align="center"><img src="media/turntable.gif" width="68%" alt="PLA turntable"><img src="media/installed.png" width="28%" alt="Prototype mounted on the chassis"></p>

The animation shows the v2.15 mesh. The prototype fit photo was sharpened with AI. Refer to the CAD files for dimensions.

## Print in PLA

Open the [3MF](PLA/A1_V2_16_PLA_Support.3mf) as a project in Bambu Studio. Keep the sideways orientation and select your spool profile. The [STL](PLA/P2011B_v2_16_PLA.stl) is in assembly coordinates in millimetres. In [OpenSCAD](PLA/P2011B_v2_16_PLA.scad), set `part=1` for the light housing, `part=2` for a mount test or `part=0` for the full assembly.

| Printer | Layer | Walls | Top / bottom | Infill | Support | Brim |
| --- | --- | --- | --- | --- | --- | --- |
| A1 · 0.4 mm · textured PEI | 0.20 mm | 2 · Arachne | 3 / 3 | 10% gyroid | Tree · 40° · plate only | 9 mm |

Estimated use is 8.48 g and about one hour. The 1.2 mm shield has five shallow 0.2 mm ribs and matching inner grooves. Cold weather behaviour and failure order under impact are unverified.

## Fit the light

[Download the interactive assembly](https://github.com/jekeam/mjx-20208-bumper/releases/download/v2.16/viewer.html) and open it locally in a WebGL browser. Drag the slider for an exploded view. The board and diffuser are schematic.

<p align="center"><img src="media/PLA-side.png" width="49%" alt="PLA · CAD render"><img src="media/PLA-rear.png" width="49%" alt="LED mount · CAD render"></p>

1. Clear the support material from the sockets and the 9.1 × 4.8 mm window.
2. Feed the plug through the window first. Route the wire sideways behind the wall, leaving slack near the solder joint.
3. Seat the 26.57 mm board and clip in the 30.07 mm diffuser. Check that the clips clear the board and the leads move freely.
4. Test fit without forcing the screws. Overall width is 64.85 mm. The centre pitch is 12 mm with 2.10 mm recesses. The outer socket pitch is estimated at 25.8 mm with 1.60 mm recesses.

**Personal use only.** [No sales of files or physical prints.](LICENSE.md)
