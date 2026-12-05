# 🧪 3D Printed Periodic Table — Atomic Radius 3D Topography

[![3D Printable](https://img.shields.io/badge/3D%20Printable-100%25%20Watertight%20STL-00b4d8?style=for-the-badge)](stl/)
[![Elements](https://img.shields.io/badge/Elements-118%20%2B%204%20Placeholders-f77f00?style=for-the-badge)](stl/elements/)
[![Print Bed](https://img.shields.io/badge/Bed%20Size-200%C3%97200%20mm%20Ready-2a9d8f?style=for-the-badge)](stl/base_en/split_8pcs/)
[![Languages](https://img.shields.io/badge/Editions-English%20%26%20T%C3%BCrk%C3%A7e-6c63ff?style=for-the-badge)](stl/)
[![License](https://img.shields.io/badge/License-CC%20BY--SA%204.0-58a6ff?style=for-the-badge)](LICENSE)

> **A modular, snap-together 3D Periodic Table where every element's elevation physically represents its atomic radius (`10.0 mm` Hydrogen → `30.0 mm` Francium).**
>
> *Her elementin yüksekliğinin atom yarıçapıyla fiziksel olarak orantılı olduğu (`10.0 mm` Hidrojen → `30.0 mm` Fransiyum), 200×200 mm yazıcılara uygun, sıkı geçmeli ve modüler 3D Periyodik Tablo.*

![3D Printed Periodic Table Hero](assets/images/hero_3d_periodic_table.png)

---

## ✨ Live Assembly & Fit Animations / Montaj ve Geçme Animasyonları

### 1. 8-Piece Interlocking Base + Element Tile Drop-In
*8 parçalı sıkı geçmeli zeminin birleşmesi ve element taşlarının atom yarıçapı yükseltilerine yerleşimi:*

![Periodic Table Assembly Animation](assets/animations/periodic_table_assembly.gif)

### 2. Mechanical Clearance & Gap Engineering (Pop-Out Spec Cards)
*Element kapakları ile yükseltiler arasındaki `0.5 mm` geçme payı, `6.0 mm` kapak boşluğu ve `11.0 mm` kırlangıç kuyruğu kanalı:*

![Exploded Fit and Pop-Out Callouts](assets/animations/exploded_fit_and_callouts.gif)

---

## 🎯 Key Features / Öne Çıkan Özellikler

| Feature / Özellik | Specification / Teknik Detay |
|---|---|
| **Full Assembled Footprint** | **`670.0 × 344.0 mm`** (`2.5 mm` base plate, `R = 12.0 mm` rounded outer corners) |
| **Atomic Radius 3D Topography** | **`10.0 mm` (H) → `30.0 mm` (Fr)** across 90 main-table pedestals (`20.0 mm` proportional range) |
| **Modular Element Tiles** | **118 IUPAC elements** (`H`–`Og`) + **4 Lanthanide/Actinide placeholders** (`La-Lu`, `Ac-Lr`, `*`, `**`) |
| **Tile Dimensions** | **`30.0 × 40.0 × 8.0 mm`**, `R = 2.5 mm`, `2.0 mm` perimeter wall, `1.0 mm` recessed **Arial Bold** text |
| **Pedestal & Fit Tolerance** | **`25.0 × 35.0 mm`** hollow post (`1.5 mm` wall) → **`0.5 mm`/side** clearance inside `26 × 36 mm` cap pocket |
| **Spacing Math** | **`6.0 mm`** cap-to-cap gap · **`11.0 mm`** pedestal-to-pedestal channel (`Pitch X = 36 mm, Y = 46 mm`) |
| **200×200 mm Printer Split** | **8 balanced dovetail pieces** (`A1`–`B4`, max `184.1 × 194.9 mm`), `4.2 mm` tab, **`0.15 mm` snug press-fit** |
| **Bilingual Base Editions** | Clean public **English (`PERIODIC TABLE`)** & **Turkish (`PERİYODİK TABLO`)** bases (Full + 8-Piece) |
| **Mesh Quality** | **100% Watertight / Manifold** binary STLs — zero slicer errors, support-free |

---

## 📂 Repository Structure / Klasör Yapısı

```text
3d-printed-periodic-table/
├── README.md                                   # Bilingual project showcase & quick-start guide
├── LICENSE                                     # CC BY-SA 4.0 Open Hardware License
├── docs/
│   ├── 3D_Periodic_Table_Complete_Guide.pdf    # Illustrated printable handbook (EN & TR)
│   ├── BUILD_GUIDE_EN.md                       # Step-by-step English print & assembly guide
│   ├── KULLANIM_VE_BASKI_KILAVUZU_TR.md        # Adım adım Türkçe baskı ve montaj kılavuzu
│   ├── THINGIVERSE_PRINTABLES_LISTING.md       # Ready-to-publish Thingiverse / Printables / MakerWorld kit
│   └── ELEMENT_HEIGHTS_AND_SPECS.csv           # Exact coordinates, atomic radii & heights for all 90 slots
├── assets/
│   ├── images/                                 # Hero renders, TR/EN blueprints, cross-section & element sheets
│   └── animations/                             # Assembly & exploded callout GIF animations
└── stl/
    ├── elements/                               # 118 element STLs (001_H..118_Og) + 4 Lanthanide/Actinide tiles
    ├── base_en/
    │   ├── full/                               # Periodic_Table_Base_EN_Full.stl (670×344×30 mm)
    │   └── split_8pcs/                         # Base_EN_A1.stl .. Base_EN_B4.stl (fits 200×200 mm bed)
    └── base_tr/
        ├── full/                               # Periodic_Table_Base_TR_Full.stl (670×344×30 mm)
        └── split_8pcs/                         # Base_TR_A1.stl .. Base_TR_B4.stl (fits 200×200 mm bed)
```

---

## 📐 Technical Blueprints & Cross-Section / Teknik Resimler

### Mechanical Fit Cross-Section
![Mechanical Cross Section](assets/images/cap_pedestal_cross_section.png)

### 8-Piece Interlocking Assembly Map (`≤ 184.1 × 194.9 mm`)
![8-Piece Interlocking Map](assets/images/split_8pcs_assembly_map.png)

<details>
<summary><b>View Full English & Turkish Base Blueprints / İngilizce & Türkçe Zemin Teknik Resimleri</b></summary>

#### English Edition (`PERIODIC TABLE`)
![English Base Blueprint](assets/images/base_en_blueprint.png)

#### Türkçe Versiyon (`PERİYODİK TABLO`)
![Turkish Base Blueprint](assets/images/base_tr_blueprint.png)

</details>

<details>
<summary><b>View All 118 Element Tiles & Placeholders / Tüm 118 Element ve Yer Tutucular</b></summary>

![Elements 1-60](assets/images/elements_001_060_sheet.png)
![Elements 61-118](assets/images/elements_061_118_sheet.png)
![Lanthanide & Actinide Placeholders](assets/images/placeholders_sheet.png)

</details>

---

## 🖨️ Recommended 3D Print Settings / Önerilen Baskı Ayarları

| Parameter | Element Tiles (`stl/elements/`) | Interlocking Base (`split_8pcs/`) |
|---|---|---|
| **Print Orientation** | **Face-down** (pre-oriented at `Z = 0` for glass-smooth text face!) | **Flat on base** (`Z = 0`, piece ID `A1`–`B4` engraved on bottom) |
| **Layer Height** | `0.16 – 0.20 mm` | `0.20 mm` |
| **Nozzle** | `0.4 mm` | `0.4 mm` |
| **Walls / Perimeters** | `3` walls | `3` walls (gives solid `1.5 mm` pedestal walls!) |
| **Infill** | `15%` Gyroid / Grid | `15%` Grid |
| **Supports** | **None needed!** (bridges `1.0 mm` recessed text cleanly) | **None needed!** |
| **Multi-Color Tip** | Print face-down on textured/smooth PEI; fill `1.0 mm` recessed symbols with acrylic paint or print with AMS/MMU | Filament color swap at `Z = 2.6 mm` makes **`PERIODIC TABLE`** / **`PERİYODİK TABLO`** pop in a contrasting color! |

---

## 📖 Documentation & Downloads / Dokümantasyon

- 📘 **Complete Illustrated PDF Guide (EN & TR):** [docs/3D_Periodic_Table_Complete_Guide.pdf](docs/3D_Periodic_Table_Complete_Guide.pdf)
- 🇬🇧 **Detailed English Build Guide:** [docs/BUILD_GUIDE_EN.md](docs/BUILD_GUIDE_EN.md)
- 🇹🇷 **Detaylı Türkçe Baskı & Montaj Kılavuzu:** [docs/KULLANIM_VE_BASKI_KILAVUZU_TR.md](docs/KULLANIM_VE_BASKI_KILAVUZU_TR.md)
- 🚀 **Thingiverse / Printables / MakerWorld Listing Kit:** [docs/THINGIVERSE_PRINTABLES_LISTING.md](docs/THINGIVERSE_PRINTABLES_LISTING.md)
- 📊 **Full 90-Slot Height & Radius Data (CSV):** [docs/ELEMENT_HEIGHTS_AND_SPECS.csv](docs/ELEMENT_HEIGHTS_AND_SPECS.csv)

---

## 📄 License / Lisans

- **3D Models (`.stl`), Diagrams, Animations & Documentation:** Licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE).
