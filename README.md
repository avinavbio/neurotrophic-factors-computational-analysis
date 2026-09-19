# Computational Analysis of Neurotrophic Factors

A reproducible computational biology project investigating **neurotrophic factors, protein–ligand interactions, molecular docking, and computational evaluation of docking performance**.

## Research focus

- Neurotrophic factors and neuronal signaling
- Protein structure and binding pockets
- Protein–ligand interactions
- Molecular docking and virtual screening
- Docking-tool benchmarking
- Molecular dynamics simulation
- Computational analysis of biological systems

## Workflow

Protein structure → binding-site identification → active ligand collection → decoy selection → docking → ROC/AUC evaluation → enrichment analysis → molecular dynamics

## Structural system

The initial structural analysis uses **PDB structure 1BND**, an experimentally determined neurotrophin structure containing a BDNF/NT-3 heterodimer.

## Docking benchmark

The initial benchmark compares:

- AutoDock Vina
- Smina
- GNINA

Nine candidate pockets were evaluated.

The workflow includes reported active compounds and DUD-E-derived decoys, followed by pocket-wise ROC/AUC and enrichment analysis.

## Analysis scripts

Scripts from the dissertation workflow include:

- `filter_mw_dude.py`
- `mwdude_filter.py`
- `extract_vina_scores.py`
- `plot_all_roc_combined.py`
- `plot_docking_distribution.py`
- `graph2.py`
- `graph3.py`

## Repository structure

```
analysis/       ROC, enrichment and docking-score analysis
data/           Reference data and metadata
docking/        Vina, Smina and GNINA workflows
figures/        Selected generated figures
ligands/        Active compounds and decoys
md/             Molecular dynamics documentation
notebooks/      Exploratory analysis
scripts/        Reproducible analysis scripts
structures/     Protein structures and pockets
docs/           Methodology and results
```

## Reproducibility

The project will document software versions, input structures, ligand/decoy selection, docking parameters, search spaces, analysis scripts and computational environments.

Large raw docking outputs and molecular-dynamics trajectories will not be committed blindly to Git.

## Status

🚧 **Research repository under development**

This repository will progressively contain cleaned scripts, methodology, selected results, figures, and reproducibility information.

---

**Bioinformatics • Structural Biology • Neuroinformatics**

[GitHub profile](https://github.com/BROTHERAVI)
