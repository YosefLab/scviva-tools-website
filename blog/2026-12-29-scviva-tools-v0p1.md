---
slug: scviva-tools-v0-1
title: "scviva-tools 0.1: VISION, DiagVI, faster Harreman and corrected resolVI neighbors"
description: "What the scviva-tools 0.1 series adds for spatial omics analysis: VISION signature scoring, DiagVI integration, a faster and more specific Harreman, Apple Silicon support, and fixes that require rerunning some analyses."
date: 2026-12-29
author: Ori Kronfeld
tags: [scviva-tools, spatial, release]
---

import useBaseUrl from '@docusaurus/useBaseUrl';

## Introduction

Our July post introduced scviva-tools as a single package for spatial transcriptomics models. This post covers what the 0.1 series has added since then, up to version 0.1.9: signature analysis with VISION, DiagVI for integrating unpaired modalities, a faster Harreman with an updated metabolite-transporter database, and support for Apple Silicon GPUs.

Version 0.1.9 also fixes errors that affected results. **If you trained resolVI with `prepare_data=True`, retrain the model. If you used the parametric cell-type-aware test in Harreman, recompute it.** The section on fixes near the end of this post lists every case we think you should check.

<!--truncate-->

## 1. VISION: which gene signatures are organized in the tissue?

VISION[^1] scores curated gene signatures, such as KEGG pathways or Hallmark sets, in each cell or spot. It then uses Geary's C to test whether each score varies systematically over the neighbor graph. Version 0.1.7 adds it as `scviva.tools.vision.VisionAnalysis`, a Python port of visionpy and R VISION. The interactive web report was not ported: results are available from `va.results` and in the AnnData object.

The graph can be built from spatial coordinates or from a latent embedding. VISION also provides one-vs-all differential expression of signatures and metadata, a ranking of the genes that drive each signature, and signature clustering. It needs gene sets as input and does not discover new ones. For unsupervised gene modules, use Harreman.

In this example, `kegg_metab` is a dictionary that maps pathway names to lists of genes:

```python
from scviva.tools.vision import VisionAnalysis

va = VisionAnalysis(adata, norm_data_key="log_norm")
va.setup(compute_neighbors_on_key="spatial_unrolled", num_neighbors=5)
va.load_signatures(dicts=[kegg_metab], min_signature_genes=5, sig_gene_threshold=0.001)
va.compute_signatures()
va.compute_differential_expression()

autocorr = adata.uns["vision_signature_scores"].sort_values("c_prime", ascending=False)
```

<img alt="Two mouse colon tissue sections with each Visium spot colored by its oxidative phosphorylation score, showing bands and patches of high and low scores" width="100%" src={useBaseUrl('img/blog-post-scviva-tools-v0p1/vision-tutorial-2.png')} />

Figure 1: VISION score of the KEGG oxidative phosphorylation pathway, the most spatially autocorrelated KEGG metabolic pathway in the VISION tutorial. The data are Visium sections of mouse colon at Day 0 (left) and at Day 14, during regeneration after colitis (right).

### Signatures within one cell type

In spot-based data, a signature can look spatially organized only because cell-type composition changes across the tissue. A dedicated tutorial combines VISION with DestVI[^2] to test signatures separately within each cell type. `setup_adata_from_destvi` creates one observation per spot and cell type, and `compute_signatures_per_group` runs the autocorrelation tests.

Deconvolved expression still carries some signal from the other cell types in a spot. The tutorial shows how to detect this with marker-gene controls and how to reduce it by regressing out the proportions of the other cell types. In its colon example, this correction reduced the number of significant marker sets belonging to another cell type from 10 to 1. The correction is partial, and calls in rare cell types did not survive the tutorial's replication and stability checks.

<img alt="Heatmap of spatial autocorrelation for 23 gene signatures in colonocytes, goblet cells, stem and transit-amplifying cells, neural cells and stromal cells, with the highest value for oxidative phosphorylation in stem and transit-amplifying cells" width="100%" src={useBaseUrl('img/blog-post-scviva-tools-v0p1/visium-colon-destvi-vision-1.png')} />

Figure 2: Signatures that are spatially autocorrelated within a cell type in the mouse colon. Color shows C′ (1 − Geary's C) after correction for the other cell types' proportions. Colored entries were significant after this correction, in at least half of the posterior draws, and in both sections. The tutorial advises caution with the neural-cell column: these cells are assigned to almost every spot, so their signal probably mixes several cell types.

### VISION and Harreman together

`HarremanAnalysis.vs` runs VISION on Harreman's neighbor graph, and `integrate_vision_hotspot_results` tests which signatures are associated with which gene modules. This helps to annotate modules that were found without prior gene sets.

<img alt="Bar chart of eight KEGG metabolic pathways enriched in Module 2, led by steroid biosynthesis" width="100%" src={useBaseUrl('img/blog-post-scviva-tools-v0p1/visium-colon-harreman-pipeline-18.png')} />

Figure 3: KEGG metabolic pathways associated with one of the seven super-modules in the Harreman colon tutorial, ordered by log2 enrichment score. Only associations with p below 0.05 are shown.

Learn more: [VISION user guide](https://docs.scviva-tools.org/en/latest/user_guide/models/vision.html), [VISION tutorial](https://docs.scviva-tools.org/en/latest/tutorials/Vision_tutorial.html), [cell-type-specific signatures with DestVI](https://docs.scviva-tools.org/en/latest/tutorials/Visium_colon_DestVI_VISION.html).

## 2. DiagVI: integrating modalities that share few features

The July post listed DiagVI among the models of the package. Since version 0.1.7 it is part of scviva-tools itself, migrated from scvi-tools, as `scviva.external.diagvi.DIAGVI`. Its dependencies are in the `spatial` extra: `pip install "scviva-tools[spatial]"`.

DiagVI aligns two datasets measured in different cells, for example scRNA-seq and spatial proteomics. Each modality has its own variational autoencoder. A guidance graph, an idea shared with GLUE[^3], links related features such as a gene and its protein, and unbalanced optimal transport[^4] aligns the cells while allowing cell-type proportions to differ. All measured features contribute to training, not only the shared ones. The resulting latent space can be used for label transfer and for imputing features across modalities.

In the example below, `correspondence` is a table with one column per modality and one row per linked gene and protein. Only the RNA data have cell-type labels:

```python
from scviva.external.diagvi import DIAGVI

input_dict = {"rna": adata_rna, "protein": adata_protein}
guidance_graph = DIAGVI.construct_custom_guidance_graph(input_dict, correspondence)

DIAGVI.setup_anndata(
    adata_rna, layer="counts", labels_key="annotation_l2", likelihood="nb", gmm_prior=True
)
DIAGVI.setup_anndata(
    adata_protein, layer="scaled", likelihood="normal", normalize_lib=False, gmm_prior=True
)

model = DIAGVI(adatas=input_dict, guidance_graph=guidance_graph, n_latent=20)
model.train(max_epochs=50, batch_size=2048)
latents = model.get_latent_representation()
```

<img alt="UMAP plots for joint PCA, CCA, scVI, scANVI and DiagVI, colored by modality in the top row and by cell type in the bottom row; RNA and protein cells overlap most in the DiagVI plot" width="100%" src={useBaseUrl('img/blog-post-scviva-tools-v0p1/diagvi-spatial-proteomics-4.png')} />

Figure 4: Embeddings of RNA and protein measurements from a human renal cell carcinoma sample, colored by modality (top) and cell type (bottom). The two measurements come from the same cells but were treated as unpaired for training. The plots are cropped because some of the baseline embeddings contain strong outliers.

<img alt="Bar chart of FOSCTTM for five methods; DiagVI has the lowest value, followed by CCA, joint PCA, scANVI and scVI" width="100%" src={useBaseUrl('img/blog-post-scviva-tools-v0p1/diagvi-spatial-proteomics-5.png')} />

Figure 5: FOSCTTM on held-out cells from the same experiment. This metric measures how close the two true measurements of a cell are in the embedding, relative to other cells; lower is better.

scVI and scANVI were not designed for this task, and the tutorial includes them as general-purpose baselines. DiagVI is not always the best choice either. In the spatial transcriptomics tutorial, scANVI scored slightly higher when about 350 genes were shared between scRNA-seq and seqFISH, while DiagVI scored higher when only 50 shared genes were kept.

**Changed default in 0.1.9.** The cell-type classifier is now trained with the LogitNorm loss. To train as in earlier releases, pass `classification_loss="ce"` to `DIAGVI`. Models saved before this option existed load with `"ce"`.

Learn more: [DiagVI user guide](https://docs.scviva-tools.org/en/latest/user_guide/models/diagvi.html), [spatial proteomics tutorial](https://docs.scviva-tools.org/en/latest/tutorials/DiagVI_spatial_proteomics.html), [spatial transcriptomics tutorial](https://docs.scviva-tools.org/en/latest/tutorials/DiagVI_spatial_transcriptomics.html).

## 3. Harreman: transport direction and your own database

Harreman[^5] infers metabolic exchange and ligand-receptor communication between neighboring cells. Version 0.1.9 gives you more control over which interactions are tested:

- **HarremanDB v2** adds metabolite-transporter associations from the genome-scale metabolic models RECON2, Human-GEM and Mouse-GEM. It records whether a gene imports or exports the metabolite.
- **`use_directionality=True`** skips importer-importer and exporter-exporter pairs, which do not describe an exchange from one cell to another. The default is `False`.
- **`transporter_db=`** accepts your own table, as a DataFrame or CSV file in the HarremanDB format, in place of the bundled database.
- **`umi_counts_obs_key=`** normalizes by the full library size of each cell. Without it, the library size covers only the analyzed genes, and Harreman now warns when this is the case.

```python
from scviva.tools import HarremanAnalysis

ha = HarremanAnalysis(adata, layer_key="counts")
ha.setup(
    compute_neighbors_on_key="spatial_unrolled",
    species="mouse",
    database="both",  # metabolite transporters and ligand-receptor pairs
    n_neighbors=5,
    sample_key="cond",
    use_directionality=True,  # new in 0.1.9
)
ha.filter_genes(model="danb", autocorrelation_filt=True)
ha.compute_gene_pairs(ct_specific=False)
ha.compute_cell_communication(
    mode="standard", test="non-parametric", n_permutations=1000, layer_key_np_test="log_norm"
)
ha.select_significant_interactions(fdr_threshold=0.05, test="non-parametric")
```

<img alt="Two mouse colon sections with spots colored by creatine interaction score; high scores follow the layers of the rolled tissue" width="100%" src={useBaseUrl('img/blog-post-scviva-tools-v0p1/visium-colon-harreman-pipeline-26.png')} />

Figure 6: Normalized Harreman interaction scores for creatine in mouse colon at Day 0 (left) and Day 14 (right). Darker spots have stronger local co-expression of the transporter genes linked to creatine. The tutorial run behind this figure did not set `use_directionality`.

Learn more: [Harreman user guide](https://docs.scviva-tools.org/en/latest/user_guide/models/harreman.html), [mouse colon tutorial](https://docs.scviva-tools.org/en/latest/tutorials/Visium_colon_Harreman_pipeline.html).

## 4. Harreman on hundreds of thousands of cells

Version 0.1.9 also reduces the run time and memory use of Harreman. The optimizations leave results unchanged up to round-off. These are the measurements reported in the changelog, each for its own setting:

| Step                                | Setting                   | Before        | 0.1.9                             |
| ----------------------------------- | ------------------------- | ------------- | --------------------------------- |
| Cell-type-aware communication       | 500k cells, 20 cell types | 4.7 h, 250 GB | 19 min, 56 GB on CPU; 41 s on GPU |
| Communication permutation tests     | 30k cells, CPU            | 42 s          | 8 s                               |
| Neighbor graph on an embedding      | 177k cells, 50 PCs        | 71 min        | 5 s                               |
| Hotspot centering and module scores | 1M cells                  | 96 s          | 17 s                              |
| Pairwise gene correlation           | 952k-bead Slide-seq       | 109 GB        | 32 GB                             |

You get most of this without changing your code. `compute_local_correlation` now works on blocks of genes, with a default memory target of 4 GB per block that you can change with `chunk_memory_gb`. For embeddings with more than three dimensions, `compute_knn_graph` uses an exact brute-force search by default. The approximate `algorithm="pynndescent"` is still available, but the user guide recommends it only when the exact search is too slow.

## 5. Apple Silicon GPUs

Since version 0.1.7, models can train on the GPU of Apple Silicon Macs through PyTorch's MPS backend:

- Pass `accelerator="mps"` to `model.train()`. To let `accelerator="auto"` choose MPS, set the environment variable `SCVI_ALLOW_MPS_AUTO=1`.
- Training has been verified for resolVI and scVIVA.
- Harreman and Hotspot statistics also run on MPS. They use 32-bit floats there, because MPS has no 64-bit floats, and 64-bit floats on other devices.

If `pip install "scviva-tools[all]"` failed on your Mac or Windows machine, try again with 0.1.9: the RAPIDS packages are now installed only on Linux.

## 6. Fixes that change results

All of these fixes are in version 0.1.9. Please check whether they apply to your analyses.

**resolVI: retrain models set up with `prepare_data=True`.** resolVI[^6] uses the spatial neighbors of each cell to estimate how much of its signal comes from the cells around it. `ResolVI.setup_anndata(..., prepare_data=True)` stored neighbors of neighbors instead of the nearest neighbors, and in some configurations a cell could be its own neighbor. On a 117k-cell Xenium section, the fix changed the mean diffusion proportion from 0.04 to 0.38. Call `setup_anndata` again, which recomputes cached neighbors, and then retrain. See the [resolVI tutorial](https://docs.scviva-tools.org/en/latest/tutorials/resolVI_tutorial.html).

**Harreman: recompute parametric cell-type-aware results.** The parametric test of `compute_ct_cell_communication` was not calibrated. Its false-positive rate was 0.11 to 0.27, and up to 0.5 for genes absent from the receiver cell type. Two related errors affected interaction scores: parametric scores for pairs of a gene or complex with itself had Z values near 0, and cell-type-aware scores left out gene pairs that involve a complex.

**Harreman with a resolVI model: rerun the communication analysis.** `HarremanAnalysis(adata, model=resolvi_model)` ignored the denoised expression. It is now the default layer for `compute_cell_communication`. Use `test="non-parametric"` with it, because the parametric test now raises an error on this layer.

**Stereoscope and DestVI: check the gene order.** `SpatialStereoscope.from_rna_model`[^7] could silently mismatch genes when the spatial data did not have the same genes in the same order as the reference. It now matches them by name and accepts a subset of the reference genes. `DestVI.from_rna_model` compared only the number of genes, and now raises an error unless the genes and their order are identical. If your earlier inputs differed in gene order, refit the spatial model.

**DiagVI: recompute classifier confidences.** `predict_celltype` applied the softmax twice, so `probabilities` and `confidence` were wrong. The predicted labels are unchanged.

**VISION: rerun differential expression from 0.1.7 or 0.1.8.** Under pandas 3, Wilcoxon scores and p-values were identical for all features of a group. Log fold changes were missing for signature scores, proteins and numeric metadata. Wilcoxon scores are now reported as the AUC, between 0 and 1, as in R VISION. Tied signature scores are also ranked differently before Geary's C is computed, so autocorrelation values can change.

## Summary

The 0.1 series now covers signature analysis with VISION and integration of unpaired modalities with DiagVI. Harreman can take transport direction into account and handles much larger datasets, and models can train on Apple Silicon. We recommend that all users upgrade with `pip install -U scviva-tools`, and then check the fixes above before reusing earlier resolVI, Harreman, Stereoscope, DestVI, DiagVI or VISION results.

The [documentation](https://docs.scviva-tools.org/en/latest/) has the installation guide, user guide and tutorials. Questions and bug reports are welcome on [GitHub](https://github.com/YosefLab/scviva-tools).

## References

[^1]: DeTomaso, D. et al. Functional interpretation of single cell similarity maps. _Nature Communications_ 10, 4376 (2019). [doi:10.1038/s41467-019-12235-0](https://doi.org/10.1038/s41467-019-12235-0)

[^2]: Lopez, R. et al. DestVI identifies continuums of cell types in spatial transcriptomics data. _Nature Biotechnology_ (2022). [doi:10.1038/s41587-022-01272-8](https://doi.org/10.1038/s41587-022-01272-8)

[^3]: Cao, Z.-J. and Gao, G. Multi-omics single-cell data integration and regulatory inference with graph-linked embedding. [_Nature Biotechnology_](https://www.nature.com/articles/s41587-022-01284-4) (2022).

[^4]: Séjourné, T. et al. Sinkhorn Divergences for Unbalanced Optimal Transport. [arXiv:1910.12958](https://arxiv.org/abs/1910.12958) (2023).

[^5]: Etxezarreta Arrastoa, O. et al. Metabolic zonation and characterization of tissue slices with spatial transcriptomics. _bioRxiv_ (2025). [doi:10.1101/2025.11.11.687271](https://doi.org/10.1101/2025.11.11.687271)

[^6]: Ergen, C. and Yosef, N. ResolVI - addressing noise and bias in spatial transcriptomics. _bioRxiv_ (2025). [doi:10.1101/2025.01.20.634005](https://doi.org/10.1101/2025.01.20.634005)

[^7]: Andersson, A. et al. Single-cell and spatial transcriptomics enables probabilistic inference of cell type topography. _Communications Biology_ 3 (2020). [doi:10.1038/s42003-020-01247-y](https://doi.org/10.1038/s42003-020-01247-y)
