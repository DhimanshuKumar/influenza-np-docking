# 🦠 Influenza A Nucleoprotein CADD Pipeline

> End-to-end computer-assisted drug discovery targeting Influenza A NP,
> identifying non-toxic NP-binding molecules with better predicted affinity than naproxen.

---

## 📋 Overview

| **Target** | Influenza A Nucleoprotein (NP) |

| **Goal** | Identify novel antiviral lead molecules |

| **Approach** | GUI-based CADD (phylogenetic analysis → ligand library curation → docking → ADMET → QSAR) |


## 🔬 Workflow
Influenza NP sequences

↓

Phylogenetic Analysis (Mega12)

↓

Homology Modeling (SWISS-MODEL and Alphafold)

↓

Binding Site Detection (Prankweb)

↓

Virtual Screening & Docking (Cresset Flare, AMDock, AutoDock-Vina, AutoDock4)

↓

ADMET Filtering (DeepPK)

↓

QSAR Modeling (pIC50 = -log(2×Ki))

↓

Lead Identification


## 🛠️ Tools Used


| Mega12 | Phylogenetic analysis | Software (GUI) |

| Swiss-Model | Homology modeling | Web server |

| Alpha-Fold | Homology modelling and Ab-inito Design | | Web Server |

| Prank-Web | Binding Site Detection | | Web Server |

| AMDock | Molecular docking | Software (GUI) |

| DeepPk | ADMET Filtering | Web server |

| PADEL (AI-assisted) | QSAR descriptor generator | Script |

| Python (AI-assisted) | QSAR modeling | Script |

## Results

*This repository contains an ongoing PhD research workflow. Final results will be updated after publication.*

- **Lead compound:** [Molecule name] showed the best predicted binding affinity
  
- **Binding affinity:** Ki = [X] nM compared with naproxen [Y] nM

- **QSAR analysis:** Model performance metrics included R² = [value] and Q² = [value]

- **ADMET screening:** Selected compounds showed acceptable drug-like and non-toxic profiles


## 📁 Repository Structure
influenza-np-docking/

├── README.md

├── workflow_diagram.png

├── tools_used.txt

├── inputs/

│ ├── influenza_NP.pdb

│ └── ligands.smiles

├── outputs/

│ ├── docking_results.csv

│ ├── top_leads.csv

│ └── qsar_model.png

└── step_by_step/

├── 01_phylogenetic_analysis.md

├── 02_protein_prep.md

├── 03_ligand_prep.md

├── 04_docking_AMDock.md

├── 05_Fpocket_analysis.md

├── 06_ADMET_PADEL.md

└── 07_QSAR_modeling.md


## 📖 How to Reproduce

See `step_by_step/` folder for detailed GUI instructions for each step.

---

## Citation

If you use this repository, please cite this work as:

**Dhimanshu Kumar. _Influenza A Nucleoprotein CADD Pipeline: Docking, ADMET Filtering, and QSAR Modeling_. Manuscript under review, 2026.**

If you reuse any part of this repository before publication, please contact the author first.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

**Dhimanshu Kumar**

PhD Scholar [2025-2028] | Amity University Punjab

Email: kumardhimanshu3@gmail.com

LinkedIn: https://www.linkedin.com/in/dhimanshukumar/
