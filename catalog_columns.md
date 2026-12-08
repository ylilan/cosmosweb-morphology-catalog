# COSMOS-Web Morphology Catalog: Column Guide

This file provides a compact guide to the FITS catalog naming convention.

The same parameter groups are repeated for four NIRCam filters:

```text
f115w
f150w
f277w
f444w
```

In the patterns below, replace `xxx` with the desired filter name.

## Source identification

| Column | Description |
|---|---|
| `ID` | Source ID matched to the COSMOS-Web / COSMOS2025 photometric catalog |
| `RA` | Right ascension |
| `DEC` | Declination |

The common `ID` can be used to match this morphology catalog to the COSMOS2025 parent catalog for redshift, stellar mass, SFR, and other photometric or physical quantities.

## Photometric SNR

| Column pattern | Description |
|---|---|
| `snr_xxx` | Photometric SNR in the corresponding NIRCam band |

The SNR values are adopted from the COSMOS2025 parent catalog and are defined as the model flux density divided by its reported uncertainty in the corresponding band.

For example:

```python
snr = cat["snr_f277w"]
good = snr > 10
```

The released morphology catalog itself is not restricted by an SNR cut. The accompanying paper uses SNR > 10 as a conservative selection for several illustrative analyses, while lower-SNR measurements remain in the public catalog.

## Single-Sérsic model

| Column pattern | Description |
|---|---|
| `rearc_xxx_sersic` | Half-light radius in arcsec |
| `nsersic_xxx_sersic` | Sérsic index |
| `phi_xxx_sersic` | Position angle |
| `qratio_xxx_sersic` | Axis ratio |
| `mag_xxx_sersic` | Model magnitude |
| `rearc_xxx_sersic_err` | Assigned uncertainty on half-light radius |
| `nsersic_xxx_sersic_err` | Assigned uncertainty on Sérsic index |
| `phi_xxx_sersic_err` | Assigned uncertainty on position angle |
| `qratio_xxx_sersic_err` | Assigned uncertainty on axis ratio |
| `mag_xxx_sersic_err` | Assigned uncertainty on magnitude |

Example:

```python
n_f277w = cat["nsersic_f277w_sersic"]
```

## Bulge + disk decomposition

The adopted decomposition uses a compact bulge component and an exponential disk component.

### Bulge component

| Column pattern | Description |
|---|---|
| `rearc_bulge_xxx_bd` | Bulge half-light radius |
| `nsersic_bulge_xxx_bd` | Bulge Sérsic index |
| `phi_bulge_xxx_bd` | Bulge position angle |
| `qratio_bulge_xxx_bd` | Bulge axis ratio |
| `mag_bulge_xxx_bd` | Bulge magnitude |

### Disk component

| Column pattern | Description |
|---|---|
| `rearc_disk_xxx_bd` | Disk half-light radius |
| `nsersic_disk_xxx_bd` | Disk Sérsic index |
| `phi_disk_xxx_bd` | Disk position angle |
| `qratio_disk_xxx_bd` | Disk axis ratio |
| `mag_disk_xxx_bd` | Disk magnitude |

### Assigned uncertainties

The catalog includes component uncertainties following the same naming pattern, for example:

```text
rearc_bulge_f277w_bd_err
mag_bulge_f277w_bd_err
qratio_bulge_f277w_bd_err
phi_bulge_f277w_bd_err

rearc_disk_f277w_bd_err
mag_disk_f277w_bd_err
qratio_disk_f277w_bd_err
phi_disk_f277w_bd_err
```

### Bulge-to-total ratio

`B/T` can be computed from the component magnitudes:

```python
m_bulge = cat["mag_bulge_f277w_bd"]
m_disk = cat["mag_disk_f277w_bd"]
valid = (m_bulge != -999) & (m_disk != -999)
f_bulge = 10**(-0.4 * m_bulge[valid])
f_disk  = 10**(-0.4 * m_disk[valid])

bt = f_bulge / (f_bulge + f_disk)
```

`B/T` is a model-dependent quantity from the adopted decomposition and should not automatically be interpreted as the physical bulge fraction of every galaxy.

## Point-source + Sérsic-host decomposition

| Column pattern | Description |
|---|---|
| `rearc_host_xxx_ps` | Half-light radius of the extended host component |
| `nsersic_host_xxx_ps` | Sérsic index of the extended host |
| `phi_host_xxx_ps` | Position angle of the extended host |
| `qratio_host_xxx_ps` | Axis ratio of the extended host |
| `mag_host_xxx_ps` | Magnitude of the extended host |
| `p2t_flux_ratio_xxx_ps` | Point-to-total flux ratio |

The catalog also includes assigned uncertainties for the host parameters:

```text
rearc_host_xxx_ps_err
nsersic_host_xxx_ps_err
phi_host_xxx_ps_err
qratio_host_xxx_ps_err
mag_host_xxx_ps_err
```

The point-source fraction should be treated as a model-dependent measure of unresolved central light and is not, by itself, an AGN classification.

## Fit-quality diagnostics

| Column pattern | Description |
|---|---|
| `bic_xxx_sersic` | Bayesian Information Criterion for the single-Sérsic fit |
| `reduced_Chisq_xxx_sersic` | Reduced chi-square for the single-Sérsic fit |
| `bic_list_xxx_bd` | Bayesian Information Criterion for the bulge+disk fit |
| `reduced_Chisq_list_xxx_bd` | Reduced chi-square for the bulge+disk fit |
| `bic_list_xxx_ps` | Bayesian Information Criterion for the point-source + host fit |
| `reduced_Chisq_list_xxx_ps` | Reduced chi-square for the point-source + host fit |

These quantities are fitting diagnostics. They should not be used alone as an automatic physical model classifier.

## Non-parametric morphology

The following `statmorph` quantities are provided in each filter:

| Column pattern | Description |
|---|---|
| `gini_xxx` | Gini coefficient |
| `m20_xxx` | M20 statistic |
| `concentration_xxx` | Concentration |
| `asymmetry_xxx` | Asymmetry |
| `smoothness_xxx` | Smoothness |
| `cas_flag_xxx` | `statmorph` quality flag |

A conservative `statmorph` selection used in the paper is:

```python
good = cat["cas_flag_f277w"] == 0
```

For analyses that also require relatively high photometric quality, this can be combined with the SNR selection:

```python
good = (cat["cas_flag_f277w"] == 0) & (cat["snr_f277w"] > 10)
```

Users should consult the paper for the interpretation of the quality flag and for selections appropriate to their science case.

## Filter-independent access

```python
bands = ["f115w", "f150w", "f277w", "f444w"]

for band in bands:
    snr = cat[f"snr_{band}"]
    n = cat[f"nsersic_{band}_sersic"]
    re = cat[f"rearc_{band}_sersic"]
```

## Notes

The catalog uses `-999` for unavailable or invalid values. 

- Half-light radii with the `rearc_` prefix are in arcsec.
- Magnitudes are model magnitudes in the corresponding NIRCam filter.
- The `snr_xxx` columns are auxiliary quantities adopted from the COSMOS2025 parent catalog for convenient morphology-quality selections.
- The morphology catalog itself is not restricted by an SNR cut.
- Redshift, stellar mass, SFR, and other physical properties remain available from COSMOS2025 and can be matched through `ID`.
- Multi-component quantities depend on the adopted decomposition.
- Consult the accompanying paper for model assumptions, parameter limits, uncertainty estimation, injection-recovery tests, and recommended quality selections.
