# VPN-Site-to-Site-Mikrotik
Projek akhir semester 1 kelas 11-TJKT, mata pelajaran Mikrotik.

# <p align="center"><img src="logo-vpn-project.png" alt="VPN Site-to-Site Project Logo" width="100"></p>

<h1 align="center">🛡️ Proyek Simulasi VPN Site-to-Site (HQ ↔ Branch) 🌐</h1>

<p align="center">
  <img src="https://img.shields.io/badge/status-Simulasi-blue?style=for-the-badge" alt="Status Proyek">
  <img src="https://img.shields.io/badge/platform-GNS3-orange?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/router-MikroTik_CHR-brightgreen?style=for-the-badge" alt="Router">
  <img src="https://img.shields.io/badge/protocol-WireGuard-lightgrey?style=for-the-badge" alt="Protocol">
</p>

---

## 📖 Deskripsi Proyek

Selamat datang di repositori proyek simulasi **VPN Site-to-Site** yang menghubungkan jaringan **Kantor Pusat (`R-HQ`)** dan **Kantor Cabang (`R-Branch`)**. Proyek ini dibangun di atas platform **GNS3** menggunakan **MikroTik CHR (RouterOS v7)** dengan protokol **WireGuard** untuk menciptakan tunnel komunikasi yang aman, terenkripsi, dan berkinerja tinggi melalui jaringan WAN/internet simulasi.

Proyek ini sangat cocok untuk media pembelajaran jaringan, persiapan ujian sertifikasi (seperti MTCNA/MTCRE), atau uji coba (PoC) konfigurasi VPN sebelum diimplementasikan di lingkungan produksi asli.

---

## 🛠️ Spesifikasi & Perangkat

<p align="center"><img src="wireguard-logo.png" alt="WireGuard Logo" width="80"></p>

Proyek ini menggunakan kombinasi perangkat keras (simulasi) dan perangkat lunak berikut:

| Komponen | Teknologi / Perangkat | Deskripsi |
| :--- | :--- | :--- |
| **Emulator** | **GNS3** | Platform simulasi jaringan utama. |
| **Router** | **MikroTik CHR v7.x** | RouterOS v7 dipilih karena dukungan WireGuard bawaan yang mudah. |
| **Protokol VPN** | **WireGuard** | Protokol VPN modern yang cepat, aman, dan efisien. |
| **Jalur WAN** | **1x Cloud Node** | Menyimulasikan koneksi internet publik. `eth0` untuk R-HQ, `eth1` untuk R-Branch. |
| **Klien LAN** | **VPCS / Linux Node** | Perangkat klien untuk pengujian konektivitas dari dalam jaringan. |
| **Manajemen** | **Winbox & PuTTY** | Tools untuk konfigurasi jarak jauh ke router. |

---

## 🗺️ Diagram Topologi Jaringan

Berikut adalah representasi visual dari topologi yang dibangun dalam GNS3:

<p align="center"><img src="topologi-vpn-gns3.png" alt="Diagram Topologi VPN Site to Site Berwarna di GNS3" width="800"></p>

> **Catatan:** Diagram ini menunjukkan bagaimana semua komponen terhubung, termasuk alamat IP segmen LAN, WAN, dan Tunnel WireGuard.

---

## 📍 Rencana Alamat IP (IP Addressing Plan)

Konfigurasi alamat IP diatur sebagai berikut:

| **Segmen Jaringan** | **Perangkat / Interface** | **Alamat IP / Subnet** | **Keterangan / Gateway** |
| :--- | :--- | :--- | :--- |
| 🏙️ **LAN Kantor Pusat** | `R-HQ` (`ether2`) | `192.168.10.1/24` | Gateway LAN HQ |
| | `PC-HQ` | `192.168.10.10/24` | Gateway: `192.168.10.1` |
| ☁️ **WAN / Internet HQ** | `R-HQ` (`ether1`) → Cloud `eth0` | `203.0.113.1/24` | IP Publik Statis HQ (simulasi) |
| 🏢 **LAN Kantor Cabang** | `R-Branch` (`ether2`) | `192.168.20.1/24` | Gateway LAN Branch |
| | `PC-Branch` | `192.168.20.10/24` | Gateway: `192.168.20.1` |
| ☁️ **WAN / Internet Branch** | `R-Branch` (`ether1`) → Cloud `eth1` | `198.51.100.1/24` | IP Publik Statis Branch (simulasi) |
| 🔒 **Tunnel VPN WireGuard**| `R-HQ` (`wg-hq`) | `10.10.10.1/30` | Endpoint Tunnel sisi HQ |
| | `R-Branch` (`wg-branch`) | `10.10.10.2/30` | Endpoint Tunnel sisi Branch |

---

## 🚀 Langkah-langkah Konfigurasi Utama

Proyek ini mengikuti alur konfigurasi standar untuk VPN Site-to-Site MikroTik. Detail perintah lengkap dapat ditemukan di folder `configs/`.

### 1️⃣ Persiapan Awal (Basics)
Di kedua router, konfigurasikan IP di interface WAN (`ether1`) dan LAN (`ether2`), serta tambahkan *default route* (`0.0.0.0/0`) ke gateway ISP simulasi agar kedua router bisa saling `ping` melalui IP publik.

### 2️⃣ Membuat Interface & Kunci WireGuard
Buat interface WireGuard baru di masing-masing router (`R-HQ` dan `R-Branch`). Setelah interface dibuat, router akan secara otomatis membuat pasangan kunci (**Public Key** & **Private Key**). Salin **Public Key** dari router lawan.

### 3️⃣ Mengatur IP Tunnel WireGuard
Pasang alamat IP tunnel sesuai rencana (HQ: `10.10.10.1/30`, Branch: `10.10.10.2/30`) pada interface WireGuard yang baru dibuat.

### 4️⃣ Mendaftarkan Peer (Pasangan)
Di tab **Peers**, daftarkan router lawan dengan informasi:
* **Interface:** Interface WireGuard lokal Anda.
* **Public Key:** Kunci Publik milik router LAWAN yang sudah disalin.
* **Endpoint:** IP Publik/WAN milik router LAWAN (HQ: `203.0.113.1`, Branch: `198.51.100.1`).
* **Endpoint Port:** `13231` (atau port yang dikonfigurasi).
* **Allowed Address:** Masukkan IP Tunnel lawan (`/32`) DAN segmen subnet LAN lawan (`/24`). Contoh di HQ: `10.10.10.2/32, 192.168.20.0/24`.

### 5️⃣ Menambahkan Rute Statis (Static Routing)
Agar trafik LAN bisa menyeberang ke LAN lawan, tambahkan rute statis:
* **Di `R-HQ`:** Tujuan `192.168.20.0/24` lewat gateway `10.10.10.2` (IP Tunnel Branch).
* **Di `R-Branch`:** Tujuan `192.168.10.0/24` lewat gateway `10.10.10.1` (IP Tunnel HQ).

---

## ✅ Pengujian konektivitas (Verifikasi)

Gunakan klien di masing-masing LAN untuk memverifikasi bahwa tunnel VPN bekerja:

**1. Cek Handshake di Winbox:** Buka menu `WireGuard` → tab `Peers` di salah satu router. Pastikan kolom `Last Handshake` terisi dengan waktu yang baru saja lewat dan nilai `Tx`/`Rx` bergerak.

**2. Ping Antar Klien LAN:** Dari terminal `PC-HQ` (`192.168.10.10`), jalankan perintah:
   ```text
   ping 192.168.20.10
