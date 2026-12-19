# ASEEL-Rear-Wing

**ASEEL Racing Team** — Formula Student Team  
**École Nationale Polytechnique d'Oran (ENPO), Algeria**

![ASEEL Rear Wing Variant 2 Swan-Neck Overview](Images/v2_fig_01_swan_neck_overview.png)

---

## 1. Project Overview

This repository contains the native SolidWorks 2024 CAD models, universal CAD exchange exports (STEP, Parasolid, STL), engineering documentation, and verification records for the **Rear Aerodynamic Wing Assembly (Variant 2 — Top-Mounted Swan-Neck Aluminum Truss Architecture)** developed by **ASEEL Racing Team** at **École Nationale Polytechnique d'Oran (ENPO)**.

The assembly integrates the rear wing airfoil package (`Rear_WIng_V1_2024`) onto the ASEEL Formula Student spaceframe chassis using a lightweight, top-mounted skeletal 6061-T6 aluminum swan-neck truss system with tubular spaceframe bracing and zero-drill split clamps on the Main Hoop Braces.

> **Related Repositories:**
> - Complete Vehicle & Aero Integration: [ASEEL-FS-Car](https://github.com/zeezoubld/ASEEL-FS-Car)
> - Front Aerodynamic Wing: [ASEEL-Front-Wing](https://github.com/zeezoubld/ASEEL-Front-Wing)

---

## 2. Engineering Objectives

- **Maximize unobstructed suction-side airflow:** Mount the rear wing from the top (pressure side) via swan-neck trusses so the entire lower suction surface of both wing elements remains free of vertical pylons or under-wing brackets.
- **Minimize structural mass and manufacturing complexity:** Achieve a lightweight mounting system (`2.709 kg` total including fasteners — a `56%` / `3.44 kg` reduction compared to the team's earlier Variant 1 side-frame pylon design) using 2D waterjet/laser-cut flat plates, simple bent/CNC L-brackets, straight aluminum tubes, and a single standardized welded steel clevis family.
- **Comply with Formula Student Germany (FSG) aerodynamic envelope rules:** Maintain rear wing height below the FSG T 8.2.1 `1100 mm` limit (`1080.0 mm` verified) and keep mounting hardware strictly inboard of the FSG T 8.2.2 width reference (`|Y| ≤ 202 mm`).
- **Protect primary chassis structure:** Attach to the `Ø32 mm` Main Hoop Braces via zero-drill CNC split clamps (`RW_05_MHB_Tube_Clamp`) and triangulate fore-aft and lateral aerodynamic loads into the intermediate and rearmost bulkhead upper cross-tubes.
- **Deliver FEA-ready and cross-platform CAD:** Provide both full native SolidWorks assemblies with all referenced components and clean, fastener-free Parasolid/STEP assemblies for ANSYS Static Structural analysis.

---

## 3. Design Description

![Side Elevation and FSG Vertical Envelope](Images/v2_fig_02_side_view.png)

### Key Architectural Features

1. **Top-Mounted 6061-T6 Swan-Neck Trusses (`SN_01_SwanNeck_Truss_Pylon`):**
   - Two flat `5.0 mm` 6061-T6 aluminum skeletal trusses (`641.97 × 214.0 × 5.0 mm`, `607.0 g` each) positioned symmetrically at `Y = ±193.75 mm` (`387.5 mm` center-to-center spacing).
   - Arch cleanly over the top (pressure side) of both the mainplane and upper flap, reaching a maximum height of `Z = 994.0 mm` (`H = 1067.5 mm` above the `Z = -73.51 mm` ground plane — `12.5 mm` below the endplate top and `32.5 mm` below the `1100 mm` FSG T 8.2.1 limit).
   - Forward truss noses bolt directly into reused zero-drill CNC split clamps (`RW_05_MHB_Tube_Clamp`) on the `Ø32 mm` Main Hoop Braces (`Z = 825.9 mm`).

2. **Upper-Surface Airfoil L-Brackets (`SN_02_LBracket_*`):**
   - Six `4.0 mm` 6061-T6 bent/CNC L-brackets (`2` each for `MP_Front`, `MP_Rear`, and `Flap_Top`) tie the composite airfoil pressure surfaces rigidly to the swan-neck trusses at each local tangent angle (`+3.89°` at `X = -1500 mm`, `-8.92°` at `X = -1655 mm`, and `-35.21°` at `X = -1795 mm`).
   - *Fabrication note:* Requires potted aluminum inserts, blind rivets, or bonded internal aluminum ribs inside the composite upper skin at the six mounting pads so `12× M5` fasteners transfer downforce loads into the internal core/spars without skin delamination.

3. **Triangulated Tubular Support Substructure:**
   - **2× Front Down-Struts (`SN_03_Front_Down_Strut`):** `Ø16×2 mm` 6061-T6 tubes (`L = 424.91 mm`, `103.2 g` each, Euler buckling load `P_cr = 8.3 kN`) running `> 170 mm` forward of the mainplane leading edge down to the intermediate bulkhead upper cross-tube (`X = -1470 mm, Y = ±193.75 mm`).
   - **2× Rear Diagonal V-Struts (`SN_04_Rear_Diag_VStrut`):** `Ø18×2 mm` 6061-T6 tubes (`L = 602.29 mm`, `167.4 g` each, `P_cr = 6.1 kN`) sweeping `> 55 mm` below the mainplane down to the rearmost bulkhead upper cross-tube (`X = -1770 mm, Y = ±45.0 mm`) to triangulate pitch and lateral FSG T 8.4.2 loads.
   - **1× Upper Horizontal Cross-Tie (`SN_05_Upper_CrossTie`):** `Ø16×2 mm` 6061-T6 tube (`L = 382.51 mm`, `114.2 g`) tying left and right swan-neck noses together at `X = -1322 mm, Z = 804 mm`.
   - **4× Standardized Steel Clevises (`SN_06_Interm_Clevis`):** `3.0 mm` EN 1.0037 (S235JR) TIG-welded clevises (`77.5 g` each), single part number shared across both rear bulkhead cross-tubes.

![Rear Elevation and Swan-Neck Truss Close-Up](Images/v2_fig_03_rear_and_closeup.png)

### Verified Geometric & Regulatory Parameters

| Parameter | Verified CAD Value | Reference / Status |
|---|---|---|
| Ground Plane Reference (`Z_ground`) | `-73.51 mm` | Vehicle baseline |
| Rear Wing Bounding Box (X / Y / Z) | `[-1990.00, -1346.17]` / `[-405.44, +405.44]` / `[546.17, 1006.49] mm` | `swan_neck_verification.json` |
| Rear Wing Maximum Height (`H_max`) | `1080.00 mm` | FSG T 8.2.1 (`< 1100 mm`, `20.0 mm` margin) |
| Swan-Neck Truss Max Height (`H`) | `1067.5 mm` (`Z = 994.0 mm`) | `32.5 mm` below `1100 mm` limit |
| Mounting System Lateral Span | `Y ∈ [-202, +202] mm` (trusses at `Y = ±193.75 mm`) | Strictly inboard of FSG T 8.2.2 (`700 mm`) |
| Total Mounting System Mass | `2.709 kg` (`2.461 kg` custom + `0.248 kg` hardware) | Excludes `12× M5` airfoil fasteners & wing mass |
| Rear Wing Airfoil Profiles / Chords / AoAs | `[TBD — Not documented in provided files]` | See `Rear_WIng_V1_2024.SLDPRT` |
| Rear Wing Composite Layup & Wing Mass | `[TBD — Placeholder]` | Pending manufacturing specification |

---

## 4. Aerodynamic Purpose & Expected Contribution to Vehicle Performance

- **Rear-axle downforce generation:** The multi-element rear wing increases normal vertical load on the rear tires to improve cornering grip, traction out of low- and medium-speed corners, and high-speed directional stability in Formula Student autocross, skidpad, and endurance events.
- **Clean suction-surface flow:** Adopting a top-mounted swan-neck truss architecture avoids mounting pylons on the lower high-suction surface of the mainplane and flap, reducing premature flow separation and interference drag compared to bottom-mounted struts.
- **Vehicle aerodynamic balance:** Designed to operate as part of the complete front-and-rear aerodynamic package (see [ASEEL-FS-Car](https://github.com/zeezoubld/ASEEL-FS-Car)) to balance the front wing's downforce and control center-of-pressure distribution.
- **Aerodynamic Performance Metrics (CFD / Track):**
  - Downforce (`C_L` / `N` at reference speed): `[TBD — Pending 3D full-car CFD and track validation]`
  - Drag (`C_D` / `N` at reference speed) & `L/D`: `[TBD — Pending 3D full-car CFD and track validation]`
  - Center-of-pressure contribution: `[TBD — Pending integrated aero balance study]`

---

## 5. CAD Software & Tools Used

- **Primary CAD Platform:** SolidWorks 2024 (verified via STEP AP203 `SwSTEP 2.0` export headers)
- **Universal Exchange Formats Provided:**
  - STEP AP203 (`.STEP`) — full assemblies and individual custom parts
  - Parasolid (`.x_t`) — full assembly and fastener-free ANSYS FEA assembly
  - STL (`.STL`) — individual custom mounting parts for visualization / rapid prototyping
- **Target Structural Analysis Tooling:** ANSYS Static Structural (dedicated fastener-free FEA export included; simulation results `[TBD]`)

---

## 6. Main CAD Files & Descriptions

| File Path | Format | Size | Description |
|---|---|---:|---|
| [`CAD/Native/assembly/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.SLDASM`](CAD/Native/assembly/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.SLDASM) | SolidWorks Assembly | 12.14 MB | Complete rear wing, Variant 2 swan-neck mounts, fasteners, and vehicle baseline assembly |
| [`CAD/Native/assembly/ASEEL_SwanNeck_Mounts_ANSYS_FEA.SLDASM`](CAD/Native/assembly/ASEEL_SwanNeck_Mounts_ANSYS_FEA.SLDASM) | SolidWorks Assembly | 0.23 MB | Clean fastener-free rear wing and swan-neck mounting sub-assembly for FEA |
| [`CAD/Native/parts/`](CAD/Native/parts/) | SolidWorks Parts (17 `.SLDPRT`) | 11.33 MB | All 8 custom `SN_*` parts plus 9 referenced wing, clamp, hardware, and vehicle baseline parts |
| [`CAD/STEP/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.STEP`](CAD/STEP/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.STEP) | STEP AP203 | 48.76 MB | Self-contained universal CAD export of the full rear wing + vehicle assembly |
| [`CAD/STEP/ASEEL_SwanNeck_Mounts_ANSYS_FEA.STEP`](CAD/STEP/ASEEL_SwanNeck_Mounts_ANSYS_FEA.STEP) | STEP AP203 | 1.28 MB | Universal STEP export of the fastener-free ANSYS FEA mounting sub-assembly |
| [`CAD/STEP/Parts/`](CAD/STEP/Parts/) | STEP AP203 (8 `.STEP`) | 0.47 MB | Individual STEP exports for `SN_01` through `SN_06` |
| [`CAD/Parasolid/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.x_t`](CAD/Parasolid/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.x_t) | Parasolid | 20.69 MB | Parasolid export of the complete integrated assembly |
| [`CAD/Parasolid/ASEEL_SwanNeck_Mounts_ANSYS_FEA.x_t`](CAD/Parasolid/ASEEL_SwanNeck_Mounts_ANSYS_FEA.x_t) | Parasolid | 0.29 MB | Fastener-free Parasolid export prepared for ANSYS Static Structural |
| [`CAD/STL/`](CAD/STL/) | STL (8 `.STL`) | 0.32 MB | Individual mesh exports for `SN_01` through `SN_06` |
| [`Documentation/Variant2_SwanNeck_Report.md`](Documentation/Variant2_SwanNeck_Report.md) | Markdown | 9 KB | Variant 2 technical design report, BOM, and Variant 1 vs. Variant 2 comparison |
| [`Documentation/swan_neck_parts_catalog.json`](Documentation/swan_neck_parts_catalog.json) | JSON | 7 KB | Exact mount coordinates, bounding boxes, volumes, and masses for `SN_01`–`SN_06` |
| [`Documentation/swan_neck_verification.json`](Documentation/swan_neck_verification.json) | JSON | 2 KB | SolidWorks bounding-box, ground-height, and interference audit log |

> **Opening Native Assemblies in SolidWorks:** All 17 referenced `.SLDPRT` files are located in `CAD/Native/parts/`. If SolidWorks prompts for a referenced file location after cloning, point it to `CAD/Native/parts/` (or add that folder under *Tools → Options → File Locations → Referenced Documents*).

---

## 7. Assembly Structure & Component Breakdown

### Repository Layout

```text
ASEEL-Rear-Wing/
├── README.md
├── .gitignore
├── CAD/
│   ├── Native/
│   │   ├── assembly/     # 2 SolidWorks 2024 .SLDASM files
│   │   └── parts/        # 17 SolidWorks 2024 .SLDPRT files (8 custom + 9 referenced)
│   ├── STEP/             # 2 assembly .STEP files + Parts/ (8 custom part .STEP files)
│   ├── Parasolid/        # 2 assembly .x_t files
│   └── STL/              # 8 custom part .STL files
├── Documentation/        # Design report, parts catalog JSON, verification JSON
└── Images/               # Overview, side elevation, and rear/truss close-up renders
```

### Mounting System Bill of Materials (`ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly`)

| Component File | Qty | Unit Mass (g) | Total Mass (g) | Material & Process |
|---|---:|---:|---:|---|
| `SN_01_SwanNeck_Truss_Pylon.SLDPRT` | 2 | 607.0 | 1214.0 | `5 mm` 6061-T6 Aluminum (2D waterjet/laser) |
| `SN_02_LBracket_MP_Front.SLDPRT` | 2 | 17.2 | 34.4 | `4 mm` 6061-T6 Aluminum (bent/CNC) |
| `SN_02_LBracket_MP_Rear.SLDPRT` | 2 | 17.6 | 35.2 | `4 mm` 6061-T6 Aluminum (bent/CNC) |
| `SN_02_LBracket_Flap_Top.SLDPRT` | 2 | 16.8 | 33.6 | `4 mm` 6061-T6 Aluminum (bent/CNC) |
| `SN_03_Front_Down_Strut.SLDPRT` | 2 | 103.2 | 206.4 | `Ø16×2 mm` 6061-T6 Tube + M6 Spherical Rod Ends |
| `SN_04_Rear_Diag_VStrut.SLDPRT` | 2 | 167.4 | 334.8 | `Ø18×2 mm` 6061-T6 Tube + M6 Spherical Rod Ends |
| `SN_05_Upper_CrossTie.SLDPRT` | 1 | 114.2 | 114.2 | `Ø16×2 mm` 6061-T6 Tube + M8 Tapped Bungs |
| `SN_06_Interm_Clevis.SLDPRT` | 4 | 77.5 | 310.0 | `3 mm` EN 1.0037 (S235JR) Steel (TIG welded) |
| `RW_05_MHB_Tube_Clamp.SLDPRT` *(Reused)* | 2 | 89.0 | 178.0 | 6061-T6 CNC Split Clamp (`Ø32 mm` MHB) |
| `RW_HW_Bolt_M8x25`, `RW_HW_Bolt_M6x25`, `RW_HW_Nut_M6_Nyloc` | 38 (`2× M8`, `18× M6` bolts, `18× M6` nuts) | — | 248.4 | ISO 4762 Grade 10.9 + ISO 10511 Nyloc |
| **Total Mounting Hardware & Structure** | **57** | — | **2709.0 (`2.709 kg`)** | *(Plus `12× M5` airfoil top-skin fasteners)* |

### Additional Referenced Components Included for Assembly Integrity

- **Rear Wing Baseline:** `Rear_WIng_V1_2024.SLDPRT` (mainplane, upper flap, and endplates).
- **Vehicle Baseline Reference Parts:** `chassis_1207_Default_As_Machined_.STEP.SLDPRT`, `ASEEL_FSAE_FrontBodywork.STEP.SLDPRT`, `ASEEL_FSAE_NoseCone.STEP.SLDPRT`, and `ASEEL_FSAE_Sidepods.STEP.SLDPRT`.

---

## 8. Development Status

| Milestone | Status | Notes |
|---|---|---|
| 3D CAD Design & Vehicle Packaging | **Completed** | Verified in SolidWorks 2024 (`H_max = 1080.0 mm < 1100 mm`) |
| CAD Interference Audit | **Completed** | `0` chassis, bodywork, or rear wing aerodynamic interferences (`swan_neck_verification.json` records 8 minor hardware/joint-interface overlaps ≤ `32.49 mm³`; `SN_04` lower clevis uses M6 spherical Heim joint + `2 mm` misalignment spacers for its `14°` lateral angle) |
| ANSYS Static Structural FEA | **Prepared / Pending Results** | Fastener-free FEA CAD exported (`ASEEL_SwanNeck_Mounts_ANSYS_FEA.x_t`); full stress/deflection report `[TBD]` |
| Full-Car 3D CFD Validation | `[TBD]` | Pending integrated aerodynamic simulations |
| Manufacturing & Assembly | `[TBD]` | Pending waterjet cutting, TIG welding, and composite wing insert bonding |
| Physical FSG T 8.4.1 / T 8.4.2 Load Testing | `[TBD]` | Required prior to track running |

---

## 9. Future Development & Optimization Possibilities

- Run full ANSYS Static Structural FEA on `ASEEL_SwanNeck_Mounts_ANSYS_FEA.x_t` under peak aerodynamic downforce/drag and FSG T 8.4.1 / T 8.4.2 test load cases to further optimize truss lightening pockets and confirm safety factors.
- Couple the rear wing CAD with the front wing and full chassis in 3D CFD to optimize flap angle of attack, slot gap/overlap, endplate geometry (louvers/cutouts), and overall front-to-rear aero balance.
- Evaluate adjustable flap-angle mounting holes on `SN_01_SwanNeck_Truss_Pylon` or a Drag Reduction System (DRS) actuator mechanism in future iterations.
- Document detailed 2D engineering drawings (`.SLDDRW` / `.PDF`) and composite layup schedules for workshop manufacturing.

---

## 10. Team Attribution

- **Team:** ASEEL Racing Team
- **Institution:** École Nationale Polytechnique d'Oran (ENPO), Oran, Algeria
- **Subteam / Department:** Aerodynamics & Composites `[TBD — Add specific subteam leads and contributors]`
- **Competition Season:** `[TBD — Insert Formula Student season]`
- **Disclaimer:** Standard ISO fastener geometry and any reused vehicle baseline reference parts are included solely to maintain SolidWorks assembly integrity; no third-party ownership claims are made.
