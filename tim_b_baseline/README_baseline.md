# Tim B: Reproduksi Baseline GVAMP (Sistem Komunikasi Digital)

Status ringkas (3 Desember 2026): **baseline noise optik (16-ASK-0,2 dan 16-ASK-1) berhasil direproduksi dan cocok dengan hasil penulis.** Baseline noise elektrik dan rate-vs-iterasi **belum dijalankan oleh tim**. Bagian bertanda `[ISI]` harus diisi oleh anggota yang menjalankan.

## 1. Rujukan

- Paper: D. Plabst, M. Akrout, T. Prinz, A. Mezghani, and G. Kramer, "Information Rates of Approximate Message Passing for Bandlimited Direct-Detection Channels," IEEE Trans. Inf. Theory, 2026, doi: 10.1109/TIT.2026.3686091. Preprint: arXiv:2508.01438.
- Kode resmi: https://github.com/DPlabst/gvamp-sic-dd (lisensi MIT; file LICENSE tidak diubah).
- Repositori ini adalah fork dari repositori di atas. File asli (`helpers/`, `png/`, `results/r2/`) tidak boleh diubah.

## 2. Lingkungan

| Item | Nilai |
|---|---|
| Platform | Windows 64-bit (dari header file .mat hasil run: PCWIN64) |
| Versi MATLAB | 2023b (penulis menguji pada R2024b Update 5; skrip memakai blok `arguments`, sehingga butuh R2019b atau lebih baru, dan sintaks name=value butuh R2021a atau lebih baru) |
| Spesifikasi laptop  | Ram 8GB / CPU Amd Ryzen 5 5500 |

## 3. Cara menjalankan

1. Buka MATLAB dan arahkan Current Folder ke **folder utama repositori** (tempat `gvamp.m` berada). `gvamp.m` menambahkan path dengan alamat relatif (`helpers/vamp/`, `helpers/comm`, dst.), jadi skrip harus dijalankan dari folder utama.
2. Pastikan folder `results/r2/` ada, karena hasil ditulis ke sana.
3. Jalankan skrip: `ex1a_prePD_noise` (sweep SNR, noise optik), `ex1a_prePD_noise_iter` (rate vs iterasi), atau varian `ex1b_*` (noise elektrik).
4. Hasil disimpan sebagai `.txt` dan `.mat` di `results/r2/`.

## 4. Percobaan yang dijalankan

| No | Skrip | Parameter | Hasil disimpan (waktu di header .mat) | Dijalankan oleh Allam | Status |
|---|---|---|---|---|---|
| 1 | `ex1a_prePD_noise.m`, 16-ASK-0.2 | Sama dengan skrip asli: M=16, S=4, n=2048, Nb=16, Ptx=-16:2:30, it=250, L=4 km, Rs=300 GBd | 2 Des 2026 17:08 (Windows) | [ISI] | Selesai |
| 2 | `ex1a_prePD_noise.m`, 16-ASK-1 | Sama seperti di atas | 2 Des 2026 21:53 (Windows) | - | Selesai |
| 3 | `ex1b_postPD_noise.m` (elektrik) | - | Belum ada hasil tim | - | Belum dijalankan |
| 4 | `ex1a_prePD_noise_iter.m`, `ex1b_postPD_noise_iter.m` | - | Belum ada hasil tim | - | Belum dijalankan |

Waktu eksekusi: 15.34 WIB . Catatan: selisih waktu simpan antara run 1 dan 2 adalah sekitar 4 jam 45 menit. Jika keduanya dijalankan berurutan dalam satu sesi, itu perkiraan durasi satu sweep penuh (5-8 jam).

## 5. Perbandingan dengan hasil rujukan penulis

| Uji | Hasil | Rujukan | Cocok? |
|---|---|---|---|
| File `.txt` optik tim vs `results/r2` penulis (SNR, IqYX, IqYXs_1, IqYXs_4, EXIT, SER, kedua modulasi) | Selisih maksimum 0 pada semua kolom yang dibandingkan | Identik | Ya |
| File `.mat` optik tim vs penulis (32 variabel numerik) | Selisih maksimum sekitar 2,2e-10 | Identik hingga ketelitian numerik | Ya |
| Gain o = 0,2 terhadap o = 1, noise optik | 5,62 dB pada rate 3,55 bpcu (5,50 dB pada 3,0 bpcu; 4,95 dB pada 2,0 bpcu) | sekitar 5,6 dB | Ya |
| Gap 16-ASK-0,2 ke kapasitas koheren real, noise optik | 0,43 sampai 0,50 bpcu pada SNR sumbu plot 12 sampai 24 dB | sekitar 0,4 bpcu | Mendekati (lihat catatan 1) |
| Gain o = 0,2 terhadap o = 1, noise elektrik | 2,68 dB pada rate 3,55 bpcu | sekitar 2,7 dB | Dihitung dari **file penulis**, belum dijalankan tim |
| Rate vs iterasi (kurva traces) | Belum ada hasil tim | Gambar `png/*_traces.png` | Belum diuji |

Alasan hasil identik: skrip memakai seed tetap (`rng(rb + 123456)` per blok), sehingga run yang sama menghasilkan angka yang sama.

## 6. Catatan dan perbedaan dengan paper

1. Kolom SNR di file `.txt` untuk noise optik **berbeda sekitar 6 dB** dari sumbu SNR di gambar `png/prePD_noise-16-ASK-o_rates.png` (mis. rate 3,53 bpcu ada di SNR 18 dB di `.txt` dan 24 dB di gambar). Selisih ini saya perkirakan dari pencocokan angka dengan gambar, bukan dari kode (skrip pembuat gambar tidak ada di repositori). Perhitungan gap ke kapasitas di atas memakai pergeseran 6,02 dB. Untuk noise elektrik tidak ada pergeseran. Sebelum dipakai di paper, tentukan definisi SNR yang dipakai dan tulis di bagian System Model.
2. Skrip contoh memakai 16 blok dan M = 16, sedangkan paper memakai 128 blok dan M hingga 64 pada beberapa gambar.
3. Pada file penulis untuk noise elektrik o = 1, titik SNR 17 dB di `.txt` memiliki rate 3,9375 bpcu (turun dari 4,0). Penyebabnya satu dari 16 blok pada stage 4 tidak konvergen (rate stage 4 = 3,75 = 4 x 15/16). Paper juga menyebut GVAMP tidak selalu konvergen pada semua frame.
4. Lima gambar di folder `png/` identik byte-per-byte dengan gambar milik penulis. Itu bukan hasil tim, jadi jangan dipakai sebagai kurva di paper. Buat kurva sendiri dari file `.mat` atau `.txt` hasil tim.

## 7. Masalah dan solusi

| Masalah | Penyebab | Solusi |
|---|---|---|
| Error di baris pemanggilan `gvamp(` | dikarenaka versi matlab yang tidak mengandung beberapa Add on | kami mengganti matlabnya dari version 2025b ke 2023b |
| Hasil lama tertimpa | `overwrite_flag = 1` di `gvamp.m` | Cadangkan `results/r2` sebelum menjalankan |
| File `.txt` hasil Windows memakai CRLF | Perilaku Windows | Tidak memengaruhi angka |

## 8. Serah-terima ke Tim C dan D

Parameter yang tersedia di `gvamp.m` (dibaca dari kode) dan relevan untuk modifikasi:

- `P` (precoder): `cO` (circulant ortogonal real, default skrip), `cU` (unitary kompleks), `cDC` (dispersi kromatik, kompleks), `cDR` (dispersi kromatik simetri Hermitian, real), `_` (tanpa precoder).
- `m` (modulasi): `M-ASK-o` atau `M-MB-o-nu` (shaping Maxwell-Boltzmann).
- `outdencfg = {[a, b], 'SPA'}`: skala variansi noise optik dan elektrik yang dipakai output denoiser (untuk skenario mismatch). Nilai `[0, 0]` dipakai di skrip asli.
- `annealcfg = {[100, 1], [0.36, 0.19, 1], [0]}`: annealing dimatikan setelah `round(100) * exp(-1 * (stage - 1))` iterasi, yaitu 100; 36,8; 13,5; 5,0 untuk stage 1 sampai 4.
- `dampcfgStepW = [3, 3, 1]`: jendela damping bernilai 3 pada semua stage dengan konfigurasi ini.
- `Nr`: jumlah percobaan ulang per blok (dipilih berdasarkan biaya APP terendah). Skrip asli memakai `Nr = 1`.
- `n`, `Nb`, `S`, `it` (maks 250), `alp`, `L`, `Rs`, `nu`, `Ptx`. Toleransi berhenti `vamptol = 1e-6` ditulis langsung di `gvamp.m`.

Status baseline untuk Tim C: **noise optik siap dipakai sebagai pembanding.** Noise elektrik dan rate-vs-iterasi perlu dijalankan dulu jika novelty memakainya.

## 9. Anggota Tim B

Tobagus, Allam, Kenza, Fadil, Egista. Kontribusi masing-masing:

- **Allam**: menjalankan kode di MATLAB (sweep SNR noise optik untuk 16-ASK-0,2 dan 16-ASK-1) dan menyimpan hasilnya.
- **Tobagus**: mengatur repositori GitHub (fork, struktur folder `tim_b_baseline`, unggah hasil, dan akses anggota).
- **Kenza**: Mempelajari repositori dan skrip, lalu menyusun penjelasan parameternya.
- **Fadil**: Menulis dan melengkapi README_baseline.md dan log percobaan.
- **Egista**: Membantu menyelesaikan error saat menjalankan kode dan menyiapkan serah-terima ke Tim C dan D.
