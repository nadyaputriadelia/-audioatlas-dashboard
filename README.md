# AudioAtlas — Desain Bergerak + Seluruh Analisis

Versi ini menggabungkan desain audio ungu–pink yang disetujui dengan SEMUA fitur analisis dari dashboard awal. Ini dashboard Streamlit lengkap, bukan halaman demonstrasi desain.

## Memperbarui Streamlit yang sudah online

1. Ganti `app.py` pada repository GitHub yang dipakai oleh aplikasi Streamlit dengan `app.py` pada paket ini. Jika mengunduh berkas bernama `ADS app.py`, ubah namanya menjadi `app.py` untuk mengganti main file yang sama.
2. Pertahankan `analysis_core.py`, `download_data.py`, folder `results/`, dan folder `data/` yang sudah ada. Seluruh fungsi analisis tetap menggunakannya.
3. Salin `.streamlit/config.toml` untuk tema warna lengkap. Kode juga memuat CSS agar visual utamanya tetap mengikuti palet yang disetujui.
4. Commit perubahan. Aplikasi Streamlit Community Cloud yang terhubung dengan repository tersebut akan memperbarui aplikasi. Jika diperlukan, pilih Reboot app.

Pembuatan berkas ini tidak otomatis mengubah repository GitHub atau deployment Streamlit milik pengguna.

## Menjalankan lokal

Ekstrak ZIP, buka terminal pada folder `AudioAtlas_Complete`, lalu:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Semua hasil, model referensi, dan 3.000 WAV disertakan. Tidak perlu menghitung ulang studi untuk membuka dashboard.

## Seluruh tab tetap ada

| Tab | Komponen yang dipertahankan |
| --- | --- |
| Overview | KPI, cakupan subset, pertanyaan riset, distribusi durasi per angka, PCA, pemilihan train/validation/test, dan interpretasi |
| Listening room | Pilih angka/speaker/rekaman, putar audio, durasi asli dan setelah trim, partisi, waveform, log-Mel spectrogram, MFCC, upload WAV, prediksi DTW, ranking jarak per angka, dan referensi terdekat |
| Inside DTW | Pilih dua rekaman, putar keduanya, matriks biaya lokal, jalur penyelarasan, skor ternormalisasi, perbandingan pasangan angka sama dan berbeda |
| Model report | Accuracy dan macro-F1, pembanding Euclidean, interval bootstrap, pemilihan confusion matrix, precision/recall/F1 per kelas, dengarkan salah prediksi, filter semua test, dan ekspor prediksi |
| Tempo lab | Perbandingan 0,8×/1,0×/1,2×, pemilihan rekaman, tiga pemutar tempo, label aktual dan hasil prediksi |
| Study notes | Rancangan analisis, split penutur, preprocessing, MFCC, metode, batas interpretasi, provenance, executive summary lengkap, ekspor metadata dan ringkasan |

## Desain yang dipertahankan

Hero Hear the Pattern, kaset berlapis, vinyl berputar, headphone melayang, reel tape bergerak, pita teks berjalan, palet plum/violet/pink/coral, dan tombol Motion on/off. Ilustrasi CSS/SVG disematkan sebagai gambar vektor agar tampil konsisten di Streamlit. Tata letak dan tab menyesuaikan lebar layar.

Tombol navigasi atas dapat membuka menu melalui `?view=overview`, `?view=listening`, atau `?view=notes`. Enam tab utama selalu tersedia. Gerakan dapat dijeda, dan preferensi pengurangan gerakan dari sistem dihormati.

## Data dan hasil

- Subset: 3.000 rekaman, 60 penutur, 10 angka.
- Pembagian penutur: 36 train, 12 validation, 12 test; 1.800/600/600 rekaman.
- Test: DTW accuracy 92,50%, macro-F1 0,9247; Euclidean accuracy 92,83%, macro-F1 0,9284.
- Selisih akurasi belum mendukung keunggulan yang jelas; interval bootstrap klaster penutur memuat nol.
- Angka hasil analisis, split, model, dan prediksi tetap sama dengan studi yang telah dieksekusi. Perubahan utamanya tampilan dan pengembalian komponen analisis.

Notebook `AudioAtlas_Analisis_AudioMNIST.ipynb` tetap disertakan beserta output eksekusinya. Semua hasil rinci tersedia pada `results/`.

## Catatan

Jarak DTW bukan probabilitas. Prediksi unggahan tetap memakai preprocessing dan model dari analisis awal; gunakan satu angka bahasa Inggris, maksimal 10 detik. Dataset dan sumber lisensi berada di `results/source_LICENSE` dan manifest sumber.
