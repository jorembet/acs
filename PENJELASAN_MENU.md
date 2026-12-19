# Penjelasan Menu Aplikasi ACS

Dokumen ini menjelaskan fungsi setiap menu dan submenu pada sidebar aplikasi **Authentication Centralization System (ACS)**. Ketersediaan menu bergantung pada peran pengguna (RBAC) dan konfigurasi fitur.

## Catatan Peran

- **Admin** melihat hampir seluruh menu, termasuk Administrasi dan Audit Log.
- **NOC** berfokus pada Monitoring & NOC, FreeRADIUS, Production, dan operasi jaringan.
- **Teknisi** mendapat menu yang lebih ringkas: Work Order & SPK (FSM) dan Absen Kerja.
- **Billing** berfokus pada Billing, Akuntansi, HRD, dan dokumen.
- **Mitra Admin / Reseller / Agent** melihat sidebar kemitraan: voucher, wallet, penjualan, referral, dan tema.
- **Readonly** hanya dapat melihat menu yang diizinkan.
- **Pelanggan** memakai portal pelanggan, bukan sidebar staf.

---

## 1. Overview

Dashboard ringkasan kondisi sistem: kesehatan API dan database, jumlah perangkat aktif, pelanggan, tagihan, alarm terbuka, serta pintasan ke modul yang sering dipakai. Untuk mitra/agent, menu ini berubah menjadi dashboard kemitraan dengan ringkasan penjualan, saldo, dan aktivitas.

---

## 2. ERP Terpadu

Pusat proses bisnis lintas divisi.

- **360° Command Center** — KPI keuangan dan operasional: MRR, ARPU, kas/bank, umur piutang, nilai aset, serapan anggaran, dan rekonsiliasi jurnal.
- **CRM & Pipeline Sales** — Mencatat prospek, survey, penawaran, konversi menjadi pelanggan, pembuatan work order/SPK, dan komisi sales.
- **e-Procurement & PO** — Master supplier, purchase order, approval berjenjang, penerimaan barang (GRN), dan jurnal persediaan otomatis.
- **Work Order (FSM)** — Pengelolaan pekerjaan lapangan: penugasan teknisi, status pekerjaan, checklist, GPS, pengukuran, foto, BAST, SLA, dan MTTR.
- **OPEX & Anggaran** — Pengajuan biaya operasional, kontrol pagu per divisi, persetujuan, dan jurnal pembayaran.
- **Kontrak SLA Korporat** — Evaluasi uptime bulanan dan perhitungan restitusi untuk pelanggan dedicated/korporat.
- **Aturan Bisnis ERP** — Parameter komisi sales internal, ambang approval PO, dan potongan PPh 21 payroll.

---

## 3. Monitoring & NOC

Pusat pemantauan jaringan dan operasi NOC 24/7.

- **Redaman Optik & Mass Outage** — Status optik ONU/OLT otomatis, deteksi gangguan massal PON/feeder, dan daftar perangkat bermasalah.
- **Perangkat Terpasang** — Daftar seluruh perangkat produksi: OLT, ONT, router, switch, AP, ODP, OTB, dan kabel beserta lokasi serta statusnya.
- **Session Auth Login** — Sesi PPPoE dan hotspot yang sedang aktif, termasuk informasi pengguna dan perangkat.
- **Log Auth RADIUS** — Riwayat autentikasi RADIUS (`radpostauth`) untuk menelusuri accept/reject.
- **Diagnostic & Sesi Zombie** — Uji ping/latency, pemindaian port, pembersihan sesi `radacct` yang nyangkut, dan auto-heal sinkronisasi.
- **Upstream BGP/IXP & Rasio** — Status link transit/peering, latensi gateway, kapasitas upstream, dan rasio oversubscription.
- **Maintenance & Broadcast WA** — Jadwal pemeliharaan, pengumuman gangguan, dan broadcast WhatsApp ke pelanggan terdampak.
- **Logbook Shift NOC 24/7** — Serah terima shift Pagi/Sore/Malam yang tersinkron dengan timeline kerja HRD.

---

## 4. Akuntansi & Stok

Modul keuangan dan gudang dengan pembukuan double-entry.

- **Mode Mudah (Terpandu)** — Alur langkah demi langkah untuk pengguna yang belum terbiasa dengan istilah akuntansi.
- **Pembelian & Stok** — Master SKU, pembelian peralatan, penambahan stok, HPP rata-rata, dan jurnal pembelian.
- **Penjualan** — Pencatatan penjualan barang/jasa beserta jurnal pendapatan.
- **Kartu Stok** — Audit trail mutasi stok: masuk pembelian, keluar produksi, kembali dari dismantle, dan write-off.
- **Jurnal Umum** — Semua jurnal otomatis dan input jurnal manual (debit = kredit).
- **Buku Besar & COA** — Bagan akun dan buku besar per akun.
- **Laporan Keuangan** — Laba rugi, neraca, neraca saldo, arus kas, dan perubahan ekuitas.
- **Perpajakan** — Pencatatan kewajiban pajak, termasuk PPh 21 dari payroll.
- **Aset & Penyusutan** — Aset tetap ISP dan mitra, penyusutan otomatis, nilai buku, ROI/BEP, dan mutasi aset.

---

## 5. Config Perangkat

Konfigurasi perangkat dan perencanaan jaringan.

- **Profile & Uplink OLT** — Profil OLT, uplink, dan parameter koneksi perangkat.
- **Pengaturan ONU (OMCI)** — Provisioning ONU: mode WAN, PPPoE, VLAN, IP, dan konfigurasi OMCI.
- **Planning IP Address** — Pool IP IPv4/IPv6 dan alokasi untuk PPPoE, hotspot, serta manajemen.
- **TR-069 / GenieACS** — Integrasi CWMP untuk melihat perangkat, mengganti SSID/password WiFi, refresh object, dan reboot ONT.
- **Router MikroTik** — Inventori, kredensial, dan pengelolaan router RouterOS.
- **HTTPS Domain Hotspot (Tunnel & VPN)** — Pengaturan domain HTTPS untuk halaman login hotspot.
- **Access Point Ruijie** — Inventori dan konfigurasi AP Ruijie Reyee.
- **Ubiquiti (airMAX / UniFi)** — Inventori dan konfigurasi perangkat Ubiquiti, termasuk opsi WPA2-Enterprise (RADIUS, EAP Identity/Password).

---

## 6. Production

Inventori perangkat yang sudah terpasang di jaringan produksi, berasal dari stok gudang.

- **OLT** — Optical Line Terminal yang aktif.
- **ONT** — Perangkat ONT/ONU pelanggan.
- **Router** — Router yang terpasang.
- **Switch** — Switch jaringan.
- **ODP** — Optical Distribution Point.
- **OTB** — Optical Termination Box.
- **Kabel** — Kabel backbone, dropwire, RJ45, dan jenis kabel lain.

Setiap pemasangan atau dismantle dapat membentuk jurnal akuntansi otomatis.

---

## 7. Pelanggan & Paket

- **Daftar Pelanggan** — Data pelanggan, kontak, alamat, perangkat, dan status layanan.
- **Tambah Pelanggan** — Form pendaftaran pelanggan baru.
- **Paket Internet** — Daftar paket, harga, kecepatan, dan pengaturan layanan.

---

## 8. Peta Pelanggan (GPS)

Peta lokasi pelanggan dan perangkat dengan koordinat GPS, berguna untuk perencanaan dan penanganan gangguan.

---

## 9. Topologi Jaringan

Visualisasi hubungan OLT, ODP, OTB, pelanggan, dan perangkat jaringan.

---

## 10. PPPoE & Billing

- **Langganan PPPoE** — Data langganan aktif, paket, dan kredensial PPPoE.
- **Invoice & Tagihan** — Invoice bulanan, status bayar, jatuh tempo, dan tindakan isolir.
- **Pembayaran** — Riwayat pembayaran, kanal pembayaran, dan rekonsiliasi.

---

## 11. Voucher Hotspot

- **Generate Voucher** — Membuat voucher hotspot sesuai produk.
- **Reseller & Top-Up Saldo** — Pengelolaan reseller dan saldo.
- **Pembukuan & Siklus** — Siklus akuntansi voucher: produksi, terjual, terpakai, dan kedaluwarsa.
- **Tercetak & radacct** — Voucher yang tercetak dan penggunaannya di sesi RADIUS.
- **Cetak & Export A4** — Cetak lembar A4 dan ekspor script/format, termasuk mode QR WiFi PEAP.
- **Template & QR Code** — Desain template voucher dan QR code (login hotspot atau WiFi WPA2-Enterprise/PEAP).

---

## 12. WhatsApp Bot

- **Koneksi & QR** — Status koneksi gateway WhatsApp lokal (`gpon-wa`), pairing QR, dan konfigurasi transport (chat API eksternal atau Meta Cloud API).
- **Bot Interaktif** — Aturan balasan otomatis dan alur percakapan pelanggan.
- **Kirim Pesan** — Kirim pesan manual dari dashboard.
- **Broadcast** — Kirim pengumuman ke banyak penerima.
- **Riwayat & Inbox** — Riwayat pesan dan daftar opt-out.

Setiap pesan keluar dari gateway menyertakan kode referensi `#REFF-XXXXXXXX`.

---

## 13. Tiket CS & Gangguan

Pengelolaan tiket pelanggan: keluhan, gangguan jaringan, prioritas, SLA, penugasan, dan status penyelesaian.

---

## 14. FreeRADIUS

- **Server & Sinkronisasi** — Server RADIUS, status, dan sinkronisasi konfigurasi.
- **Uji radtest & Accounting** — Pengujian autentikasi dan data accounting.
- **Login by MAC (MikroTik)** — Autentikasi perangkat berdasarkan MAC.
- **NAS Client (MikroTik/OLT)** — Daftar NAS dan shared secret.
- **Generator Script & Config** — Membuat script konfigurasi RADIUS untuk perangkat, termasuk referensi WiFi Enterprise/PEAP.

---

## 15. Laporan

Laporan operasional dan bisnis: pelanggan, penjualan, keuangan, jaringan, dan laporan lain yang tersedia sesuai peran.

---

## 16. HRD & SDM

- **Karyawan & Divisi** — Data karyawan, jabatan, dan akun login per divisi.
- **Absen Kerja** — Absensi harian karyawan.
- **Timeline Kerja** — Riwayat aktivitas kerja, termasuk sinkronisasi logbook NOC.
- **Payroll & Slip Gaji** — Perhitungan gaji, komisi, potongan, PPh 21, dan slip gaji.

---

## 17. Dokumen Pelanggan

- **SPK (Perintah Kerja)** — Surat perintah kerja untuk pemasangan/perbaikan.
- **Surat Jalan (DO Logistik)** — Pengeluaran material dari gudang ke teknisi/pelanggan.
- **BALAP (Lapangan)** — Berita acara hasil pekerjaan lapangan.
- **BAUT (Uji Terima)** — Berita acara uji terima.
- **BAST (Serah Terima)** — Berita acara serah terima; dapat mengaktifkan layanan pelanggan.

---

## 18. Alarm

Daftar alarm jaringan yang terbuka/tertutup, tingkat keparahan, kode alarm, pesan, dan tindakan pembersihan.

---

## 19. API Mitra / Vendor

Integrasi Custom API Hub: endpoint mitra/vendor, metode HTTP, variabel, token, dan pemetaan respons.

---

## 20. Administrasi

- **Branding & Tipografi** — Nama brand, subtitle, SSID voucher (termasuk QR PEAP), tema warna, font, ukuran font, lebar sidebar, ukuran font sidebar, dan jarak antar menu.
- **User & RBAC** — Manajemen pengguna, peran, dan hak akses.
- **Kapasitas & Skala ONU** — Kapasitas perangkat, target ONU, dan interval polling.
- **Pemisahan Server (Multi-IP)** — Konfigurasi topologi frontend/API/worker/database dan generator file deployment.
- **Payment Gateway & Otomatisasi** — Konfigurasi payment gateway, webhook, CoA/PoD, pengingat, dan poller MRTG.
- **Backup & Restore Database** — Backup, unduh, verifikasi, dan restore database.
- **Dummy Data (Uji Coba)** — Membuat/menghapus data uji coba untuk seluruh modul.
- **Flowchart & ERD Aplikasi** — Diagram arsitektur, alur, dan ERD database.
- **Readme** — Dokumentasi in-app: README, PRD, dan SECURITY.

---

## 21. Audit Log

Jejak audit perubahan penting: login, perubahan pengaturan, administrasi pengguna, dan aksi sensitif lain.

---

## 22. Tampilan & Tema (Khusus Mitra)

Pengaturan tema dan tampilan untuk pengguna mitra/reseller/agent.

---

## 23. Komunikasi Tim (E2EE)

Pesan internal tim dengan enkripsi end-to-end untuk koordinasi operasional.

---

## 24. Panduan & Help ERP

Dokumentasi bantuan sesuai peran: Panduan Agent, Reseller, Mitra Admin, SOP Teknisi, atau Panduan & Help ERP untuk staf internal.

---

## Footer Sidebar

- **Login** — Menampilkan username dan peran yang sedang aktif.
- **Keluar** — Logout dari sesi saat ini.
