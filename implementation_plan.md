# Parametric Ziploc & Kirkland Signature Bag Box Holder — Implementation Plan

## Goal Description
Design a fully parametric, 3D-printable holder in **SolidCraft** for horizontal cardboard Ziploc, Kirkland Signature, and Winco bag/glove boxes. Each holder features:
- An **open-top rectangular sleeve** with sliding clearance so cardboard boxes drop in smoothly from above.
- A **swooping front cutout** with retaining side ears and a low front lip so bags/gloves pull out effortlessly without the box tipping forward.
- **Four recesses for `60 × 10 × 3 mm` neodymium bar magnets** on the back face (2 top, 2 bottom, `2.6 mm` deep so magnets sit **0.4 mm proud** for direct fridge contact + thin protective tape).
- **Support-free pointed-top honeycomb (hexagon) cutouts** on the side walls and base to cut filament usage and weight while keeping the back wall solid (`5.6 mm` thick) to withstand strong neodymium pull forces.
- **Prusa MK4S (`250 × 210 × 220 mm`) print-bed compatibility**: holders ≤ `245 mm` wide print as a single piece; holders > `245 mm` wide split cleanly down the center (`X = 0`) into Left & Right halves joined by **interlocking bowtie keys**.

---

## Confirmed Decisions
- **Fresh SolidCraft document**: Will call `new_design` so `wand_display` is untouched, and save to `/home/robb/Projects/3D/Ziploc Bag Boxes/ziploc_holder.sc`.
- **Magnets**: 4× `60 × 10 × 3 mm` neodymium bar magnets per holder (`2 top + 2 bottom`, symmetric about `X = 0`). Recess depth `2.6 mm` leaves magnets **`0.4 mm` proud** (room for thin electrical/painter's tape to prevent fridge scratches and add grip). Back wall thickness `5.6 mm` keeps a full `3.0 mm` solid wall behind every magnet.
- **Prusa MK4S bed limit**: Build volume `250 × 210 × 220 mm`. Any holder with `outer_w > 245 mm` is exported as a **2-piece split** (Left half + Right half + Bowtie Keys). Every split holder's Left half, Right half, and Bowtie Keys still fit together on a **single MK4S print bed** side-by-side!

---

## Parametric Architecture

### Coordinate System
- **X (Width)**: Centered on `0` (`-outer_w/2` to `+outer_w/2`), left-to-right across the fridge.
- **Y (Depth)**: Centered on `0`, with **Front** at `-outer_d/2` (dispenser side) and **Back** at `+outer_d/2` (fridge side).
- **Z (Height)**: Base sits on `Z = 0` (print bed) up to `Z = outer_h` (open top rim).

### User Parameters

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `box_w` | `285 mm` | Cardboard box width (X, horizontal) — defaults to Ziploc Gallon |
| `box_d` | `77 mm` | Cardboard box depth (Y, front-to-back) |
| `box_h` | `127 mm` | Cardboard box height (Z, vertical) |
| `clearance` | `2.5 mm` | Sliding fit clearance added to `box_w` and `box_d` |
| `wall_t` | `3.0 mm` | Side, front, and bottom wall thickness |
| `r_outer` | `4.0 mm` | Exterior vertical corner fillet radius |
| `swoop_ear_w` | `24 mm` | Width of left/right front retaining tabs (measured from inner walls) |
| `swoop_lip_h` | `18 mm` | Height of front retaining lip above inner floor |
| `swoop_r` | `12 mm` | Smooth fillet radius on front swoop transitions |
| `mag_len` | `60.0 mm` | Neodymium bar magnet length (horizontal) |
| `mag_w` | `10.0 mm` | Neodymium bar magnet width (vertical) |
| `mag_fit` | `0.5 mm` | Fit clearance added to `mag_len` and `mag_w` (`60.5 × 10.5 mm` pocket) |
| `mag_recess_depth` | `2.6 mm` | Depth of back magnet pockets (leaves 3.0 mm magnet 0.4 mm proud) |
| `mag_edge_margin` | `10.0 mm` | Distance from top/bottom outer edges to magnet pockets |
| `mag_end_margin` | `8.0 mm` | Distance from left/right outer edges to magnet pockets |
| `hex_d` | `16.0 mm` | Pointed-top hexagon flat-to-flat diameter |
| `hex_rib` | `3.2 mm` | Solid rib thickness between adjacent hexagons |
| `hex_border` | `8.0 mm` | Solid frame border around honeycomb cutout regions |
| `center_rib_w` | `24.0 mm` | Solid center strip along `X = 0` on the base (keeps split seam & bowtie pockets in solid material) |
| `bowtie_len` | `20.0 mm` | Total bowtie key length spanning across `X = 0` (`±10 mm`) |
| `bowtie_w` | `12.0 mm` | Outer end width of bowtie key |
| `bowtie_neck` | `7.0 mm` | Narrow center waist width of bowtie key |
| `bowtie_tol` | `0.15 mm` | Per-side print clearance between bowtie key and pocket |

### Derived Parameters (Expressions)
- `back_wall_t = wall_t + mag_recess_depth` (`5.6 mm` — keeps a full `3.0 mm` solid wall behind the magnet pockets)
- `inner_w = box_w + clearance`, `inner_d = box_d + clearance`, `inner_h = box_h`
- `outer_w = inner_w + 2 * wall_t` (`box_w + 8.5 mm`)
- `outer_d = inner_d + wall_t + back_wall_t` (`box_d + 11.1 mm`)
- `outer_h = inner_h + wall_t` (`box_h + 3.0 mm`)
- `hex_px = hex_d + hex_rib` (`19.2 mm` horizontal pitch)
- `hex_py = hex_px * sqrt(3)` (`33.255 mm` 2-row staggered pitch)

### Size Presets & Prusa MK4S Fit (`250 × 210 × 220 mm`)

| Preset Name | `box_w` × `box_d` × `box_h` (mm) | Outer Size (mm) | Print Mode (MK4S) |
| :--- | :---: | :---: | :---: |
| **Ziploc Gallon (34 bags)** | `285 × 77 × 127` | `293.5 × 88.1 × 130.0` | **2-Piece Split** (`146.8 mm` / half) |
| **Ziploc Half Gallon (40 bags)** | `288 × 76 × 127` | `296.5 × 87.1 × 130.0` | **2-Piece Split** (`148.3 mm` / half) |
| **Kirkland Signature Nitrile Exam Gloves (200 gloves)** | `243 × 81 × 128` | `251.5 × 92.1 × 131.0` | **2-Piece Split** (`125.8 mm` / half) |
| **Kirkland Signature Freezer Quart Plus (44 bags)** | `222 × 77 × 90` | `230.5 × 88.1 × 93.0` | **Single Piece** |
| **Winco Snack (50 bags)** | `178 × 65 × 77` | `186.5 × 76.1 × 80.0` | **Single Piece** |
| **Winco Square Snack (100 bags)** | `139 × 77 × 77` | `147.5 × 88.1 × 80.0` | **Single Piece** |
| **Kirkland Signature Gallon Plus (unconfirmed)** | `315 × 82 × 127` | `323.5 × 93.1 × 130.0` | **2-Piece Split** (`161.8 mm` / half) |
| **Ziploc Quart (unconfirmed)** | `198 × 76 × 90` | `206.5 × 87.1 × 93.0` | **Single Piece** |
| **Ziploc Sandwich (unconfirmed)** | `185 × 76 × 77` | `193.5 × 87.1 × 80.0` | **Single Piece** |

### Build Feature Tree

```mermaid
flowchart TD
    S1["Stage 1: Parameters & Outer Shell<br/>Outer block + vertical fillets + inner cavity cut"]
    S2["Stage 2: Front Swoop Cutout<br/>XZ sketch on front face + extrude cut through front wall"]
    S3["Stage 3: Neodymium Magnet Pockets<br/>XZ sketch on back face: 4× 60.5×10.5×2.6 mm pockets<br/>(2 top, 2 bottom, symmetric about X=0)"]
    S4["Stage 4: Honeycomb Cutouts<br/>Pointed-top hex cuts + 2-subgrid spacing_extent patterns<br/>(Sides via YZ symmetric cut; Base left & right of solid center rib)"]
    S5["Stage 5: Split & Bowtie Joinery (Wide Boxes > 245 mm)<br/>Split body on YZ (X=0) -> Holder_L & Holder_R<br/>2 bottom through-bowtie pockets + 1 back recessed bowtie pocket<br/>+ matching BowtieKey body (0.15 mm clearance)"]
    S6["Stage 6: Verify & Export<br/>Parameter sweep across all 9 presets + screenshots + 3MF exports"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

---

## Proposed Changes

### SolidCraft Parametric CAD Model

#### [NEW] [ziploc_holder.sc](file:///home/robb/Projects/3D/Ziploc%20Bag%20Boxes/ziploc_holder.sc)
1. **Stage 1 — Parameters & Hollow Box**:
   - Define all user and derived parameters.
   - Create centered outer block (`solid.box`), fillet the 4 outer vertical edges (`r_outer`), and cut the inner open-top cavity (`solid.box` with `operation: "cut"`) positioned so the front wall is `wall_t` (`3.0 mm`) and the back wall is `back_wall_t` (`5.6 mm`).
2. **Stage 2 — Front Swoop**:
   - `XZ` sketch at `offset = -outer_d/2`, fully constrained (`dof = 0`): symmetric upward-opening trapezoidal U-cutout sloping inward at ~55° from the retaining ears (`±(inner_w/2 - swoop_ear_w)`) down to `z = wall_t + swoop_lip_h` with smooth `swoop_r` fillets. Extrude-cut through front wall.
3. **Stage 3 — 4× Neodymium Magnet Pockets**:
   - `XZ` sketch at `offset = outer_d/2`, fully constrained (`dof = 0`): one `60.5 × 10.5 mm` pocket at the top-right corner (`mag_end_margin` from `+outer_w/2`, `mag_edge_margin` from `outer_h`), extrude-cut `-Y` by `mag_recess_depth` (`2.6 mm`), then patterned 2×2 via `solid.pattern.rectangular` along `-X` (`outer_w - 2*mag_end_margin - (mag_len + mag_fit)`) and `-Z` (`outer_h - 2*mag_edge_margin - (mag_w + mag_fit)`).
   - *Note*: On every preset (including the smallest `147.5 mm` Winco Square Snack), the left and right magnets never overlap or cross `X = 0` (minimum center gap `10.5 mm`).
4. **Stage 4 — Support-Free Pointed-Top Honeycomb Cutouts**:
   - **Side Walls (`YZ` plane at `X = 0`)**: 2-subgrid staggered pointed-top hexagon cuts (`spacing_extent`, `alignment: "center"`) extruded symmetrically through both side walls.
   - **Bottom Face (`XY` plane at `Z = 0`)**: 2-subgrid staggered hexagon cuts on the right half (`X > center_rib_w/2`) and mirrored/patterned symmetrically on the left half (`X < -center_rib_w/2`), leaving a solid `center_rib_w` (`24 mm`) strip along `X = 0` so the split seam and bowtie pockets always sit in solid plastic.
5. **Stage 5 — 2-Piece Split & Interlocking Bowtie Keys** *(active for wide presets > 245 mm; rolled back before split for single-piece presets)*:
   - `solid.split_body` on `YZ` (`X = 0`) producing `Holder_L` and `Holder_R`.
   - **Bottom Bowtie Pockets (`XY` plane)**: 2 through-pockets (`3.0 mm` deep) centered on `X = 0` near the front and back of the floor.
   - **Back-Wall Bowtie Pocket (`XZ` plane, back face)**: 1 recessed pocket (`3.0 mm` deep into the `5.6 mm` back wall, leaving `2.6 mm` solid inner backing) centered at `X = 0`, `Z = outer_h/2` (right in the `~89 mm` vertical gap between the top and bottom magnets; upright bowtie flanks print support-free).
   - **Matching `BowtieKey` Body**: Extruded `3.0 mm` thick with `bowtie_tol` (`0.15 mm`) inset clearance on all sides — print 3 copies per split holder (2 for the bottom, 1 for the back wall).

---

### Workspace Exports & Documentation

#### [NEW] [README.md](file:///home/robb/Projects/3D/Ziploc%20Bag%20Boxes/README.md)
- Complete parameter reference, preset table (marking unmeasured presets `(unconfirmed)`), magnet installation tips (epoxy/CA glue + thin painter's/electrical tape over magnets to prevent fridge scratches), Prusa MK4S print settings (0.2 mm layer height, 3–4 perimeters, 0% supports, upright orientation), and assembly instructions for the 2-piece split holders.

#### [NEW] Exported `.3mf` Files (`exports/`)
- **Single-piece presets**:
  - `exports/kirkland_freezer_quart_plus.3mf`
  - `exports/winco_snack.3mf`
  - `exports/winco_square_snack.3mf`
  - `exports/ziploc_quart_unconfirmed.3mf`
  - `exports/ziploc_sandwich_unconfirmed.3mf`
- **2-piece split presets** (each with `left`, `right`, plus shared `bowtie_key_print_3x.3mf`):
  - `exports/bowtie_key_print_3x.3mf`
  - `exports/ziploc_gallon_left.3mf` & `exports/ziploc_gallon_right.3mf`
  - `exports/ziploc_half_gallon_left.3mf` & `exports/ziploc_half_gallon_right.3mf`
  - `exports/kirkland_nitrile_gloves_left.3mf` & `exports/kirkland_nitrile_gloves_right.3mf`
  - `exports/kirkland_gallon_plus_unconfirmed_left.3mf` & `exports/kirkland_gallon_plus_unconfirmed_right.3mf`

---

## Verification Plan

### Automated CAD Checks (SolidCraft MCP)
1. **Stage-by-stage `measure {}` validation**: Verify bounding box, closed solid status, and exact volume deltas after each stage.
2. **Sketch DOF check**: Confirm `sketch.solve` reports `dof: 0` on every sketch.
3. **Parametric Sweep**: Test all 9 presets (from `Winco Square Snack` up to `Kirkland Gallon Plus (unconfirmed)`) confirming `errors: []`, zero wall breaches, clean magnet spacing, and exact `outer_w ≤ 245 mm` (single-piece) or half-width `≤ 165 mm` (split) for the Prusa MK4S bed.
4. **Visual Inspection (`screenshot`)**: Capture isometric, front, back, bottom, and split-joinery views to verify the swoop, neodymium magnet pockets, honeycomb margins, and bowtie keys.

### Manual Verification (User)
- Open [ziploc_holder.sc](file:///home/robb/Projects/3D/Ziploc%20Bag%20Boxes/ziploc_holder.sc) in SolidCraft to inspect or customize parameters.
- Load one `.3mf` (or split pair + bowtie key) into PrusaSlicer for your MK4S to verify bed fit and zero supports needed.
