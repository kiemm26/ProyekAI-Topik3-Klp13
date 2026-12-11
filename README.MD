# Sistem Pakar Prioritas Penerimaan dengan UCI Nursery

Proyek akhir Kecerdasan Buatan (KOM1327), Kelompok 13. Prototipe akademik ini mempelajari cara membentuk basis pengetahuan dari data dan menjelaskan keputusan melalui jejak inferensi. Data berasal dari [UCI Nursery](https://archive.ics.uci.edu/dataset/76/nursery), yang berisi 12.960 profil dengan delapan atribut kategorikal dan lima kelas target.

## Metode

Notebook perancangan melatih Decision Tree ID3 pada data latih dengan pembagian terstratifikasi sekitar 80:20 dan seed 42. Pohon dibatasi hingga kedalaman 2 agar jumlah aturan berada dalam rentang 10–15 yang diminta panduan proyek. Setiap sisi pohon diekstrak menjadi satu aturan IF–THEN. Hasilnya adalah 13 aturan, terdiri atas dua aturan pembentuk fakta antara dan sebelas aturan pembentuk fakta kelas.

Forward chaining memakai delapan atribut profil sebagai fakta awal. Pada setiap putaran, aturan yang premisnya terpenuhi dijalankan dan konsekuensinya ditambahkan ke memori kerja. Notebook mencatat aturan yang aktif sampai inferensi berhenti. Label UCI digunakan saat pelatihan dan evaluasi.

## Struktur proyek

| Lokasi | Isi |
|---|---|
| [notebook/nursery_id3_13_rules.ipynb](notebook/nursery_id3_13_rules.ipynb) | Perancangan basis pengetahuan dengan ID3 dan ekstraksi 13 aturan |
| [notebook/eksperimen_nursery_id3.ipynb](notebook/eksperimen_nursery_id3.ipynb) | Pengujian 13 aturan dengan CSV hasil cleaning sesuai rancangan eksperimen laporan |
| [dataset/nursery/nursery.data](dataset/nursery/nursery.data) | Data mentah UCI Nursery untuk eksperimen ID3 |
| [dataset/dataset_nursery.csv](dataset/dataset_nursery.csv) | CSV hasil cleaning dengan kolom `class_uci` untuk notebook eksperimen dan prototipe proposal |
| [docs/](docs/) | Panduan proyek akhir dan tautan laporan Google Docs |
| [output/](output/) |  |

## Menjalankan eksperimen ID3

Jalankan semua sel di [notebook eksperimen](notebook/eksperimen_nursery_id3.ipynb) dengan Python 3.10 atau lebih baru. Notebook memakai 13 aturan hasil perancangan dan membaca CSV hasil cleaning dari folder `dataset/`. Rangkaian uji mencakup kasus manual, validitas jejak, cakupan aturan dan keputusan, konsistensi urutan aturan, serta kesesuaian label UCI.

Untuk membentuk ulang aturan dari awal melalui notebook perancangan, ikuti langkah berikut.

1. Buka notebook perancangan di Jupyter atau Google Colab dengan Python 3.10 atau lebih baru. Kode memakai pustaka standar Python.
2. Jalankan seluruh sel secara berurutan. Sel eksekusi mengunduh `nursery.data` dari UCI dan menjalankan eksperimen.
3. Lihat ringkasan evaluasi dan contoh jejak inferensi di keluaran notebook. Notebook juga menulis `hasil_id3_13/tree.json` dan `hasil_id3_13/rules.csv` relatif terhadap direktori kerja kernel.

Untuk memakai data lokal, ganti baris `path = download_data()` pada sel terakhir dengan `path = "../dataset/nursery/nursery.data"` jika kernel berjalan dari folder `notebook/`. Gunakan `path = "dataset/nursery/nursery.data"` jika kernel berjalan dari root proyek.

Untuk menjalankan prototipe proposal, buka notebook 12 aturan dan arahkan `DATA` ke CSV. Jika kernel berjalan dari folder `notebook/`, gunakan `DATA = Path("../dataset/dataset_nursery.csv")`. Jika kernel berjalan dari root proyek, gunakan `DATA = Path("dataset/dataset_nursery.csv")`.

## Hasil dasar ID3

Konfigurasi di atas menghasilkan 10.367 data latih dan 2.593 data uji.

| Metrik | Hasil |
|---|---:|
| Jumlah aturan hasil ekstraksi | 13 |
| Kecocokan prediksi pohon dan forward chaining pada data uji | 100% |
| Kesesuaian prediksi dengan label UCI pada data uji | 82,95% |
| Macro-F1 pada data uji | 0,5037 |

Pohon memakai `health` dan `has_nurs` untuk menentukan kelas dalam konfigurasi ini. Model memprediksi `not_recom`, `priority`, dan `spec_prior`. Kelas `recommend` dan `very_recom` ada di data uji dengan recall 0. Hasil ini menggambarkan prototipe pada dataset UCI Nursery dan hanya digunakan untuk tujuan akademik.

