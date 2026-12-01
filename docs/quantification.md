# Fluorescence Quantification

The project records identify mean intensity, integrated intensity, segmented area and normalization as candidate quantities. The definitions below are proposed measurement conventions; implementation is not confirmed.

For a region containing N pixels with intensities I_i:

- Mean intensity: sum of I_i divided by N.
- Integrated intensity: sum of I_i.
- Area: N pixels, or N multiplied by calibrated pixel area when spatial calibration is available.
- Background-corrected integrated intensity, if a uniform per-pixel background estimate B is appropriate: sum of I_i minus N times B.

An appropriate background estimator must be defined for the acquisition conditions. The simplified correction assumes a uniform background within the region; it is not universally applicable.

## Normalization and interpretation

Normalization requires a justified reference and an explicit experimental design. Avoid comparing arbitrary intensity values across incompatible acquisition settings. Pixel intensity is not automatically an absolute measure of molecular concentration.

The experimental unit, channel interpretation, correction method and statistical protocol remain to be defined.

[Back to project overview](../README.md)
