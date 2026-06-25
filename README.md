# fMRIPrep Equivalence — verifier & benchmark

A **verifier** and **benchmark suite** that certify fMRIPrep workflow
reconstructions against the Nipype reference within numerical-equivalence bounds:
byte-identity where engine determinism permits, and Chatelain et al. (2024)
numerical-equivalence bounds for kernels with thread-scheduling non-determinism,
GPU code, or parallel BLAS. Reference datasets are drawn from OpenNeuro.

Used by **NiPreps-next** to validate each engine reconstruction (Nextflow, Dask,
Snakemake) of fMRIPrep and to publish per-engine equivalence reports alongside
fMRIPrep releases.

Part of **NiPreps-next: grounded synthesis of fMRI pipelines** (Open Source for
the Life Sciences, Track 1). The granular roadmap lives on the
*NiPreps-next — OS4LS Track 1* project board.
