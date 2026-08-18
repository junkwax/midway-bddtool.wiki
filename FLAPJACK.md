# FLAPJACK

[Home](Home) › [Stage Catalog](Stage-Catalog) › FLAPJACK

**Contents:** [Download](#download) · [Video](#video) · [Arena](#arena) · [Animated Arena](#animated-arena) · [Props](#props) · [How to enable](#how-to-enable) · [Budget](#budget)

## Credits

| | |
|---|---|
| **Author** | _unattributed_ |
| **Stage name** | `FLAPJACK` |
| **Tested in MAME** | not reported |
| **Use** | Free to use in MK2 builds |

## Download

- [`FLAPJACK.BDB`](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/FLAPJACK.BDB) — blocks, modules and palettes
- [`FLAPJACK.BDD`](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/FLAPJACK.BDD) — the image data

The two together are the stage. See [How to enable](#how-to-enable)
for where they go.

---

## Video

The camera panning the full width of the stage and back, every frame at
full size — the smoothest look at this stage: [`scroll.mp4`](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/scroll.mp4)

### Youtube - https://www.youtube.com/watch?v=YC4toD8oSP8
[![MK2 Waffle House](http://img.youtube.com/vi/YC4toD8oSP8/0.jpg)](http://www.youtube.com/watch?v=YC4toD8oSP8 "MK2 Waffle House Stage")

## Arena

The whole stage, all planes flattened:

![arena layout](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/arena_layout.png)

In-game framing (400×254) at the stage's start camera:

![arena in game](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/arena_game.png)

## Animated Arena

The same pan with the real per-plane parallax, at reduced size and frame rate
so it stays a reasonable download — see [Video](#video) for the full-size, every-frame version:

![scrolling](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/scroll.gif)

## Props

Every image in the BDD (104), at native size. Index 0 is transparent.

| | Image | Size | Palette |
|---|---:|---:|---:|
| ![1](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/000_01.png) | `0x01` | 360×20 | 6 |
| ![9](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/001_09.png) | `0x09` | 36×28 | 11 |
| ![11](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/002_0B.png) | `0x0B` | 39×50 | 11 |
| ![12](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/003_0C.png) | `0x0C` | 24×18 | 12 |
| ![27](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/004_1B.png) | `0x1B` | 16×20 | 10 |
| ![28](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/005_1C.png) | `0x1C` | 16×31 | 10 |
| ![29](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/006_1D.png) | `0x1D` | 16×43 | 10 |
| ![30](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/007_1E.png) | `0x1E` | 16×53 | 10 |
| ![31](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/008_1F.png) | `0x1F` | 2×49 | 10 |
| ![83](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/009_53.png) | `0x53` | 391×50 | 5 |
| ![84](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/010_54.png) | `0x54` | 391×21 | 5 |
| ![88](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/011_58.png) | `0x58` | 96×81 | 7 |
| ![93](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/012_5D.png) | `0x5D` | 69×74 | 1 |
| ![94](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/013_5E.png) | `0x5E` | 71×74 | 2 |
| ![95](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/014_5F.png) | `0x5F` | 57×74 | 3 |
| ![96](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/015_60.png) | `0x60` | 70×74 | 4 |
| ![98](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/016_62.png) | `0x62` | 3×2 | 12 |
| ![110](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/017_6E.png) | `0x6E` | 79×70 | 8 |
| ![111](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/018_6F.png) | `0x6F` | 40×39 | 6 |
| ![102](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/019_66.png) | `0x66` | 40×39 | 6 |
| ![103](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/020_67.png) | `0x67` | 40×40 | 6 |
| ![104](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/021_68.png) | `0x68` | 40×41 | 6 |
| ![105](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/022_69.png) | `0x69` | 40×42 | 6 |
| ![106](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/023_6A.png) | `0x6A` | 40×43 | 6 |
| ![112](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/024_70.png) | `0x70` | 40×43 | 6 |
| ![108](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/025_6C.png) | `0x6C` | 40×43 | 6 |
| ![113](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/026_71.png) | `0x71` | 40×44 | 6 |
| ![114](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/027_72.png) | `0x72` | 40×49 | 6 |
| ![115](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/028_73.png) | `0x73` | 40×49 | 6 |
| ![116](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/029_74.png) | `0x74` | 40×48 | 6 |
| ![117](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/030_75.png) | `0x75` | 40×48 | 6 |
| ![118](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/031_76.png) | `0x76` | 40×48 | 6 |
| ![119](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/032_77.png) | `0x77` | 40×47 | 6 |
| ![120](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/033_78.png) | `0x78` | 40×47 | 6 |
| ![121](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/034_79.png) | `0x79` | 40×47 | 6 |
| ![122](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/035_7A.png) | `0x7A` | 30×47 | 6 |
| ![124](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/036_7C.png) | `0x7C` | 20×43 | 6 |
| ![125](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/037_7D.png) | `0x7D` | 11×26 | 8 |
| ![126](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/038_7E.png) | `0x7E` | 14×5 | 10 |
| ![127](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/039_7F.png) | `0x7F` | 11×23 | 8 |
| ![128](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/040_80.png) | `0x80` | 2×3 | 6 |
| ![109](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/041_6D.png) | `0x6D` | 14×6 | 6 |
| ![129](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/042_81.png) | `0x81` | 1×1 | 6 |
| ![130](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/043_82.png) | `0x82` | 5×4 | 6 |
| ![131](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/044_83.png) | `0x83` | 5×4 | 6 |
| ![132](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/045_84.png) | `0x84` | 5×3 | 6 |
| ![133](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/046_85.png) | `0x85` | 2×2 | 6 |
| ![134](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/047_86.png) | `0x86` | 6×5 | 6 |
| ![135](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/048_87.png) | `0x87` | 5×5 | 6 |
| ![136](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/049_88.png) | `0x88` | 4×2 | 6 |
| ![137](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/050_89.png) | `0x89` | 6×5 | 6 |
| ![138](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/051_8A.png) | `0x8A` | 8×63 | 7 |
| ![139](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/052_8B.png) | `0x8B` | 6×53 | 7 |
| ![140](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/053_8C.png) | `0x8C` | 6×45 | 7 |
| ![141](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/054_8D.png) | `0x8D` | 7×41 | 7 |
| ![142](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/055_8E.png) | `0x8E` | 11×36 | 7 |
| ![154](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/056_9A.png) | `0x9A` | 60×38 | 9 |
| ![144](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/057_90.png) | `0x90` | 16×14 | 10 |
| ![156](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/058_9C.png) | `0x9C` | 16×15 | 10 |
| ![146](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/059_92.png) | `0x92` | 16×18 | 10 |
| ![147](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/060_93.png) | `0x93` | 16×18 | 10 |
| ![148](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/061_94.png) | `0x94` | 9×18 | 10 |
| ![86](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/062_56.png) | `0x56` | 16×79 | 0 |
| ![87](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/063_57.png) | `0x57` | 16×23 | 0 |
| ![157](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/064_9D.png) | `0x9D` | 16×24 | 0 |
| ![89](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/065_59.png) | `0x59` | 16×23 | 0 |
| ![90](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/066_5A.png) | `0x5A` | 16×23 | 0 |
| ![91](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/067_5B.png) | `0x5B` | 16×23 | 0 |
| ![92](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/068_5C.png) | `0x5C` | 16×23 | 0 |
| ![158](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/069_9E.png) | `0x9E` | 16×23 | 0 |
| ![159](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/070_9F.png) | `0x9F` | 16×23 | 0 |
| ![160](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/071_A0.png) | `0xA0` | 16×23 | 0 |
| ![161](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/072_A1.png) | `0xA1` | 16×23 | 0 |
| ![97](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/073_61.png) | `0x61` | 16×22 | 0 |
| ![162](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/074_A2.png) | `0xA2` | 16×22 | 0 |
| ![99](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/075_63.png) | `0x63` | 16×22 | 0 |
| ![100](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/076_64.png) | `0x64` | 16×22 | 0 |
| ![101](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/077_65.png) | `0x65` | 16×22 | 0 |
| ![163](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/078_A3.png) | `0xA3` | 16×22 | 0 |
| ![164](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/079_A4.png) | `0xA4` | 16×79 | 0 |
| ![165](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/080_A5.png) | `0xA5` | 10×79 | 0 |
| ![166](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/081_A6.png) | `0xA6` | 12×55 | 0 |
| ![167](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/082_A7.png) | `0xA7` | 16×41 | 0 |
| ![107](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/083_6B.png) | `0x6B` | 16×42 | 0 |
| ![168](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/084_A8.png) | `0xA8` | 16×41 | 0 |
| ![169](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/085_A9.png) | `0xA9` | 16×41 | 0 |
| ![170](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/086_AA.png) | `0xAA` | 16×41 | 0 |
| ![171](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/087_AB.png) | `0xAB` | 16×41 | 0 |
| ![172](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/088_AC.png) | `0xAC` | 16×40 | 0 |
| ![173](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/089_AD.png) | `0xAD` | 16×40 | 0 |
| ![174](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/090_AE.png) | `0xAE` | 16×41 | 0 |
| ![175](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/091_AF.png) | `0xAF` | 16×40 | 0 |
| ![176](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/092_B0.png) | `0xB0` | 16×40 | 0 |
| ![177](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/093_B1.png) | `0xB1` | 16×40 | 0 |
| ![178](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/094_B2.png) | `0xB2` | 16×40 | 0 |
| ![179](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/095_B3.png) | `0xB3` | 16×41 | 0 |
| ![180](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/096_B4.png) | `0xB4` | 16×40 | 0 |
| ![181](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/097_B5.png) | `0xB5` | 16×40 | 0 |
| ![182](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/098_B6.png) | `0xB6` | 16×51 | 0 |
| ![123](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/099_7B.png) | `0x7B` | 11×51 | 0 |
| ![186](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/100_BA.png) | `0xBA` | 330×62 | 13 |
| ![208](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/101_D0.png) | `0xD0` | 18×40 | 12 |
| ![155](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/102_9B.png) | `0x9B` | 23×17 | 12 |
| ![209](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/props/103_D1.png) | `0xD1` | 22×11 | 12 |

## How to enable

These steps target an `mk2-main` source tree. The values below were read from
the stage as authored -- substitute your own bg id if it collides.

### 1. Put the files in `data/`

Copy [`FLAPJACK.BDB`](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/FLAPJACK.BDB) and [`FLAPJACK.BDD`](https://raw.githubusercontent.com/wiki/junkwax/midway-bddtool/stages/FLAPJACK/FLAPJACK.BDD) into `mk2-main/data/`.

### 2. Add it to the background `.LOD`

In `data/BGNDTEST.LOD` (or whichever `.LOD` builds your backgrounds), add:

```
BBB> FLAPJACK
```

LOAD2 then emits this stage's `*HDRS`, `*BLKS` and `*PALS` into
`BGNDTBL.ASM` / `BGNDPAL.ASM` / `BGNDEQU.H`.

### 3. Declare the stage in `BGND.ASM`

Plane bindings this stage was authored against:

| baklst | Module | Offset x,y | Parallax | Draw rank |
|---:|---|---|---:|---:|
| 1 | `FLAP6BMOD` | 48, 31 | 1.233x | 40 |
| 2 | `FLAP2BMOD` | 660, 32 | 1.24x | 100 |
| 3 | `FLAP7BMOD` | 382, 116 | 1.23x | 20 |
| 4 | `FLAP5BMOD` | 75, 25 | 1.2x | 50 |
| 5 | `FLAP3BMOD` | 100, 116 | 1.23x | 30 |
| 6 | `FLAP0BMOD` | 5, 224 | 1.25x | 70 |
| 7 | `FLAP1BMOD` | 6, 95 | 1.23x | 10 |
| 8 | `FLAP4BMOD` | 92, 99 | 1.2x | 60 |

Parallax is relative to the fighter plane (`0x20000` = 2.0 px/frame).
Rates above 1.0 are foreground planes.

`<stage>_mod` header words:

```
	.word	00h		; autoerase / background colour
	.word	255		; ground y
	.word	10		; initial world y
	.word	193		; initial world x
	.word	40		; scroll left limit
	.word	310		; scroll right limit
```

### 4. Give it a bg id

Add the stage's `_mod` label to `table_o_mods` in `BGND.ASM`. The entry's index
is the bg id passed to `do_a11_background`.

### 5. Floor

No skew floor -- the ground is ordinary blocks on the fighter plane. No
`<stage>_floor_info` or `floor_code` dlists entry needed.

### 6. Palettes and build

14 palette(s). Run **Tools > Sync MK2 Runtime Palettes** in bddtool (or merge
the generated `BGNDPAL.ASM` entries by hand), then run LOAD2 over the `.LOD`
and rebuild. Only 16 hardware palette slots exist at runtime, shared with the
fighters.

## Budget

| Check | Value | Limit |
|---|---:|---:|
| Modules (planes) | 8 | 100 |
| Blocks | 104 | 2500 |
| Image headers | 104 | 400 |
| Palettes | 14 | 256 |
| Largest block | 15345 bytes | 65500 |
| Peak display objects | 81 | 358 |

> No hard LOAD2 issues reported by the editor.

See the [Stage Author's Checklist](Stage-Authors-Checklist) for what these
limits mean.

---

Generated by [midway-bddtool](https://github.com/junkwax/midway-bddtool) — **File > Share Stage...**
