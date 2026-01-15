# ADLS-PV-TRT
# PV-IRT Defect Synthetic Dataset (ADLS-IRGAN)

## English

This repository provides a **GAN-generated** photovoltaic (PV) infrared thermography (IRT) defect image dataset for **data augmentation and further research**.  
**Important:** All images are **generated samples**, **NOT** real measurements.

---

## Dataset summary

- **Content:** 11 defect classes (**No_Anomaly excluded**)
- **Size:** 2,000 images per class (**22,000 images total**)
- **Modality:** single-channel grayscale
- **Resolution:** **40 × 24** (W × H, pixels)
- **Organization:** class-wise folders (ready to use after extraction)

---

## Folder structure (after extraction)

> The following is shown as a “code block” so GitHub renders it in a clean, monospaced directory-tree style.

```text
Cell/
Cell-Multi/
Cracking/
Diode/
Diode-Multi/
Hot-Spot/
Hot-Spot-Multi/
Offline-Module/
Shadowing/
Soiling/
Vegetation/
```

---

## Download

- Recommended: download the dataset archive from **GitHub Releases** (or a Zenodo mirror if you create one).
- After download, **extract** the archive; you should see the 11 folders listed above.
- Download: GitHub Releases → v1.0.0 (ADLS_PV_IRT.zip)
### File integrity (recommended)

For each released archive, provide a checksum (e.g., **SHA256**) in the Release notes, for example:

- `ADLS_PV_IRT_11cls_40x24_2000perclass_v1.0.zip`
- `SHA256: <paste-hash-here>`

(Users can verify with standard tools such as `sha256sum` on Linux/macOS or `CertUtil` on Windows.)

---

## Recommended usage

- Use this dataset as **training-set augmentation** (recommended: mix with real data whenever possible).
- Avoid relying on **generated-only training** when evaluating real-world generalization.

---

## License

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.  
You are free to share and adapt the material with appropriate attribution.

> Compliance note: This repository contains generated samples.  
> If your workflow involves training on any third-party real datasets, please ensure compliance with the original dataset licenses and citation requirements.

---

## Citation

Please cite the associated paper (if available) or the BibTeX/DOI provided in the GitHub Release (and the Zenodo DOI if you later archive it).

**BibTeX (placeholder):**
```bibtex
@dataset{adls_irgan_pv_irt_11cls,
  title        = {PV-IRT Defect Synthetic Dataset (ADLS-IRGAN), 11 classes, 40x24},
  author       = {<Your Name(s)>},
  year         = {2026},
  version      = {v1.0},
  howpublished = {GitHub Release / Zenodo},
  note         = {All images are GAN-generated samples (not real measurements). License: CC BY 4.0.}
}
```

---

## Contact

For questions or issues, please open a GitHub Issue in this repository.

---
