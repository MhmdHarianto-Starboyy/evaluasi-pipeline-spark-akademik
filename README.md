# evaluasi-pipeline-spark-akademik
Tugas Proyek Big Data - Evaluasi Efisiensi Data Engineering Pipeline dengan Apache Spark 

# Evaluasi Efisiensi Data Engineering Pipeline pada Pengolahan Dataset Akademik Menggunakan Apache Spark dengan Variasi Ukuran Dataset

Tugas mata kuliah **Big Data**.

Repo ini berisi notebook yang mengevaluasi efisiensi pipeline data engineering (Ingestion, Cleansing, Transformation) di Apache Spark pada dataset akademik mahasiswa berukuran lebih dari 5 GB, dengan variasi ukuran 10%, 25%, 50%, dan 100%.

## Anggota Kelompok dan Pembagian Tugas

| No | Nama | Peran | Bagian Notebook | Branch |
|---|---|---|---|---|
| 1 | Muhammad Harianto | Ketua | Bagian 1-6: Latar belakang, Setup, Seed Hugging Face, Pembangkitan dataset. Review dan merge Pull Request. | `ketua-bagian-awal` |
| 2 | Taqiya | Anggota 1 | Bagian 7-8: Implementasi pipeline dan Eksperimen A (skalabilitas), Mengerjakan Laporan dan PPT| `taqiya-pipeline-eksp-a` |
| 3 | Elisabet | Anggota 2 | Bagian 9 dan 11: Eksperimen B (CSV vs Parquet) dan Validasi, Mengerjakan Laporan dan PPT. | `elisabeth-eksp-b-validasi` |
| 4 | Anggun | Anggota 3 | Bagian 10 dan 12: Eksperimen C (shuffle partitions) dan Ringkasan, Mengerjakan Laporan dan PPT. | `anggun-eksp-c-ringkasan` |
| 5 | Imelda | Anggota 4 | Bagian 13-15: Menjalankan eksperimen berat satu kali, Pembahasan, Kesimpulan, Referensi. Mengerjakan Laporan dan PPT. | `imelda-pembahasan-kesimpulan` |

## Struktur Repo

```
.
├── Evaluasi_Pipeline_Spark_Dataset_Akademik.ipynb   # notebook utama
├── hasil/                                           # CSV dan grafik hasil eksperimen (dari Ketua)
├── README.md
└── .gitignore
```

## Cara Menjalankan Notebook

Buka di Google Colab (ganti `<username>` dengan username GitHub Ketua):

```
https://colab.research.google.com/github/<username>/evaluasi-pipeline-spark-akademik/blob/main/Evaluasi_Pipeline_Spark_Dataset_Akademik.ipynb
```

Kebutuhan: RAM minimal 12 GB, disk kosong sekitar 30 GB, waktu eksekusi penuh 1-3 jam.

> **Hanya Imelda Anggota 4** yang menjalankan notebook penuh (dataset 5 GB). Anggota lain memakai file di folder `hasil/` untuk analisis.

Untuk mencoba kode dengan cepat, ubah sementara `TARGET_GB = 0.3` dan beri komentar pada baris `assert full_gb > 5`. **Kembalikan ke semula sebelum commit.**

## Alur Kerja Git

1. Buat branch sendiri dari `main` (lihat tabel di atas).
2. Edit **hanya sel di bagian milik sendiri**.
3. Commit dan push ke branch masing-masing.
4. Buat **Pull Request** ke `main`. Ketua melakukan review dan merge.

```bash
git clone https://github.com/<username>/evaluasi-pipeline-spark-akademik.git
cd evaluasi-pipeline-spark-akademik
git checkout -b nama-branch-anda
# ...edit...
git add .
git commit -m "Pesan perubahan"
git push origin nama-branch-anda
```

Disarankan memasang `nbstripout` agar output sel tidak ikut ter-commit:

```bash
pip install nbstripout
nbstripout --install
```

## Dataset

Dataset mahasiswa asli di Hugging Face berukuran kecil. Dataset lebih dari 5 GB dibangkitkan dengan Spark dari seed data asli `neuralsorcerer/student-performance` (CC0), ditambah kolom akademik (nim, prodi, semester, nilai, kehadiran) dan data kotor yang sengaja disisipkan untuk tahap cleansing. Dataset tidak disimpan di repo.

## Referensi

- Apache Spark Documentation: https://spark.apache.org/docs/latest/
- Hugging Face: https://huggingface.co/datasets/neuralsorcerer/student-performance
