# DGCA: Dual-Granularity Compact Adaptation for Multimodal Continual Instruction Tuning

This document provides the official download links and directory preparation guide for the two benchmark suites used in **DGCA**:

1. **MLLM-DCL** (Domain Continual Learning, stored in `Domain_data/`, from [MLLM-CL Paper](https://arxiv.org/abs/2506.05453) | [Official Repo](https://github.com/bjzhb666/MLLM-CL))
2. **UCIT** ([Paper](https://arxiv.org/abs/2503.12941) | [Official Repo](https://github.com/Ghy0501/HiDe-LLaVA))

---

## 1. Target Directory Structure

After downloading and extracting all images and instruction JSON files, organize them strictly as follows:

```text
your_path/
├── Domain_data/                  # MLLM-DCL (IID train & test in each folder)
│   ├── AD/                       # Autonomous Driving
│   ├── Med/                      # Medical
│   ├── RS/                       # Remote Sensing
│   ├── Sci/                      # Science
│   └── Fin/                      # Finance
└── UCIT/                         # Unseen Continual Instruction Tuning
    ├── datasets/                 # Raw images for all 6 UCIT tasks
    │   ├── ArxivQA/
    │   │   └── images/
    │   ├── CLEVR/                # (or CLEVR-Math/ depending on script paths)
    │   │   └── images/{train,val,test}/
    │   ├── Flickr30k/
    │   │   └── {train,val}/
    │   ├── IconQA/
    │   │   └── iconqa_data/iconqa/
    │   ├── ImageNet-R/
    │   │   └── {train,test}/
    │   └── VizWiz/
    │       └── {train,val,test}/
    ├── ArxivQA/                  # Instruction JSONs (train_4w.json, test_3000.json, ...)
    ├── CLEVR-Math/               # Instruction JSONs
    ├── Flickr30k/                # Instruction JSONs
    ├── IconQA/                   # Instruction JSONs
    ├── ImageNet-R/               # Instruction JSONs
    └── VizWiz/                   # Instruction JSONs (unzipped from VizWiz.zip)
```

> **Note:** Remember to update the data root path (`your_path`) in all training and evaluation scripts before running experiments.

---

## 2. Benchmark 1: MLLM-DCL (`Domain_data/`)

All images and instruction sets for **MLLM-DCL** are hosted on **Hugging Face** and **ModelScope**:

- **Official Hugging Face Repo (`domain/` subset):** https://huggingface.co/datasets/MLLM-CL/MLLM-CL/tree/main/domain
- **DCL-Only Lightweight Mirror (~18.8 GB, Hugging Face):** https://huggingface.co/datasets/vantuan5644/MLLM-CL-DCL
- **ModelScope Mirror (Recommended in Mainland China):** https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL
- **Replay & Router Data (Optional, for Replay / MR-LoRA):** https://huggingface.co/datasets/MLLM-CL/MLLM-CL-ReplayData

Default continual learning order: `RS → Med → AD → Sci → Fin` (each directory contains `images/`, `train.json`, and `test.json`).

| Folder | Domain | Hugging Face Path | ModelScope Direct Tarball |
| :--- | :--- | :--- | :--- |
| `AD` | Autonomous Driving | [MLLM-CL/domain/AD](https://huggingface.co/datasets/MLLM-CL/MLLM-CL/tree/main/domain/AD) | [AD.tar.gz](https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL/resolve/master/AD.tar.gz) |
| `Med` | Medical | [MLLM-CL/domain/Med](https://huggingface.co/datasets/MLLM-CL/MLLM-CL/tree/main/domain/Med) | [Med.tar.gz](https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL/resolve/master/Med.tar.gz) |
| `RS` | Remote Sensing | [MLLM-CL/domain/RS](https://huggingface.co/datasets/MLLM-CL/MLLM-CL/tree/main/domain/RS) | [RS.tar.gz](https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL/resolve/master/RS.tar.gz) |
| `Sci` | Science | [MLLM-CL/domain/Sci](https://huggingface.co/datasets/MLLM-CL/MLLM-CL/tree/main/domain/Sci) | [Sci.tar.gz](https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL/resolve/master/Sci.tar.gz) |
| `Fin` | Finance | [MLLM-CL/domain/Fin](https://huggingface.co/datasets/MLLM-CL/MLLM-CL/tree/main/domain/Fin) | [Fin.tar.gz](https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL/resolve/master/Fin.tar.gz) |

---

## 3. Benchmark 2: UCIT

Default continual learning order: `ImageNet-R → ArxivQA → VizWiz → IconQA → CLEVR-Math → Flickr30k`.

UCIT requires downloading **both** the instruction JSON files (placed directly under `UCIT/<Dataset>/`) and the raw images (placed under `UCIT/datasets/<Dataset>/`).

### 3.1 Instruction Sets (`UCIT/<Dataset>/`)

- **Official Hugging Face Repo (`HaiyangGuo/UCIT`):** https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT
- **MLLM-CL Organization Mirror (`MLLM-CL/UCIT`):** https://huggingface.co/datasets/MLLM-CL/UCIT

> **Tip:** After downloading `HaiyangGuo/UCIT`, unzip `UCIT/VizWiz.zip` into `UCIT/VizWiz/` so that its folder structure matches the other 5 tasks.

### 3.2 Raw Image Datasets (`UCIT/datasets/<Dataset>/`)

| Task Folder | Instruction JSONs (HF) | Official Raw Image Download Link | Notes / Expected Image Subdir |
| :--- | :--- | :--- | :--- |
| `ArxivQA` | [UCIT/ArxivQA](https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT/ArxivQA) | [MMInstruction/ArxivQA (Hugging Face)](https://huggingface.co/datasets/MMInstruction/ArxivQA) | Extract to `UCIT/datasets/ArxivQA/images/` |
| `CLEVR-Math` | [UCIT/CLEVR-Math](https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT/CLEVR-Math) | [CLEVR v1.0 Official Page (Stanford)](https://cs.stanford.edu/people/jcjohns/clevr/) | Uses CLEVR v1.0 images (`train/`, `val/`, `test/` under `images/`) |
| `Flickr30k` | [UCIT/Flickr30k](https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT/Flickr30k) | [Flickr30k (Kaggle Mirror)](https://www.kaggle.com/datasets/adityajn105/flickr30k) | Organize splits according to `train_brief_4w.json` / `test_3000.json` image paths |
| `IconQA` | [UCIT/IconQA](https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT/IconQA) | [IconQA Official Site](https://iconqa.github.io/) / [GitHub](https://github.com/lupantech/IconQA) | Download via S3 or Google Drive links on the official site; extract to `iconqa_data/iconqa/` |
| `ImageNet-R` | [UCIT/ImageNet-R](https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT/ImageNet-R) | [imagenet-r.tar (UC Berkeley Direct)](https://people.eecs.berkeley.edu/~hendrycks/imagenet-r.tar) | Also check [HaiyangGuo/UCIT](https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT/ImageNet-R) for train/test image splits |
| `VizWiz` | [UCIT/VizWiz.zip](https://huggingface.co/datasets/HaiyangGuo/UCIT/tree/main/UCIT) | [VizWiz-Captions Official Page](https://vizwiz.org/tasks-and-datasets/image-captioning/) | Download `train`, `val`, and `test` image archives into `UCIT/datasets/VizWiz/` |

---

## 4. Quick Download Commands

### 4.1 Download MLLM-DCL (`Domain_data`)

**Option A — Via Hugging Face CLI (Domain subset only):**
```bash
pip install -U huggingface_hub

# Download only the domain/ subset
huggingface-cli download MLLM-CL/MLLM-CL --repo-type dataset --include "domain/*" --local-dir ./your_path/MLLM-CL_raw

# Rename/move to match DGCA structure
mv ./your_path/MLLM-CL_raw/domain ./your_path/Domain_data
```

**Option B — Via ModelScope Direct Tarballs:**
```bash
mkdir -p ./your_path/Domain_data

# MLLM-DCL (Domain_data)
for d in AD Med RS Sci Fin; do
  wget -c "[https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL/resolve/master/$](https://www.modelscope.cn/datasets/MLLM-CL/MLLM-CL/resolve/master/$){d}.tar.gz" -P ./your_path/Domain_data
  tar -xzf "./your_path/Domain_data/${d}.tar.gz" -C ./your_path/Domain_data
done
```

### 4.2 Download UCIT Instructions & Images

```bash
# 1. Download UCIT instruction JSONs
huggingface-cli download HaiyangGuo/UCIT --repo-type dataset --local-dir ./your_path/UCIT_raw
mv ./your_path/UCIT_raw/UCIT ./your_path/UCIT
unzip -q ./your_path/UCIT/VizWiz.zip -d ./your_path/UCIT/

# 2. Create image directory
mkdir -p ./your_path/UCIT/datasets

# Example: Direct CLI downloads for ArxivQA & ImageNet-R
huggingface-cli download MMInstruction/ArxivQA --repo-type dataset --local-dir ./your_path/UCIT/datasets/ArxivQA
wget -c [https://people.eecs.berkeley.edu/~hendrycks/imagenet-r.tar](https://people.eecs.berkeley.edu/~hendrycks/imagenet-r.tar) -P ./your_path/UCIT/datasets/
tar -xf ./your_path/UCIT/datasets/imagenet-r.tar -C ./your_path/UCIT/datasets/
```

---

## 5. Path Verification Checklist

Before launching training or evaluation in **DGCA**:

1. Inspect the `"image"` field inside one sample of each JSON file (e.g., `UCIT/ArxivQA/train_4w.json`, `Domain_data/AD/train.json`) to verify that `<image_folder> + <image_field>` resolves to an existing file on disk.
2. Replace the placeholder data paths in all `.sh` / `.json` / `.yaml` scripts under `DGCA` with your actual `your_path`.
