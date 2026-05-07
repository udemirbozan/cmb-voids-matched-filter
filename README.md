# Optimal matched-filter analysis of CMB lensing on cosmic voids

Analysis pipeline for measuring the CMB lensing signal stacked on 2D cosmic
voids from the DES Y3 Legacy Survey, cross-correlated against Planck CMB
lensing maps and validated against the MICE simulation.

## Pipeline

1. **Stacking** — gnomonic projection of the CMB κ-map at each void centre,
   with random map-rotation per void to suppress residual coherent foregrounds
   (`void_stack_cmb_*` family).
2. **Radial profile** — azimuthally-averaged stacked profile around each void
   centre (`profile_from_2D_stack`).
3. **Optimal matched filter** — construct an L-mode filter from a normalised
   template profile and the Planck total-κ power spectrum, returning the
   amplitude-to-noise ratio Γ (`matched_filter`).
4. **Jackknife covariance** — both *k-means cluster* JK and *random-split* JK
   over voids; covariance matrix and Cholesky decomposition for synthetic
   data generation (`void_stack_cmb_mice_*_jk`,
   `calculate_jackknife_covariance`, `calculate_mean_profiles`).
5. **Redshift binning** — LOWZ / MIDZ / HIGHZ subsamples
   (z ≤ 0.43, 0.43 < z < 0.59, z ≥ 0.59) for both DES Y3 and MICE.

## Stack

`healpy`, `astropy`, `fitsio`, `numpy`, `scipy`, `matplotlib`, `kmeans_radec`.

## Running

The notebook contains hardcoded Google Drive paths because the analysis was
run in Colab against pre-computed map and void catalogues
(MICE κ-maps, Planck `dat_klm.fits`, DES Y3 2D void catalogues). It is shared
as a **code reference** for the algorithmic content (stacking, matched
filter, jackknife covariance) rather than as a runnable artifact.

## Author

Umut Emek Demirbozan — observational cosmologist (PhD, IFAE Barcelona, 2025).