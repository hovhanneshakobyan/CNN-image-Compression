# ── Safe & Compatible Installation for CompressAI ─────────────────────────────

# 1. Uninstall any existing NumPy (avoids version conflicts)
!pip uninstall -y numpy

# 2. Install the known-good version (1.26.4)
!pip install numpy==1.26.4 --no-cache-dir --force-reinstall

# 3. Install CompressAI without letting it pull incompatible dependencies
!pip install compressai --no-deps --force-reinstall

# 4. Rebuild torch-geometric from source (fixes most binary incompatibility issues)
!pip install --no-binary :all: torch-geometric

# 5. Install all other required packages with safe versions
!pip install pillow-heif pytorch-msssim scikit-image tqdm matplotlib requests zipfile36 pillow==11.3.*

print("\nInstallation finished.")
print("IMPORTANT: Now go to menu → Runtime → Restart runtime (or Ctrl+M .)")
print("After restart, do NOT rerun this cell — proceed directly to your main code.")


# 📦 Neural Image Compression – Full Pipeline (CompressAI + JPEG + HEIC)

This project provides a complete **Neural vs Classical Image Compression Benchmark** using:

- **Cheng2020-attn** (CompressAI)
- **JPEG**
- **HEIC**
- **CLIC Professional** + **Kodak** datasets

This code is fully tested and works **100% in Google Colab**.

---

## 🚀 Features Included

### **1. Automatic Dataset Download**
- Kodak (24 images)
- CLIC Professional (train + valid)
- Removes broken `._` MacOS files

### **2. Neural Codec Evaluation (CompressAI)**
Metrics:
- **BPP**
- **PSNR**
- **SSIM**
- **MS-SSIM**

### **3. Classical Codec Baselines**
Codec quality levels:
- 30, 50, 70, 90

Includes:
- JPEG (PIL)
- HEIC (pillow-heif)

### **4. Full Fine-Tuning Pipeline**
- Model: cheng2020-attn
- Quality = 3
- Dataset = CLIC Train
- Checkpoint saved after each epoch
- Final model: fine_tuned_q3_final.pth

### **5. Inference With Fine-Tuned Model**
- Compress → Decompress test image
- Compute BPP
- Save reconstructed image
- Side-by-side visual comparison

### **6. RD Curve Visualization**
Plots:
- PSNR vs BPP
- MS-SSIM vs BPP

For:
- Cheng2020-attn
- JPEG
- HEIC

---

## 📂 Project Folder Structure

datasets/
  ├── kodak/
  └── clic/professional/
      ├── valid/
      └── train/

fine_tuned_q3_epoch1.pth
fine_tuned_q3_epoch2.pth
...
fine_tuned_q3_final.pth
fine_tuned_test.png

---

## ▶ Running in Google Colab

1. Put the installation block in the first cell  
2. Run it  
3. Restart runtime manually  
4. Run the main script  

Do NOT re-run installation cell after restart.

---

## 📜 License

MIT License.
