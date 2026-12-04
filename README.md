# Parametric Fridge-Mounted Ziploc & Kirkland Box Holders

A fully parametric SolidCraft CAD design ([ziploc_holder.sc](ziploc_holder.sc)) and ready-to-slice `.3mf` exports for horizontal fridge-mounted Ziploc, Kirkland Signature, and Winco bag/glove box holders—sized for the **Prusa MK4S** (`250 × 210 × 220 mm`).

## Features
- **Open-top sliding sleeve** with `2.5 mm` clearance so cardboard boxes drop in smoothly.
- **Swooping front cutout** with retaining side tabs and an `18 mm` front lip so bags/gloves pull out cleanly without tipping the box.
- **4× `60 × 10 × 3 mm` neodymium bar magnet pockets** on the back face (`60.5 × 10.5 × 2.6 mm`), leaving each magnet **`0.4 mm` proud** for flush fridge contact over a `3.0 mm` solid plastic backing (`5.6 mm` total back wall).
- **Support-free pointed-top honeycomb cutouts** on both side walls and the bottom floor (`14 mm` flat-to-flat, `3 mm` ribs) to reduce filament and weight.
- **Prusa MK4S 2-piece split + bowtie keys** for boxes wider than `245 mm`: splits cleanly at `X = 0` through a solid `24 mm` center rib with 2 blind bottom bowtie pockets (`3.0 mm` deep from the inside over a `1.0 mm` solid bottom shelf so keys can't fall through) and 1 recessed back-wall bowtie pocket (`3.0 mm` deep).

---

## Box Size Presets & Ready-to-Print Exports

| Preset | `box_w` × `box_d` × `box_h` (mm) | Outer Size (mm) | Print Mode (MK4S) | Export File(s) |
| :--- | :---: | :---: | :---: | :--- |
| **Ziploc Gallon (34 bags)** | `285 × 77 × 127` | `293.5 × 88.1 × 130.0` | 2-Piece Split | `exports/ziploc_gallon_left.3mf`, `exports/ziploc_gallon_right.3mf` + 3× `bowtie_key_print_3x.3mf` |
| **Ziploc Half Gallon (40 bags)** | `288 × 76 × 127` | `296.5 × 87.1 × 130.0` | 2-Piece Split | `exports/ziploc_half_gallon_left.3mf`, `exports/ziploc_half_gallon_right.3mf` + 3× `bowtie_key_print_3x.3mf` |
| **Kirkland Signature Nitrile Exam Gloves (200 gloves)** | `243 × 81 × 128` | `251.5 × 92.1 × 131.0` | 2-Piece Split | `exports/kirkland_nitrile_gloves_left.3mf`, `exports/kirkland_nitrile_gloves_right.3mf` + 3× `bowtie_key_print_3x.3mf` |
| **Kirkland Signature Freezer Quart Plus (44 bags)** | `222 × 77 × 90` | `230.5 × 88.1 × 93.0` | Single Piece | `exports/kirkland_freezer_quart_plus.3mf` |
| **Winco Snack (50 bags)** | `178 × 65 × 77` | `186.5 × 76.1 × 80.0` | Single Piece | `exports/winco_snack.3mf` |
| **Winco Square Snack (100 bags)** | `139 × 77 × 77` | `147.5 × 88.1 × 80.0` | Single Piece | `exports/winco_square_snack.3mf` |
| **Kirkland Signature Gallon Plus (unconfirmed)** | `315 × 82 × 127` | `323.5 × 93.1 × 130.0` | 2-Piece Split | `exports/kirkland_gallon_plus_unconfirmed_left.3mf`, `exports/kirkland_gallon_plus_unconfirmed_right.3mf` + 3× `bowtie_key_print_3x.3mf` |
| **Ziploc Quart (unconfirmed)** | `198 × 76 × 90` | `206.5 × 87.1 × 93.0` | Single Piece | `exports/ziploc_quart_unconfirmed.3mf` |
| **Ziploc Sandwich (unconfirmed)** | `185 × 76 × 77` | `193.5 × 87.1 × 80.0` | Single Piece | `exports/ziploc_sandwich_unconfirmed.3mf` |

---

## Prusa MK4S Print Settings
- **Orientation:** Print upright on the flat bottom face (`Z = 0`). Both halves + 3× bowtie keys of every split holder fit together on a **single MK4S build plate** side-by-side.
- **Supports:** **None required** (pointed-top hexagons have 30° walls, swoop opens upward, and the back bowtie recess bridges cleanly across each 10 mm half).
- **Material:** PLA or PETG (PETG recommended for extra toughness when pulling off strong neodymium magnets).
- **Layer Height:** `0.20 mm` (STRUCTURAL profile).
- **Perimeters / Infill:** `3–4 perimeters`, `15–20% Gyroid` infill.

## Assembly & Magnet Installation
1. **2-Piece Split Holders:** Dry-fit `Holder_L` and `Holder_R` with the 3 `BowtieKey` pieces—drop the 2 bottom keys in from the **inside** of the holder (they rest on the `1.0 mm` solid floor shelf and sit flush with the inner floor) and press the 1 back key into the rear recess. Apply CA glue (superglue) or 2-part epoxy to the seam and pockets, press the 3 keys in flush, and let cure flat on a table.
2. **Magnets:** Glue four **`60 × 10 × 3 mm` neodymium bar magnets** into the 4 back recesses using epoxy or gel CA glue.
3. **Fridge Scratch Protection:** Place a strip of thin electrical tape, vinyl tape, or painter's tape over the exposed `0.4 mm` proud magnet faces—this protects your fridge's paint/stainless finish and adds extra friction against downward sliding.

---

## Customizing in SolidCraft
Open `ziploc_holder.sc` in SolidCraft and edit the user parameters:
- **Box size:** `box_w`, `box_d`, `box_h`, `clearance` (`2.5 mm`)
- **Magnets:** `mag_len` (`60 mm`), `mag_w` (`10 mm`), `mag_fit` (`0.5 mm`), `mag_recess_depth` (`2.6 mm`)
- **Honeycomb:** `hex_d` (`14 mm`), `hex_rib` (`3 mm`), `hex_border` (`7 mm`)
- **Single-piece export:** Roll the SolidCraft timeline back to just before `BotBowtieSketch` (feature 28) to export the unified `Holder` body without the center split or bowtie pockets.
