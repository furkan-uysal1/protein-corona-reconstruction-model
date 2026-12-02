# Reconstructing Pre-Wash Protein Corona


## **Abstract:**


Washing and separating nanoparticles can remove bound proteins, so the measured protein corona may not reflect the coating present beforehand. It is unclear under which measurement conditions the pre-wash composition can be recovered at all. This computational study asked how observation timing, measurement noise, and species resolution affect reconstruction of selected pre-wash protein amounts. A dissociation-only model used benchmark dissociation rates for HDL, HSA, and fibrinogen from Dell'Orco et al. (2010). Starting amounts were synthetic, and applying the rates to an idealized wash is an exploratory assumption, not validated wash behavior. HSA and fibrinogen share equal rates, so aggregate signals identify only their combined amount. Reconstruction was evaluated across first measurement times (0–30 min), noise levels (0.5–4 times baseline), observation models (species-specific or aggregate), and aliquot numbers (8 or 24) using weighted nonnegative least squares, with 500 noise repetitions per condition. At baseline noise, the combined HSA-plus-fibrinogen amount was recovered with a median absolute relative error of 1.9% for species-specific measurements starting at time zero and 4.1% at 15 min, but 19.2% at 30 min. HDL stayed near 1.3% at every delay. Aggregate measurements degraded faster (62.3% with 8 aliquots and 35.1% with 24 at 30 min), and individual HSA and fibrinogen amounts could not be recovered from them. An uncorrected baseline exceeded 45% error from 5 min onward. No estimation failed numerically (0 of 40,000).  


## **Awards:** 

## Stage 2A: Timing, noise, and aliquot-number tests

`Stage2A_TimingNoiseBaseline.ipynb` runs synthetic recovery tests of HDL and HSA+Fibrinogen with weighted NNLS, using the measurement arms from Stage 1 (species-specific 8 aliquots, aggregate 8 aliquots, aggregate 24 aliquots).

- **Test 1 (delay):** first-sample time of 5, 15, and 30 min.
- **Test 2 (noise):** noise scaled 0.5x, 1x, 2x, and 4x.
- **Test 3 (aliquots):** 4, 8, 16, and 24 aliquots at 5 and 30 min delay.

Main finding: HDL error stays below about 7% in every test. HSA+Fibrinogen is much more sensitive to delay (5.5% to 62% for aggregate, 8 aliquots) than to noise or aliquot number, and species-specific sampling with 8 aliquots beats aggregate sampling with 24.

Outputs are in `results/`. All data are synthetic.
