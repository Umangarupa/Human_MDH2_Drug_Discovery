# Human Mitochondrial Malate Dehydrogenase (hMDH2)

**Author:** Umanga Rupakheti

**UniProt ID:** P40926

**PDB ID:** 2DFD

## Description

Human MDH2 is involved in the TCA cycle and the malate-aspartate shuttle. This project focused on identifying a potential binding pocket, screening fragments, and improving the predicted binding affinity of a selected fragment.

## Structural Analysis

The AlphaFold structure was aligned with the experimental structure (2DFD). The chain B alignment resulted in an RMSD of 1.49 Å across 314 residues.

![AlphaFold structure](images/alphafold.png)

![Structural alignment](images/strucutre_alignment.png)

## Binding Pocket and Fragment Screening

Pocket 4 was selected based on its pocket score of 0.99. A total of 19 fragments were screened using GNINA. Benzenesulfonamide had the best docking affinity score of −6.29 kcal/mol.

![Binding pockets](images/binding_pockets.png)

![Fragment screening](images/fragment_screening.png)

## Fragment Modification

DeepFrag identified hydroxyl, methoxy, and ethoxy modifications. The hydroxyl modification improved the predicted docking affinity to −6.65 kcal/mol.

![DeepFrag modifications](images/deepfrag_modi.png)

![Redocking results](images/redocking_result.png)

## Boltz2 Analysis

Boltz2 predicted an IC50 of approximately 49.17 µM for 4-hydroxybenzenesulfonamide, with a ligand iPTM score of 0.6481.

![Boltz2 structure](images/boltz2_struc.png)

## Comparison of Binding Poses

The GNINA and Boltz2 protein structures aligned with an RMSD of 0.29 Å across 314 residues in each chain alignment. However, the predicted ligand positions differed.

![Binding pose alignment](images/binding_pose.png)

![Boltz2 interactions](images/blotz2_inter.png)

![GNINA interactions](images/gnina_inter.png)

Experimental activity assays are needed to determine whether the molecule inhibits human MDH2. Ligand selectivity and pocket conservation were not determined.

## Data

Input files, computational results, and Colab notebooks are organized by program in the data folder. Figures are stored in the images folder.

## Authors

Umanga Rupakheti

## Deposition Date

12/11/2026

## License

This work is licensed under a Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0). https://creativecommons.org/licenses/by-nc/4.0/

## References

-   Ait-El-Mkadem, S., et al. "Mutations in MDH2, Encoding a Krebs Cycle Enzyme, Cause Early-Onset Severe Encephalopathy." American Journal of Human Genetics, 2017. https://doi.org/10.1016/j.ajhg.2016.11.014.

-   Angapelly, S., et al. "Discovery of 4-Sulfamoyl-Phenyl-β-Lactams as a New Class of Potent Carbonic Anhydrase Isoforms I, II, IV and VII Inhibitors." Bioorganic & Medicinal Chemistry, 2017. https://doi.org/10.1016/j.bmc.2016.11.027.

-   Ban, H. S., et al. "A Novel Malate Dehydrogenase 2 Inhibitor Suppresses Hypoxia-Inducible Factor-1 by Regulating Mitochondrial Respiration." PLOS ONE, 2016. https://doi.org/10.1371/journal.pone.0162568.

-   Nocentini, A., et al. Journal of Medicinal Chemistry, 2020. https://doi.org/10.1021/acs.jmedchem.9b02135.

-   UniProt Consortium. Human Mitochondrial Malate Dehydrogenase (P40926). https://www.uniprot.org/uniprotkb/P40926/entry.

-   RCSB Protein Data Bank. Human Malate Dehydrogenase (2DFD). https://doi.org/10.2210/pdb2DFD/pdb.
