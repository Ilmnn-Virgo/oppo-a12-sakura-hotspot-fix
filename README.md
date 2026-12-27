# OPPO A12 Sakura Hotspot Fix

Fix hotspot untuk **Project Sakura 5.1** di **OPPO A12 (OP4BFB)**, dipasang dengan metode root **APatch 0.14.0**.

> **DWYOR** (Do With Your Own Risk). Hanya dicoba di Sakura OPPO A12/OP4BFB. Jangan pakai di perangkat atau ROM lain.

## Isi release v1.0

| File | Fungsi |
| --- | --- |
| `boot-kernel-hotspot-nat.img` | Boot dengan kernel yang mengaktifkan CT target + rpfilter untuk NAT hotspot. GPU stock, tanpa overclock. |
| `Sakura-Hotspot-Tethering-Overlay-Test-v1.zip` | Modul overlay tethering: menghidupkan kembali `TetheringConfigOverlay.apk.bak` agar interface `ap0` dan DHCP hotspot jalan. |
| `modul-fix-greenscreen-a12.zip` | Modul opsional untuk kamera hitam / video hijau (greenscreen), bekerja lewat Magic Mount-rs. |

Untuk hotspot, boot dan modul overlay dipakai bersama; modul greenscreen opsional, hanya bila mengalami kamera hitam/video hijau.

## APatch (unduh dari sumber resmi)

APK APatch **tidak** diupload ulang di repo ini. Unduh dari rilis resmi:

- APK APatch 0.14.0: https://github.com/bmax121/APatch/releases/download/11307/APatch_11307_6ccd02f_HEAD-release-signed.apk
- Halaman release: https://github.com/bmax121/APatch/releases/tag/11307

Metode root yang dipakai dan dicoba adalah APatch 0.14.0; belum dicoba dengan Magisk/KernelSU.

## Cara pasang

1. **Backup boot** yang sedang dipakai (boot asli/bersih) dan simpan di tempat aman untuk rollback.
2. **Patch boot bersih** `boot-kernel-hotspot-nat.img` dari release dengan APatch 0.14.0.
3. **Flash** boot hasil patch.
4. **Install modul** `Sakura-Hotspot-Tethering-Overlay-Test-v1.zip` di APatch. Bila perlu, install juga `modul-fix-greenscreen-a12.zip`.
5. **Reboot**.
6. Nyalakan hotspot pada **2.4 GHz** dengan keamanan **WPA2**, lalu uji perangkat lain bisa tersambung, mendapat IP (DHCP), dan internet jalan.

## Rollback

1. Nonaktifkan/hapus modul overlay (dan modul greenscreen bila terpasang) di APatch, lalu reboot.
2. Flash kembali backup boot asli yang disimpan pada langkah 1.
3. Reboot dan pastikan perangkat booting normal.

## Catatan dan batasan

- Hanya dicoba di Project Sakura 5.1, OPPO A12/OP4BFB.
- Metode root: APatch 0.14.0. Belum dicoba dengan Magisk/KernelSU.
- Fingerprint tidak bekerja.
- SELinux permissive.
- DWYOR: risiko bootloop/kerusakan ditanggung sendiri; selalu siapkan backup boot sebelum flash.

## Credit

- Fix greenscreen: berawal dari `kernel-patches.zip` KAGA-KOKO — thanks `@picasso170606` dan `@NeonzGamingYT`. Repack systemless oleh Virgo, tanpa sepolicy asli.
- Modul hotspot dan compile kernel: Virgo.
