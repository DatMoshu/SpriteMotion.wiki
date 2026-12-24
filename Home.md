# SpriteMotion

**Author new equipment for Ultima Online's classic 2D characters: fit a 3D item on the animated UO body, render it
in Blender, and get client-ready frames for every action and facing.**

![A CC0 starter outfit on Levy's UO body, rendered by SpriteMotion: the walk in the five stored directions](images/outfit-walk-5dir.gif)

SpriteMotion is a local, MIT-licensed toolkit. You bring a 3D item, a template or a mapped asset-pack part. You
place it on the animated UO body in a browser, and Blender renders transparent equipment frames, a UOFiddler `.vd`
file and client import packages. Everything stays on your machine.

> **Status: development preview (0.2.0, unreleased).** The authoring path works end to end. Coverage of every
> action, facing and slot, and in-game validation, are still open. See the [UO Parity Roadmap](UO-Parity-Roadmap).

## Start here

1. **[Installation](Installation):** requirements, environment, body setup and every setting.
2. **[Quick Tour: Workbench](Quick-Tour-Workbench):** your first build and review.
3. **[Gallery](Gallery):** what the tools and their output look like today.

```powershell
git clone https://github.com/DatMoshu/SpriteMotion.git
cd SpriteMotion
git lfs install; git lfs pull
python tools/worktree-venv/run.py
python tools/uo-content/pipeline.py setup --source third_party/UO_Model3D_v13
launchers\editor\workbench.bat cc0-starter
```

Content Studio opens at `http://127.0.0.1:8772` and Fit Lab at `http://127.0.0.1:8774`. To dress a character with one
click per item, try the new [Wardrobe](Wardrobe) (on the `int` branch). You need Python 3.10+,
Blender 4.2+ and Git LFS. Client staging and original-sprite reference views also need your own UO client
(`SPRITEMOTION_UO_SOURCE`).

## What works today

| Component | What it does |
|---|---|
| [Wardrobe](Wardrobe) | Browse items as thumbnails, press **Equip** and see them on the animated UO character; layers, undo, dyes, saved outfits, sprite export. Opens the bundled CC0 items or the 3D models of your own client installation |
| [Content Studio](Content-Studio) | Import GLB/FBX/STL/BLEND items or pick a CC0 starter; build a 5-action preview or all 35 actions; review all 8 facings; download VD and import packages |
| [Fit Lab](Fit-Lab) | Live 3D body through the UO camera; per-slot offset, rotation, scale and binding; scoped corrections; body hiding under clothes; Blender render pane; undo, history and autosave |
| [Blender Build Pipeline](Blender-Build-Pipeline) | 256×256 canvas, anchor (128,192); independent VD alpha and anchor validation; selective rebuilds that leave untouched blocks byte-identical |
| Client staging | Patched **copies** of `anim.mul`/`anim.idx`, `art.mul`, tiledata and a cosmetic ModernUO/ServUO item class. Your client is never modified |
| [CC0 starter equipment](Gallery) | CC0 examples for all 25 UO layer routes, modelled on the UO body |
| [Sprite Pose Editor](Sprite-Pose-Editor) | The earlier reconstruction workflow: annotate sprites, fit a rig, render, compare |

## Guides

| Guide | Use it when |
|---|---|
| [Fit a slot in Fit Lab](Guide-Fit-Lab-Workflow) | a part floats, pokes through or sits wrong in some animations or facings |
| [Render an item end to end](Guide-Blender-Render-End-to-End) | you want finished frames, a `.vd` and an import package |
| [Clean up with masking](Guide-Masking-Cleanup) | the render has holes, or the body shows through the item |
| [Troubleshoot a failing step](Guide-Troubleshooting) | something fails and you don't know which part |
| [Take content into GUO](Guide-Export-to-GUO) | you want SpriteMotion content staged for the GUO client and a private shard |

Reference: [Architecture](Architecture) · [Data Contracts](Data-Contracts) · [Asset Packs](Asset-Packs) ·
[Glossary](Glossary) · [FAQ](FAQ)

## Contributing

The open problem is parity: every action, every facing, every slot, working in a real classic client. Useful help
ranges from Blender and Python rigging to web UI fixes, UO file-format knowledge, CC0 3D items, Linux and macOS
testing, and equipping items on your own test shard. Start with [Contributing](Contributing), pick an item from the
[roadmap](UO-Parity-Roadmap), and say hello in
[Discussions](https://github.com/DatMoshu/SpriteMotion/discussions).

## Credits

The UO body is **UO_Model3D v13 by Levy** ([Kserian/UO_Model3D](https://github.com/Kserian/UO_Model3D)), included
with permission. The CC0 clothing, armour, sword and shield were made for this project; the hood and jewellery come from
[Quaternius](https://quaternius.com/) and [Kenney](https://kenney.nl/).
