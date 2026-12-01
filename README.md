# VERA-HDMI-Expansion

<p align="center">
  <img src="images/VERA-HDMI-Expansion.png" alt="VERA-HDMI-Expansion Board" width="500"/>
</p>

<p align="center">
  An open-source HDMI expansion board for the <strong>VERA-MODULE-RBL</strong> video module.
</p>

---

## 📖 Overview

This project provides the complete design files for an HDMI expansion board specifically created for the **VERA-MODULE-RBL**. Its purpose is to convert the VERA module's native video signal into a standard HDMI output, allowing it to be easily connected to modern monitors and TVs.

The project was designed in KiCad, and all source files are included for viewing, modification, and manufacturing.

## ✨ Key Features

- 🔌 **Native HDMI Output:** Delivers a clean digital signal for maximum video quality.
- 🧩 **Compact Design:** Engineered to integrate seamlessly with the VERA-MODULE-RBL.
- ⚙️ **MS9288-Based:** Utilizes a dedicated chip for digital video to HDMI conversion.
- 📂 **Open Source:** All KiCad design files are freely available in this repository.

## 🛠️ How It Works

The board connects directly to the VERA-MODULE-RBL. The heart of the circuit is the **MS9288A/C** video converter chip, a specialized IC that receives digital video data from the VERA module, processes it, and encodes it into a TMDS (Transition-Minimized Differential Signaling) signal compatible with the HDMI standard.

This signal is then exposed via a standard HDMI connector, ready to be plugged into any modern display.

---

## 📚 Project Files & Documentation

### Schematic

The complete circuit schematic is available as a PDF for easy viewing.

- **[➡️ View Schematic (PDF)](VERA-HDMI-Expansion.pdf)**

### Bill of Materials (BOM)

An interactive HTML Bill of Materials (iBOM) is provided to simplify component identification and assembly.

- **[➡️ Open Interactive BOM](https://gianlucarenzi.github.io/Vera-HDMI-Expansion/BOM/ibom.html)**

### Mechanical Assembly

The board is mounted on the VERA-MODULE-RBL-XE with four 14 mm M3 standoffs and
eight M3x6 screws; J2 plugs into the J1 box header of the module.

- **[➡️ Mechanical BOM and stacking](Documentation/MECHANICAL-BOM.md)**
- 3D model of the stack: [`images/VERA-XE-HDMI-assembly.step`](images/VERA-XE-HDMI-assembly.step)

---

## 🏭 Manufacturing

This repository contains all the necessary files for board production, including:
- KiCad source files (`.kicad_pcb`, `.sch`).
- Python scripts (`generate_cpl.py`, `jlcpcb-check-bom.py`) to automate the generation of Component Placement Lists (CPL) and to verify the BOM against JLCPCB's library.
- Manufacturing outputs in the `production/` directory.

### Board Renders

<table align="center">
  <tr>
    <td align="center"><strong>Top View</strong></td>
    <td align="center"><strong>Bottom View</strong></td>
  </tr>
  <tr>
    <td><img src="images/VERA-HDMI-Expansion-TOP.png" alt="Top View" width="400"></td>
    <td><img src="images/VERA-HDMI-Expansion-BOTTOM.png" alt="Bottom View" width="400"></td>
  </tr>
</table>

### PCB Layers

One image for each copper layer, made by `output_job.sh` from the Gerber files in `production/`: the board outline and `Cmts.User` are always on, then only that layer.

<table align="center">
  <tr>
    <td align="center"><strong>Layer 1 - F.Cu</strong></td>
    <td align="center"><strong>Layer 2 - In1.Cu</strong></td>
  </tr>
  <tr>
    <td><img src="images/F.Cu-L1.png" alt="F.Cu, layer 1" width="400"></td>
    <td><img src="images/In1.Cu-L2.png" alt="In1.Cu, layer 2" width="400"></td>
  </tr>
  <tr>
    <td align="center"><strong>Layer 3 - In2.Cu</strong></td>
    <td align="center"><strong>Layer 4 - B.Cu</strong></td>
  </tr>
  <tr>
    <td><img src="images/In2.Cu-L3.png" alt="In2.Cu, layer 3" width="400"></td>
    <td><img src="images/B.Cu-L4.png" alt="B.Cu, layer 4" width="400"></td>
  </tr>
</table>

---

## 📜 License

This project is released under the terms specified in the [LICENSE](LICENSE) file.