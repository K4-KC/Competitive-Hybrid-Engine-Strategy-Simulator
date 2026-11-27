# Visual and UI design

> **Last verified:** 2026-11-27 against commit `cdb5f3b`. **Method:** static reading of the scenes, scripts, `project.godot` and import files; pixel measurement of every PNG, and a read-only parse of the `.aseprite` layer, cel and slice tables, the `chess.ico` directory and the font name table (Python standard library only); headless runtime probes in Godot 4.7.2 against a scratch copy of the project (node rectangles, textures, `SpriteFrames`, a PCK export listing). No frame was rendered. **Audience:** contributors and maintainers.

This page specifies the visual language and screen layout as implemented, the asset and atlas contracts the scripts depend on, and the art pipeline. Scene structure, threading and code-level drift live in [ui-and-scenes](../architecture/ui-and-scenes.md); the game vision lives in [game-design](game-design.md).

Conventions used here:

- Coordinates are viewport pixels in the 480 x 270 space, x to the right and y down. Ranges written `x0..x1` are inclusive. Paths are relative to `C.H.E.S.S/` unless they start with `docs/`.
- The probes ran headless, so layout numbers come from node rectangles and pixel arithmetic, not screenshots. Colours come from decoded PNG pixels.
- "Inferred:" marks a conclusion drawn from conventions in the files. "Proposed:" marks a recommendation. "Unknown" means the repository does not say.
- The default launch (`run/main_scene`) is the PvP scene. The other scenes run only when launched directly; see [getting-started](../development/getting-started.md) and [status](../status.md).

If you need to:

- Add or change a sprite, marker or aura: [Checklist: add or change an atlas slice](#checklist-add-or-change-an-atlas-slice), with the file list in [Asset inventory](#asset-inventory).
- Replace the PvP background or board art: [Checklist: change the PvP background or board](#checklist-change-the-pvp-background-or-board).
- Add a label, button or panel: [Checklist: add an overlay element in a live scene](#checklist-add-an-overlay-element-in-a-live-scene).
- Add a seasonal or alternate skin: [Checklist: add a seasonal or alternate piece skin](#checklist-add-a-seasonal-or-alternate-piece-skin).
- See what is unfinished or inconsistent: [Design debt](#design-debt).

## Visual language at a glance

| Property | Value | Where it is set |
|---|---|---|
| Style | Pixel art, flat colours, 1-bit alpha in every PNG except one atlas slice (`b_aura`, 80 pixels at alpha 117) | measured on the PNGs |
| Logical viewport | 480 x 270 | `project.godot`: `display/window/size/viewport_width`, `viewport_height` |
| Window mode | Fullscreen (`window/size/mode=3`), not resizable | `project.godot` |
| Stretch | Mode `canvas_items`, scale mode `integer`, aspect `keep` (the default; not written in the file) | `project.godot`, probe |
| Texture filtering | Nearest. Project default `rendering/textures/canvas_textures/default_texture_filter=0`, plus explicit `texture_filter = 1` on the PvP `background`, `board0` and `BGStensil` nodes | `project.godot`, `player_vs_player.tscn` |
| Tile | 16 x 16 px (`TILE_SIZE`) | every board script |
| Board | 8 x 8 tiles = 128 x 128 px, white at the bottom, never flipped. A 144 px figure in an uncommitted CLAUDE.md revision was wrong; see [KI-082](../known-issues.md#ki-082) | scripts, `board0.png` |
| Text | Engine default font at size 8 on the few labels; the bundled font (the README calls it a pixel font) is used only by the disabled main menu | see [Fonts and text](#fonts-and-text) |
| Theme, shaders, tint | No theme resource file, no shader and no `modulate` anywhere in the repository. Buttons and panels use the engine default theme. `main.gd` builds a `Theme` object at runtime, but only inside the never-called `setup_main_menu_ui()` (see [Fonts and text](#fonts-and-text)) | repository search |
| Background where none is drawn | Engine default clear colour (0.3, 0.3, 0.3), visible in PvC, CvC and Perft | probe |
| Side colours | Baked into the sprites (two colour ramps, section below). There is no palette swap | `board_sheet.png` |

Integer scaling means the window shows the 480 x 270 canvas at the largest whole-number factor that fits, with the remainder left as bars. Inferred, not observed (headless): with `scale_mode=integer` the factor is `floor(min(W/480, H/270))`:

| Screen | Factor | Canvas on screen |
|---|---|---|
| 1280 x 720 | 2 | 960 x 540 |
| 1920 x 1080 | 4 | 1920 x 1080 (exact) |
| 2560 x 1440 | 5 | 2400 x 1350 |
| 3840 x 2160 | 8 | 3840 x 2160 (exact) |

Resolutions below 480 x 270 are outside this rule; the minimum supported resolution is Unknown.

### Palette

Measured from the shipped PNGs. The 16-colour `palette` layer of `aseprite/CHESS_UI.aseprite` (Inferred: a colour reference; it appears only in the hidden `BGStensil` texture) holds `#003030 #005959 #008282 #00acac #00d5d5 #00ffff #0e5b04 #259507 #381d1d #412928 #42d800 #49545b #5f4e49 #92989d #dadcde #1c1f20`. The shipped art also uses `#000000`, `#4b3533`, the four hat reds and the hat greys `#6d767c` and `#b6babd`, none of which is in that layer (the other two hat greys, `#92989d` and `#49545b`, are). `#259507` and `#0e5b04` appear in no shipped PNG.

| Hex | Used for |
|---|---|
| `#000000` | The baked black frame of `background.png`; the outline of every piece sprite; a 120-pixel glyph inside the round dial (the only black inside the usable area) |
| `#381d1d` | Dark squares; sidebar; upper right panel; the 4 px ring around the board |
| `#5f4e49` | Light squares; top bar |
| `#4b3533` | Main-area fill; the `moved` and `moved_` markers; the label glyphs on the board |
| `#412928` | Lower right panel |
| `#49545b` | Inactive mode pills; ring of the round dial |
| `#dadcde` | The active mode pill (the `PVP` one) |
| `#1c1f20` | Pill text; dial fill |
| `#92989d` | The three-line menu icon |
| `#42d800` | The selection frame, the move and capture markers, and every aura (`b_aura` also uses it at alpha 117). The last-move markers are `#4b3533`, above |
| `#00ffff` `#00d5d5` `#00acac` | Side 0 (white) pieces: lightest, mid and darkest shade. The mid shade is the largest fill area in each of the six pieces |
| `#008282` `#005959` `#003030` | Side 1 (black) pieces: lightest, mid and darkest shade, in the same roles |
| `#aa0000` `#7f0000` `#d40000` `#550000` | Hat reds on `k0_santa` and `k1_santa` |
| `#92989d` `#6d767c` `#49545b` `#b6babd` | Hat trim greys on the santa kings |

Contrast, computed with the WCAG relative-luminance formula from the values above (a calculation, not a usability test):

| Pair | vs light square `#5f4e49` | vs dark square `#381d1d` |
|---|---|---|
| Last-move marker `#4b3533` | 1.44 | 1.36 |
| Highlight green `#42d800` | 4.14 | 8.12 |
| Side 0 lightest shade `#00ffff` | 6.27 | 12.30 |
| Side 0 mid shade `#00d5d5` | 4.29 | 8.43 |
| Side 0 darkest shade `#00acac` | 2.81 | 5.51 |
| Side 1 lightest shade `#008282` | 1.69 | 3.32 |
| Side 1 mid shade `#005959` | 1.04 | 1.89 |
| Side 1 darkest shade `#003030` | 1.82 | 1.08 |
| Piece outline `#000000` | 2.67 | 1.36 |
| Light square against dark square | 1.96 | n/a |

The Side 1 mid shade, the largest fill area in every black-side piece, is almost the same luminance as the light squares (1.04). Inferred: on a light square the black outline (2.67), not the fill, makes a black-side piece readable. See [Design debt](#design-debt).

## Screen geometry

### PvP layout

The PvP scene root is a script-less `Node2D`. A `CanvasLayer` holds four `Control` nodes; the board script runs on `board0`.

| Node | Rectangle | Notes |
|---|---|---|
| `background` (`TextureRect`) | 0, 0, 480, 270 | Anchors centred, offsets -240/-135/240/135. `background.png`. |
| `board0` (`TextureRect`, `board_0.gd`) | 176, 72, 128, 128 | Anchors centred, offsets -64/-63/64/65. `AtlasTexture` region (176, 72, 128, 128) of an embedded 480 x 270 texture. |
| `TextureButton` | 54, 59, 42, 17 | `visible = false`. Its `AtlasTexture` has no atlas. Nothing connects to it. |
| `BGStensil` (`TextureRect`) | 0, 0, 480, 270 | `visible = false`, `z_index = -1`. The nominal offsets (plus or minus 20) are overridden by the 480 x 270 texture's minimum size. |

`board0` creates its children at runtime, in this order: `Highlights` (`Node2D`), `Pieces` (`Node2D`), the `Board` node, and a `CanvasLayer` with the promotion panel. Draw order follows tree order, so highlights are drawn under pieces and both over the board texture.

The vertical offsets are asymmetric (-63 and 65). A symmetric plus or minus 64 would put the top edge at y 71, one row above the board art at y 72. Inferred: the offsets were tuned to the art.

Baked into `background.png` (all rectangles measured; none is interactive; the board area is plain fill, the board itself comes from the `board0` node):

```text
+----------------------------------------------------------------------+
| baked black frame: 48 px left/right, 24 px top, 22 px bottom         |
|  +----------+----------------------------------------+------------+  |
|  |          | top bar x102..431, y24..49             |            |  |
|  |sidebar   +----------------------------------------+ right panel|  |
|  |x48..101  | main area x102..351                    | x352..431  |  |
|  |[PVP]     |       +--------------------+           | y50..174   |  |
|  |[PVC]     |       |frame 136x136       |           |            |  |
|  |[PERFT]   |       | board area         |           |            |  |
|  |          |       | x176..303 y72..199 |           |            |  |
|  |          |       | (plain fill)       |           |            |  |
|  |          |       |                    |           +------------+  |
|  |          |       +--------------------+           | lower panel|  |
|  |(dial)    |                                        | y175..247  |  |
|  +----------+----------------------------------------+------------+  |
|                                                                      |
+----------------------------------------------------------------------+
```

The diagram is schematic, not to scale. Exact rectangles:

| Element | Rectangle (x0..x1, y0..y1) | Size | Colour |
|---|---|---|---|
| Black frame | everything outside x48..431, y24..247 | 48 px left and right, 24 px top (y0..23), 22 px bottom (y248..269) | `#000000` |
| Sidebar | 48..101, 24..247 | 54 x 224 | `#381d1d` |
| Top bar | 102..431, 24..49 | 330 x 26 | `#5f4e49` |
| Main area | 102..351, 50..247 | 250 x 198 | `#4b3533` |
| Upper right panel | 352..431, 50..174 | 80 x 125 | `#381d1d` |
| Lower right panel | 352..431, 175..247 | 80 x 73 | `#412928` |
| Pill in the lower right panel | 357..426, 231..242 | 70 x 12 | `#4b3533` |
| Board frame (4 px ring) | 172..307, 68..203 | 136 x 136 | `#381d1d` |
| Board area (no art baked in) | 176..303, 72..199 | 128 x 128 | `#4b3533`, the main-area fill. The checkerboard (`#5f4e49`, `#381d1d`) is the texture of the `board0` node drawn over it, not part of `background.png` |
| Three-line menu icon | 58..74, 30..45 | 17 x 16 | `#92989d` |
| `PVP` pill (active) | 54..95, 59..75 | 42 x 17 | `#dadcde` |
| `PVC` pill | 54..95, 81..97 | 42 x 17 | `#49545b` |
| `PERFT` pill | 54..95, 103..119 | 42 x 17 | `#49545b` |
| Round dial | 60..89, 205..234 | 30 x 30 | ring `#49545b`, fill `#1c1f20`, and a 120-pixel `#000000` glyph (rows y215..224, x61..88: a 28 px band at y219..220 with tapering wedges) |

The usable interface area is therefore x48..431, y24..247 (384 x 224); the black frame is part of the image, on top of any bars the integer scaling adds.

What the baked art implies, all Inferred: the three pills match the three modes of the disabled menu (see [KI-043](../known-issues.md#ki-043)), and the hidden `TextureButton` sits exactly on the `PVP` pill, so it looks like a placeholder for a sidebar button. The source layer behind the dial is named `music` and the README lists audio as not implemented, so the dial may be an audio control. The purpose of the right panels and the lower pill is Unknown: they carry no text.

The live scene shows no turn indicator, check indicator, game result, move list or captured-piece display. The result is only printed to the console ([KI-007](../known-issues.md#ki-007)).

### Grid, board and click mapping

`board_0.gd` uses `TILE_SIZE = 16` and `BOARD_OFFSET = Vector2(8, 8)`. `BOARD_OFFSET` is half a tile: it turns a tile's top-left into its centre for `Sprite2D` placement; it is not a margin.

- `grid_to_pixel(g) = g * 16 + (8, 8)`, in the local space of `board0`, whose origin is viewport (176, 72). Pieces and highlights are children of `board0`, so they follow it.
- Grid coordinates are `(file, 7 - rank_index)`, so grid y 0 is rank 8. The board is never flipped, including when Black is to move.
- Clicks use `get_local_mouse_position()` on `board0` followed by `floor(p / 16)`. Inferred from engine behaviour (not observed, headless): this stays correct under integer scaling because the local position is derived through the canvas transform.
- The board art is a standard checkerboard: a8 (top-left) is light, a1 (bottom-left) is dark.

| Square | Tile top-left | Sprite centre |
|---|---|---|
| a8 | (176, 72) | (184, 80) |
| h8 | (288, 72) | (296, 80) |
| a1 | (176, 184) | (184, 192) |
| h1 | (288, 184) | (296, 192) |
| e2 | (240, 168) | (248, 176) |

General form: `x = 176 + 16 * file`, `y = 72 + 16 * (7 - rank_index)`, with `rank_index` 0 for rank 1 (add 8 to each for the centre). The probe confirmed the a1 sprite at (184, 192), the e8 sprite at (248, 80) and the e2 selection marker at (248, 176).

### Other scenes

| Scene | Board art on screen (inclusive) | Background | Overlays |
|---|---|---|---|
| PvP | x176..303, y72..199 | full-screen `background.png` | promotion panel only |
| PvC, CvC, Perft | x0..127, y1..128 | none (clear colour) | PvC: promotion panel and one label, neither built in practice ([KI-001](../known-issues.md#ki-001)); CvC: two labels; Perft: promotion panel (analysis output goes to the console) |
| Main menu (`main.tscn`) | x192..319, y193..320 | none | none (`setup_main_menu_ui()` is not called) |

PvC, CvC, Perft and the menu use a `Sprite2D` named `Board0` showing the whole 480 x 270 `board0.png` centred on its position. At position (64, 64) the texture's top-left is (-176, -71), and the opaque board art (image x176..303, y72..199) lands at screen y 1..128 while pieces use a grid starting at y 0 ([KI-075](../known-issues.md#ki-075)). At (256, 256) the menu's board art ends at y 320, so its bottom 51 rows (y270..320) lie below the 270 px viewport ([KI-044](../known-issues.md#ki-044) gives the same extents, x192..320 by y193..321 with exclusive upper bounds). The 256 position is a leftover of the removed 512 x 512 base size in `window_dpi.gd` (Inferred; the file is unreferenced, see [KI-076](../known-issues.md#ki-076)).

## Asset inventory

Every file under `assets/` and `aseprite/`, plus the two icon files at the project root. Sizes are bytes as committed.

| Path | Bytes | Type and dimensions | Used by | Notes |
|---|---|---|---|---|
| `assets/sprites/board_sheet.png` | 1,671 | PNG RGBA 112 x 64 | all board scenes (via atlas lookup) | Sprite atlas, 7 x 4 cells of 16 x 16. |
| `assets/sprites/board_sheet.json` | 3,797 | Aseprite JSON, 26 slices | all board scenes (read at runtime with `FileAccess`) | Slice name to rectangle map. |
| `assets/textures/backgrounds/background.png` | 2,328 | PNG RGBA 480 x 270, fully opaque, 9 colours | PvP `background` | Sidebar, bars, panels, baked black frame. |
| `assets/textures/backgrounds/board0.png` | 1,265 | PNG RGBA 480 x 270, only the 128 x 128 board is opaque | PvC, CvC, Perft, main menu `Board0` | Board art at x176..303, y72..199, with baked label glyphs. |
| `assets/textures/backgrounds/board0.json` | 634 | Aseprite JSON, array form, slice `board0` at (176, 64, 128, 128) | nothing | Stale: the art is at y 72. |
| `assets/textures/backgrounds/backgroundBGLayer_.png` | 595 | PNG RGBA 480 x 270, fully transparent | nothing | No non-transparent pixel. |
| `assets/fonts/SheepyK4.ttc` | 29,340 | TrueType collection, two faces: Sheepy K4 Regular and Bold, version 1.1 | `main.gd` (disabled menu) only | Licence unstated ([KI-055](../known-issues.md#ki-055)). |
| `icon.png` | 1,010 | PNG RGBA 256 x 256, 5 colours | `config/icon`; Discord thumbnail URL in `deploy.yml` ([KI-047](../known-issues.md#ki-047)) | The `n0` knight scaled 16x, except one source pixel (4, 9). |
| `chess.ico` | 100,703 | ICO, 6 entries: 16, 32, 48, 64, 128, 256 px | `config/windows_native_icon` | The 256 px entry is an embedded PNG of 1,009 bytes whose decoded pixels equal `icon.png` (1,010 bytes), so the two are pixel-identical but not byte-identical; the other entries were not compared. |
| `aseprite/CHESS_UI.aseprite` | 9,010 | Aseprite 480 x 270, 1 frame, 21 layers | art source | Hidden from Godot by `aseprite/.gdignore`. |
| `aseprite/board_sheet.aseprite` | 3,577 | Aseprite 112 x 64, 1 frame, 3 layers, 26 slices | art source | Same. |

Each PNG, the font and `icon.png` also has a `.import` sidecar (762 to 986 bytes) that must travel with it; they carry the resource uids the scenes reference. Import settings, identical for all five PNGs: importer `texture`, type `CompressedTexture2D`, `compress/mode=0` (lossless), `mipmaps/generate=false`, `process/fix_alpha_border=true`, `process/premult_alpha=false`, `process/size_limit=0`. Filtering is not an import setting; it comes from the project default and from node properties. The font imports with `font_data_dynamic` into a `FontFile` (`antialiasing=1`, `hinting=1`, `generate_mipmaps=false`, `disable_embedded_bitmaps=true`, `allow_system_fallback=true`, `compress=true`).

`board_sheet.json` must reach exported builds because the scripts open it by path at runtime. A `--export-pack` run with Godot 4.7.2 on a scratch copy listed `res://assets/sprites/board_sheet.json` among the stored files (preset `export_filter="all_resources"`, empty `include_filter`). CI exports with Godot 4.5 ([KI-050](../known-issues.md#ki-050)); whether 4.5 packs the file the same way was not tested.

## Sprite atlas

`assets/sprites/board_sheet.png` is 112 x 64: 7 columns by 4 rows of 16 x 16 cells. Two cells are empty.

```text
        x=0      16       32        48       64        80       96
y=0     p0       n0       b0        r0       q0        k0       k0_santa
y=16    p1       n1       b1        r1       q1        k1       k1_santa
y=32    move     capture  selected  moved    moved_    (empty)  (empty)
y=48    p_aura   n_aura   b_aura    r_aura   q_aura    k_aura   k_santa_aura
```

### JSON structure

`board_sheet.json` is Aseprite's JSON export in hash form:

- `frames`: an object with one key, `board_sheet.aseprite`, frame (0, 0, 112, 64), duration 100.
- `meta`: `app`, `version` ("1.3.16.1-x64"), `format` ("RGBA8888"), `size` (112 x 64), `scale`, an empty `frameTags`, `layers` (`aura`, `pieces`, `moves`) and `slices`.
- `meta.slices`: 26 entries. Each has `name`, `color` (always `#0000ffff`, unused by the code) and `keys`, a list with exactly one key `{frame: 0, bounds: {x, y, w, h}}`.

The slice names and bounds equal those stored in `aseprite/board_sheet.aseprite`. `board0.json` differs in form: `frames` is an array, there is no `layers` list, and it has a single slice.

### Slices by role

All slices are 16 x 16. The suffix `0` is the white side and `1` the black side, matching `decode_piece`'s colour (0 for the white bit, 1 for the black bit).

| Role | Count | Names and origin (x, y) |
|---|---|---|
| White pieces | 6 | `p0` (0,0), `n0` (16,0), `b0` (32,0), `r0` (48,0), `q0` (64,0), `k0` (80,0) |
| Black pieces | 6 | `p1` (0,16), `n1` (16,16), `b1` (32,16), `r1` (48,16), `q1` (64,16), `k1` (80,16) |
| Seasonal kings | 2 | `k0_santa` (96,0), `k1_santa` (96,16) |
| Move markers | 5 | `move` (0,32), `capture` (16,32), `selected` (32,32), `moved` (48,32), `moved_` (64,32) |
| Auras | 7 | `p_aura` (0,48), `n_aura` (16,48), `b_aura` (32,48), `r_aura` (48,48), `q_aura` (64,48), `k_aura` (80,48), `k_santa_aura` (96,48) |

In `meta.slices` the black piece row (`k1`, `q1`, `r1`, `b1`, `n1`, `p1`) and the aura row (`k_santa_aura`, `k_aura`, `q_aura`, `r_aura`, `b_aura`, `n_aura`, `p_aura`) are listed in reverse order; the white piece row, the two santa kings (`k0_santa`, `k1_santa`) and the markers are in natural order. Order has no effect on lookup, which is by name.

### How scripts look slices up

Each of the four board scripts carries its own copy of the loader (`load_aseprite_assets`, `get_slice_texture`); the steps are in [ui-and-scenes, section 4](../architecture/ui-and-scenes.md#4-atlas-loading-the-code-contract). What matters for art: lookup is by slice name, only the first key of each slice is read (a slice cannot carry per-frame bounds), and the `frames`, `layers` and `color` fields are ignored. A name that is not in the JSON raises `Invalid access to property or key '<name>' on a base object of type 'Dictionary'` and `get_slice_texture` returns null (reproduced in the 4.7.2 probe).

Names are built in code from these patterns (the strings are the only link between art and code):

| Pattern | Built from | Where |
|---|---|---|
| `<p/n/b/r/q/k><0/1>` | piece type letter plus colour digit | all scenes |
| `k<0/1>_santa` | `"k" + colour + "_santa"` in season | PvP `refresh_visuals` |
| `<type>_aura`, `k_santa_aura` | piece type plus `_aura`; `k_santa` plus `_aura` in season | PvP `select_piece` |
| `selected`, `move`, `capture`, `moved`, `moved_` | literals | see [Highlights](#highlights-last-move-and-auras) |
| `q0`, `r0`, `b0`, `n0` | promotion button icons at creation, replaced by the pawn's colour when promotion starts | PvP |

Slice usage by scene: PvP uses all 26; PvC and Perft use the 12 pieces plus `selected`, `move`, `capture` and `moved`; CvC uses the 12 pieces plus `moved`.

### Pixel facts

- Pieces: 1-bit alpha, a `#000000` outline, three shades per side. The bottom row (y 15) of every piece cell is empty, so pieces sit one pixel above the tile bottom. Occupied extents inside the cell: `p` (3,5)-(12,14); `n` and `b` (2,2)-(13,14); `r` (2,3)-(13,14); `q` and `k` (1,2)-(14,14); the santa kings (1,0)-(15,14), which touch the right and top edges.
- Markers and auras (opaque pixels; extents inside the cell):

| Slice | Opaque px | Extent |
|---|---|---|
| `move` | 12 | (6,6)-(9,9) |
| `capture` | 32 | (0,0)-(15,15) |
| `selected` | 64 | (0,0)-(15,15) |
| `moved`, `moved_` | 28 each (`#4b3533`) | (0,0)-(15,15) |
| `p_aura` | 24 | (2,4)-(13,14) |
| `n_aura`, `q_aura`, `k_aura`, `k_santa_aura` | 30, 38, 32, 18 | (1,1)-(14,13) |
| `r_aura` | 28 | (1,2)-(14,13) |
| `b_aura` | 108 (28 opaque, 80 at alpha 117) | (1,1)-(14,13) |

In the sheet's opaque-pixel masks (no frame was rendered), `capture` is four corner brackets of 4 px by 4 px, `selected` is a 1 px frame with one extra pixel inside each corner, `moved` and `moved_` are borders of alternating dots (one dot in two along each edge), and each aura is a thin outline slightly larger than the matching piece. `moved` and `moved_` share no opaque pixel (28 + 28 = 56 in their union), so they are complementary phases of one border (Inferred: alternating them at 2 fps makes the dots appear to shift by one pixel). Inferred: the auras are halos that peek out from behind the piece.

## Board and background art

`background.png` and `board0.png` are both 480 x 270 flattened exports of `CHESS_UI.aseprite`; the background has 9 colours, the board image 4 (two squares, the label colour, transparent).

- The board image is transparent outside the 128 x 128 board. Squares are 16 x 16, alternating `#5f4e49` and `#381d1d`.
- 89 pixels of `#4b3533` form label glyphs of about 3 x 3 pixels at the top row and the left column of squares (the `labels` layer). They read as file and rank labels (Inferred). They are pixels of the texture, so they cannot follow a flipped board.
- `background.png` has no board; the 4 px ring at 172..307 x 68..203 is the frame around the board area.
- The hidden `BGStensil` node holds an embedded 480 x 270 flattened copy of every layer of `CHESS_UI.aseprite`: the background layers, the normally hidden `Board` group (a mock mid-game position with a selected piece, move markers and last-move frames) and the `palette` swatches in the top-left corner (x1..36, y1..111). The scene never shows it (`visible = false`, `z_index = -1`, no script reference); Inferred: it is kept as a design reference.

## Highlights, last move and auras

| State | Trigger | Slice | Placed on | Cleared when | Scenes |
|---|---|---|---|---|---|
| Selection frame | Click on a piece of the side to move | `selected` | the piece's square | deselect, move, undo, promotion start | PvP, PvC, Perft |
| Aura | same click | `<type>_aura`, or `k_santa_aura` for the king in season | the piece's square, after the frame | same | PvP only |
| Quiet-move marker | each legal target that is empty | `move` | the target | same | PvP, PvC, Perft |
| Capture marker | target occupied, or a pawn moving to another file onto an empty square (en passant) | `capture` | the target | same | PvP, PvC, Perft |
| Last move | after a completed move, a completed promotion, and after undo (re-marks the previous move from the move list) | `moved` + `moved_` (animated) in PvP; static `moved` elsewhere | start and end squares | the next move or undo | all four |

Notes:

- Selecting a piece spawns the frame, then the aura, then one marker per legal target (4 sprites for the e2 pawn from the start position: frame, aura, two markers; measured).
- Everything lives under `Highlights`, which is created before `Pieces`: highlights are drawn beneath pieces. Within `Highlights`, creation order decides, so a new selection marker is drawn over an older last-move marker. Capture brackets span the full cell, and auras extend about one pixel past the piece's top (and past its sides for pawns, knights, bishops and rooks), so both stay partly visible around a piece (measured extents; the visual effect is Inferred).
- The last-move marker in PvP is an `AnimatedSprite2D` with one animation `default`, frames `moved` and `moved_`, 2 fps, looping: one frame per 0.5 s (measured). PvC, CvC and Perft show a static `moved` and never use `moved_`.
- `spawn_move_highlight` calls `add_animation("default")` on a new `SpriteFrames` that already has that animation. The 4.7.2 probe logged `SpriteFrames already has animation 'default'.` twice per `update_last_move_visuals` call. The animation configured afterwards is intact in the probe (`default`, looping, 2 fps, frames `moved` and `moved_`), which is why [KI-042](../known-issues.md#ki-042) treats the errors as non-fatal; no frame was rendered, so the blink itself was not observed.
- Seasonal kings: `is_christmas_season()` is true from 1 December to 6 January inclusive by the local system date, evaluated on every `refresh_visuals` and `select_piece`. Only PvP implements it. On 2026-11-27 the season was inactive, so the santa path was verified by reading the code and the slice names, not at runtime.

## Overlay UI

### Promotion panel

Built in `setup_ui` of PvP, PvC and Perft (and the orphaned `player_vs_player.gd`): a `PanelContainer` holding an `HBoxContainer` with four `Button` nodes in the order Q, R, B, N, inside a new `CanvasLayer` so it is positioned in viewport coordinates.

- Position: the script sets `anchors_preset = PRESET_CENTER`, then `position = Vector2(10, 52)`. The preset has no effect: the probe read all four anchors as 0, so `position` alone decides (see [ui-and-scenes, section 3.8](../architecture/ui-and-scenes.md#38-promotion-ui)). Measured in the probe: panel rectangle (10, 52, 108, 24); buttons 24 x 24 at x 10, 38, 66, 94 (4 px separation). Each button has `custom_minimum_size` 16 x 16, grown to 24 x 24 by the default theme, with a 16 x 16 icon.
- Icons: PvP gives each button the white slice (`q0` and so on) at creation and sets the pawn's colour in `start_promotion`; PvC and Perft set the icons only in `start_promotion`.
- Behaviour: hidden until `attempt_move` returns 2; shows, clears the selection markers, and sets `is_promoting`, which blocks board clicks and undo (PvP still quits on Q or Esc). There is no cancel ([KI-016](../known-issues.md#ki-016)).
- The rectangle spans x10..117, y52..75 in the viewport. In PvP that covers part of the black margin (x10..47), the sidebar, the whole `PVP` pill (54..95 x 59..75) and a strip of the main area (x102..117), and it is far from the board (x176..303). Inferred: the constants come from the earlier layout with the board at the top-left (the board was 0..128 square, so this rectangle sat inside it); the same constants appear in the other scenes. No register entry covers this.

### Labels

| Scene | Label | Text | Position | Font |
|---|---|---|---|---|
| PvC | `thinking_label` | `Computer thinking...` (shown while `ai_thinking`) | (10, 140) | size 8 override |
| CvC | `thinking_label` | `<White/Black> thinking...` | (10, 140) | size 8 override |
| CvC | `status_label` | `Move N`, `Move N - <side>'s turn`, `Game Over - White wins!` and similar | (10, 150) | size 8 override |
| PvP, Perft | none | n/a | n/a | n/a |

Labels sit on a `CanvasLayer` below the top-left board of those scenes. The probe measured minimum sizes of 80 x 12 for `Computer thinking...` and 87 x 12 for `Move 12 - White's turn`. No colour override is set. In PvC the label is never created in practice because `_ready` aborts earlier ([KI-001](../known-issues.md#ki-001)); PvC's game over is console-only ([KI-038](../known-issues.md#ki-038)).

## Input affordances

All input is raw key codes and mouse events; the project defines no `InputMap` actions (probe). The scripts handle only `InputEventKey` and left-button `InputEventMouseButton`, and add no touch, gamepad, right-click, drag-and-drop or board-hover handling and no keyboard navigation. Engine defaults that might still apply (touch-to-mouse emulation, focus navigation of the default-theme buttons) were not tested.

| Input | Action | Scenes | Notes |
|---|---|---|---|
| Left click on a piece of the side to move | Select; show markers | PvP, PvC, Perft | PvC lets only the human colour select. |
| Left click on the selected piece | Deselect | same | |
| Left click on a legal target | Move; if a pawn reaches the last rank, open the promotion panel | same | `attempt_move` returns 2 for promotion. |
| Left click on another own piece | Re-select | same | |
| Left click on an empty square, an opponent's piece or a non-target square | Deselect | same | A click outside the board is ignored and keeps the selection. |
| Left arrow | Undo one ply (PvC undoes two: the engine reply and the player's move) | PvP, PvC, Perft | No echo guard, so holding the key rewinds repeatedly ([KI-041](../known-issues.md#ki-041)). No redo. |
| Q or Escape | Quit without confirmation | PvP only (the menu script handles Q only) | PvC, CvC and Perft have no quit key and the window is fullscreen without chrome ([KI-039](../known-issues.md#ki-039)). |

PvP reads the mouse with `get_local_mouse_position()`; PvC and Perft read `event.position`. Input is ignored while a promotion is pending, while the engine thinks (PvC) and while perft analysis runs (Perft). CvC has no input handler at all. Code-level details are in [ui-and-scenes](../architecture/ui-and-scenes.md).

## Fonts and text

- The bundled font `assets/fonts/SheepyK4.ttc` is a TrueType collection with two faces (Regular, Bold; version 1.1). Its name table (description field) reads `Font inspired by and mostly taken directly from a PC game called "Sheepy: A Short Adventure" and added in my own style`, and its licence-description field reads `It's free`. The redistribution terms are otherwise unstated ([KI-055](../known-issues.md#ki-055)). The import file sets no face index, so Godot's default, face 0 (Regular), applies (Inferred).
- Only `main.gd` loads it, inside `setup_main_menu_ui()`, which is never called ([KI-043](../known-issues.md#ki-043)). That function builds a `Theme` with `default_font` set to the font and `default_font_size = 8` (`CUSTOM_FONT_SIZE`) on a `PanelContainer`, so the theme cascades to its children, and sets nearest filtering on the panel. The README lists a custom pixel font as an integrated feature; in the live scenes no text uses it.
- All live text (the PvC and CvC labels) uses the engine's built-in default font, reported by the probe as Open Sans SemiBold, with `font_size` overridden to 8. `gui/theme/custom` and `gui/theme/custom_font` are unset.
- `gui/fonts/dynamic_fonts/use_oversampling=false` is set in `project.godot`. Inferred: it keeps glyph rasterisation at the 480 x 270 base size instead of the scaled window size.
- The `PVP`, `PVC` and `PERFT` pill texts and the menu icon are pixels in `background.png`, not text nodes.

## Art pipeline

### Sources and outputs

```text
aseprite/board_sheet.aseprite --> assets/sprites/board_sheet.png + board_sheet.json
aseprite/CHESS_UI.aseprite    --> assets/textures/backgrounds/background.png
                              --> assets/textures/backgrounds/board0.png (+ stale board0.json)
                              --> embedded textures inside player_vs_player.tscn
```

Each output was compared with a fresh composite of its source, decoded with the Python standard library:

| Output | Source selection | Result |
|---|---|---|
| `board_sheet.png` | all three layers | 0 pixels differ |
| `board_sheet.json` slices | slice table | the 26 names and bounds match |
| `background.png` | visible layers, excluding `palette` (the `Board` group is hidden) | 0 pixels differ; the `background` node's recorded source hash equals the MD5 of the current `CHESS_UI.aseprite` |
| `board0.png` | layers `board0` and `labels` | 0 pixels differ (the `board0` layer alone differs by the 89 label pixels) |
| `board0.json` | slice `board0` | stale: records y 64, the source slice is at y 72 |
| Embedded board texture (PvP) | layers `board0` and `labels` | identical to `board0.png` (0 differing pixels in the probe) |
| Embedded `BGStensil` texture (PvP) | all layers, hidden included | 88 pixels differ from a fresh all-layer composite. All 88 are the ring of the round dial (x60..89, y205..234): `#49545b` in the source layers, `#dadcde` in the embedded texture. Why the embedded copy differs is Unknown |

The `board0` and `BGStensil` nodes record different source hashes from the current file's MD5, although `board0`'s pixels match. Whether those hashes mean stale exports or a different hashing scheme is Unknown.

`CHESS_UI.aseprite` has one 480 x 270 frame and 21 layers (5 groups and 16 image layers):

- `BGLayer` group: `background`, `right panel` (group: `right panel bg`), `top bar`, `side panel` (group: `panel`, `music`, `Modes` group with `side buttons` and `texts`, and `3 lines`), `darkness` (the full-canvas black layer that creates the frame), `border`.
- `Board` group (hidden): `board0`, `labels`, `pieces`, `aura`, `moves`. It has one slice, `board0`, at (176, 72, 128, 128).
- `palette` (the swatch layer): absent from `background.png` and `board0.png`, present in the `BGStensil` texture.

`board_sheet.aseprite` has the layers `aura`, `pieces`, `moves` and the 26 slices. The layer and slice tables were read from the file's layer and slice chunks (documented Aseprite binary format); pixel content was compared as above.

### The editor plugin that is not in the repo

The scene metadata (`_aseprite_wizard_config_` on `background`, `board0` and `BGStensil` in `player_vs_player.tscn`) records an editor plugin's export configuration: source `res://aseprite/CHESS_UI.aseprite`, per-node output folder and name, layer lists, `slice`, `only_visible` and `embed_tex`. The three nodes differ: `background` exports to `res://assets/textures/backgrounds` as `background` with `only_visible` true and the key `o_ex_p` set to `palette` (Inferred: a layer-exclusion pattern, consistent with the swatches being absent from `background.png`); `board0` embeds the texture with layers `board0` and `labels` and slice `board0`; `BGStensil` embeds everything with `only_visible` false. The plugin is not in the repository (`addons/` is gitignored and absent, `editor_plugins` is empty), so a fresh clone renders the committed outputs but cannot regenerate them with the same tool ([KI-077](../known-issues.md#ki-077)). The name "Aseprite Wizard" comes from the metadata key, from that register entry, and from `README.md`, which lists "Custom pixel art pipeline using Aseprite Wizard addon". With the plugin absent, that the key belongs to that addon is Inferred. The Aseprite version recorded in the JSON is 1.3.16.1-x64; the exact export settings that produced the committed PNGs and JSON are Unknown.

### Checklist: add or change an atlas slice

Inferred from the current files and the loader. Run it for every new marker, aura, piece or seasonal variant.

1. Proposed: before editing, export the unmodified `board_sheet.aseprite` with your settings and confirm that the PNG has 0 pixels differing from the committed `board_sheet.png` and that the slice names and bounds equal the committed JSON. The export settings that produced the committed files are Unknown ([The editor plugin that is not in the repo](#the-editor-plugin-that-is-not-in-the-repo)), so this round trip is the only way to learn whether yours match.
2. In `aseprite/board_sheet.aseprite`, draw in a free 16 x 16 cell (free: (80, 32) and (96, 32)) or extend the canvas by whole 16 px rows or columns. Nothing in the code depends on the PNG size. Pick the layer by row, as the current file does (measured from the layer cels): `pieces` holds the two piece rows (y 0 and y 16, santa kings included), `moves` holds the marker row (y 32, so both free cells), `aura` holds the aura row (y 48). Keep 1-bit alpha unless translucency is the point (`b_aura` is the only precedent).
3. Add a 16 x 16 slice named per the patterns above. Follow existing naming: side digit for pieces, `_aura` suffix for auras, `_santa` for the seasonal kings. Note the existing irregularities (`k0_santa` against `k_santa_aura`, and `moved_` with a trailing underscore as the second animation frame) before choosing a scheme.
4. Export the sheet PNG and a JSON that lists slices (and layers), overwriting `assets/sprites/board_sheet.png` and `board_sheet.json` under the same file names so the `.import` sidecar and uid stay valid. Without the plugin, use Aseprite's own exporter and match the committed JSON's shape (`frames` keyed `board_sheet.aseprite`, `meta.slices`, hash form; see [JSON structure](#json-structure)). No command line or settings are given here because none were verified.
5. Reimport in Godot (open the editor, or `godot --headless --path C.H.E.S.S --editor --quit`) and commit the PNG, JSON and `.aseprite` together.
6. Reference the slice by name through `get_slice_texture` in each scene that needs it. Each scene owns a loader copy, but every copy reads all of `meta.slices` into a dictionary, so a new slice resolves by name in every scene without loader changes; only the code that requests the name is per scene. Animated markers are two slices plus an `AnimatedSprite2D`, not a multi-key slice.
7. Check that a missing name fails loudly: a typo raises the `Dictionary` access error above and, outside PvP's `spawn_highlight`, passes null on.
8. Verify in the game: launch the PvP board (`godot --path C.H.E.S.S`, see [getting-started](../development/getting-started.md)), trigger the code path that uses the slice (for a marker or aura, click a piece of the side to move), then quit with Q or Esc. To check another scene, launch its `.tscn` directly; those scenes have no quit key, and [RUN-03](../development/troubleshooting.md#run-03) covers a closable window.
9. Proposed: add a SceneTree check script that loads the JSON and asserts every name in the table above exists, and re-run the pixel comparison used for this page after each export.

### Checklist: change the PvP background or board

Inferred from `player_vs_player.tscn`, `board_0.gd` and the pipeline table above.

1. Edit `aseprite/CHESS_UI.aseprite`. If the board moves or resizes, update `board0` offsets and the `AtlasTexture` region in `player_vs_player.tscn`; the script positions are board-local and need no change as long as tiles stay 16 px.
2. Re-export `background.png` (visible layers, no `palette`) and `board0.png` (`board0` and `labels`). The PvP board texture is embedded in the scene, so it needs the plugin or a manual swap. Proposed: point the `AtlasTexture` at `assets/textures/backgrounds/board0.png` (the same pixels, measured) to remove the dependency on the embedded copy.
3. Regenerate or delete `board0.json`, which no code reads.
4. For PvC, CvC and Perft, which draw `board0.png` at (64, 64), re-check the 1 px offset and the global-coordinate click mapping ([KI-075](../known-issues.md#ki-075)).
5. Inferred: keep overlay elements inside x48..431, y24..247 (the area the baked art leaves for the interface) and on integer coordinates.

### Checklist: add an overlay element in a live scene

Inferred from `setup_ui` and `main.gd`.

1. Add it on a `CanvasLayer` so coordinates are viewport pixels. For PvP, avoid the baked sidebar pills and panels unless the element is meant to replace them.
2. Use integer positions and sizes. Texture nodes inherit nearest filtering from the project default.
3. For text, follow `main.gd`: a `Theme` with `default_font` and `default_font_size = 8`, applied to a container so it cascades.
4. If it blocks input, gate the scene's `_input` the way `is_promoting` does and keep the quit key reachable ([KI-039](../known-issues.md#ki-039)).

### Checklist: add a seasonal or alternate piece skin

Inferred from the `_santa` precedent in PvP: two piece slices (`k0_santa`, `k1_santa`), one aura slice (`k_santa_aura`), a date predicate (`is_christmas_season()`), and the two code sites that switch the slice name: `refresh_visuals` (the piece) and the aura match in `select_piece`. The promotion buttons are built from `q`, `r`, `b` and `n` only, so a king skin leaves them alone; a skin for one of those four would also have to reach the promotion icons (`setup_ui` and `start_promotion`), which the santa precedent does not exercise. Only the king is handled today, and only in PvP.

## Design debt

Per-scene visual drift. The full code-level drift matrix (click coordinates, null-texture guards, promotion icons, quit keys and more) is owned by [ui-and-scenes, section 5.3](../architecture/ui-and-scenes.md#53-drift-matrix).

| Visual feature | PvP | PvC | CvC | Perft |
|---|---|---|---|---|
| Full-screen background | yes | no | no | no |
| Board node | `TextureRect` with atlas region at (176, 72) | `Sprite2D` at (64, 64) | same | same |
| Aura on selection | yes | no | no | no |
| Last-move marker | 2-frame animation | static | static | static |
| Seasonal kings | yes | no | no | no |
| On-screen text | none | one label | two labels | none |

Items and where they stand. The Severity column is copied from the register entry that describes the item (the highest, if several do); entries cited only for context do not set it. "Unregistered" means no entry covers the item.

| Item | Evidence | Register | Severity |
|---|---|---|---|
| No on-screen result, turn or check feedback | scene tree has no such nodes | [KI-007](../known-issues.md#ki-007), [KI-038](../known-issues.md#ki-038) | major |
| Promotion panel placed for a top-left board | panel at (10, 52) overlays the PvP margin, sidebar and `PVP` pill, away from the board ([Promotion panel](#promotion-panel)) | none | unregistered |
| Last-move marker contrast 1.44 and 1.36 against the squares | computed from the palette | none | unregistered |
| Black-side piece fill contrast 1.04 against light squares | computed from the palette ([Palette](#palette)) | none | unregistered |
| Labels placed for a top-left board | labels at (10, 140) and (10, 150) | none | unregistered |
| Held Left arrow rewinds repeatedly | no echo guard | [KI-041](../known-issues.md#ki-041) | minor |
| Two engine errors per last-move update | reproduced at runtime in Godot 4.7.2 | [KI-042](../known-issues.md#ki-042) | minor |
| No quit key outside PvP | fullscreen, no window chrome | [KI-039](../known-issues.md#ki-039) | minor |
| `main.tscn` board at (256, 256) | art at x192..319, y193..320; the bottom 51 rows are below the viewport | [KI-044](../known-issues.md#ki-044), [KI-043](../known-issues.md#ki-043) | minor |
| Baked sidebar is decoration; hidden `TextureButton` stub; menu unreachable | no connections; `setup_main_menu_ui()` not called | [KI-043](../known-issues.md#ki-043), [KI-076](../known-issues.md#ki-076) | minor |
| Fixed board orientation and baked labels | no flip; labels are texture pixels | [KI-038](../known-issues.md#ki-038) covers the missing colour choice only | minor (partial) |
| `board0.json` records slice y 64; art and source are at y 72 | JSON against `board0.png` and `CHESS_UI.aseprite`; nothing reads the file | [KI-076](../known-issues.md#ki-076) lists it as unreferenced; [KI-044](../known-issues.md#ki-044) notes in its evidence that the slice says y=64, and its menu extents agree with the measurement on the PNG (y193..320 inclusive) | info |
| 1 px art/grid offset in PvC, CvC, Perft | art at y 1..128 against grid from y 0 | [KI-075](../known-issues.md#ki-075) | info |
| Hidden `BGStensil` and `TextureButton` nodes | not referenced by any script | [KI-076](../known-issues.md#ki-076) | info |
| Unused assets: `backgroundBGLayer_.png`, `board0.json`; the font used only by the disabled menu | no references | [KI-076](../known-issues.md#ki-076); the font's licence is [KI-055](../known-issues.md#ki-055) | info (font licence: minor) |
| Orphaned scripts: `player_vs_player.gd` (64 px tile, preloads of missing files), `window_dpi.gd` | unreferenced | [KI-076](../known-issues.md#ki-076) | info |
| Art pipeline not reproducible from the repo | plugin absent | [KI-077](../known-issues.md#ki-077) | info |
| Per-scene copies of the loader, constants and input | [ui-and-scenes, section 5.3](../architecture/ui-and-scenes.md#53-drift-matrix) | [KI-075](../known-issues.md#ki-075) | info |

Proposed: add the four unregistered rows to the register. Two of them reach players of the default PvP scene (the panel placement, whenever a pawn promotes, and the last-move marker contrast, after every move); the black-side fill contrast applies to every game, and the label placement matters only in the off-default scenes. Then, ordered by what a player sees first: add an on-screen result and turn indicator; move the promotion panel and labels next to the board in screen coordinates; share one board-view helper (atlas loader, coordinate conversion, highlights) so a fix lands once; delete or relocate the dead nodes and files. The roadmap owns sequencing; see [roadmap](../roadmap.md).

## Unknown

- The exact Aseprite export settings (or plugin version) behind the committed PNG and JSON files.
- Whether the differing recorded hashes on the PvP `board0` and `BGStensil` nodes mean stale exports, and why the embedded `BGStensil` texture differs from the source in the dial ring.
- The intended purpose of the right panels, the lower pill and the dial.
- The behaviour of the real fullscreen window at any specific resolution; scaling results above are arithmetic, not observation.
- Whether Godot 4.5, which CI uses, packs `board_sheet.json` exactly as 4.7.2 did.
- The minimum supported resolution.
