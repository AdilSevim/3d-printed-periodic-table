# 3D Periodic Table — Atomic Radius Topography System

**Precision-engineered modular 3D-printable periodic table where vertical elevation encodes physical atomic radius.**  
Three chassis editions (Compact 90-slot, Standalone 30-slot f-block, Integrated 120-slot) | `10.0 mm` (H) to `30.0 mm` (Fr) Z-topography | `172` watertight binary STLs | `200 × 200 mm` bed-ready interlocking architecture | English & Turkish editions

![3D Periodic Table Studio Product View](assets/images/hero_3d_periodic_table.png)

---

## Product Architecture

Conventional periodic tables flatten periodic law into a two-dimensional grid. This hardware system converts atomic radius into physical geometry: 90 main-table hollow pedestals rise linearly across a `20.0 mm` dynamic range (`10.0 mm` minimum at Hydrogen through `30.0 mm` maximum at Francium), making group expansion and period contraction immediately legible from any viewing angle.

Every mechanical interface — cap-to-pedestal radial slip fit, cap-to-cap optical pitch, pedestal channel width, and interlocking dovetail interference — is derived from a single parametric datum system so that 140 independent STL files print without supports and assemble without post-processing.

- **Two-part modular architecture:** `30.0 × 40.0 × 8.0 mm` face-down element caps seat onto `25.0 × 35.0 mm` hollow pedestals with uniform `0.50 mm` per-side clearance.
- **Zero-compromise printer segmentation:** The `670.0 × 344.0 mm` chassis splits into 8 balanced interlocking sections (`A1`–`B4`, maximum envelope `184.1 × 194.9 mm`), engineered specifically for `200 × 200 mm` and `210 × 210 mm` FDM build plates.
- **Seam-isolated dovetail channels:** All cut planes run along the exact centerline of the `11.0 mm` pedestal-to-pedestal channel (`5.5 mm` wall setback), keeping every pedestal wall structurally intact.
- **Production-ready localization:** Clean, unbranded **English (`PERIODIC TABLE`)** and **Turkish (`PERİYODİK TABLO`)** base editions in both single-piece and 8-piece interlocking configurations.

---

## Assembly & Mechanical Fit Motion Studies

### 1. Chassis Interlock & Element Population Sequence
Eight dovetail-locked base plates establish the `670 × 344 mm` datum plane before the 90 main-table element caps seat onto their atomic-radius pedestals.

![Chassis Interlock and Element Population](assets/animations/periodic_table_assembly.gif)

### 2. Clearance Stack-Up & Dovetail Channel Geometry
Cross-sectional view of the `11.0 mm` pedestal seam channel, `6.0 mm` cap-to-cap optical spacing, `0.50 mm` per-side cap slip clearance, and `4.2 mm` locking dovetail profile.

![Mechanical Fit and Clearance Callouts](assets/animations/exploded_fit_and_callouts.gif)

---

## Mechanical & Dimensional Specifications

| Subsystem | Parameter | Nominal Value | Engineering Rationale |
|---|---|---|---|
| **Chassis** | Overall Footprint (`X × Y`) | `670.0 × 344.0 mm` | `18×30 + 17×6 + 2×14` (X) · `7×40 + 6×6 + 2×14` (Y) |
| **Chassis** | Plate Thickness & Corner Radius | `2.50 mm` / `R 12.0 mm` | Rigid low-warp base; raised title `+1.50 mm` (`Z = 2.5 → 4.0 mm`) |
| **Chassis** | Perimeter Border (Edge to Cap) | `14.0 mm` symmetric | `16.5 mm` edge-to-pedestal setback on all four sides |
| **Element Cap** | Outer Envelope (`X × Y × Z`) | `30.0 × 40.0 × 8.0 mm` | Outer corner `R 2.50 mm`; `2.00 mm` perimeter shell |
| **Element Cap** | Internal Mounting Pocket | `26.0 × 36.0 × 5.0 mm` | Inner corner `R 0.50 mm`; `3.00 mm` front face wall |
| **Element Cap** | Recessed Typography | `1.00 mm` depth | Arial Bold, pre-oriented face-down at `Z = 0` for PEI finish |
| **Pedestal** | Outer Envelope & Wall | `25.0 × 35.0 mm` / `1.50 mm` | Hollow `22.0 × 32.0 mm` core; `R 0.50 mm` outer corners |
| **Pedestal** | Z-Topography Range | `10.00 mm` – `30.00 mm` | Linearly mapped from empirical atomic radius (`H` → `Fr`) |
| **Fit & Pitch** | Cap-to-Pedestal Clearance | `0.50 mm` / side | Smooth drop-in seating without binding or sanding |
| **Fit & Pitch** | Grid Pitch (`X` / `Y`) | `36.0 mm` / `46.0 mm` | Constant `6.0 mm` cap gap; `11.0 mm` pedestal channel |
| **Interlock** | Dovetail Tab Geometry | `4.2 mm` depth · `8.0 / 11.5 mm` | `22.6°` locking angle, `R 0.60 mm` fillets, `1.3 mm` wall margin |
| **Interlock** | Female Socket Clearance | `0.15 mm` uniform | Tool-free FDM snug press-fit tuned for `0.4 mm` nozzles |
| **Mesh QA** | Topology Integrity | `172 / 172` Watertight | Zero non-manifold edges, zero self-intersections, support-free |

---

## Three Chassis Editions

The system ships as **three independent hardware configurations** sharing one unified pedestal, cap, and dovetail datum standard (available in both **English** and **Turkish**):

| Edition | Configuration | Assembled Footprint | Pedestal Slots | `200 × 200 mm` Split | STL Directory |
|---|---|---|---|---|---|
| **Edition 1: Compact Main Table** | 18 × 7 main table with `La-Lu` / `Ac-Lr` placeholders | `670.0 × 344.0 mm` | `90` | `8` pieces (`A1`–`B4`, max `184.1 × 194.9 mm`) | `stl/base_en/`, `stl/base_tr/` |
| **Edition 2: Standalone f-Block** | Separate Lanthanides (`57–71`) & Actinides (`89–103`) tray | `562.0 × 130.0 mm` | `30` | `3` pieces (`F1`–`F3`, max `195.2 × 130.0 mm`) | `stl/fblock_standalone_en/`, `stl/fblock_standalone_tr/` |
| **Edition 3: Integrated 120-Slot** | Monolithic main table + centered stepped lower f-block wing | `670.0 × 458.0 mm` | `120` | `11` brick-bonded pieces (`A1`–`C3`, max `194.9 × 194.9 mm`) | `stl/base_integrated_en/`, `stl/base_integrated_tr/` |

### Edition 3 — Integrated 120-Slot System (`670.0 × 458.0 mm`)
All 118 IUPAC elements plus the two f-block reference placeholders mounted on a single stepped chassis, preserving true **Lanthanide contraction (`La 22.5 mm → Lu 21.3 mm`)** and **Actinide contraction (`Ac 23.1 mm → Lr 21.2 mm`)** on the identical `10.0 – 30.0 mm` global atomic-radius scale.

![Integrated 120-Slot Studio View](assets/images/hero_integrated_120_studio.png)

### Edition 3 — 11-Piece Brick-Bonded Interlocking Map
Row `C` (`C1`, keystone `C2`, `C3`) bridges directly across Row `B`'s vertical seams (`X = 155, 335, 515 mm`), eliminating collinear hinge lines and increasing assembled board rigidity.

![Integrated 11-Piece Assembly Map](assets/images/integrated_11pcs_assembly_map.png)

### Edition 2 — Standalone 30-Slot f-Block Tray (`562.0 × 130.0 mm`)
Independent modular tray engineered to pair alongside Edition 1 on desks or display shelves, splitting cleanly into 3 interlocking sections (`F1`–`F3`).

![Standalone f-Block Assembly Map](assets/images/fblock_standalone_assembly.png)

---

## Technical Drawings

### Mechanical Fit Cross-Section
![Mechanical Cross-Section](assets/images/cap_pedestal_cross_section.png)

### 8-Piece Interlocking Chassis Map (`<= 184.1 × 194.9 mm`)
![8-Piece Interlocking Map](assets/images/split_8pcs_assembly_map.png)

<details>
<summary>Full Chassis Blueprints — English (PERIODIC TABLE) &amp; Turkish (PERİYODİK TABLO)</summary>

#### English Edition (`stl/base_en/`)
![English Base Blueprint](assets/images/base_en_blueprint.png)

#### Turkish Edition (`stl/base_tr/`)
![Turkish Base Blueprint](assets/images/base_tr_blueprint.png)

</details>

<details>
<summary>Complete Element Tile Catalog — 118 IUPAC Elements + 4 Placeholders</summary>

![Elements 1-60](assets/images/elements_001_060_sheet.png)
![Elements 61-118](assets/images/elements_061_118_sheet.png)
![Lanthanide and Actinide Placeholders](assets/images/placeholders_sheet.png)

</details>

---

## Repository Layout

```text
3d-printed-periodic-table/
├── README.md                                   # Technical overview and quick-start specification
├── LICENSE                                     # CC BY-SA 4.0 Open Hardware License
├── docs/
│   ├── 3D_Periodic_Table_Complete_Guide.pdf    # 6-page illustrated engineering & build handbook (EN / TR)
│   ├── BUILD_GUIDE_EN.md                       # Printing, tolerance tuning, and assembly guide (English)
│   ├── KULLANIM_VE_BASKI_KILAVUZU_TR.md        # Baski, tolerans ve montaj kilavuzu (Turkce)
│   ├── THINGIVERSE_PRINTABLES_LISTING.md       # Publishing copy, BOM, and platform metadata (EN / TR)
│   ├── ELEMENT_HEIGHTS_AND_SPECS.csv           # Exact XY coordinates, atomic radii, and Z-heights (90 main slots)
│   └── FBLOCK_HEIGHTS_AND_SPECS.csv            # Exact XY coordinates, atomic radii, and Z-heights (30 f-block slots)
├── assets/
│   ├── images/                                 # Studio hero renders, blueprints, cross-section, tile & assembly maps
│   └── animations/                             # Assembly sequence and clearance callout GIFs
└── stl/
    ├── elements/                               # 118 IUPAC element STLs (001_H..118_Og) + 4 placeholder tiles
    ├── base_en/                                # Edition 1 (Compact 90-slot EN): full/ + split_8pcs/
    ├── base_tr/                                # Edition 1 (Compact 90-slot TR): full/ + split_8pcs/
    ├── fblock_standalone_en/                   # Edition 2 (Standalone 30-slot f-block EN): full/ + split_3pcs/
    ├── fblock_standalone_tr/                   # Edition 2 (Standalone 30-slot f-block TR): full/ + split_3pcs/
    ├── base_integrated_en/                     # Edition 3 (Integrated 120-slot EN): full/ + split_11pcs/
    └── base_integrated_tr/                     # Edition 3 (Integrated 120-slot TR): full/ + split_11pcs/
```

---

## Manufacturing Profile (FDM)

| Parameter | Element Caps (`stl/elements/`) | Interlocking Chassis (`split_8pcs/`) |
|---|---|---|
| **Build Plate Orientation** | Face-down (`Z = 0` pre-oriented) | Flat on base (`Z = 0`; underside IDs `A1`–`B4`) |
| **Nozzle Diameter** | `0.40 mm` | `0.40 mm` |
| **Layer Height** | `0.16 – 0.20 mm` | `0.20 mm` |
| **Perimeters / Walls** | `3` | `3` (yields solid `1.50 mm` pedestal walls) |
| **Infill** | `15%` Gyroid or Grid | `15%` Grid |
| **Supports** | Disabled (`1.0 mm` recessed glyphs bridge cleanly) | Disabled (zero overhangs) |
| **First-Layer Tuning** | Standard PEI adhesion | Elephant's Foot Compensation `0.15 mm` for crisp dovetails |
| **Multi-Color Process** | AMS/MMU face-down swap or acrylic infill on `1.0 mm` text | Filament swap at `Z = 2.60 mm` on `A1`–`A3` for raised header contrast |
| **Material Budget (PLA)** | ~`530 g` (90 main-table caps) / ~`695 g` (all 118) | ~`1,000 g` (complete 8-piece chassis) |

---

## Türkçe Özet

Bu proje, periyodik tablodaki atom yarıçapı değişimini doğrudan fiziksel yüksekliğe dönüştüren modüler bir 3D baskı donanım sistemidir. Ana tablodaki 90 yükselti **`10.0 mm` (Hidrojen)** ile **`30.0 mm` (Fransiyum)** arasında atom yarıçapıyla doğrusal orantılı yükselir.

- **Tam Zemin Ölçüsü:** `670.0 × 344.0 × 2.5 mm` (`R = 12.0 mm` dış köşeler, `14.0 mm` simetrik dış çerçeve)
- **200 × 200 mm Yazıcı Uyumu:** 8 dengeli parça (`A1`–`B4`, maksimum parça `184.1 × 194.9 mm`); kesim hatları yalnızca yükseltiler arasındaki `11.0 mm` boşlukların tam ortasından geçer (`4.2 mm` kırlangıç kuyruğu, `0.15 mm` sıkı geçme toleransı)
- **Element Kapakları:** `30.0 × 40.0 × 8.0 mm`, `1.0 mm` girintili Arial Bold tipografi, `26 × 36 × 5 mm` arka oyuk (`25 × 35 mm` yükseltiye kenar başına `0.50 mm` rahat geçme payı)
- **Üç Farklı Zemin Konfigürasyonu (TR & EN):**
  1. **Sürüm 1 — Kompakt Ana Tablo (`670 × 344 mm`, 90 yükselti):** Mevcut 8 parçalı (`A1`–`B4`) geçmeli ana zemin + `La-Lu` / `Ac-Lr` yer tutucular.
  2. **Sürüm 2 — Bağımsız Lantanit & Aktinit Modülü (`562 × 130 mm`, 30 yükselti):** Ana tablodan ayrı durabilen, 3 parçalı (`F1`–`F3`, maks. `195.2 × 130.0 mm`) sıkı geçmeli f-bloğu tablası.
  3. **Sürüm 3 — Entegre 120 Gözlü Tam Şasi (`670 × 458 mm`, 120 yükselti):** Ana zeminin alt-orta kısmına basamaklı eklenmiş f-bloğu uzantısı; 200×200 mm yazıcılar için 11 parçalı tuğla örgülü (staggered brick-bonded `A1`–`C3`) kilitli sistem.
- **Paket Kapsamı:** 118 IUPAC elementi + 4 yer tutucu + 3 zemin sürümü (TR & EN, tek parça ve parçalı) = **172 adet %100 watertight STL**

Detaylı Türkçe baskı ve montaj kılavuzu için: [docs/KULLANIM_VE_BASKI_KILAVUZU_TR.md](docs/KULLANIM_VE_BASKI_KILAVUZU_TR.md)

---

## Documentation Index

- **Illustrated Engineering & Build Handbook (PDF, EN & TR):** [docs/3D_Periodic_Table_Complete_Guide.pdf](docs/3D_Periodic_Table_Complete_Guide.pdf)
- **Build & Assembly Guide (English):** [docs/BUILD_GUIDE_EN.md](docs/BUILD_GUIDE_EN.md)
- **Baskı ve Montaj Kılavuzu (Türkçe):** [docs/KULLANIM_VE_BASKI_KILAVUZU_TR.md](docs/KULLANIM_VE_BASKI_KILAVUZU_TR.md)
- **Thingiverse / Printables / MakerWorld Listing Kit:** [docs/THINGIVERSE_PRINTABLES_LISTING.md](docs/THINGIVERSE_PRINTABLES_LISTING.md)
- **90-Slot Main Coordinate & Atomic-Radius Dataset (CSV):** [docs/ELEMENT_HEIGHTS_AND_SPECS.csv](docs/ELEMENT_HEIGHTS_AND_SPECS.csv)
- **30-Slot f-Block Coordinate & Atomic-Radius Dataset (CSV):** [docs/FBLOCK_HEIGHTS_AND_SPECS.csv](docs/FBLOCK_HEIGHTS_AND_SPECS.csv)

---

## License

All 3D STL geometries, technical drawings, animations, and documentation are released under the **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** license. See [LICENSE](LICENSE) for full terms.
