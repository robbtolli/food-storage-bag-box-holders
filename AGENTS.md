# AGENTS.md — Parametric Ziploc & Kirkland Box Holders

Guidance for AI coding/CAD agents working in this repository.

## Project Structure
- `ziploc_holder.sc` — Master parametric **SolidCraft** CAD model.
- `exports/` — Ready-to-slice `.3mf` files for all 9 box presets (5 single-piece holders, 4 left/right split pairs, `bowtie_key_print_2x.3mf`, and `back_bowtie_key_print_3x.3mf`).
- `README.md` — User-facing parameter guide, preset table, print settings, and assembly instructions.
- `implementation_plan.md` — Detailed design specification and architecture notes.

## Hardware & Print Constraints
- **Printer:** Prusa MK4S with MMU3 (`250 × 210 × 220 mm` build volume, `0.4 mm` nozzle).
- **Magnets:** `60 × 10 × 3 mm` neodymium bar magnets (`mag_rows = 3` → **6 pockets** `3 rows × 2 cols` on large/tall presets with `box_h >= 127 mm`; `mag_rows = 2` → **4 pockets** `2 × 2` on smaller presets).
  - Pockets are `60.5 × 10.5 × 2.85 mm` (`mag_recess_depth = 2.85 mm + mag_pad_t`, with `mag_pad_t = 0.0 mm` for 5-minute epoxy) so magnets sit **flush** (`~0.15 mm` epoxy bondline) for flat grip-tape coverage over a `3.0 mm` solid backing (`back_wall_t = 5.85 mm`).
  - Top ceiling of every magnet pocket has a **45° chamfer** (`mag_recess_depth - 0.05`, patterned inside `RectangularPattern1` from `Chamfer1`) so all pockets print **100% support-free** while keeping the full `10.5 mm` magnet seat below.
- **2-Piece Split Rule:** Any holder with `outer_w > 245 mm` (`box_w > 236.5 mm`) is split at `YZ` (`X = 0`) into `Holder_L` and `Holder_R`, joined by 5 bowtie keys (`0.15 mm` per-side clearance):
  - **2 blind bottom bowtie pockets** (`20 × 12 mm`, `7 mm` neck, `3.0 mm` deep from the inside of the `4.0 mm` floor, leaving a `1.0 mm` solid retaining shelf underneath so keys cannot fall through) → `BowtieKey` (`bowtie_key_print_2x.3mf`).
  - **3 recessed back-wall bowtie pockets** (`32 × 18 mm`, `11 mm` neck, `3.0 mm` deep into the `5.6 mm` back wall, spaced at `Z = 24 mm`, `outer_h / 2`, `outer_h - 24 mm`) → `BackBowtieKey` (`back_bowtie_key_print_3x.3mf`).
  - Both halves + 2× bottom keys + 3× back keys of every split preset fit together on a **single MK4S plate**.

## SolidCraft CAD Conventions (`solidcraft` MCP)
1. **Do not modify unrelated open designs** (e.g., `wand_display`). Always open `ziploc_holder.sc` or start a new design.
2. **Allowed paths (headless MCP):** SolidCraft MCP only reads/writes inside its temp directory (`/tmp/solidcraft-mcp-*`). Copy `ziploc_holder.sc` there before `open`, and copy saved `.sc` / exported `.3mf` files back to this workspace afterward.
3. **Timeline rollback for exports:**
   - **Single-piece presets (`outer_w <= 245 mm`):** Roll the timeline back to `BotLHexBPattern` (just before `BotBowtieBlindSketch`) before exporting the unified holder body.
   - **2-piece split presets (`outer_w > 245 mm`):** Keep timeline at the end (`timeline.roll_to_end`) and export `Holder_L`, `Holder_R`, `BowtieKey`, and `BackBowtieKey` separately.
4. **Verification:**
   - Keep every sketch fully constrained (`dof: 0`).
   - Verify every geometry edit with `measure {summary: true}` (`closed: true`, zero `errors` across parameter changes) and visual `screenshot` checks.
   - Preserve support-free geometry: pointed-top hexagons (`hex_d = 14 mm`, `hex_rib = 3 mm`, `hex_border = 7 mm`), 45° magnet pocket top chamfers (`Chamfer1` patterned in `RectangularPattern1`), and `bottom_t = 4.0 mm` blind bottom bowtie pockets.

## Prusa Slicing & Printing Workflow (`prusa` MCP)
- **Use the `prusa` MCP server** for slicing and sending prints to the MK4S:
  1. `slicer_upload_file` → upload `.3mf` via `curl`.
  2. `slicer_start` → arrange all parts on one plate (for split presets: Left + Right + 2× `bowtie_key_print_2x.3mf` + 3× `back_bowtie_key_print_3x.3mf`), `quality: "normal"`, `infill_pattern: "gyroid"`, `infill_percent: 15`, **`supports: "off"`**, `brim: "off"`, and set `tool` to the user's requested MMU slot (1–5).
  3. `slicer_status` → confirm `status: "succeeded"` and `warnings: []`.
  4. `slicer_upload_to_connect` → save `.bgcode` to Prusa Connect Files.
- **MMU Tool Mapping:** This MK4S firmware does not apply runtime `tool_mapping` via Connect (`mapping_supported: false`), so always slice with the exact target MMU `tool` slot (1-based) and confirm loaded materials via `printer_list_materials` / `printer_suggest_tool_mapping`.
- **Printer Safety Rule:** Never call `printer_print_file` with `start_now: true` or `printer_set_ready` until the user explicitly confirms the print sheet is empty and in place. Queue with `start_now: false` first.

## Box Size Presets (`box_w × box_d × box_h` in mm)
| Preset | Dimensions (mm) | Mode |
| :--- | :---: | :--- |
| Ziploc Gallon (34 bags) | `285 × 77 × 127` | 2-Piece Split |
| Ziploc Half Gallon (40 bags) | `288 × 76 × 127` | 2-Piece Split |
| Kirkland Signature Nitrile Exam Gloves (200 gloves) | `243 × 81 × 128` | 2-Piece Split |
| Kirkland Signature Freezer Quart Plus (44 bags) | `222 × 77 × 90` | Single Piece |
| Winco Snack (50 bags) | `178 × 65 × 77` | Single Piece |
| Winco Square Snack (100 bags) | `139 × 77 × 77` | Single Piece |
| Kirkland Signature Gallon Plus | `328 × 74 × 78` | 2-Piece Split (4 magnets, 2 back bowties) |
| Ziploc Quart (unconfirmed) | `198 × 76 × 90` | Single Piece |
| Ziploc Sandwich (unconfirmed) | `185 × 76 × 77` | Single Piece |
