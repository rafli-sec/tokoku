# 🎯 MASTER PLAN: Sistem Informasi Inventory, Keuangan, dan Notifikasi Utang

## 1. DESKRIPSI SISTEM
Sistem ini adalah aplikasi berbasis web yang digunakan untuk mengelola operasional toko secara terintegrasi, meliputi:
- Manajemen inventory (barang & stok)
- Transaksi penjualan (tunai & utang)
- Pencatatan keuangan (kas masuk & keluar)
- Manajemen utang pelanggan
- Notifikasi pengingat utang otomatis via WhatsApp

**Pendekatan Pengembangan**: `Backend-first`. Seluruh logika bisnis (database, relasi, transaksi, perhitungan, API/Services) akan dibangun dan diuji terlebih dahulu menggunakan fitur-fitur internal Laravel (Tinker/Tests) sebelum UI/Frontend dikembangkan.

## ⚙️ 2. TECH STACK (FIXED)
- **Backend**: Laravel 12
- **Frontend**: React + TypeScript + Inertia.js
- **Database**: MySQL
- **Styling**: Tailwind CSS
- **WhatsApp API**: HTTP API (Fonnte)

## 👤 3. ROLE & AKSES
- **Admin**: Akses penuh ke semua fitur, modul, dan laporan.
- **Kasir**: 
  - Hanya dapat melakukan: Transaksi Penjualan, Input Pembayaran Utang, dan melihat Daftar Barang/Pelanggan dasar.
  - ❌ Tidak bisa: Kelola kas manual, lihat laporan keuangan, kelola master data (hapus barang/edit harga master).

## 🧱 4. STRUKTUR DATABASE (FINAL & DETAIL)
Berikut adalah struktur tabel yang akan diimplementasikan beserta kolom utamanya:
1. `users` (id, name, email, password, role:enum[admin,kasir])
2. `pelanggan` (id, nama, no_wa, alamat)
3. `barang` (id, nama_barang, satuan, stok, harga_beli, harga_jual)
4. `log_stok` (id, id_barang, tipe:enum[masuk,keluar], jumlah, keterangan, created_by)
5. `transaksi_penjualan` (id, id_pelanggan:nullable, tipe_transaksi:enum[tunai,utang], total_harga, tgl_transaksi, created_by)
6. `detail_penjualan` (id, id_transaksi, id_barang, jumlah, harga, subtotal)
7. `utang` (id, id_pelanggan, created_by, keterangan, total_utang, sisa_utang, tgl_transaksi, tgl_jatuh_tempo, status:enum[belum_lunas,lunas,jatuh_tempo])
8. `riwayat_pembayaran` (id, id_utang, jumlah_bayar, tgl_bayar, bukti_foto:nullable, catatan)
9. `kas_toko` (id, tipe:enum[masuk,keluar], kategori, jumlah, keterangan, tgl_transaksi, referensi_type:nullable, referensi_id:nullable, created_by)
10. `log_whatsapp` (id, id_utang, no_tujuan, tipe_pesan, status:enum[pending,sent,failed], waktu_kirim, response)

## ⚠️ 5. RULE SISTEM (BUSINESS LOGIC WAJIB)
- **RULE 1 — Pelanggan**: Data pelanggan bersifat opsional untuk transaksi tunai, tetapi **WAJIB** diisi untuk transaksi utang.
- **RULE 2 — Stok & Mutasi**: Stok di tabel `barang` tidak boleh diubah langsung secara manual. Semua perubahan (penjualan, retur, restock) harus melalui tabel `log_stok` yang akan memicu update stok barang. Stok tidak boleh < 0.
- **RULE 3 — Keuangan Terpusat**: Semua arus uang masuk/keluar **harus** tercatat di tabel `kas_toko`.
- **RULE 4 — Kas Polymorphic**: Tabel `kas_toko` tidak memiliki strict foreign key. Gunakan *Polymorphic Relations* atau kolom `referensi_type` (cth: 'Penjualan', 'Pembayaran Utang') dan `referensi_id` untuk melacak sumber dana.
- **RULE 5 — Validasi Ketat**: Sisa utang tidak boleh negatif. Pembayaran yang melebihi sisa utang harus ditolak.

## 🔄 6. CORE FLOW SISTEM

### 🛒 A. TRANSAKSI TUNAI
1. Simpan ke `transaksi_penjualan` (id_pelanggan = null).
2. Simpan item ke `detail_penjualan`.
3. Hitung total, kurangi stok barang, dan catat ke `log_stok` (keluar).
4. Catat pemasukan ke `kas_toko` (masuk).

### 💳 B. TRANSAKSI UTANG
1. Validasi: Pelanggan WAJIB dipilih.
2. Simpan ke `transaksi_penjualan` (tipe = utang).
3. Simpan tagihan ke tabel `utang` (status = belum_lunas).
4. Kurangi stok barang & catat ke `log_stok` (keluar).
5. *(Kas toko tidak bertambah karena uang belum diterima).*

### 💰 C. PEMBAYARAN UTANG
1. Validasi sisa utang.
2. Simpan ke `riwayat_pembayaran`.
3. Update `sisa_utang` di tabel `utang`.
4. Catat pemasukan ke `kas_toko` (masuk).
5. Jika `sisa_utang` == 0, update status utang menjadi `lunas`.

### 🔔 D. NOTIFIKASI WA (OTOMATIS)
- **Cron Job Harian Laravel (`schedule:run`)**:
  - Filter tabel `utang` di mana status `!= lunas` AND `(tgl_jatuh_tempo - hari_ini == 7)`.
  - Jika ada: Panggil API Fonnte untuk kirim pesan WA.
  - Catat hasil pengiriman (sukses/gagal) ke tabel `log_whatsapp`.

## 🚀 7. IMPLEMENTATION PLAN (STEP BY STEP)

- **PHASE 1 — SETUP BACKEND**: Install Laravel 12, Setup DB config, Install Breeze (React/Inertia), Setup Role Middleware.
- **PHASE 2 — DATABASE**: Buat semua migration sesuai struktur poin 4, jalankan `migrate`, buat Factory/Seeder dummy.
- **PHASE 3 — MODEL & RELASI**: Buat Eloquent Model, definisikan relasi (`belongsTo`, `hasMany`), dan siapkan aksesors jika perlu.
- **PHASE 4 — INVENTORY (Backend)**: Buat Controller/Service/Action untuk CRUD Barang dan logic otomatisasi `log_stok`.
- **PHASE 5 — TRANSAKSI (Backend)**: Buat `DB::transaction()` untuk meng-handle simpan Penjualan + potong stok + tambah Kas Tunai/Catat Utang.
- **PHASE 6 — UTANG & PEMBAYARAN (Backend)**: Buat logic CRUD utang dan logic pembayaran (update sisa utang & trigger penambahan kas).
- **PHASE 7 — NOTIFIKASI (Backend)**: Buat `Console Command` untuk Cron Job jatuh tempo utang, integrasi dengan HTTP Client Fonnte, simpan ke log.
- **PHASE 8 — FRONTEND (React)**: Setelah backend tervalidasi kuat, bangun UI (Dashboard, POS Kasir, Data Master) menggunakan React & Tailwind.

## 🧠 8. BACKEND STRATEGY (PENTING)
Gunakan fitur `DB::transaction()` untuk setiap operasi kompleks (Transaksi Penjualan, Pembayaran Utang) agar jika terjadi *error* di tengah jalan (misal stok gagal update), uang kas tidak terlanjur tercatat (*rollback* otomatis).

```php
DB::transaction(function () {
    // 1. Insert Transaksi
    // 2. Insert Detail
    // 3. Update Stok via Log Stok
    // 4. Insert Kas
});
```

## 🧪 9. TESTING PLAN
- **TEST 1 — Tunai**: ✔ Transaksi masuk, ✔ Stok berkurang, ✔ Kas bertambah sesuai total.
- **TEST 2 — Utang**: ✔ Transaksi masuk, ✔ Data Utang tercatat, ✔ Stok berkurang, ✔ Kas **tidak** bertambah.
- **TEST 3 — Bayar Utang**: ✔ Riwayat masuk, ✔ Sisa utang berkurang, ✔ Kas bertambah, ✔ Status Lunas jika sisa 0.
- **TEST 4 — Notifikasi**: ✔ Cron trigger tepat 7 hari sebelum jatuh tempo, ✔ API terkirim, ✔ Log tercatat.

## ⚠️ 10. HAL YANG HARUS DIHINDARI
- ❌ **Langsung buat frontend**: Jangan buat UI sebelum logic database & relasi fix.
- ❌ **Update stok manual**: Jangan pernah lakukan `$barang->update(['stok' => ...])` tanpa melalui Service/Action yang juga membuat `log_stok`.
- ❌ **Tidak pakai transaction DB**: Rawan data tidak konsisten (*orphan data*).

## 🎯 11. TARGET & KESIMPULAN
Backend harus kokoh: Semua logic berjalan konsisten, anti error, dan siap dihubungkan ke UI. Plan ini spesifik, tidak ambigu, dan siap untuk dieksekusi secara terstruktur tahap demi tahap.

## 📁 12. GIT VERSION CONTROL (WAJIB)
- **Komit Berkala**: Setiap menyelesaikan satu "Phase" atau satu fitur (misal: selesai buat migration, selesai auth), wajib dilakukan `git add`, `git commit`, dan `git push` ke repository.
- **Pesan Komit Jelas**: Gunakan pesan yang deskriptif (contoh: `feat: add migration for utang & kas`).
- Tujuan: Menghindari kehilangan kode dan memudahkan *rollback* jika terjadi kesalahan fatal.