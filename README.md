# Perbandingan YOLOv8s dan YOLOv8m untuk Deteksi Perilaku dan Penghitungan Sapi pada Citra CCTV

Proyek Computer Vision Kelompok 8, Universitas Sumatera Utara. Model mendeteksi empat kelas aktivitas sapi pada citra CCTV dan menghitung jumlah deteksi setiap kelas per gambar.

**Anggota** — Farhan Ar Rahman, Jason Sanjaya, Sulung Ismanara Mujianto, Vuitton Varian Utomo, dan Marco Aprilian Leonard.

## Demo di Google Colab

1. Buka [notebook demo](notebooks/Demo_Penghitungan_Sapi_YOLOv8s%20%281%29.ipynb) di Google Colab.
2. Jalankan sel 1 untuk memasang Ultralytics. Di sel 2, gunakan mode `SUMBER_BOBOT = "upload"` dan unggah checkpoint `best.pt` YOLOv8s baseline hasil pelatihan CBVD-5.
3. Jalankan sel 3 dan unggah satu atau beberapa foto CCTV. Notebook menampilkan foto, kotak deteksi, dan hitungan untuk makan, minum, berdiri, dan berbaring.
4. Jalankan sel 4 jika ingin mengunduh gambar hasil dan CSV hitungan sebagai ZIP.

Demo memakai ukuran input 1280 piksel, confidence 0,25, dan IoU NMS 0,70. GPU digunakan jika tersedia. Hitungan berlaku per gambar.

## Dataset dan checkpoint

- [CBVD-5 di Kaggle](https://www.kaggle.com/datasets/fandaoerji/cbvd-5cow-behavior-video-dataset)
- [Dokumentasi pemetaan kelas dan pembagian data](data/README.md)
- Ekspor YOLO final `cbvd5_preprocessed_yolo.zip` - terdapat di https://drive.google.com/drive/folders/1-MwAPIENDEIgaOPkhxtYEh-fd2mE7nRZ?usp=drive_link.
- Checkpoint `best.pt` YOLOv8s baseline - terdapat di https://drive.google.com/drive/folders/1-MwAPIENDEIgaOPkhxtYEh-fd2mE7nRZ?usp=drive_link.
- Checkpoint `best.pt` YOLOv8m - terdapat di https://drive.google.com/drive/folders/1-MwAPIENDEIgaOPkhxtYEh-fd2mE7nRZ?usp=drive_link.

## Evaluasi dan benchmark

1. Buka [notebook evaluasi dan benchmark](notebooks/13_Evaluasi_dan_Demo_Sapi.ipynb) di Google Colab dengan runtime GPU.
2. Siapkan ZIP ekspor final dan kedua checkpoint di Google Drive. Sesuaikan `PROJECT`, `DATA_SOURCE`, dan `WEIGHTS` di sel konfigurasi. Isi `SPLIT_MANIFEST` bila manifest tersedia.
3. Jalankan notebook untuk mengulang evaluasi pada 382 citra uji dan benchmark. Simpan tabel metrik dan contoh keluaran final di `results/final/`.

| Metrik | YOLOv8s | YOLOv8m |
|---|---:|---:|
| mAP50 data uji | 69,25% | 72,29% |
| mAP50–95 data uji | 36,67% | 37,58% |
| Latensi median pipeline pada Tesla T4 | 27,16 ms | 57,90 ms |

Benchmark memakai frame yang sudah tersedia di RAM. Angka latensi mencakup preprocessing, inferensi, NMS, dan pemindahan hasil ke CPU. Notebook memakai komponen Google Colab untuk unggah file dan akses Drive. `requirements.txt` mencatat dependensi Python notebook demo dan evaluasi final.

## Struktur yang digunakan

- `notebooks/` — preprocessing, pelatihan, eksperimen, evaluasi, dan demo.
- `data/` — dokumentasi dataset dan berkas audit yang disertakan.
- [Hasil evaluasi final](results/final/) — tabel metrik, konfigurasi evaluasi, dan visualisasi hasil.
- [Audit preprocessing terbaru](03_hasil/Terbaru/) — manifest split, ringkasan kurasi, dan grafik.
