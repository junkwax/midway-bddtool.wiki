# Submitting a Stage

Stages are submitted as **issues**, not wiki edits — the wiki cannot accept file
uploads, and issues give the submission a review thread. Accepted stages get
published to the **[Stage Catalog](Stage-Catalog)**.

## The easy way

In bddtool, with your stage saved:

**File → Share Stage...**

It builds a bundle next to a folder you pick:

| File | What it is |
|---|---|
| `<NAME>.BDB` / `<NAME>.BDD` | Your stage |
| `composite.png` | A preview render |
| `<NAME>.md` | A ready-to-publish wiki page |
| `<NAME>-stage.zip` | All of the above, for attaching |

Then it offers three buttons:

1. **Open submission issue** — opens a pre-filled issue in your browser
2. **Open bundle folder** — so you can drag the zip in
3. **Copy wiki page** — puts the generated page on your clipboard

Drag `<NAME>-stage.zip` into the issue body and submit. That's it.

## What the generated page contains

The `<NAME>.md` page isn't a template. Its **How to enable** section is generated
from your stage's real `BGND.ASM` bindings, so it lists the actual plane→module
assignments, parallax rates, placement offsets, draw ranks, ground Y, start
camera, scroll limits and background colour — plus whether the stage needs a skew
floor. Someone installing your stage can follow it directly.

If your stage has no `<stage>_mod` block yet, the page says so and lists the
modules that still need binding to planes.

## Doing it by hand

If you would rather not use the app:

1. Zip your `.BDB`, `.BDD` and a preview PNG together.
2. Open a [stage submission issue](https://github.com/junkwax/midway-bddtool/issues/new?template=stage-submission.yml).
3. Attach the zip and fill in the form.

## Before you submit

Run **Tools → Validate...** and clear any hard LOAD2 issues. The
[Stage Author's Checklist](Stage-Authors-Checklist) covers the limits that cause
a stage to build fine and then render wrong.

Please only submit art you made, or art that is cleared for redistribution.
