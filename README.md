Automated Virtual Screening of PubChem Compounds Against Acetylcholinesterase (AChE)
1. Overview
This project implements an automated molecular docking and virtual screening workflow to identify potential small-molecule inhibitors of Acetylcholinesterase (AChE) from compounds available in the PubChem database.
The workflow was developed using Python to automate the preparation, execution, and analysis of molecular docking, enabling the screening of a large set of candidate compounds against the AChE target.
The project demonstrates the application of computational drug discovery, molecular docking, cheminformatics, and Python-based workflow automation for preliminary hit identification.

2. Objective:
To computationally screen compounds from the PubChem database against Acetylcholinesterase (AChE) and identify candidate molecules with favorable predicted binding affinities for further investigation.

3. Workflow
PubChem Compound Database
          ↓
Compound Selection / Retrieval
          ↓
Ligand Preparation
          ↓
Protein Preparation
          ↓
Docking Parameter Setup
          ↓
Automated Molecular Docking
          ↓
Binding Affinity Calculation
          ↓
Ranking of Compounds
          ↓
Identification of Potential Hits

4. Target Protein
Acetylcholinesterase (AChE)
AChE is an enzyme responsible for the hydrolysis of the neurotransmitter acetylcholine. Because modulation of AChE activity is relevant to neurological disorders, it is an important target in computational drug-discovery studies.

5. Dataset
Candidate small molecules were obtained from the PubChem database and prepared for molecular docking against the selected AChE structure.
The compounds were processed computationally before being subjected to docking to ensure compatibility with the docking workflow.

6. Methodology:
   
1. Compound Retrieval

Candidate compounds were obtained from PubChem and organized for computational screening.

2. Ligand Preparation

The retrieved compounds were prepared as docking-compatible ligand structures. The workflow included processing the molecular structures and preparing the input files required for docking.

3. Protein Preparation

The selected AChE protein structure was prepared for docking by generating an appropriate receptor structure and defining the relevant docking region.

4. Automated Docking

A Python-based automated workflow was used to execute molecular docking for multiple compounds rather than manually docking each ligand individually.

This allowed the screening process to be scaled to a larger compound set while maintaining a consistent docking procedure.

5. Docking Analysis

The resulting docking scores were collected and compared to rank the screened compounds.
Compounds showing more favorable predicted binding affinities were prioritized as potential hits for further computational or experimental investigation.

7. Technologies & Tools

Python – workflow automation and data processing
PubChem – compound database
AutoDock Vina – molecular docking
RDKit – cheminformatics and molecular structure processing
Open Babel – molecular format conversion/preparation
Pandas – data organization and analysis
NumPy – numerical processing
PyMOL / UCSF Chimera – molecular visualization and interaction analysis

8. Key Features

Automated molecular docking using Python
Screening of multiple PubChem compounds
Computational targeting of Acetylcholinesterase
Automated collection and ranking of docking scores
Application of cheminformatics tools for ligand processing
Molecular visualization for analysis of protein–ligand interactions

9. Results
The docking workflow generated predicted binding affinities for the screened compounds.
The compounds were ranked according to their docking scores, allowing potentially promising molecules to be prioritized for further analysis.

The docking workflow generated predicted binding affinities for the screened compounds.

The compounds were ranked according to their docking scores, allowing potentially promising molecules to be prioritized for further analysis.
