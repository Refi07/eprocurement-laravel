# Sistem Informasi E-Procurement — PT Nusantara Jaya

Aplikasi web pengelolaan pengadaan barang dan jasa perusahaan berbasis **Procure-to-Pay (P2P)** secara *end-to-end*. Sistem ini mendigitalisasi alur pengajuan pembelian, persetujuan berjenjang, tender vendor, penerimaan barang, hingga verifikasi tagihan secara transparan dan terintegrasi.

---

## Fitur Utama

1. **Autentikasi & Manajemen Role**
   - Hak akses terpisah untuk *Staff/Requester*, *Manager/Approver*, *Procurement Officer*, dan *Vendor*.
2. **Data Master Terpusat**
   - Pengelolaan data Barang/Item (kode, satuan, harga estimasi), Data Departemen, dan Data Vendor.
3. **Purchase Requisition (PR) & Tiered Approval**
   - Pengajuan kebutuhan barang oleh departemen dengan persetujuan berjenjang otomatis berdasarkan nominal anggaran (*Approval Level 1* untuk nilai <= Rp 50.000.000 dan *Approval Level 2* untuk nilai > Rp 50.000.000).
4. **Request for Quotation (RFQ) & Vendor Bidding**
   - Pembuatan paket tender berdasarkan PR yang disetujui serta pengajuan penawaran harga (*Quotation*) oleh vendor.
5. **Purchase Order (PO) & Goods Receipt (GR)**
   - Penerbitan dokumen PO resmi kepada vendor pemenang dan pencatatan penerimaan barang di gudang.
6. **Invoice & 3-Way Matching**
   - Verifikasi otomatis kesesuaian data antara *Purchase Order (PO)*, *Goods Receipt (GR)*, dan *Invoice* sebelum proses pembayaran.

---

## Teknologi yang Digunakan

- **Backend:** PHP 8.2, Laravel 11
- **Frontend:** Blade Templates, Tailwind CSS, Alpine.js
- **Database:** MySQL
- **Tools & Environment:** Git, GitHub, Laragon, Composer

---

## Cara Instalasi & Menjalankan Aplikasi

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/Refi07/eprocurement-laravel.git](https://github.com/Refi07/eprocurement-laravel.git)
   cd eprocurement-laravel