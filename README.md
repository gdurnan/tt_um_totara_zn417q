![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg)

# ZN417Q-style AM receiver with differential tap (SKY130, 1x2 analog tile)

The ZN416-style TRF AM receiver (tank, three gain stages, detector, AGC) with its earpiece amplifier replaced by a
differential tap before the detector: TAP (ua[4]) is the carrier from the third stage, inverted, and TAPN (ua[5]) is
TAP inverted again, for an external I/Q (quadrature) mixer. 14 MOSFETs, two 5 pF MiM capacitors and 11 poly resistors,
laid out and routed with tōtara. It passes Magic's DRC, LVS (netgen), the antenna check and Tiny Tapeout's precheck.
Placed by tōtara's explorer (12 annealed seeds, seed 2 kept, keep-apart rules inferred from the gain stages): the weighted coupling
between stages is 4.5 times lower than the first, hand placement, with the same gain and bandwidth in every corner.
After layout, with Tiny Tapeout's pin path, TAP and TAPN are within 0.7 dB and 178.3-179.5 degrees of each other at
1 MHz in every corner from -40 to 125 C. What to connect to each pin is in [docs/info.md](docs/info.md).

## With tōtara

- **Open it:** File > Tiny Tapeout > Open Example > ZN417Q-style AM receiver with differential tap (or Open Project and choose this folder), or
  `java -jar app/totara.jar --tt-edit examples/tinytapeout/tt_um_totara_zn417q`
- **See it in 3D:** the editor's **3D** button (Build > View the Tile in 3D, Ctrl+3), or File > Tiny Tapeout >
  View Tile in 3D.
- **Check it:** `--tt-check`, `--tt-drc`, `--tt-lvs`, `--tt-antenna`, `--tt-precheck` on this folder.
- **Make it again from the schematic:** `sh examples/tinytapeout/make-zn417q.sh app/totara.jar
  examples/tinytapeout/ZN417Q-style-AM-Receiver-with-Differential-Tap.schematic.json work/tt_um_totara_zn417q [jyakumi.jar]`
- **Step by step:** `documentation/zn417q.pdf` (what is different) and `documentation/zn416.pdf` (every step).

| Folder | What is in it |
|---|---|
| `info.yaml`, `src/project.v`, `gds/`, `lef/`, `docs/`, `.github/` | the Tiny Tapeout project (what is submitted) |
| `src/tt_um_totara_zn417q.json` | the schematic the layout is checked against |
| `totara-tt.json` | tōtara's description of the tile: devices, wires, vias |
| `layout/` | the core as Magic drew it; `layout/magic/` the extracted netlists and the LVS report |
| `simulation/after layout (C, pins)` | the 20 ms AM transient after layout, with Tiny Tapeout's pin path |
| `simulation/after layout (RC, pins), DC` | the operating point with the wiring's resistance too |
| `simulation/corners, small signal (C, pins)` | TAP and TAPN at every corner and -40, 27, 125 C |

To submit it: copy this folder out, rename the top module to one of your own (`tt_um_yourname_...` in `info.yaml`),
and follow `documentation/tapeout.pdf`.

# Tiny Tapeout Analog Project Template

- [Read the documentation for project](docs/info.md)

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital designs manufactured on a real chip.

To learn more and get started, visit https://tinytapeout.com.

## Analog projects

For specifications and instructions, see the [analog specs page](https://tinytapeout.com/specs/analog/).

## Enable GitHub actions to build the results page

- [Enabling GitHub Pages](https://tinytapeout.com/faq/#my-github-action-is-failing-on-the-pages-part)

## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Learn how semiconductors work](https://tinytapeout.com/siliwiz/)
- [Join the community](https://tinytapeout.com/discord)

## What next?

- [Submit your design to the next shuttle](https://app.tinytapeout.com/).
- Edit [this README](README.md) and explain your design, how it works, and how to test it.
- Share your project on your social network of choice:
  - LinkedIn [#tinytapeout](https://www.linkedin.com/search/results/content/?keywords=%23tinytapeout) [@TinyTapeout](https://www.linkedin.com/company/100708654/)
  - Mastodon [#tinytapeout](https://chaos.social/tags/tinytapeout) [@matthewvenn](https://chaos.social/@matthewvenn)
  - X (formerly Twitter) [#tinytapeout](https://twitter.com/hashtag/tinytapeout) [@tinytapeout](https://twitter.com/tinytapeout)
  - Bluesky [@tinytapeout.com](https://bsky.app/profile/tinytapeout.com)
