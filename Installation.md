# Installation

This page sets up SpriteMotion for the current UO equipment workflow (Content Studio, Fit Lab and the Blender
build). The older reconstruction workflow has extra steps at the end.

## What you need

| Requirement | Why | How SpriteMotion finds it |
|---|---|---|
| **Your own Ultima Online client files** (legally obtained) | Sprite extraction (original reference sprites), client staging, the outfit lab, region masks and the client-dependent test | `SPRITEMOTION_UO_SOURCE` = your UO client folder (with `anim.mul` / `anim.idx`) |
| **UO_Model3D v13** (by **Levy**), vendored in `third_party/UO_Model3D_v13` | The canonical body, rig, 35 actions and reference renderer used by every UO build | Installed once with `tools/uo-content/pipeline.py setup --source third_party/UO_Model3D_v13` |
| **Blender 4.2+** (4.2 LTS and 5.2 LTS tested; 5.2 LTS recommended for new work) | Fit Lab export, all rendering and VD output | `SPRITEMOTION_BLENDER`, else the newest install under Program Files |
| **Python 3.10+** | Everything | On `PATH`. The checkout environment is created outside the repository by `tools/worktree-venv/run.py` |
| Godot 4.7 (optional) | Only for the [Sprite Pose Editor](Sprite-Pose-Editor) | `tools/godot/`, downloaded by `launchers\pipeline\0-setup.bat` |

> **No game data is included.** SpriteMotion never ships UO client files, extracted sprites, commercial asset
> packs or generated game content. The vendored body has all original-client data stripped. Builds and renders are
> written outside the checkout, under `SPRITEMOTION_WORK_ROOT` (see [Local storage](https://github.com/DatMoshu/SpriteMotion/blob/main/docs/local-storage.md)).

## 1. Clone and create the Python environment

Windows (PowerShell):

```powershell
git clone https://github.com/DatMoshu/SpriteMotion.git
cd SpriteMotion
python tools/worktree-venv/run.py
```

```sh
git clone https://github.com/DatMoshu/SpriteMotion.git
cd SpriteMotion
python3 tools/worktree-venv/run.py
```

The package lives in `common/` and imports as `spritemotion`. Its runtime dependencies are NumPy, Pillow and SciPy;
`[test]` adds pytest and jsonschema. The environment is stored outside the checkout (override the folder with
`SPRITEMOTION_WORK_ROOT`). Content Studio rejects a Python that lives inside the repository. The command prints
the interpreter it created; the Windows and shell launchers pick that interpreter up automatically.

## 2. Point SpriteMotion at your UO client

**This step is required for anything that reads the client.** Either edit the one launcher settings file,
`launchers\_shared\config.bat`, and fill in the value after the `=`:

```bat
if not defined SPRITEMOTION_UO_SOURCE set "SPRITEMOTION_UO_SOURCE=<your UO client folder>"
```

or set an environment variable (an environment variable always wins over `config.bat`):

```powershell
setx SPRITEMOTION_UO_SOURCE "<your UO client folder>"
```

```sh
export SPRITEMOTION_UO_SOURCE="<your UO client folder>"
```

Without it, these will not work: `launchers\pipeline\1-extract-uo.bat` (sprite extraction), the
[outfit lab](https://github.com/DatMoshu/SpriteMotion/blob/main/games/ultima-online/outfit-lab/README.md), region
masks, and the test that checks the bundled body-400 annotations against your frames. Client staging takes the same
folder as `--client <client-folder>`; it reads from it and writes patched copies elsewhere.

Nothing is copied from the client into the repository.

## 3. Install the UO_Model3D body (v13)

The current UO equipment workflow is built on **UO_Model3D v13 by Levy**: the shared body
(`UO_Body_0x190.blend`), its 54-bone rig `UO_Rig`, the 35 original actions and the reference render/bind/VD tools.
It is vendored in `third_party/UO_Model3D_v13` (upstream commit `b212cee`, shared with the author's permission) and
fetched by `git lfs pull`.

```powershell
python tools/uo-content/pipeline.py setup --source third_party/UO_Model3D_v13
```

This installs the scene and its reviewed tools into `<SPRITEMOTION_WORK_ROOT>/inputs/canonical-model`, keeping source hashes
and attribution. It does not use the older v12 archive. Do not run setup while builds are active. Re-running setup
with another source folder is also how you roll back to an earlier model version.

## 4. Blender

Install Blender yourself. If it is not on `PATH` or in the usual Windows install folder, set
`SPRITEMOTION_BLENDER` to the executable (in `config.bat` or the environment). A `.blend` saved by 5.2 may not open
correctly in 4.2, so switch a whole project at once.

## 5. Start the tools

```powershell
launchers/editor/workbench.bat cc0-starter
```

```sh
sh launchers/editor/workbench.sh cc0-starter
```

The workbench prepares the CC0 starter lab export if it is missing, then starts **Content Studio**
(http://127.0.0.1:8772) and **Fit Lab** (http://127.0.0.1:8774). Continue with
[Quick Tour: Workbench](Quick-Tour-Workbench).

Individual launchers:

| Windows | Linux / macOS | Opens |
|---|---|---|
| `launchers\editor\content-studio.bat` | `sh launchers/editor/content-studio.sh` | Content Studio, port 8772 |
| `launchers\editor\fit-lab.bat <pack>` | `sh launchers/editor/fit-lab.sh <pack>` | Fit Lab, port 8774 |
| `launchers\editor\workbench.bat [pack]` | `sh launchers/editor/workbench.sh [pack]` | Both |

Launchers use the interpreter from `tools/worktree-venv/run.py`. Set `SPRITEMOTION_PYTHON` to override.
Shell launchers can be run with `sh` without changing file permissions.

## All settings

Every setting resolves in this order: **environment variable**, then `launchers\_shared\config.bat`, then the
built-in default. `config.bat` is the only launcher file you should edit.

| Setting | Default | Purpose |
|---|---|---|
| `SPRITEMOTION_UO_SOURCE` | none | Your UO client folder |
| `SPRITEMOTION_BLENDER` | newest Blender under Program Files | Blender executable |
| `SPRITEMOTION_PYTHON` | the checkout environment from `tools/worktree-venv/run.py` | Python for the launchers |
| `SPRITEMOTION_FIT_PACK` | none | Default pack for Fit Lab and the workbench |
| `SPRITEMOTION_SIDECAR` | `../SpriteMotion-Sidecar` | Local folder for licensed pack mappings and scripts (never pushed) |
| `SPRITEMOTION_GODOT` | `tools\godot\Godot_v4.7-stable_win64.exe` | Godot for the Sprite Pose Editor |
| `SPRITEMOTION_DATASET` | `workspace\ultima-online\body-400` | Dataset for the pose editor and pipeline launchers |
| `SPRITEMOTION_BLEND`, `SPRITEMOTION_ARMATURE`, `SPRITEMOTION_MAPPING` | `workspace\ultima-online\model.blend`, none, Rigify mapping | Reconstruction workflow: your model, its armature and rig mapping |
| `SPRITEMOTION_FRAME_START`, `SPRITEMOTION_FRAME_STEP` | `1`, `4` | Reconstruction timeline: source frame *f* is keyed at start + *f* x step |
| `SPRITEMOTION_UO_ANIM_SOURCE` | `auto` | Force `mul` or `uop` when extracting |

## Optional: the reconstruction workflow

For the [Sprite Pose Editor](Sprite-Pose-Editor) and the extract/fit/render/compare loop:

```bat
launchers\pipeline\0-setup.bat          :: venv, package, and the checksum-verified Godot 4.7 download
launchers\editor\sample-character.bat   :: try the editor on the procedural sample (no game data needed)
launchers\pipeline\1-extract-uo.bat     :: extract body 400 from your client (needs SPRITEMOTION_UO_SOURCE)
```

On other platforms run `python tools/godot/fetch.py` for Godot.

## Verify the install

```powershell
launchers\dev\all-gates.bat
```

Blender tests run when Blender is found; the UO extraction test runs only when `SPRITEMOTION_UO_SOURCE` is set.
Problems? See the [FAQ](FAQ).
