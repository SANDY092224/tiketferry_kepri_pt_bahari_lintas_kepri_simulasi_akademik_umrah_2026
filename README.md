# TiketFerry Kepri — Prototipe Simulasi MPPL 2026

> **Perancangan dan Pengembangan Aplikasi Mobile Informasi Jadwal dan Pemesanan Tiket Kapal Ferry Antarpulau di Kepulauan Riau**

Prototipe antarmuka web interaktif berbasis **PMBOK Edisi ke-6** untuk mata kuliah **Manajemen Proyek Piranti Lunak (MPPL)**, Program Studi Teknik Informatika, **Universitas Maritim Raja Ali Haji (UMRAH)**, Tanjungpinang.

---

## Live Demo

* **GitHub Pages:** `https://USERNAME_TUAN.github.io/tiketferry-kepri/`
* **Video Presentasi Simulasi:** `[Tempel tautan YouTube / Google Drive]`
* **Laporan & Slide:** `[Opsional: tempel tautan folder Google Drive]`

*(File ini berjalan penuh di browser tanpa server, database, atau koneksi backend.)*

---

## Tentang Proyek

Proyek ini menyimulasikan perencanaan pembangunan aplikasi jadwal dan pemesanan tiket ferry antarpulau untuk rute awal **Tanjungpinang – Batam** bagi klien fiktif **PT Bahari Lintas Kepri**. Fokus utama penugasan adalah kualitas perencanaan manajemen proyek (ruang lingkup, jadwal, biaya, mutu, risiko, komunikasi, pengadaan, stakeholder, dan integrasi), sementara prototipe ini berfungsi sebagai **alat bantu visualisasi** untuk simulasi presentasi kepada klien/sponsor.

### Ringkasan Rencana Proyek (PMBOK)
| Parameter | Keterangan |
| :--- | :--- |
| **Kerangka Kerja** | PMBOK Guide Edisi ke-6 (10 Knowledge Areas) |
| **Klien / Sponsor** | PT Bahari Lintas Kepri (fiktif) — Direktur Operasional |
| **Jadwal Proyek** | 4 Januari – 23 April 2027 (16 minggu) |
| **Estimasi Anggaran** | Rp107.470.000 (TK Rp85.000.000 + Non-TK Rp12.700.000 + Kontingensi 10% Rp9.770.000) |
| **Tim Pelaksana (Rencana)** | 7 orang (1 PM, 1 BA, 1 UI/UX, 2 Mobile Flutter, 1 Backend, 1 QA) |

### Ruang Lingkup v1
* **Termasuk (*In-Scope*):** registrasi & login, pencarian jadwal, status keberangkatan, pemesanan, data penumpang, pembayaran digital, e-tiket QR, riwayat pesanan, notifikasi, serta panel admin (jadwal, kuota kursi, scan tiket, dan laporan penjualan).
* **Tidak Termasuk (*Out-of-Scope*):** pelacakan kapal *real-time*, pemilihan nomor kursi, rute internasional, integrasi sistem imigrasi, dan *refund* otomatis.

---

## Fitur Prototipe (`index.html`)

Prototipe dibangun dalam **satu file HTML mandiri** (HTML, CSS, dan JavaScript murni tanpa CDN/framework eksternal) dengan tiga mode tampilan:

1. **Aplikasi Penumpang:** pencarian rute Tanjungpinang (Sri Bintan Pura) ↔ Batam (Telaga Punggur), filter status, pemesanan dengan penguncian kuota sementara 15 menit, validasi NIK/Paspor, simulasi pembayaran (QRIS / VA / E-Wallet), e-tiket QR Code (*offline-ready* & unduh PNG), notifikasi, dan profil demo.
2. **Panel Admin Operator:** dasbor ringkasan, kelola jadwal & kuota, pemindai tiket QR (termasuk skenario demo valid / duplikat / belum lunas), manifes penumpang (*masking* NIK & ekspor CSV), serta laporan penjualan (ekspor CSV & cetak).
3. **Ringkasan Proyek PMBOK:** tampilan terintegrasi untuk *Project Charter*, matriks ruang lingkup, *Gantt Chart* 16 minggu beserta Jalur Kritis, rincian anggaran, *risk register*, dan profil tim perencana.

---

## Cara Menjalankan Secara Lokal

1. Unduh file `index.html` atau lakukan *clone* repositori ini:
   ```bash
   git clone [https://github.com/USERNAME_TUAN/tiketferry-kepri.git](https://github.com/USERNAME_TUAN/tiketferry-kepri.git)
