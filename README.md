# Parametric Fridge-Mounted Ziploc & Kirkland Box Holders

![Parametric Ziploc & Kirkland Box Holder](images/ziploc_holder.png)

A fully parametric SolidCraft CAD design ([ziploc_holder.sc](ziploc_holder.sc)) and ready-to-slice `.3mf` exports for horizontal fridge-mounted Ziploc, Kirkland Signature, and Winco bag/glove box holders—sized for the **Prusa MK4S** (`250 × 210 × 220 mm`).

## Features
- **Open-top sliding sleeve** with `2.5 mm` clearance so cardboard boxes drop in smoothly.
- **Swooping front cutout** with retaining side tabs and an `18 mm` front lip so bags/gloves pull out cleanly without tipping the box.
- **`60 × 10 × 3 mm` neodymium bar magnet pockets** on the back face (`60.5 × 10.5 × 2.85 mm`, `mag_pad_t = 0.0 mm` for 5-minute epoxy) with **45° support-free top chamfers**: **6 pockets (`3 rows × 2 cols`)** on large/tall presets (`box_h >= 127 mm`) and **4 pockets (`2 × 2`)** on smaller presets, leaving each magnet **flush** with the back wall (`~0.15 mm` epoxy bondline) for flat grip-tape coverage over a `3.0 mm` solid plastic backing (`5.85 mm` total back wall).
- **Support-free pointed-top honeycomb cutouts** on both side walls and the bottom floor (`14 mm` flat-to-flat, `3 mm` ribs) to reduce filament and weight.
- **Prusa MK4S 2-piece split + 5 bowtie keys** for boxes wider than `245 mm`: splits cleanly at `X = 0` through a solid `24 mm` center rib with **2 blind bottom bowtie pockets** (`20 × 12 mm`, `3.0 mm` deep from the inside over a `1.0 mm` solid bottom shelf so keys can't fall through) and **3 larger recessed back-wall bowtie pockets** (`32 × 18 mm`, `11 mm` neck, `3.0 mm` deep).

---

## Box Size Presets & Ready-to-Print Exports

| Preset | `box_w` × `box_d` × `box_h` (mm) | Outer Size (mm) | Print Mode (MK4S) | Export File(s) |
| :--- | :---: | :---: | :---: | :--- |
| **Ziploc Gallon (34 bags)** | `285 × 77 × 127` | `293.5 × 88.1 × 131.0` | 2-Piece Split (6 magnets) | `exports/ziploc_gallon_left.3mf`, `exports/ziploc_gallon_right.3mf` + 2× `bowtie_key_print_2x.3mf` + 3× `back_bowtie_key_print_3x.3mf` |
| **Ziploc Half Gallon (40 bags)** | `288 × 76 × 127` | `296.5 × 87.1 × 131.0` | 2-Piece Split (6 magnets) | `exports/ziploc_half_gallon_left.3mf`, `exports/ziploc_half_gallon_right.3mf` + 2× `bowtie_key_print_2x.3mf` + 3× `back_bowtie_key_print_3x.3mf` |
| **Kirkland Signature Nitrile Exam Gloves (200 gloves)** | `243 × 81 × 128` | `251.5 × 92.1 × 132.0` | 2-Piece Split (6 magnets) | `exports/kirkland_nitrile_gloves_left.3mf`, `exports/kirkland_nitrile_gloves_right.3mf` + 2× `bowtie_key_print_2x.3mf` + 3× `back_bowtie_key_print_3x.3mf` |
| **Kirkland Signature Freezer Quart Plus (44 bags)** | `222 × 77 × 90` | `230.5 × 88.1 × 94.0` | Single Piece (4 magnets) | `exports/kirkland_freezer_quart_plus.3mf` |
| **Winco Snack (50 bags)** | `178 × 65 × 77` | `186.5 × 76.1 × 81.0` | Single Piece (4 magnets) | `exports/winco_snack.3mf` |
| **Winco Square Snack (100 bags)** | `139 × 77 × 77` | `147.5 × 88.1 × 81.0` | Single Piece (4 magnets) | `exports/winco_square_snack.3mf` |
| **Kirkland Signature Gallon Plus** | `328 × 74 × 78` | `336.5 × 85.35 × 82.0` | 2-Piece Split (4 magnets, 2 back bowties) | `exports/kirkland_gallon_plus_left.3mf`, `exports/kirkland_gallon_plus_right.3mf` + 2× `bowtie_key_print_2x.3mf` + 2× `back_bowtie_key_print_3x.3mf` |
| **Ziploc Quart (unconfirmed)** | `198 × 76 × 90` | `206.5 × 87.1 × 94.0` | Single Piece (4 magnets) | `exports/ziploc_quart_unconfirmed.3mf` |
| **Ziploc Sandwich** | `196 × 76 × 128` | `204.5 × 87.35 × 132.0` | Single Piece (6 magnets) | `exports/ziploc_sandwich.3mf` |

---

## Prusa MK4S Print Settings
- **Orientation:** Print upright on the flat bottom face (`Z = 0`). Both halves + 3× bowtie keys of every split holder fit together on a **single MK4S build plate** side-by-side.
- **Supports:** **None required** (pointed-top hexagons have 30° walls, swoop opens upward, and the back bowtie recess bridges cleanly across each 10 mm half).
- **Material:** PLA or PETG (PETG recommended for extra toughness when pulling off strong neodymium magnets).
- **Layer Height:** `0.20 mm` (STRUCTURAL profile).
- **Perimeters / Infill:** `3–4 perimeters`, `15–20% Gyroid` infill.

## Assembly & Magnet Installation
1. **2-Piece Split Holders:** Dry-fit `Holder_L` and `Holder_R` with the 5 keys—drop the 2 smaller `BowtieKey` pieces (`20 × 12 mm`) into the blind pockets from the **inside** of the holder (they rest on the `1.0 mm` solid floor shelf and sit flush with the inner floor) and press the 3 larger `BackBowtieKey` pieces (`32 × 18 mm`) into the 3 rear recesses. Apply CA glue (superglue) or 2-part epoxy to the seam and pockets, press the keys in flush, and let cure flat on a table.
2. **Magnets:** Glue **`60 × 10 × 3 mm` neodymium bar magnets** into the back recesses (6 magnets for large/tall boxes, 4 for smaller boxes) using epoxy or gel CA glue.
3. **High-Friction / Scratch Protection (Recommended for Heavy Boxes):** Place thin (~0.5 mm) non-abrasive **CatTongue grip tape** strips on the back wall between the magnet columns—this dramatically increases shear friction on painted fridge steel and prevents sliding even with heavy boxes (like a 908 g box of gloves).

---

## Customizing in SolidCraft
Open `ziploc_holder.sc` in SolidCraft:

### Selecting a Preset
All 9 box presets are built into the **Configurations** table in `ziploc_holder.sc`:
- Open the **Configurations** panel and activate any preset row to switch `box_w`, `box_d`, `box_h`, `mag_rows`, `back_bowtie_rows`, and single-piece vs. 2-piece split mode automatically.

### Adding a New Preset
1. In the **Configurations** table, add a new row (or duplicate a similar preset).
2. Set `box_w`, `box_d`, and `box_h` to your box's dimensions.
3. Set `mag_rows` (`3` for tall boxes with `box_h >= 127 mm`, `2` for shorter boxes) and `back_bowtie_rows` (`3` for tall split boxes, `2` for shorter split boxes).
4. Set the 6 split/bowtie feature columns (`BotBowtieBlindPockets`, `Extrude1`, `RectangularPattern2`, `Split_YZ`, `BowtieKeyFeature`, `Extrude2`) to **suppressed** for single-piece boxes (`box_w <= 236.5 mm`), or **unsuppressed** for 2-piece split boxes (`box_w > 236.5 mm`).

### Editing Parameters Directly
You can also edit user parameters directly in the **Parameters** panel:
- **Box size:** `box_w`, `box_d`, `box_h`, `clearance` (`2.5 mm`)
- **Magnets:** `mag_len` (`60 mm`), `mag_w` (`10 mm`), `mag_fit` (`0.5 mm`), `mag_pad_t` (`0.0 mm`), `mag_recess_depth` (`2.85 mm + mag_pad_t = 2.85 mm`)
- **Honeycomb:** `hex_d` (`14 mm`), `hex_rib` (`3 mm`), `hex_border` (`7 mm`)
- **Manual single-piece export:** If not using a single-piece Configuration row, roll the SolidCraft timeline back to `BotLHexBPattern` (just before `BotBowtieBlindSketch`) to export the unified `Holder_R` body without the center split or bowtie pockets.
