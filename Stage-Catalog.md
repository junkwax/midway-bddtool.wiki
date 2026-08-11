# Stage Catalog

Community background stages for *Mortal Kombat II*, built with midway-bddtool.

Each entry links to a page with a preview, the stage's budget figures, and
**How to enable** instructions generated from that stage's real `BGND.ASM`
bindings — plane assignments, parallax rates, ground Y, start camera, scroll
limits and whether it needs a skew floor.

## Stages

| Stage | Author | Planes | Blocks |
|---|---|---:|---:|
<!-- stages:begin -->
| [FLAPJACK](FLAPJACK) | @junkwax | 8 | 104 |
<!-- stages:end -->

## Submitting

See **[Submitting a Stage](Submitting-a-Stage)**. In short: **File → Share
Stage...** in bddtool builds the bundle and opens a pre-filled issue; attach the
zip it made.

## Installing one

Every stage page carries its own instructions, but the shape is always:

1. Copy the `.BDB` and `.BDD` into `mk2-main/data/`.
2. Add a `BBB> <NAME>` line to your background `.LOD`.
3. Add the stage's `_mod` block, `_scroll` table and `dlists` to `BGND.ASM`.
4. Register the `_mod` label in `table_o_mods` — its index is the bg id.
5. Sync the palettes, run LOAD2, rebuild.

The [Stage Author's Checklist](Stage-Authors-Checklist) explains the limits if
something builds but renders wrong.
