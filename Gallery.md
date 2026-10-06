# Gallery

Screenshots and recordings of the current tools, made with the bundled **CC0 starter equipment** on the UO_Model3D
body. No original UO client art appears on this page.

## CC0 starter items on the body

![Eight CC0 starter items on the 3D body](images/cc0-slot-mosaic.png)

Eight of the bundled CC0 starter items on the animated 3D body, mid-walk: arms, hood, robe, sword (top row); round
shield, boots, cloak, backpack (bottom row). The starter set covers all 25 UO layer routes; see
[examples/cc0-starter](https://github.com/DatMoshu/SpriteMotion/blob/main/examples/cc0-starter/README.md).

## Fit Lab

Recorded frame by frame, so every clip loops cleanly as a GIF. These show the restyled Fit Lab from [PR #19](https://github.com/DatMoshu/SpriteMotion/pull/19)
(pending merge).

![Fit Lab tour](images/fit-lab-tour.gif)

[▶ Watch the Fit Lab tour (MP4)](videos/fit-lab-tour.mp4): the whole lab while a CC0 vest walks through all 8 facings.

| | |
|---|---|
| ![Vest in the 2×2 view](images/fit-lab-vest-quad.gif) **Vest (InnerTorso)** in the 2×2 view: orbit, front, side and back, all 8 facings. [MP4](videos/fit-lab-vest-quad.mp4) | ![Backpack in the 2×2 view](images/fit-lab-backpack-quad.gif) **Backpack** (rigid binding) in the 2×2 view. [MP4](videos/fit-lab-backpack-quad.mp4) |

![Front and back of the vest during one walk cycle](images/fit-lab-front-back.gif)

Front and back of the vest over one walk cycle: a short loop for posts and chat.

![Fit Lab overview](images/fit-lab-overview.png)

The full Fit Lab layout with the robe (OuterTorso) selected: slot and item list (left), the 3D pane in 2×2, the
Blender render pane, action and facing ring, enlarged slot preview, and the Fit tab with slot fit, binding, per-item
and left/right offsets.

![Blender sprite sheet in Fit Lab](images/fit-lab-sprite-sheet.png)

The **Sprite sheet** view of the Blender render pane for the robe: every frame of the 5 stored directions
(directions 5 to 7 are mirrored from 3 to 1 in the client). The status reads *Matches the saved fit*.

![Body faces hidden under the sleeves](images/fit-lab-hidden-faces.png)

**Hidden faces** turned on for the sleeves (Arms, layer 19), in red from all four sides: body faces under the
garment are removed from the fitting body so they cannot poke through. The bar reports the number of hidden faces.

### One screenshot per slot

| | |
|---|---|
| ![Arms](images/fit-lab-slot-arms.png) Arms (layer 19) | ![Helm](images/fit-lab-slot-helm.png) Helm (layer 6), hood with rigid binding |
| ![OuterTorso](images/fit-lab-slot-outertorso.png) OuterTorso (layer 22), robe | ![OneHanded](images/fit-lab-slot-onehanded.png) OneHanded (layer 1), sword |
| ![TwoHanded](images/fit-lab-slot-twohanded.png) TwoHanded (layer 2), round shield | ![Shoes](images/fit-lab-slot-shoes.png) Shoes (layer 3), boots |
| ![Cloak](images/fit-lab-slot-cloak.png) Cloak (layer 20) | ![Backpack](images/fit-lab-slot-backpack.png) Backpack (layer 21), rigid binding |

### Right-hand tabs

| | |
|---|---|
| ![Corrections tab](images/fit-lab-tab-corrections.png) **Corrections**: scoped deltas for this item, a group or specific poses, plus body-masking override. | ![Render tab](images/fit-lab-tab-render.png) **Render**: build the selected item at a chosen coverage, or rebuild only changed blocks. |
| ![Measure tab](images/fit-lab-tab-measure.png) **Measure**: poke-through counts over checked actions in 5 directions, and the head-steadying A/B. | ![History tab](images/fit-lab-tab-history.png) **History**: the edit list and the saved-version backups with **Restore backup**. |

## Content Studio

![Content Studio rendered robe cycling directions](images/studio-review.gif)

[▶ Watch the Content Studio review (MP4)](videos/studio-review.mp4): rendered robe frames cycling through the 8
directions.

![Content Studio start page](images/studio-overview.png)

The start page: **Create an item** (CC0 starter or your own asset/template, name, equipment type, description,
picture or 3D model, base color, preview or full build), **Export options**, **Animation review** and **Builds**.

![Content Studio with a starter selected](images/studio-starter-selected.png)

A bundled starter selected (22. OuterTorso, robe), with **Download source GLB**. Each finished build offers Load
settings, Review, VD, Import package, Blender scene, Validation and Build log.

![Content Studio animation review](images/studio-review.png)

**Animation review** of the robe build: action, direction (SE shown), play/pause, frame slider, and toggles for the
original body and the new item.

## Sprite Pose Editor and the sample character

![Sample character in the Sprite Pose Editor](images/sample-character-editor.png)

The procedural sample character (`wave`, south view, an approved pose) in the Godot-based Sprite Pose Editor.

![Sample comparison sheet](images/sample-wave-compare.png)

Comparison sheet from the sample loop: for each frame, sprite with joints, the Blender render, and the difference.

![Sprite Pose Editor on the test fixture](images/sprite-pose-editor.png)

The editor's own test fixture: a rig-projection estimate, labelled *not independent evidence*, before review.
