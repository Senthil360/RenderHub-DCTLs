## 🆕 RenderHub DCTLs December 2026 — Complete Bundled Release

> 🌐 **Visit [renderhub.in](https://renderhub.in) for comprehensive documentation, product guides, and our full suite of color tools!**

This milestone release includes **all 10 RenderHub DCTLs** in one bundle, alongside the starter **RH PowerGrade** in the repository's `powergrades/` folder.

---

### 🌟 NEW: RH DRT (`RH-DRT.dctle`)
* **Display Rendering Transform:** Full photochemical pipeline inside a DCTL taking your scene-referred working space (DWG/DI) to display space.
* **Filmic Color & Contrast Rendering:** Designed to preserve chromatic richness and organic highlight roll-off across exposure changes.

### 🌟 NEW: RH Petal Hue Sat Den MT (`RH-Petal-HueSatDen-MT.dctle`)
* **Proprietary Petal Color Model:** Six-vector hue, saturation, and density sculpting built on signature Mock Theta Basis Weights.
* **Asymmetry & Width Control:** Independent Width and Deviation sliders per vector let you shape falloff asymmetrically (e.g., protecting skin tones while targeting adjacent reds or foliage).

### 🌟 NEW: RH Hue Bender (`RH_Hue_Bender.dctle`)
* **2D Hue & Luminance Selectivity:** Directional hue bending across all 6 hue vectors (Red, Yellow, Green, Cyan, Blue, Magenta) independently in Shadows, Midtones, and Highlights.
* **Customized HRO Space & Visualizer:** Includes Fixed and Native HRO modes, Zone Softness control, and a built-in Palette Visualizer.

### 🌟 NEW: RH Color Bracket (`RH_Color_Bracket.dctle`)
* **Surgical Geometric Qualification:** Define precise volumetric hue brackets without qualifier chatter or noise.
* **Targeted Shaping:** Asymmetric width, outer softness, density, saturation, and uniform hue forcing.

---

### 📦 Also Included in This Bundle
* **RH Hybrid Dye Engine (`RH_Hybrid_Dye_Engine.dctle`):** Density-dependent crossfade fusing spectral film dye simulation (multi-layer emulsion, DIR couplers, halation, silver retention) with an additive digital tone curve.
* **RH Chroma Gate (`RH_Chroma_Gate.dctle`):** 6-vector × 3-tonal-zone saturation matrix with adjustable pivots, softness, and false-colour zone mask preview.
* **RH End Tones Sculptor (`RH_End_Tones_Sculptor.dctle`):** Independent shadow and highlight RGB balance, saturation, and hue rotation with zone masks and live curve overlay.
* **RH Hue Compressor (`RH_Hue_Compressor.dctle`):** Distance-proportional 6-vector hue compression with per-vector center offset and range controls.
* **RH Subtractive Mixer (`RH_Subtractive_Mixer.dctle`):** True subtractive color mixing in physical CMY dye density space with Luminance Lock and Shift Sensitivity.
* **RH MidControl (`RH_MidControl.dctle`):** Dynamic contrast and exposure pivot engine *(updated on renderhub.in as RH Contrast Shaper)*.

---

### 💿 Installation Notes
* Copy the `.dctle` files into DaVinci Resolve's `LUT/RenderHub/` folder (or run the included `install_dctls_windows.bat` / `install_dctls_mac.command` installer scripts), then restart DaVinci Resolve Studio.
* Check out [`powergrades/`](https://github.com/Senthil360/RenderHub-DCTLs/tree/main/powergrades) in the repository for the starter **RH PowerGrade** node tree.
