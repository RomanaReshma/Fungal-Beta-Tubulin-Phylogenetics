# Comparative Sequence & Phylogenetic Analysis of Beta-Tubulin Proteins in Plant-Pathogenic Fungi

## Overview
**Beta-Tubulin** is the primary molecular target of benzimidazole fungicides (e.g., carbendazim, benomyl) used in agricultural disease control. Point mutations at conserved residues—specifically **E198** and **F200**—confer widespread fungicide resistance across major phytopathogenic fungi. This bioinformatics study evaluates evolutionary divergence and target-site conservation across economically significant crop pathogens.

## Methodology
* **Sequence Retrieval:** Curated full-length Beta-Tubulin protein sequences retrieved from [UniProtKB](https://uniprot.org) across major plant pathogens (*Fusarium oxysporum*, *Magnaporthe oryzae*, *Zymoseptoria tritici*, and *Colletotrichum gloeosporioides*), rooted with *Saccharomyces cerevisiae* as the outgroup.
* **Multiple Sequence Alignment (MSA):** Performed via **MUSCLE** in **MEGA 12** to inspect conservation across benzimidazole-binding motifs.
* **Phylogenetic Reconstruction:** Constructed a rooted **Maximum Likelihood (ML)** tree using the **JTT substitution model** with **1,000 bootstrap replications**.

## Key Outputs
![Fungal Beta-Tubulin Phylogeny](Fungal_Beta_Tubulin_Phylogeny.png)

* **`Fungal_Beta_Tubulin_Sequences.fasta`**: Raw FASTA sequences retrieved from UniProtKB.
* **`Beta_Tubulin_Aligned.fasta`**: MUSCLE multiple sequence alignment output.
* **`Fungal_Beta_Tubulin_Phylogeny.png`**: Bootstrapped Maximum Likelihood phylogenetic tree.

