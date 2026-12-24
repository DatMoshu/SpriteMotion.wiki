# Wardrobe

Dress the animated UO character: browse items as thumbnails, press **Equip**, check every animation and facing, save the
outfit and export finished sprites. No manual conversion and no Blender knowledge is needed.

> **New.** This is on the `int` branch until the next merge into `main`: run `git switch int` first.

![The Wardrobe with a CC0 outfit on the animated character](images/wardrobe-overview.png)

```powershell
launchers\editor\wardrobe.bat
```

It opens at `http://127.0.0.1:8776`. The first start prepares the character with your Blender and the
[installed UO body](Installation).

## 1. Choose where items come from

- **Bundled items** are there from the start: the CC0 starter set covers every animated slot.
- **Your own 3D client.** Press **Choose Models folder** and pick the `Models` folder of a Third Dawn era Ultima Online
  installation, or type the path of one `.grn` file. The library fills while it is still being read, and later starts take
  a fraction of a second. Files are only read: nothing in the folder is changed, copied into the project or uploaded.

Models that cannot be used are listed under **Needs attention** with the reason and what to do, for example a missing
texture or a file that was cut short.

## 2. Find something

Type part of a name, or filter by kind, slot and cut. Click a card to see the model large and turn it; motions play on the
body they were made for.

## 3. Equip it

**Equip** (or a double-click) fits the item to the UO body and shows it on the moving character. The first time takes a
few seconds; after that it is immediate.

- An item replaces what is in its slot. A two-handed weapon takes the one-handed one off.
- **Undo** and **Redo** cover every step: equip, remove, fit and dye.
- **3D** can be turned freely. **Game pixels** shows the size, colours and layer order of the client.

![Game pixels](images/wardrobe-game-pixels.png)

## 4. Correct the fit

Select a worn item to move, turn or resize it. Changes show at once in every animation. **Dye** colours the grey textures
of client models. For corrections in one pose or facing only, use [Fit Lab](Fit-Lab).

## 5. Save and export

**Save outfit** stores what is worn, by file name, with fits and dyes. Reopen it from the list at the top; replaced
versions are kept.

**Export sprites** renders the outfit in Blender and gives you, per item, a `.vd` file for the client and, for the whole
outfit, transparent frames, a sheet and an animation. The table shows for each item whether anything was cut off at the
edge and whether the game file matches the images.

## Limits

- The 3D view is a close preview. The leg push of robes, the swing of cloaks and the exact cut where the body covers an
  item come from the Blender render.
- Clothing is fitted to the male UO body. Female cuts are fitted to it too.
- Lights, books and jewellery can be viewed but not equipped: the classic client does not animate them on the character.
- Models of your own client are not yours to redistribute. Keep exports made from them private.
