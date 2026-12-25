# VPN-Site-to-Site-Mikrotik
Projek akhir semester 1 kelas 11-TJKT, mata pelajaran Mikrotik.

# VPN Site-to-Site MikroTik (HQ ↔ Branch) di GNS3

Proyek simulasi jaringan **VPN Site-to-Site** antara router **Kantor Pusat (`R-HQ`)** dan **Kantor Cabang (`R-Branch`)** menggunakan **MikroTik CHR** di **GNS3**, dikonfigurasi melalui **Winbox** / konsol, dengan **WireGuard** sebagai jalur tunnel terenkripsi.

---

## Ringkasan Proyek

* **Tujuan:** Menghubungkan dua jaringan lokal (LAN) berbeda subnet (`192.168.10.0/24` di HQ dan `192.168.20.0/24` di Branch) secara aman melalui jalur WAN/internet simulasi menggunakan WireGuard tunnel (`10.10.10.0/30`).
* **Perangkat & Tools:**
  * GNS3
  * MikroTik Cloud Hosted Router (CHR) — disarankan RouterOS v7.x untuk dukungan WireGuard bawaan
  * Winbox dan/atau PuTTY/konsol terminal
  * Node klien (`VPCS` atau `Ubuntu`/Linux) dan 1 node `Cloud`

---

## Topologi Jaringan

* **Klien HQ (`PC-HQ`):** terhubung ke `R-HQ` (`ether2`)
* **Router HQ (`R-HQ`):** `ether1` ke `Cloud` (`eth0`), `ether2` ke `PC-HQ`
* **Cloud:** menyimulasikan jalur WAN/jaringan perantara (`eth0` untuk `R-HQ`, `eth1` untuk `R-Branch`)
* **Router Branch (`R-Branch`):** `ether1` ke `Cloud` (`eth1`), `ether2` ke `PC-Branch`
* **Klien Branch (`PC-Branch`):** terhubung ke `R-Branch` (`ether2`)
* **WireGuard Tunnel:** jalur terenkripsi antar `R-HQ` dan `R-Branch` (UDP port `13231`)

---

## Rencana Alamat IP

| Segmen | Perangkat / Interface | IP / Subnet | Keterangan |
| :--- | :--- | :--- | :--- |
| WAN HQ | `R-HQ` (`ether1`) | `203.0.113.1/24` | IP statis sisi WAN HQ (GW simulasi: `203.0.113.254`) |
| WAN Branch | `R-Branch` (`ether1`) | `198.51.100.1/24` | IP statis sisi WAN Branch (GW simulasi: `198.51.100.254`) |
| LAN HQ | `R-HQ` (`ether2`) | `192.168.10.1/24` | Gateway jaringan lokal HQ |
| Klien HQ | `PC-HQ` | `192.168.10.10/24` | Gateway: `192.168.10.1` |
| LAN Branch | `R-Branch` (`ether2`) | `192.168.20.1/24` | Gateway jaringan lokal Branch |
| Klien Branch | `PC-Branch` | `192.168.20.10/24` | Gateway: `192.168.20.1` |
| Tunnel HQ | `R-HQ` (`wg-hq`) | `10.10.10.1/30` | Endpoint tunnel sisi HQ |
| Tunnel Branch | `R-Branch` (`wg-branch`) | `10.10.10.2/30` | Endpoint tunnel sisi Branch |

---

## Langkah Konfigurasi

### 1. Konfigurasi IP Dasar & Route WAN
* **Di `R-HQ`:**
  * Pasang IP `203.0.113.1/24` di `ether1` dan `192.168.10.1/24` di `ether2` (`IP → Addresses`).
  * Tambahkan default route `0.0.0.0/0` dengan gateway `203.0.113.254` (`IP → Routes`).
* **Di `R-Branch`:**
  * Pasang IP `198.51.100.1/24` di `ether1` dan `192.168.20.1/24` di `ether2` (`IP → Addresses`).
  * Tambahkan default route `0.0.0.0/0` dengan gateway `198.51.100.254` (`IP → Routes`).

### 2. Membuat Interface & IP WireGuard
* **Di `R-HQ`:**
  * Buat interface WireGuard bernama `wg-hq` dengan `Listen Port` = `13231` (`WireGuard → Interfaces`), lalu salin **Public Key**-nya.
  * Pasang IP `10.10.10.1/30` pada `wg-hq`.
* **Di `R-Branch`:**
  * Buat interface WireGuard bernama `wg-branch` dengan `Listen Port` = `13231` (`WireGuard → Interfaces`), lalu salin **Public Key**-nya.
  * Pasang IP `10.10.10.2/30` pada `wg-branch`.

### 3. Mendaftarkan Peer
* **Peer di `R-HQ` (`wg-hq`):**
  * `Public Key`: Public Key milik `wg-branch`
  * `Endpoint Address`: `198.51.100.1`
  * `Endpoint Port`: `13231`
  * `Allowed Address`: `10.10.10.2/32, 192.168.20.0/24`
* **Peer di `R-Branch` (`wg-branch`):**
  * `Public Key`: Public Key milik `wg-hq`
  * `Endpoint Address`: `203.0.113.1`
  * `Endpoint Port`: `13231`
  * `Allowed Address`: `10.10.10.1/32, 192.168.10.0/24`

### 4. Static Route Antar LAN & Firewall/NAT
* **Static Route:**
  * `R-HQ`: `Dst. Address` = `192.168.20.0/24`, `Gateway` = `10.10.10.2`
  * `R-Branch`: `Dst. Address` = `192.168.10.0/24`, `Gateway` = `10.10.10.1`
* **Firewall & NAT:**
  * Jika menggunakan aturan *drop* di firewall, izinkan trafik UDP `13231` (`input`) serta trafik antar subnet LAN/WireGuard (`forward`).
  * Jika memakai `masquerade` untuk akses keluar, pastikan trafik menuju subnet LAN lawan tidak ikut ter-NAT secara keliru.

---

## Pengujian & Verifikasi

1. **Konektivitas WAN:** Uji `ping` antar router melalui IP WAN (`203.0.113.1` ↔ `198.51.100.1`).
2. **Status Tunnel WireGuard:** Cek tab **Peers** di menu `WireGuard`—pastikan muncul `Last Handshake` dan nilai `Tx`/`Rx` bergerak saat ada trafik.
3. **Konektivitas Antar Klien LAN:** Dari `PC-HQ` (`192.168.10.10`), jalankan:
   ```text
   ping 192.168.20.10
