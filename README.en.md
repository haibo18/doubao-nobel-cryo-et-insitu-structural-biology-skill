# Cryo-Electron Tomography (cryo-ET) and In-Cell Structural Biology: Seeing Molecular Machines Inside Intact Cells

> **Date:** 2026-12-14 01:15 (Asia/Shanghai)
> **Field:** Physiology or Medicine (Nobel Prize in Physiology or Medicine track)
> **Status:** Open — formal statement, NOT proved
> **Candidate label note:** "Potential recognition" is a topic-selection judgment based on public prominence and influence. It is **not a prediction of an award and not original research**.

---

## 1. Background

Conventional structural biology (X-ray crystallography, nuclear magnetic resonance, single-particle cryo-EM) usually requires purifying a protein or macromolecular complex out of the cell and resolving its atomic structure away from its native environment. What results is an "isolated" structure that loses information about how the molecule cooperates with other components, where it sits in space, and its dynamic conformational states.

**Cryo-electron tomography (cryo-ET)** takes a different route: an intact cell or tissue lamella is rapidly plunge-vitrified (close to the living state, without ice-crystal damage), a series of low-dose two-dimensional projections (tilt series) is recorded in a transmission electron microscope at different tilt angles, and a three-dimensional tomogram is reconstructed computationally. **Subtomogram averaging** then aligns and sums many identical copies inside the cell, raising signal-to-noise and resolution to a level where conformations can be distinguished, so that molecular machines are observed **in situ**, in their native environment, together with their spatial arrangement, dynamics, and supramolecular organization.

The central figure, **Wolfgang Baumeister** (born 1946, Germany; studied biology, chemistry and physics at the Universities of Münster and Bonn, PhD in biophysics from the University of Düsseldorf in 1973; Heisenberg Fellow at the Cavendish Laboratory, Cambridge, 1981–1982; joined the Max Planck Institute of Biochemistry (MPIB) in Martinsried in 1983, became director of Structural Biology in 1988 and is now director emeritus; since 2019 distinguished professor and head of the cryo-ET center at the iHuman Institute, ShanghaiTech University; elected to the German National Academy of Sciences Leopoldina in 2001), systematically developed and applied cryo-ET, advancing it from cellular ultrastructural morphology to a discipline that quantitatively resolves in situ molecular structures.

## 2. Milestones and Verified Facts

- **Methodological foundations (from the 1980s):** Starting from correlation averaging of two-dimensional crystals (Saxton & Baumeister, 1982), the Baumeister group developed the statistical idea of aligning and summing disordered identical particles to coherently amplify the signal, later extended to three-dimensional subtomogram averaging in cells; in the 1990s automated low-dose data acquisition was developed (Dierksen 1992/1993; Grimm 1997/1998) to obtain usable projections before radiation damage sets in.
- **Cryo-focused-ion-beam thinning (cryo-FIB lamella):** Intact eukaryotic cells are thicker than the electron-microscope penetration range (~0.5–1 µm), and cryosectioning suffers compression artifacts; Rigort et al. (*Proc. Natl. Acad. Sci. USA* 2012, 109(12):4449–4454, "Focused ion beam micromachining of eukaryotic cells for cryoelectron tomography") used a focused ion beam to mill vitrified cells on EM grids into 200–500 nm, distortion-free, electron-transparent self-supporting lamellae, opening a window onto any chosen interior region of the cell.
- **In situ molecular census of the 26S proteasome (flagship application):** Asano, S.; Fukuda, Y.; Beck, F.; Aufderheide, A.; Förster, F.; Danev, R.; Baumeister, W., *Science* 2015, 347(6220):439–442 (DOI 10.1126/science.1261197, PMID 25613890). Using the Volta phase plate for contrast, they located and classified 26S proteasomes with nanometer precision in intact cultured hippocampal neurons: under no proteotoxic stress only about **20%** of 26S proteasomes were substrate-processing, while the remainder sat in the substrate-accepting ground state; both single- and double-capped forms exist, and the single-capped 26S is physiologically relevant rather than a biochemical-purification artifact.
- **Other in situ targets:** nuclear pore complex (NPC) in situ structure and turnover, ribosomes, synapses, membrane-protein and cell-wall complexes, and proteasome storage granules (paracrystalline membraneless assembly reported with Schulman, January 2026).
- **Recognition (not the Nobel Prize):** 2025 Shaw Prize in Life Science and Medicine (announced 2025-05-27, US$1.2 million), for the pioneering development and application of cryo-ET; 2026 Canada Gairdner International Award (announced 2026-03-31, CA$250,000), cited "For developing cryo-electron tomography, a method that visualizes molecular structures inside intact cells at near-native resolution, creating a new way to study cellular architecture and revealing the inner workings of life at the molecular level."

## 3. Open Problem

Can a quantitative, predictive relationship be established that maps electron dose, tilt scheme, lamella thickness, alignment accuracy, and the number of averaged copies onto the achievable in situ resolution and conformational-classification capacity, so that cryo-ET moves from "observable" to a quantitatively predictable, standardized in situ structure-determination platform without sacrificing the cell's native environment? Key difficulties: low signal-to-noise and the radiation-damage ceiling of low-dose imaging, the anisotropy of the missing wedge in thick samples, classification of heterogeneous dynamic conformations, and reliable docking of in situ densities against high-resolution purified structures (fitting/integrative modeling).

In this repository `Topic.lean`, `candidateStatement : Prop := True` is a **placeholder stub**; the imaging-method problem is not formalized as a provable theorem, and `sorry` marks an open goal that has not been proved.

## 4. Expected Contribution

- Provide the in situ spatial arrangement, copy count, and conformational distribution of molecular machines without disturbing the native cellular environment, supplementing the "cellular context" absent from purified structures;
- Offer in situ structural evidence for protein quality control (proteasome), nucleocytoplasmic transport (nuclear pore), neuronal synapses, membrane-protein and pathogenic complexes;
- Drive the "in vitro resolution to in situ observation" paradigm shift in structural biology and provide new tools for disease mechanisms (protein aggregation, neurodegeneration, infection).

## 5. Applications and Process

- **Applications:** in situ structure and dynamics of intracellular molecular machines, protein quality control and stress, nuclear-pore transport, synapses and cell junctions, membrane-protein complexes, viral/pathogen assembly inside host cells, and in situ conformational changes under drug action.
- **Process (sample–imaging–computation chain):** cells/tissues cultured or fixed on EM grids are plunge-vitrified rapidly in an ethane/propane mixture (Vitrobot plunge-freeze, avoiding ice crystals); when needed they are milled by cryo-FIB into 200–500 nm electron-transparent lamellae; a low-dose automated tilt series (~−60° to +60° steps) is collected on a transmission electron microscope (with direct electron detector, Volta phase plate); fiducial gold beads or marker-free registration reconstructs the 3D tomogram; template matching/pattern recognition locates target complexes, from which subtomograms are extracted, aligned, classified and averaged, then integrated with high-resolution structures.

## 6. Limitations and Risks

- "Potential recognition" is a topic-selection judgment based on public prominence and influence; it does not predict an award and is not original research. Baumeister has not received the Nobel Prize in Physiology or Medicine; there is no Clarivate Citation Laureate backing, and any award talk is scholarly discussion rather than an official signal.
- cryo-ET resolution mostly remains sub-nanometer to nanometer, below the near-atomic resolution of single-particle cryo-EM; the missing wedge, radiation damage, dynamic heterogeneity, and accessible sample thickness limit general atomic-resolution in situ analysis.
- This is a method developed jointly by many laboratories, not a single inventor's contribution, so the Nobel attribution is hard to foresee; it also sits next to the 2017 Nobel Prize in Chemistry for single-particle cryo-EM (Dubochet/Frank/Henderson), and jurors may treat it as one electron-microscopy family.
- There is no Lean toolchain or Mathlib cache in the cloud; `lake build` is not guaranteed, and `sorry` does not mean a completed proof.

## 7. References (Traceable Sources)

1. Gairdner Foundation 2026 official winner page (citation and biography): https://www.gairdner.org/winner/wolfgang-baumeister
2. Shaw Prize 2025 Life Science and Medicine official contribution page (cryo-ET citation): https://www.shawprize.org/sc/prizes-laureates/life-science-and-medicine/year-of-laureates/2025-life-science-and-medicine/contribution
3. Asano et al., *Science* 2015, 347, 439–442 (DOI 10.1126/science.1261197), in situ census of 26S proteasomes in hippocampal neurons: https://www.science.org/doi/10.1126/science.1261197 ; PubMed 25613890: https://pubmed.ncbi.nlm.nih.gov/25613890/
4. Rigort et al., *PNAS* 2012, 109(12):4449–4454, cryo-FIB thinning of eukaryotic cells: https://www.pnas.org/content/pnas/109/12/4449.full.pdf
5. Max Planck Institute of Biochemistry Baumeister press page (methods and objects): https://www.biochem.mpg.de/en/baumeister-press
6. ShanghaiTech University 2026-04-10 news (2026 Gairdner, iHuman cryo-ET center): https://www.shanghaitech.edu.cn/2026/0410/c1001a1120621/page.htm
7. German National Academy Leopoldina 2025 Shaw Prize announcement: https://www.leopoldina.org/en/newsroom/detail?tx_news_pi1%5Baction%5D=detail&tx_news_pi1%5Bcontroller%5D=News&tx_news_pi1%5Bnews%5D=1248
8. Nobel Prize in Physiology or Medicine laureates list (to verify awarded prizes and avoid duplication): https://www.nobelprize.org/prizes/medicine/

## 8. Repository Layout

```
doubao-nobel-cryo-et-insitu-structural-biology-skill/
├── README.md            # Chinese summary (this repo's Chinese counterpart)
├── README.en.md        # Aligned English version (this file)
├── Topic.lean          # Lean 4 open-problem stub (sorry, unproved)
├── lakefile.toml       # Lake build config (NobelDaily library)
├── lean-toolchain      # leanprover/lean4:v4.37.0-rc1
├── .gitignore          # ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md         # 0.1.0 initial entry (bilingual)
```

## 9. License

Apache-2.0 License. This repository records only public scholarly information and an open-problem stub; it does not represent original research.

---

**Honesty boundary (must read):** "Potential recognition" is a topic-selection judgment based on public prominence and influence; it is **not a prediction of an award and not original research**. There is no Lean toolchain or Mathlib cache in the cloud; `lake build` is not guaranteed, and `sorry` does not mean a completed proof.
