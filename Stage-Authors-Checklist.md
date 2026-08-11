# Stage Author's Checklist

The limits that actually bite, in the order they bite. All figures are from the
MK2 sources and measured against the 41 shipped stages — see the
[deep dive](https://github.com/junkwax/midway-bddtool/blob/main/mk2_background_deep_dive.md)
for where each one comes from.

## Will not build

| Limit | Value | Why |
|---|---:|---|
| Blocks per stage | 2500 | `MAXBLOCKS` — LOAD2 aborts the whole build |
| Image headers per stage | 400 | `MAXHDRS` |
| Palettes per stage | 256 | `MAXPALS` |
| Modules per stage | 100 | `MAXMODS` |
| Pixels in one block | 65,500 | `MAXDATA` (~256×256) |
| Modules across all stages | 500 | `MAXBLKTBLS` — a project-wide budget |
| Background files per `.LOD` | 50 | `MAXHDRTBLS` |

## Builds fine, renders wrong

These are the dangerous ones — nothing warns you.

**Blocks wider than 250 px are never drawn.** The runtime's block search backs
off by `widest_block = 250`; anything wider can be skipped entirely. The widest
block in any shipped stage is 244.

**Only 8 planes exist, one module each.** `MAXMODS` is 100, but the engine has
`baklst1`…`baklst8` and binds exactly one module to each. Modules past that
compile into the ROM and never draw. Shipped stages use 1–8.

**Blocks must be in ascending X order within each module.** The runtime binary-
searches the block table by X. All 41 shipped stages have zero inversions. bddtool
flags this as an "X-order caution" — clear it.

**A block must sit entirely inside its module rect.** One straddling the edge
belongs to no module and is dropped from every table. And if two module rects
overlap, the module declared *first* claims the block; the later one never sees it.

**Module rects get auto-shrunk** to the bounding box of the blocks they captured.
The rect you draw is a selection filter, not the module's final size.

## Runtime budget

Every visible block costs **one display object out of 358, game-wide** — shared
with both fighters, projectiles, effects and UI. When the pool runs dry the
renderer simply stops adding blocks, and holes appear at scene init.

Blocks are added 48 px before they reach the screen edge, so the working window
is 496 × 350, not 400 × 254.

What Midway shipped:

| Stage | Blocks | Peak on screen | % of pool |
|---|---:|---:|---:|
| `DEDPOOL` | 311 | 169 | 47% |
| `MK1CAVE` | 214 | 149 | 41% |
| `KUNGFU5` | 358 | 134 | 37% |
| `ARENA` | 104 | 78 | 21% |
| `BATTLE` | 41 | 31 | 8% |

Nobody went past ~47%. Treat ~180 simultaneous blocks as the ceiling.

## Chopping sprites

Splitting art into more, smaller blocks is a real trade, not a free win:

**It helps ROM size** — bits-per-pixel is computed *per block* from the highest
colour index in it, so isolating flat regions drops them from 8bpp to 4bpp or
lower. Identical blocks are deduplicated to one copy. Transparent margins can be
zero-compressed away.

**It costs runtime** — each extra visible block is another of the 358 objects and
another DMA per frame.

**Rules of thumb:**

- Over 250 px wide, or over 65,500 px area → you must chop.
- 120–244 px wide is the shipped sweet spot.
- Under 11 px wide → zero-compression is silently disabled. Avoid slivers.
- Chopping a full-screen backdrop into 16×16 tiles puts ~680 blocks in the
  working window against a 358-object pool. It will not draw.

## Names

The stage name and every palette name are parsed with `%s`, which stops at the
first space. **A space in either corrupts the file** — it shifts every field
after it. Keep the stage name to 8 characters, no spaces.

## Things that do not matter

The world width/height/depth in the BDB header are read by LOAD2 and never used
again. They are editor metadata. Only the module rectangles and the block list
drive the build. (The module, palette and block *counts* in that same header
**are** used, as bounds checks — keep them synced.)

Block X/Y alignment is arbitrary; there is no grid requirement.
