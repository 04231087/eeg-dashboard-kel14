# EEG Eye-State Intelligent Monitoring — Dashboard Streamlit (Kelompok 14)

Dashboard untuk pipeline **GA → PSO → LSTM → Fuzzy Mamdani**. Semua angka dibaca dari folder `artifacts/`
(hasil notebook `EEG_GA_PSO_LSTM_Fuzzy_v4.ipynb`), jadi dashboard otomatis mengikuti run terakhir.

| Halaman | Isi |
|---|---|
| Ringkasan | KPI model final, channel terpilih GA, info run (MODE, seed, split, versi TF) |
| Monitoring | LSTM + fuzzy pada data test / seluruh dataset / CSV upload, tombol ▶ putar, unduh hasil |
| Simulator Fuzzy | Slider `p_closed` & `closed_ratio`, aturan aktif, agregasi & centroid |
| Perbandingan Model | Metrik A–E (mean ± std antar seed), confusion matrix, kurva training |
| Optimasi GA & PSO | Kurva konvergensi, frekuensi channel, konfigurasi PSO terbaik |
| EDA | Sinyal per channel, statistik, gambar EDA |

## Cara tercepat: dari notebook
1. Jalankan notebook v4 di Colab (`MODE="FULL"` untuk laporan) sampai **bagian 11** → folder `streamlit_app/` + ZIP terbuat,
   lengkap dengan artefak dan `requirements.txt` yang versi TensorFlow-nya sama dengan Colab.
2. **Bagian 12**: isi `GITHUB_USER`, jalankan, tempel token GitHub → kode + artefak ter-push ke repo.
3. Sekali saja: **share.streamlit.io → Create app** → repo, branch `main`, file `app.py`
   → **Advanced settings → Python 3.11** → **Deploy**. Run berikutnya cukup ulangi langkah 2.

## Cara manual
1. Ekstrak `streamlit_app_full.zip` dari notebook (sudah berisi `artifacts/`).
2. Upload semua isinya ke repo GitHub (*Add file → Upload files*, folder `.streamlit` dan `artifacts` ikut).
3. Deploy seperti langkah 3 di atas.

Coba lokal: `pip install -r requirements.txt` lalu `streamlit run app.py`.

## Jika error
- **Error installing requirements / TensorFlow tidak ditemukan** → versi Python salah. Python hanya bisa diatur di
  *Advanced settings* saat deploy; hapus app lalu deploy ulang dengan Python 3.11 (`runtime.txt` diabaikan Streamlit Cloud).
- **Model gagal dimuat** → pastikan baris `tensorflow-cpu==...` di `requirements.txt` sama dengan `tf.__version__` di Colab.
- **❌ di "Status artefak" (sidebar)** → file itu belum ada di folder `artifacts/` repo.

> Sistem ini untuk riset/edukasi, **bukan alat diagnosis medis**.
