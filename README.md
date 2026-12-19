# ACS ISP Management Platform

**Authentication Centralization System (ACS)** adalah platform operasi ISP terpadu untuk manajemen jaringan, autentikasi, pelanggan, billing, ERP, akuntansi, HRD, dan operasi NOC.

![Tampilan aplikasi ACS](Screenshot.png)

## Rilis Binary

Artefak hasil compile tersedia di branch [`release`](/jorembet/acs/tree/release):

| File | Fungsi |
| --- | --- |
| `gpon-api` | API Rust/Axum + frontend React embedded, listen di port `8080` |
| `gpon-worker` | Worker latar: polling OLT/MikroTik, monitoring, billing otomatis, SLA, alarm, MRTG/NetFlow |
| `gpon-migrate` | Menjalankan migrasi skema database |
| `gpon-admin` | Utilitas administrasi CLI |
| `gpon-wa` | Gateway WhatsApp Rust (`whatsapp-rust`) + bot interaktif, port `3001` |
| `SHA256SUMS` | Checksum SHA-256 untuk verifikasi integritas |

Verifikasi:

```bash
sha256sum -c SHA256SUMS
```

## Fitur Aplikasi

### Jaringan & Perangkat

- Inventori OLT, ONT/ONU, router MikroTik, switch, Ruijie AP, ODP, OTB, dan kabel.
- Provisioning PPPoE, hotspot, VLAN, IP pool, OMCI, dan TR-069/GenieACS.
- Deploy perangkat dari stok gudang ke produksi, dismantle, dan write-off dengan jurnal otomatis.
- Monitoring redaman optik, sesi PPPoE/hotspot, alarm, SNMP trap, NetFlow/IPFIX, dan MRTG.
- Generator konfigurasi ZTE, VSOL, C-Data, MikroTik RouterOS, dan Ruijie Reyee.

### WiFi Enterprise (WPA2-Enterprise)

- FreeRADIUS PEAP-MSCHAPv2 untuk autentikasi WiFi WPA2-Enterprise.
- QR voucher mode WiFi PEAP (`WIFI:T:WPA2-EAP;S:<ssid>;E:PEAP;PH2:MSCHAPV2;I:<identity>;P:<password>;;`).
- Generator AP enterprise untuk Ubiquiti dan contoh konfigurasi MikroTik.
- SSID voucher dapat diatur dari menu Branding & Tipografi.

### Autentikasi & Pelanggan

- Manajemen pelanggan, paket internet, langganan PPPoE, dan perangkat pelanggan.
- Integrasi FreeRADIUS: `radcheck`, `radreply`, `radacct`, `radpostauth`, `radius_servers`, dan NAS client.
- Portal pelanggan, pendaftaran publik, survey publik, serta dokumen digital.
- Pengukuran kualitas jaringan dari RouterOS dan pemantauan trafik.

### Billing, Voucher & Mitra

- Invoice, pembayaran, jatuh tempo, suspensi, dan isolir.
- Produk voucher hotspot, serial, template cetak, akuntansi voucher, dan API mitra.
- Wallet mitra/reseller, top-up, komisi bertingkat, referral, dan laporan penjualan.
- Integrasi payment gateway dan webhook bertanda tangan HMAC.

### ERP, Akuntansi & HRD

- CRM & pipeline sales, procurement multi-level approval, work order/FSM, OPEX, SLA, dan aset.
- Stok gudang, kartu stok, jurnal double-entry, buku besar, aset tetap, penyusutan, dan laporan keuangan.
- HRD: karyawan, absensi, timeline kerja, payroll, PPh 21, dan dokumen HR.
- Workspace multi-divisi: Sales, Gudang, Teknisi, NOC, Keuangan, CS, HRD, dan Admin.

### NOC & Operasional

- Monitoring perangkat, alarm, sesi zombie, diagnostik live, dan korelasi insiden.
- Upstream BGP/IXP, kapasitas, dan rasio oversubscription.
- Tiket gangguan, SLA, broadcast WhatsApp, dan logbook shift NOC.
- Work order lapangan dengan GPS check-in, checklist, foto, pengukuran optik, dan BAST digital.

### WhatsApp Gateway & Bot

- Gateway WhatsApp Rust (`gpon-wa`) berbasis `whatsapp-rust`, pairing QR, dan sesi persisten di SQLite.
- Bot interaktif: `MENU`, cek tagihan, info paket/langganan, cara pembayaran, lapor gangguan, hubungi CS, status tiket, dan balasan lanjutan pada tiket aktif.
- Setiap pesan keluar menyertakan kode referensi `#REFF-XXXXXXXX`.
- `gpon-api` mem-proxy `/wa-api/*` ke gateway di port `3001`.
- Mendukung transport chat API eksternal atau Meta Cloud API sesuai konfigurasi.

### Dokumen & Administrasi

- Rantai dokumen SPK → DO → BALAP → BAUT → BAST dan cetak PDF.
- RBAC multi-user, audit log, MFA/TOTP, branding, tema, tipografi, dan ukuran sidebar.
- Kapasitas & skala ONU, pemisahan server/multi-IP, payment gateway, backup/restore, dan dummy data.
- Menu dokumentasi in-app: README, PRD, dan SECURITY.
- Komunikasi tim terenkripsi (E2EE).

## Arsitektur Runtime

- `gpon-api` menyajikan API dan frontend sekaligus di port `8080`.
- `gpon-worker` berjalan sebagai proses terpisah untuk pekerjaan latar.
- `gpon-wa` berjalan di port `3001` sebagai gateway WhatsApp Rust; `gpon-api` mem-proxy `/wa-api/*`.
- MariaDB menyimpan data utama dan tabel FreeRADIUS.
- FreeRADIUS menangani autentikasi PPPoE/hotspot.
- Cloudflare Tunnel (opsional) meneruskan akses publik ke `localhost:8080`.

## Kebutuhan Sistem

- Linux x86_64 dengan glibc 2.39 atau lebih baru.
- MariaDB/MySQL.
- FreeRADIUS untuk autentikasi PPPoE/hotspot.
- MikroTik/OLT/ONU sesuai integrasi yang dipakai.
- Cloudflare Tunnel opsional untuk akses publik.

## Dokumentasi

- [`PENJELASAN_MENU.md`](PENJELASAN_MENU.md) — penjelasan setiap menu dan submenu aplikasi.
- Branch [`release`](/jorembet/acs/tree/release) — binary hasil compile dan checksum.

## Catatan

- Binary dibangun dari source ACS versi `0.2.0`.
- Frontend web sudah tertanam di dalam `gpon-api`.
- Untuk perubahan UI, binary `gpon-api` harus di-rebuild.
- Simpan backup database dan konfigurasi sebelum upgrade.
