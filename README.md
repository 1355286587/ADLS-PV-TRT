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

## 中文

本仓库发布一套由 **GAN 生成**的光伏（PV）红外热成像（IRT）缺陷图像数据集，用于**数据增强与后续研究**。  
**重要说明：**本仓库所有图像均为**生成样本**，**不是真实测量数据**。

---

## 数据集概要

- **内容：**11 类缺陷（**不包含 No_Anomaly**）
- **规模：**每类 2,000 张（**共 22,000 张**）
- **模态：**单通道灰度
- **分辨率：****40 × 24**（宽 × 高，像素）
- **组织方式：**按类别文件夹存放（解压后可直接使用）

---

## 目录结构（解压后）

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

## 下载与校验

- 建议通过 **GitHub Releases**（或未来的 Zenodo 镜像）下载压缩包并解压使用。
- 推荐在 Release 说明中提供压缩包的 **SHA256** 校验码，方便他人验证文件完整性。

---

## 使用建议

- 建议作为**训练集数据增强**使用，并尽可能与真实数据混合训练。
- 不建议仅依赖生成数据进行训练来推断真实场景泛化能力。

---

## 许可协议

本数据集采用 **CC BY 4.0（署名 4.0 国际）**协议发布。  
允许共享与二次创作，但需进行恰当署名。

> 合规提示：本仓库仅包含生成样本。若你的工作还使用了第三方真实数据集，请遵守其原始许可与引用要求。

---

## 引用方式

请引用配套论文（如已发表），或引用 GitHub Release/Zenodo 提供的 DOI 与 BibTeX（如后续补充）。
