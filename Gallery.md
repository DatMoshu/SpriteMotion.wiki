# Gallery

Every image here was made with the current tools on **Levy's UO_Model3D body** (body 0x190, 54-bone rig) and the
bundled **CC0 starter equipment**. No original UO client art appears on this page. Captured 2026-12-17; the steps
are listed at the end.

## Rendered sprites

The frames below are final Blender output. Each item is built as its own layer, with the body as a holdout so
covered parts are cut, and stacked over the bare body in client layer order by
[`tools/whole-outfit`](https://github.com/DatMoshu/SpriteMotion/blob/main/tools/whole-outfit/README.md).
The five columns are the five stored directions; the client mirrors the other three.

![CC0 outfit, walk, five stored directions](images/outfit-walk-5dir.gif)

**Walk** (action 0): boots, pants, shirt, gloves, belt, hair, beard and cloak.

![CC0 outfit with sword and shield, one-handed slash, five stored directions](images/outfit-attack-5dir.gif)

**One-handed slash** (action 9) with the starter sword and the round shield.

![CC0 outfit, area spell, five stored directions](images/outfit-spell-5dir.gif)

**Area spell** (action 17).

<details><summary>Contact sheets (rows are directions 0 to 4, columns are frames)</summary>

![Walk contact sheet](images/outfit-walk-sheet.png)

![One-handed slash contact sheet](images/outfit-attack-sheet.png)

</details>

### One slot at a time

![Each CC0 starter item alone on the body, mid-walk](images/cc0-slot-mosaic.png)

Each item alone on the body, mid-walk: cloak, shirt, pants, boots, gloves, belt (top row); hair, beard, hood,
sword, round shield (bottom row). The starter set covers all 25 UO layer routes; see
[examples/cc0-starter](https://github.com/DatMoshu/SpriteMotion/blob/main/examples/cc0-starter/README.md).
These are the pack mapping's starting fits, not tuned art. Small pieces such as gloves and the belt are a few pixels
at UO scale, as the originals are.

## Fit Lab

![Fit Lab 2×2 view: the outfit walking, facing down-left, then up-right](images/fit-lab-outfit-quad.gif)

The 2×2 view (orbit, front, side, back) with eight slots kept visible while the shirt is edited.

![Fit Lab overview](images/fit-lab-overview.png)

The full layout: outfit controls and slot list (left), Live 3D in 2×2, the **Blender render** pane with the real
renderer output for the shirt (*Matches the saved fit*), the action, facing ring and frame slider, the slot preview,
and the **Fit** tab.

| | |
|---|---|
| ![Sprite sheet](images/fit-lab-sprite-sheet.png) **Sprite sheet:** every rendered frame of the five stored directions. Click a cell to jump the lab to that pose. | ![Hidden faces](images/fit-lab-hidden-faces.png) **Hidden faces:** body faces under the shirt (red) are removed from the fitting body so they cannot poke through. |
| ![Corrections tab](images/fit-lab-tab-corrections.png) **Corrections:** scoped deltas for an item, a group or specific poses, plus a body-masking override. | ![Render tab](images/fit-lab-tab-render.png) **Render:** build the selected item at a chosen coverage, or rebuild only changed blocks. |
| ![Measure results](images/fit-lab-measure-results.png) **Measure:** poke-through counts over the checked actions in five directions. | ![History tab](images/fit-lab-tab-history.png) **History:** the edit list and the saved-version backups. |

### Slots

| | |
|---|---|
| ![Shoes](images/fit-lab-slot-shoes.png) Shoes (layer 3), boots | ![Pants](images/fit-lab-slot-pants.png) Pants (layer 4) |
| ![Cloak](images/fit-lab-slot-cloak.png) Cloak (layer 20) | ![Hair](images/fit-lab-slot-hair.png) Hair (layer 11) |
| ![OneHanded](images/fit-lab-slot-onehanded.png) OneHanded (layer 1), sword | ![TwoHanded](images/fit-lab-slot-twohanded.png) TwoHanded (layer 2), round shield |
| ![Backpack](images/fit-lab-slot-backpack.png) Backpack (layer 21), rigid binding | ![Helm](images/fit-lab-slot-helm.png) Helm (layer 6), hood, rigid binding |

## Content Studio

![Content Studio start page](images/studio-overview.png)

The start page: **Create an item** (a CC0 starter, or your own asset or template), **Animation review** and
**Builds**. Each build offers Load settings, Review, VD, Import package, Blender scene, Validation and Build log.

![Content Studio with a starter selected](images/studio-starter-selected.png)

A bundled starter selected (20. Cloak), with **Download source GLB**.

![Content Studio animation review](images/studio-review.png)

**Animation review** of the cloak build from the back (NW). *Original body* draws the original UO sprite under the
item and needs your own client files; without them the review shows the item layer alone.

## Sprite Pose Editor and the sample character

![Sample character in the Sprite Pose Editor](images/sample-character-editor.png)

The procedural sample character (`wave`, south view, an approved pose) in the Godot-based Sprite Pose Editor.

![Sample comparison sheet](images/sample-wave-compare.png)

Comparison sheet from the sample loop: for each frame, the sprite with joints, the Blender render and the difference.

![Sprite Pose Editor on the test fixture](images/sprite-pose-editor.png)

The editor's own test fixture: a rig-projection estimate, labelled *not independent evidence*, before review.

## How these were made

- **Sprites:** `python tools/whole-outfit/run.py build`, then `body`, then `composite`, on the `cc0-starter` Fit Lab
  catalog with an empty adjustment file (`{"parts": {}, "items": {}}`), so every fit is the pack mapping's default.
- **Fit Lab and Content Studio:** headless Chromium at 1680×1050 against
  `tools/fit-lab/run.py serve --pack cc0-starter` and `tools/uo-content/studio.py`.
- **Body:** UO_Model3D v13.5 (`b212cee`), installed with `pipeline.py setup --source third_party/UO_Model3D_v13`.
