## Status
Pilot complete on one public sample. Extending to more sections.
Method design follows ideas from HEST (Mahmood Lab, NeurIPS 2024); this project does not use the HEST library or data.
## Data
- GSM6690475 (GEO series GSE213216): endometriosis lesion, 10x Visium,
  1,388 in-tissue spots, full-resolution H&E image (0.43 um/px).
- Excluded: GSE291389 (gene counts only, no images or spot coordinates).
- See data_log.csv for every dataset checked.
- Please also cite the original authors' paper (to be added).

## Pilot result (one section, one patient)
- Cut a 112 um window around each spot (224x224 px), extracted ResNet50
  (ImageNet) features, and fitted ridge regression to predict 50 highly
  variable genes (mitochondrial and ribosomal genes excluded).
- Evaluation: 5 spatial blocks with a 300 um gap between train and test spots.
- Mean Pearson r = 0.38 (averaged per block). A control using only total
  counts reached a pooled mean r of 0.21.
- The top variable genes appear to reflect tissue composition (immunoglobulin
  and smooth-muscle genes), so this is not an endometriosis-specific result.

## Limits
- One section from one patient: no claim of generalisation, no clinical claim.
- Next: more sections, a pathology foundation model, hormone-response gene
  sets, and cycle-phase transfer tests.
