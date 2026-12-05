# 📘 3D Printed Periodic Table — Complete Build & Assembly Guide (English)

## 1. Engineering Overview & Exact Dimensions

This 3D Periodic Table is engineered around a unified modular coordinate system so every element tile seats cleanly onto its corresponding atomic-radius pedestal with zero hand-filing required.

### Core Dimensional System
| Component | X (Width) | Y (Height) | Z (Depth/Height) | Key Features |
|---|---|---|---|---|
| **Element Cap (Tile)** | `30.0 mm` | `40.0 mm` | `8.0 mm` | Outer `R = 2.5 mm`, `2.0 mm` wall, `26.0 × 36.0 × 5.0 mm` back pocket, `1.0 mm` recessed Arial Bold text |
| **Base Pedestal (Post)** | `25.0 mm` | `35.0 mm` | `10.0 – 30.0 mm` | Outer `R = 0.5 mm`, `1.5 mm` hollow wall (`22 × 32 mm` inner void) |
| **Cap-to-Post Clearance** | `0.5 mm/side` | `0.5 mm/side` | `5.0 mm` overlap | Slides smoothly over pedestal with zero binding |
| **Adjacent Spacing** | `6.0 mm` cap gap | `6.0 mm` cap gap | — | `11.0 mm` pedestal-to-pedestal channel (`Pitch X = 36.0 mm, Y = 46.0 mm`) |
| **Full Base Plate** | `670.0 mm` | `344.0 mm` | `2.5 mm` (+`1.5 mm` title) | `14.0 mm` symmetric outer margin, `R = 12.0 mm` outer corners |

---

## 2. 8-Piece Interlocking Split (`≤ 200 × 200 mm` Print Bed)

Every seam is placed on the exact centerline of an `11.0 mm` pedestal channel (`5.5 mm` from each adjacent pedestal). Dovetail locking tabs protrude `4.2 mm` (leaving `1.3 mm` solid base margin before any pedestal wall) with **`0.15 mm` female clearance** for a strong press-fit.

| Piece | Grid Coverage | Dimensions (X × Y × Z) | Male Edges | Female Edges |
|---|---|---|---|---|
| **A1** | Cols 1–4, Rows 1–3 (`H, Li, Be, Na, Mg`) | `159.2 × 153.2 × 22.4 mm` | Right, Bottom | — |
| **A2** | Cols 5–9, Rows 1–3 (Title Left) | `184.1 × 153.2 × 4.0 mm` | Right, Bottom | Left |
| **A3** | Cols 10–14, Rows 1–3 (Title Right, `B, C, Al, Si`) | `184.1 × 153.2 × 18.9 mm` | Right, Bottom | Left |
| **A4** | Cols 15–18, Rows 1–3 (`He, N–Ne, P–Ar`) | `154.9 × 153.2 × 16.3 mm` | Bottom | Left |
| **B1** | Cols 1–4, Rows 4–7 (`K–Fr, La-Lu, Ac-Lr, Hf, Rf`) | `159.2 × 194.9 × 30.0 mm` | Right | Top |
| **B2** | Cols 5–9, Rows 4–7 (`V–Co, Nb–Rh, Ta–Ir, Db–Mt`) | `184.1 × 194.9 × 19.7 mm` | Right | Left, Top |
| **B3** | Cols 10–14, Rows 4–7 (`Ni–Ge, Pd–Sn, Pt–Pb, Ds–Fl`) | `184.1 × 194.9 × 21.7 mm` | Right | Left, Top |
| **B4** | Cols 15–18, Rows 4–7 (`As–Kr, Sb–Xe, Bi–Rn, Mc–Og`) | `154.9 × 194.9 × 20.7 mm` | — | Left, Top |

---

## 3. Step-by-Step Printing & Assembly Instructions

### Step 1: Test Fit (Recommended!)
1. Print **`Base_EN_A1.stl`** and **`Base_EN_A2.stl`** plus **`001_H_Hidrojen.stl`**.
2. Press `A1` (Male) downward vertically into `A2` (Female) on a flat table.
3. Slide `001_H` over the `10.0 mm` Hydrogen pedestal.
   - *Too tight on dovetails?* Enable **Elephant's Foot Compensation (`0.15 mm`)** or slightly adjust **XY Hole/Contour Compensation (`-0.05 mm`)** in your slicer.

### Step 2: Print All 8 Base Pieces
- Layer height: **`0.20 mm`** | Walls: **`3`** | Infill: **`15%`** | Supports: **OFF**
- **Pro Tip (Multi-Color Title):** Pause/swap filament at **`Z = 2.6 mm`** on `A1`, `A2`, `A3` to make the raised **`PERIODIC TABLE`** header shine in white, gold, or cyan!

### Step 3: Print Element Tiles (90 for Main Table, or All 118)
- Print **face-down** (already pre-oriented at `Z = 0` in every STL!).
- Batch **16–25 tiles per plate** on a `200 × 200 mm` bed.
- **Color-Coding by Chemical Family (Suggested Filaments):**
  - Alkali Metals (`Li–Fr`): Red / Coral
  - Alkaline Earth (`Be–Ra`): Orange / Amber
  - Transition Metals (`Sc–Cn`): Steel Blue / Slate
  - Post-Transition Metals (`Al–Fl`): Teal / Mint
  - Metalloids (`B, Si, Ge, As, Sb, Te, Po`): Olive / Green
  - Nonmetals & Halogens (`H, C–F, P–Cl, Se–Br, I, At, Ts`): Yellow / Gold
  - Noble Gases (`He–Og`): Purple / Violet
  - Lanthanide & Actinide Placeholders (`La-Lu`, `Ac-Lr`): Metallic Silver or Accent Pink

### Step 4: Final Assembly
1. Check underside codes (`A1`–`B4`) and assemble the top row (`A1+A2+A3+A4`) and bottom row (`B1+B2+B3+B4`) separately by pressing dovetails vertically on a flat surface.
2. Join Row `A` onto Row `B` along the central horizontal seam (`Y = 195 mm`).
3. Seat all 90 element caps onto their matching pedestals (see `docs/ELEMENT_HEIGHTS_AND_SPECS.csv` for exact slot coordinates and heights).
