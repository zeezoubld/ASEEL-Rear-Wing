# ASEEL Racing Team — Variant 2: Top-Mounted Swan-Neck Aluminum Truss Mount

> [!TIP]
> **Built Directly on the Verified Vehicle & Wing Baseline (Zero Rework):**
> - Reuses the exact verified vehicle assembly, actual ground plane (`Z_ground = -73.51 mm`), unmodified rear wing position (`H_max = 1080.00 mm < 1100 mm`), zero-drill Main Hoop Brace split clamps (`RW_05`), and ISO Grade 10.9 hardware.
> - **Total Mounting System Mass:** **`2.709 kg`** (`2.461 kg` custom parts + `0.248 kg` hardware) — **`3.44 kg` (56%) lighter** than Variant 1, with only **6 simple custom part families** and **zero complex box brackets**.

---

## 1. Visual Presentation (Classic FSAE Top-Mounted Swan-Neck Truss)

### 1.1 Overview & Complete Rear Vehicle Integration
![Variant 2 Top-Mounted Swan-Neck Aluminum Truss Overview](../Images/v2_fig_01_swan_neck_overview.png)

### 1.2 Side Elevation & FSG T 8.2 Vertical Envelope (`H_max = 1080.0 mm < 1100 mm`)
![Variant 2 Side View with Ghost Wing and Solid Wing Showing 1100 mm and 700 mm Envelope](../Images/v2_fig_02_side_view.png)

### 1.3 Direct Rear Elevation & Top-Mounted Skeletal Truss Close-Up
![Variant 2 Rear View and Top-Mounted Skeletal Aluminum Truss Close-Up](../Images/v2_fig_03_rear_and_closeup.png)

---

## 2. How Variant 2 Works (Simple, Proven Formula Student Architecture)

Inspired directly by classic Formula Student top-mounted skeletal aluminum swan-neck wings (such as the Cyclone FSAE reference you shared):
1. **Two Flat 2D Waterjet `5.0 mm` 6061-T6 Swan-Neck Trusses ([SN_01_SwanNeck_Truss_Pylon.SLDPRT](../CAD/Native/parts/SN_01_SwanNeck_Truss_Pylon.SLDPRT)):**
   - Positioned symmetrically at `Y = ±193.75 mm` (`387.5 mm` apart), arching cleanly **over the top (pressure side)** of BOTH the Mainplane and Upper Flap while keeping the **entire lower suction surface 100% unobstructed**.
   - Maximum truss height is `Z = 994.0 mm` (`H = 1067.5 mm` above ground — `12.5 mm` below the endplate top and **`32.5 mm` below the `1100 mm` FSG T 8.2.1 limit**).
   - Front nose bolts directly into the reused zero-drill CNC Split Tube Clamps ([RW_05_MHB_Tube_Clamp.SLDPRT](../CAD/Native/parts/RW_05_MHB_Tube_Clamp.SLDPRT)) on the `Ø32 mm` Main Hoop Braces (`Z = 825.9 mm`).
2. **Six Simple Bent/CNC `4.0 mm` 6061-T6 Airfoil L-Brackets (`SN_02_LBracket_*`):**
   - Bolt onto the top pressure surfaces of the Mainplane (`X = -1500` & `-1655 mm`) and Flap (`X = -1795 mm`) at each airfoil's exact local tangent slope (`+3.9°`, `-8.9°`, `-35.2°`), tying both aerodynamic elements rigidly to the aluminum trusses.
   - *(Fabrication note: Install potted aluminum inserts / blind rivets or bonded aluminum ribs inside the composite airfoil upper skin at these 6 foot pads so M5 fasteners transfer downforce into the core/spars without skin delamination.)*
3. **Simple Tubular Space-Frame Support Below the Swan-Neck Nose:**
   - **2× Front Down-Struts ([SN_03_Front_Down_Strut.SLDPRT](../CAD/Native/parts/SN_03_Front_Down_Strut.SLDPRT), `Ø16×2 mm`, `L = 424.9 mm`, `P_cr = 8.3 kN`):** Drop cleanly in front of the mainplane leading edge (`> 170 mm` clear) down to the Intermediate Bulkhead upper cross-tube (`X = -1470, Y = ±193.75`).
   - **2× Rear Diagonal V-Struts ([SN_04_Rear_Diag_VStrut.SLDPRT](../CAD/Native/parts/SN_04_Rear_Diag_VStrut.SLDPRT), `Ø18×2 mm`, `L = 602.3 mm`, `P_cr = 6.1 kN`):** Sweep cleanly underneath (`> 55 mm` below mainplane) down to the Rearmost Bulkhead upper cross-tube (`X = -1770, Y = ±45.0`), triangulating both fore-aft pitch and lateral T 8.4.2 loads!
   - **1× Upper Horizontal Cross-Tie ([SN_05_Upper_CrossTie.SLDPRT](../CAD/Native/parts/SN_05_Upper_CrossTie.SLDPRT), `Ø16×2 mm`, `L = 382.5 mm`):** Locks Left & Right swan-neck noses together at `X = -1322, Z = 804`.
   - **4× Identical Welded S235JR Clevises ([SN_06_Interm_Clevis.SLDPRT](../CAD/Native/parts/SN_06_Interm_Clevis.SLDPRT)):** Single part number welded onto both rear upper cross-tubes (`X = -1470` & `X = -1770`).

---

## 3. Bill of Materials & Variant 1 vs Variant 2 Comparison

| Part File (`.SLDPRT` / `.STEP`) | Qty | Unit Mass (g) | Total Mass (g) | Material & Manufacturing |
|---|---:|---:|---:|---|
| [SN_01_SwanNeck_Truss_Pylon.SLDPRT](../CAD/Native/parts/SN_01_SwanNeck_Truss_Pylon.SLDPRT) | 2 | 607.0 | 1214.0 | `5 mm` 6061-T6 Aluminum (2D waterjet/laser) |
| `SN_02_LBracket_MP_Front / MP_Rear / Flap_Top` | 6 (2 each) | ~17.2 | 103.2 | `4 mm` 6061-T6 Aluminum (bent/CNC L-feet) |
| [SN_03_Front_Down_Strut.SLDPRT](../CAD/Native/parts/SN_03_Front_Down_Strut.SLDPRT) | 2 | 103.2 | 206.4 | `Ø16×2 mm` 6061-T6 Tube + M6 Spherical Rod Ends |
| [SN_04_Rear_Diag_VStrut.SLDPRT](../CAD/Native/parts/SN_04_Rear_Diag_VStrut.SLDPRT) | 2 | 167.4 | 334.8 | `Ø18×2 mm` 6061-T6 Tube + M6 Spherical Rod Ends |
| [SN_05_Upper_CrossTie.SLDPRT](../CAD/Native/parts/SN_05_Upper_CrossTie.SLDPRT) | 1 | 114.2 | 114.2 | `Ø16×2 mm` 6061-T6 Tube + M8 Tapped Bungs |
| [SN_06_Interm_Clevis.SLDPRT](../CAD/Native/parts/SN_06_Interm_Clevis.SLDPRT) | 4 | 77.5 | 310.0 | `3 mm` EN 1.0037 (S235JR) Steel (TIG welded) |
| [RW_05_MHB_Tube_Clamp.SLDPRT](../CAD/Native/parts/RW_05_MHB_Tube_Clamp.SLDPRT) *(Reused)* | 2 | 89.0 | 178.0 | 6061-T6 CNC Split Clamp (`Ø32 mm` MHB) |
| ISO Grade 10.9 Bolts (`2× M8, 18× M6`) + Nylocs (`18× M6`) *(Reused)* | 38 | — | 248.4 | ISO 4762 Grade 10.9 + ISO 10511 Nyloc |
| **TOTAL VARIANT 2 MASS** | **57** | — | **2709.0 g (`2.709 kg`)** | *(Plus 12× M5 airfoil top-skin fasteners)* |

| Metric | Variant 1 (Endplate Side-Frame Pylons) | Variant 2 (Top-Mounted Swan-Neck Truss) |
|---|---|---|
| **Total Mounting Mass** | `6.149 kg` | **`2.709 kg` (-56% lighter!)** |
| **Fabrication Complexity** | Medium (welded box-truss step brackets + pylons) | **Very Simple** (2D waterjet flat trusses + simple L-feet + straight tubes) |
| **Under-Wing Suction Flow** | Clear under airfoil; vertical pylons outboard | **100% clean underside** (true swan-neck top mount) |
| **Airfoil Attachment** | Bolts to endplates (zero airfoil holes) | Bolts to airfoil upper surface via 6× L-feet (requires potted inserts/ribs in airfoil top skin) |
| **FSG T 8.2.1 Height (`< 1100 mm`)** | `1080.0 mm` (`20 mm` margin) | **`1080.0 mm`** (`20 mm` margin; truss top `1067.5 mm`) |
| **FSG T 8.2.2 Width (`< 700 mm`)** | Mounts `Y ∈ [-266, +266] mm` | **Mounts `Y ∈ [-202, +202] mm`** (even narrower inboard margin!) |
| **SolidWorks Interference Check** | `0` structural/chassis interferences | **`0` chassis / bodywork / rear wing interferences** *(note: `SN_04` bottom end uses standard M6 spherical Heim joint + `2 mm` misalignment spacers for its `14°` lateral angle)* |

---

## 4. Variant 2 CAD & ANSYS FEA Deliverables
- **Complete SolidWorks 2024 Assembly:** [ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.SLDASM](../CAD/Native/assembly/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.SLDASM)
- **Universal CAD Exports:** [ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.STEP](../CAD/STEP/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.STEP) | [ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.x_t](../CAD/Parasolid/ASEEL_FSAE_Rear_Wing_SwanNeck_Assembly.x_t)
- **Clean Fastener-Free ANSYS Static Structural FEA Sub-Assembly:** [ASEEL_SwanNeck_Mounts_ANSYS_FEA.x_t](../CAD/Parasolid/ASEEL_SwanNeck_Mounts_ANSYS_FEA.x_t) | [ASEEL_SwanNeck_Mounts_ANSYS_FEA.STEP](../CAD/STEP/ASEEL_SwanNeck_Mounts_ANSYS_FEA.STEP)
- **Individual Parametric `.SLDPRT` & `.STEP` Parts:** `CAD/Native/parts/` & `CAD/STEP/Parts/`
