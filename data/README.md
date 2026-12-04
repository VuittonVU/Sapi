# Dataset CBVD-5

- [Dataset sumber di Kaggle](https://www.kaggle.com/datasets/fandaoerji/cbvd-5cow-behavior-video-dataset)
- [Publikasi dataset oleh Li dkk.](https://doi.org/10.1038/s41598-024-65953-x)

Eksperimen final menggunakan ekspor YOLO hasil kurasi CBVD-5. Audit mencakup pemeriksaan batas kotak, duplikasi, dan konflik label. Pembagian data dilakukan berdasarkan kelompok rekaman.

| Split | Citra | Anotasi objek |
|---|---:|---:|
| Latih | 2.080 | 15.980 |
| Validasi | 736 | 6.192 |
| Uji | 382 | 3.140 |
| Total | 3.198 | 25.312 |

| ID YOLO | Label sumber | Label model |
|---:|---|---|
| 0 | foraging | feeding |
| 1 | drinking water | drinking |
| 2 | stand | standing |
| 3 | lying down | lying |

Setiap baris anotasi YOLO berisi `class_id x_center y_center width height`. Koordinat dan ukuran dinormalisasi terhadap dimensi gambar. Berkas label menggunakan nama dasar yang sama dengan berkas citra.

```text
dataset/
├── data.yaml
├── images/
│   ├── train/
│   ├── val/
│   └── test/
└── labels/
    ├── train/
    ├── val/
    └── test/
```

Gunakan ekspor final yang sama dengan eksperimen jika ingin mereproduksi angka paper. Di notebook evaluasi, arahkan `DATA_SOURCE` ke ZIP atau direktori hasil ekstrak. Jika tersedia, arahkan `SPLIT_MANIFEST` ke manifest yang memuat ID ekspor dan kelompok rekaman. CSV audit kurasi dapat disimpan di `data/audit/`.
