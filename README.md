# MVRC Complete Test Rig - CAD Files
## Team Redshift - Global Sustainability Challenge 2025-26
### Aashay Mody, Fateh Bindra, Tanay Naik

---

## 📦 COMPLETE PARTS LIST

### 1. BUILDING MODEL
| File | Description |
|------|-------------|
| `building_with_roof.stl` | Building with sloped roof + MVRC mounting bracket |

**Dimensions:** 150mm x 150mm x 305mm (6" x 6" x 12")  
**Features:**
- Sloped roof directs rainwater toward MVRC
- Built-in mounting bracket for MVRC
- Guide rails to position MVRC correctly
- Hollow interior to save material

---

### 2. MVRC COLUMN
| File | Description |
|------|-------------|
| `mvrc_column.stl` | Main rectangular column shell |
| `mvrc_top_cap.stl` | Cap with mesh holes for water entry |
| `mvrc_tray_01_filtering_mesh.stl` | Top tray - fine holes (2mm) |
| `mvrc_tray_02_porous_mineral.stl` | Coarse holes (5mm) for minerals |
| `mvrc_tray_03_aerial_plants.stl` | Medium holes (3mm) for plants |
| `mvrc_tray_04_bioactive_soil.stl` | Medium holes (3mm) for soil |
| `mvrc_tray_05_drainage_mesh.stl` | Bottom tray - fine holes (2mm) |

**Dimensions:** 76mm x 76mm x 305mm (3" x 3" x 12")

---

### 3. COLLECTION DISH
| File | Description |
|------|-------------|
| `collection_dish.stl` | Basin with drainage channel |

**Features:**
- Basin catches water from MVRC
- Channel directs water toward flow meter
- Slides under MVRC (30mm gap)
- Open channel end accommodates various flow meter sizes

---

## 📐 KEY DIMENSIONS

```
BUILDING:
├── Width:  150mm (6")
├── Depth:  150mm (6")
├── Height: 305mm (12") + roof slope
└── Roof slope: 40mm drop front to back

MVRC:
├── Width:  76mm (3")
├── Depth:  76mm (3")
├── Height: 305mm (12")
├── Wall:   3mm
└── Mounts: 30mm above ground level

COLLECTION DISH:
├── Basin:   ~96mm x 86mm
├── Channel: 50mm long x 25mm wide
└── Height:  25mm walls

GAP UNDER MVRC: 30mm (for dish to slide in)
```

---

## 🖨️ PRINT SETTINGS

### Recommended Settings:
| Setting | Building | MVRC Parts | Dish |
|---------|----------|------------|------|
| Layer Height | 0.2mm | 0.2mm | 0.2mm |
| Infill | 15% | 20% | 25% |
| Supports | Maybe (roof) | No | No |
| Material | PLA/PETG | PETG | PETG |

### Estimated Print Times:
| Part | Time | Filament |
|------|------|----------|
| Building | 8-12 hrs | 200-300g |
| MVRC Column | 3-4 hrs | 80-100g |
| Top Cap | 1 hr | 20g |
| Each Tray (x5) | 45 min | 25g each |
| Collection Dish | 2 hrs | 50g |
| **TOTAL** | ~18-22 hrs | ~500-600g |

### Print Orientation:
- **Building:** Flat on bed (roof pointing up)
- **MVRC Column:** Standing upright
- **Top Cap:** Flat side down
- **Trays:** Bottom down (lip up)
- **Dish:** Flat on bed

---

## 🔧 ASSEMBLY INSTRUCTIONS

### Step 1: Print All Parts
Print the building, MVRC components, and collection dish.

### Step 2: Prepare MVRC Column
1. Insert trays in order (bottom to top):
   - Tray 05: Drainage Mesh
   - Tray 04: Bioactive Soil
   - Tray 03: Aerial Plants
   - Tray 02: Porous Mineral
   - Tray 01: Filtering Mesh
2. Place top cap on column

### Step 3: Mount MVRC to Building
1. Place MVRC on the mounting bracket
2. Back of MVRC rests against building wall
3. Guide rails help center the column
4. MVRC bottom should be ~30mm above ground

### Step 4: Position Collection Dish
1. Slide dish under MVRC
2. Basin should be directly below MVRC opening
3. Channel extends outward for flow meter

### Step 5: Setup Flow Meter
1. Position flow meter at channel outlet
2. Can use various flow meter sizes
3. Water will flow through channel into meter

---

## 🧪 EXPERIMENTAL SETUP

```
           Rain / Pour Water
                 ↓
    ┌─────────────────────────┐
    │      SLOPED ROOF        │ ← Directs water to MVRC
    │         ╲               │
    │          ╲              │
    ├───────────╲─────────────┤
    │            ║            │
    │  BUILDING  ║ MVRC       │
    │            ║ (trays     │
    │            ║  inside)   │
    │            ║            │
    │            ║            │
    └────────────╨────────────┘
                 ↓
         ┌──────────────┐
         │ COLLECTION   │───→ FLOW METER
         │    DISH      │
         └──────────────┘
```

### Running the Experiment:

1. **Setup**
   - Assemble all components
   - Fill trays with appropriate substrates
   - Position flow meter at channel outlet
   - Have measured water ready (50-150mL)

2. **Baseline Test (No MVRC)**
   - Remove MVRC from building
   - Pour water directly into collection dish
   - Measure flow rate

3. **MVRC Test**
   - Mount MVRC to building
   - Pour same amount of water into top cap
   - Measure flow rate through MVRC

4. **Compare Results**
   - MVRC should significantly slow water flow
   - Record time for all water to drain
   - Calculate flow rate reduction

---

## 📊 LAYER FUNCTIONS

| # | Layer | Hole Size | Substrate Suggestions |
|---|-------|-----------|----------------------|
| 1 | Filtering Mesh | Fine (2mm) | Metal/plastic mesh screen |
| 2 | Porous Mineral | Coarse (5mm) | Pumice, perlite, LECA |
| 3 | Aerial Plants | Medium (3mm) | Tillandsia, moss, orchids |
| 4 | Bioactive Soil | Medium (3mm) | Biochar + compost mix |
| 5 | Drainage Mesh | Fine (2mm) | Gravel + mesh screen |

---

## 📷 INCLUDED IMAGES

| Image | Description |
|-------|-------------|
| `01_full_assembly.png` | Complete rig assembled |
| `02_exploded_view.png` | All components separated |
| `03_building.png` | Building model detail |
| `04_collection_dish.png` | Dish with channel |
| `05_mvrc_assembly.png` | MVRC with trays visible |
| `06_schematic.png` | 2D diagram of setup |
| `07_side_view.png` | Side profile view |

---

## 🎯 PRINTING AT CORNELL

### Rapid Prototyping Lab (Upson Hall)
- Website: rpl.engineering.cornell.edu
- Recommended for project teams
- Has large-format printers for building

### Tips:
- Building may need to be printed in sections if printer bed is small
- Consider printing building at 75% scale if needed
- MVRC parts should print at full scale for water experiments

---

## 📝 DESIGN NOTES

1. **Sloped Roof:** 40mm drop over 150mm = ~15° slope, enough to direct water

2. **Mounting Bracket:** Positioned so MVRC bottom is 30mm above ground, leaving room for dish

3. **Open Channel:** Designed to work with various flow meter sizes - just position meter at outlet

4. **Hollow Building:** Interior is hollow to reduce print time and material

5. **Modular Trays:** Can swap substrates easily between experiments

---

## 📞 CONTACT

**Team Redshift**  
Cornell University  
Global Sustainability Challenge 2025-26

Tanay Naik: tn385@cornell.edu

---

*Generated: January 2026*  
*Version: 3.0 (Complete Test Rig)*
