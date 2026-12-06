# Engineering & Build Guide (English)

## 1. Datum System & Tolerance Stack-Up

Every component in the 3D Periodic Table is referenced to a shared Cartesian datum so that printed tolerances accumulate predictably across all 18 columns and 7 rows.

| Component | X (Width) | Y (Height) | Z (Elevation / Depth) | Key Mechanical Geometry |
|---|---|---|---|---|
| **Element Cap** | `30.00 mm` | `40.00 mm` | `8.00 mm` | Outer `R 2.50 mm`; `2.00 mm` perimeter wall; `26.0 × 36.0 × 5.0 mm` rear pocket; `1.00 mm` recessed Arial Bold typography |
| **Hollow Pedestal** | `25.00 mm` | `35.00 mm` | `10.00 – 30.00 mm` | Outer `R 0.50 mm`; `1.50 mm` wall thickness (`22.0 × 32.0 mm` hollow core) |
| **Cap-to-Post Fit** | `0.50 mm / side` | `0.50 mm / side` | `5.00 mm` engagement | Uniform radial slip clearance; zero binding at `0.40 mm` nozzle tolerances |
| **Grid Spacing** | `6.00 mm` cap gap | `6.00 mm` cap gap | — | `11.00 mm` pedestal channel (`Pitch X = 36.00 mm`, `Pitch Y = 46.00 mm`) |
| **Full Chassis** | `670.00 mm` | `344.00 mm` | `2.50 mm` (+`1.50 mm` title) | `14.00 mm` cap border (`16.50 mm` pedestal setback); `R 12.0 mm` outer corners |

---

## 2. 8-Piece Interlocking Chassis Matrix (`<= 200 × 200 mm` Bed)

Cut planes are positioned at `X = 155.0, 335.0, 515.0 mm` (`4 + 5 + 5 + 4` columns) and `Y = 195.0 mm` (`3 + 4` rows), keeping every seam `5.50 mm` clear of adjacent pedestal walls. Each dovetail tab protrudes `4.20 mm` (preserving `1.30 mm` of solid base plate before the neighbor pedestal) with `0.15 mm` uniform female socket clearance.

| Piece | Grid Coverage | Bounding Box (`X × Y × Z`) | Male Edges | Female Edges |
|---|---|---|---|---|
| **A1** | Cols 1–4, Rows 1–3 (`H, Li, Be, Na, Mg`) | `159.2 × 153.2 × 22.4 mm` | Right, Bottom | None |
| **A2** | Cols 5–9, Rows 1–3 (Header Left) | `184.1 × 153.2 × 4.0 mm` | Right, Bottom | Left |
| **A3** | Cols 10–14, Rows 1–3 (Header Right, `B, C, Al, Si`) | `184.1 × 153.2 × 18.9 mm` | Right, Bottom | Left |
| **A4** | Cols 15–18, Rows 1–3 (`He, N–Ne, P–Ar`) | `154.9 × 153.2 × 16.3 mm` | Bottom | Left |
| **B1** | Cols 1–4, Rows 4–7 (`K–Fr, La-Lu, Ac-Lr, Hf, Rf`) | `159.2 × 194.9 × 30.0 mm` | Right | Top |
| **B2** | Cols 5–9, Rows 4–7 (`V–Co, Nb–Rh, Ta–Ir, Db–Mt`) | `184.1 × 194.9 × 19.7 mm` | Right | Left, Top |
| **B3** | Cols 10–14, Rows 4–7 (`Ni–Ge, Pd–Sn, Pt–Pb, Ds–Fl`) | `184.1 × 194.9 × 21.7 mm` | Right | Left, Top |
| **B4** | Cols 15–18, Rows 4–7 (`As–Kr, Sb–Xe, Bi–Rn, Mc–Og`) | `154.9 × 194.9 × 20.7 mm` | None | Left, Top |

---

## 3. Production & Assembly Procedure

### Phase 1: First-Article Tolerance Check
1. Slice and print `Base_EN_A1.stl`, `Base_EN_A2.stl`, and `001_H_Hidrojen.stl`.
2. Verify dovetail press-fit on a flat surface by pushing `A1` (Male) vertically down into `A2` (Female).
3. If first-layer squish tightens the joint, enable **Elephant's Foot Compensation (`0.15 mm`)** or apply `-0.05 mm` XY contour compensation in your slicer.
4. Seat `001_H` over the `10.0 mm` Hydrogen pedestal and confirm smooth vertical engagement.

### Phase 2: Chassis Production (`A1`–`B4`)
- **Layer height:** `0.20 mm` | **Perimeters:** `3` | **Infill:** `15%` Grid | **Supports:** Off
- **Two-tone header option:** Insert a filament pause/swap at **`Z = 2.60 mm`** on `A1`, `A2`, and `A3` to contrast the raised `PERIODIC TABLE` lettering against the matte base.

### Phase 3: Element Tile Production (`stl/elements/`)
- All 122 tile STLs are pre-oriented **face-down (`Z = 0`)** for a uniform textured or smooth PEI front surface.
- Pack `16–25` tiles per `200 × 200 mm` build plate (`0.16 – 0.20 mm` layers, `3` walls, `15%` infill, no supports).
- **Recommended architectural matte palette:** Matte charcoal base/pedestals paired with muted industrial tones by chemical family (terracotta for alkali metals, warm sand for alkaline earth, slate blue for transition metals, sage for metalloids, obsidian/graphite for nonmetals and noble gases).

### Phase 4: Final Assembly
1. Identify each chassis section via its `0.40 mm` recessed underside code (`A1`–`B4`).
2. Lock Row `A` (`A1` → `A2` → `A3` → `A4`) and Row `B` (`B1` → `B2` → `B3` → `B4`) independently on a flat surface using vertical pressure.
3. Join the completed Row `A` subassembly into Row `B` along the `Y = 195.0 mm` horizontal dovetail seam.
4. Populate all 90 pedestals with their corresponding element caps using `docs/ELEMENT_HEIGHTS_AND_SPECS.csv` as the placement reference.

---

## 4. Lanthanides & Actinides Editions (Editions 2 & 3)

### Edition 2 — Standalone 30-Slot f-Block Tray (`562.0 × 130.0 mm`)
- **Directory:** `stl/fblock_standalone_en/` (and `fblock_standalone_tr/`)
- **3-Piece Interlocking Split (`<= 200 × 200 mm`):**
  - `F1` (`La–Pm`, `Ac–Np`): `195.2 × 130.0 × 23.2 mm` (Male Right)
  - `F2` (`Sm–Dy`, `Pu–Cf`): `184.1 × 130.0 × 22.3 mm` (Female Left, Male Right)
  - `F3` (`Ho–Lu`, `Es–Lr`): `190.9 × 130.0 × 21.8 mm` (Female Left)
- **Multi-color tip:** Swap filament at `Z = 2.60 mm` to highlight the raised `LANTHANIDES (57-71) · ACTINIDES (89-103)` strip.

### Edition 3 — Integrated 120-Slot Chassis (`670.0 × 458.0 mm`)
- **Directory:** `stl/base_integrated_en/` (and `base_integrated_tr/`)
- **11-Piece Brick-Bonded Interlocking Split (`<= 200 × 200 mm`):**
  - `A1`–`A4` and `B1`–`B4` form the `670.0 × 344.0 mm` main chassis (`B1`–`B4` include Female sockets along `Y = 0`).
  - `C1` (`194.9 × 118.2 mm`, Male Top / Female Right), `C2` (`188.4 × 118.2 mm`, Male Top, Left & Right keystone), and `C3` (`194.9 × 118.2 mm`, Male Top / Female Left) lock underneath Row `B`, bridging across `B1|B2`, `B2|B3`, and `B3|B4` for maximum structural stiffness.
  - Reference `docs/FBLOCK_HEIGHTS_AND_SPECS.csv` for exact Lanthanide and Actinide pedestal coordinates and heights (`21.2 – 23.1 mm`).
