# Face Mask Detection - Image Classification Project

## Informasi Proyek

- **Nama:** Nur Bintang Hidayat
- **Email:** nbintangh@gmail.com
- **ID Dicoding:** M891D5Y1532

---

## Dataset

Dataset terdiri dari gambar wajah dengan 2 kelas:

| Kelas | Jumlah Gambar |
|-------|--------------|
| with_mask | 3,725 |
| without_mask | 3,828 |
| **Total** | **7,553** |

### Data Split
- Training: 5,287 gambar (70%)
- Validation: 1,133 gambar (15%)
- Test: 1,133 gambar (15%)

---

## Model yang Digunakan

### 1. CNN from Scratch (Baseline)
Arsitektur CNN dengan 4 convolutional blocks dan dense layers.
- **Total Parameters:** 15,100,674

### 2. Transfer Learning (MobileNetV2)
Menggunakan MobileNetV2 pre-trained pada ImageNet dengan custom classification layers.
- **Total Parameters:** 2,624,386
- **Trainable Parameters:** 365,442

---

## Hasil Evaluasi

### Perbandingan Model

| Metric | CNN Baseline | Transfer Learning |
|--------|--------------|-------------------|
| Train Accuracy | 94.32% | 98.54% |
| Validation Accuracy | 91.26% | 97.79% |
| **Test Accuracy** | **90.82%** | **97.44%** |
| Test Loss | 0.2450 | 0.0890 |
| Training Time | 45.31 min | 18.75 min |

### Confusion Matrix - Transfer Learning

|  | Predicted: with_mask | Predicted: without_mask |
|---|---|---|
| **Actual: with_mask** | 561 | 8 |
| **Actual: without_mask** | 21 | 543 |

### Classification Report - Transfer Learning

| Class | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| with_mask | 0.9639 | 0.9860 | 0.9748 | 569 |
| without_mask | 0.9855 | 0.9628 | 0.9740 | 564 |
| **Weighted Avg** | **0.9747** | **0.9744** | **0.9744** | **1,133** |

### Model Terbaik

**Transfer Learning (MobileNetV2)** dengan akurasi test **97.44%**

**Keunggulan:**
- Akurasi lebih tinggi (97.44% vs 90.82%)
- Training lebih cepat (18.75 min vs 45.31 min)
- Overfitting minimal (gap 1.10% vs 3.50%)
- Parameter lebih sedikit namun performa lebih baik

---

## Model Export

Model diekspor dalam 3 format:

1. **SavedModel** - Untuk deployment server
2. **TFLite** (9.88 MB) - Untuk mobile apps
3. **TFJS** - Untuk web applications

---

**Last Updated:** 2024-10-04