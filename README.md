# COSMOS-Web Multi-wavelength Morphology Catalog

This repository accompanies the COSMOS-Web morphology catalog of approximately 780,000 COSMOS2025 sources.

The catalog provides independent morphological measurements in four JWST/NIRCam filters:

- F115W
- F150W
- F277W
- F444W

For each filter, the release includes:

- single-Sérsic measurements;
- fixed bulge+disk decompositions;
- point-source + Sérsic-host decompositions;
- assigned parameter uncertainties;
- BIC and reduced chi-square diagnostics;
- non-parametric morphology measurements from `statmorph`;
- photometric SNR values adopted from the COSMOS2025 parent catalog for convenient quality selection.

The morphology catalog itself is **not restricted by an SNR cut**. In the accompanying paper, SNR > 10 is used as a conservative selection for several illustrative analyses, rather than as a sharp validity threshold for the released measurements.

## Repository contents

```text
.
├── README.md
├── catalog_columns.md
├── catalog_quickstart.ipynb
├── data/
│   └── cosmosweb_morphology_v1.1.fits
└── paper/
    └── cosmos_web_morphology_catalog.pdf
```

If the FITS file is distributed through a GitHub Release or an external archive instead of being committed to the repository, replace the example path above with the public download link.

## Quick start

Start with:

```text
catalog_quickstart.ipynb
```

The notebook demonstrates how to:

1. read the FITS catalog with `astropy`;
2. inspect the column structure;
3. use the included photometric SNR columns for quality selections;
4. access single-Sérsic measurements;
5. compute a model-dependent bulge-to-total ratio from the bulge+disk decomposition;
6. access the point-source + Sérsic-host decomposition;
7. work with `statmorph` measurements and quality flags;
8. make two simple diagnostic plots.

Install the minimal dependencies with:

```bash
pip install numpy matplotlib astropy
```

## Read the catalog

```python
from astropy.table import Table

cat = Table.read("data/cosmosweb_morphology_v1.0.fits")

print(len(cat))
print(cat.colnames[:20])
```

For example, the F277W single-Sérsic measurements and photometric SNR are:

```python
mag = cat["mag_f277w_sersic"]
re  = cat["rearc_f277w_sersic"]
n   = cat["nsersic_f277w_sersic"]
q   = cat["qratio_f277w_sersic"]
snr = cat["snr_f277w"]
```

The same naming convention is used for the other NIRCam filters.

## Photometric SNR

The catalog includes:

```text
snr_f115w
snr_f150w
snr_f277w
snr_f444w
```

These values are adopted from the COSMOS2025 parent catalog and are defined as the model flux density divided by its reported uncertainty in the corresponding NIRCam band.

For example, a conservative F277W selection can be made with:

```python
good = cat["snr_f277w"] > 10
```

This is a convenient analysis selection, not a requirement for a source to be included in the released morphology catalog.

## Model naming

| Suffix | Model |
|---|---|
| `_sersic` | single-Sérsic |
| `_bd` | bulge+disk |
| `_ps` | point-source + Sérsic host |
| `_err` | assigned parameter uncertainty |

See [`catalog_columns.md`](catalog_columns.md) for a compact description of the released columns.

## Relation to the COSMOS2025 parent catalog

The morphology catalog is designed to be used together with the COSMOS2025 parent catalog.

The common `ID` column can be used to match the morphology measurements to quantities such as photometric redshift, stellar mass, star formation rate, and other photometric properties available in COSMOS2025. These physical properties are not duplicated here, avoiding unnecessary duplication and possible ambiguity between catalog versions.

The photometric SNR is included as a convenience because it is directly useful for assessing and selecting the morphology measurements.

## Missing or invalid measurements

`-999` denotes an unavailable or invalid value. For each source and filter:

- If a model fit is unavailable or invalid, all parameters, fit diagnostics, and assigned uncertainties for that fit are set to `-999`.
- If a fit is retained, an unavailable or invalid uncertainty is marked `-999` in its own column.
- Non-parametric measurements are checked individually. An unavailable or invalid measurement is set to `-999`, and the original `cas_flag` is retained.

## Important interpretation notes

The catalog provides a uniform set of morphology measurements rather than an automatic physical classification for every galaxy.

In particular:

- the bulge+disk decomposition assumes a fixed two-component model;
- the resulting `B/T` is model-dependent and should not automatically be interpreted as a physical bulge fraction;
- the point-source fraction traces unresolved central light within the adopted model and is not, by itself, an AGN classification;
- BIC and reduced chi-square are fitting diagnostics and should not be used alone to identify a physically preferred model;
- users should apply quality selections appropriate for their science case.

Please consult the accompanying paper before using the catalog for quantitative science.

## Data release

**Catalog:** `cosmosweb_morphology_v1.1.fits`

**Catalog download:** _add public release / DOI link here_ (to be added)

**Paper:** _add ADS / arXiv / journal link here_ (to be added)

## Citation

If you use this catalog, please cite:

- the COSMOS-Web morphology catalog paper;
- the COSMOS2025 parent catalog.

A final BibTeX entry can be added here after publication.

## License

Add the license that is appropriate for the catalog, code, and documentation before public release. If the data products follow an existing COSMOS-Web release policy, use the same policy here rather than assigning a conflicting license.
