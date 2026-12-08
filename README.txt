RDM ADDRESS PROGRAMMER V3.1 ADVANCED
Target: ESP32-S3 Dev Module + MAX485 biasa
Web app: index.html
PWA offline: manifest.webmanifest + sw.js
Firmware: RDM_Programmer_S3_V3_1.ino

BASIS KOMPATIBILITAS
Firmware berasal dari sketch V2.0 yang sudah digunakan bersama Web App V3.0. Protokol BLE tidak diubah:
- BLE name: RDM-PROG-V2
- Service: 7b6e0001-7d3a-4f4a-9b4c-2a7c1d000001
- RX: 7b6e0002-7d3a-4f4a-9b4c-2a7c1d000001
- TX: 7b6e0003-7d3a-4f4a-9b4c-2a7c1d000001
- Commands: SCAN, GET:<index>, SET:<index>:<address>, IDENTIFY:<index>:<0|1>

FITUR V3.1
1. Auto Scan + GET: menjalankan discovery dan membaca alamat DMX perangkat dengan UID unik secara berurutan.
2. Deteksi UID ganda pada hasil discovery. Batch SET dihentikan bila UID ganda terdeteksi.
3. DMX Universe Patch: tabel fixture yang diketahui pada satu universe DMX fisik, dengan hitungan rentang slot dan indikasi overlap.
4. Pengelompokan fixture menurut tipe: PAR, Moving Head, Wash, Beam, Strobe, Dimmer, LED Bar, Lainnya.
5. PWA offline: setelah dibuka sekali melalui HTTPS dan cache berhasil, UI dapat dimuat offline. BLE tetap hanya bisa terhubung saat ESP32 aktif dan berada dalam jangkauan.
6. Backup V3.1 dapat diimpor; backup V3.0 juga diterima dan field type/channel default ditambahkan.

WIRING DEFAULT
MAX485 DI -> GPIO17 (TX)
MAX485 RO -> GPIO16 (RX) WAJIB melalui pembagi tegangan 5V ke 3.3V
MAX485 DE dan RE disatukan -> GPIO4
MAX485 VCC -> 5V; GND -> GND
Pembagi RO: RO -- 1k -- node GPIO16; node -- 2k -- GND.
XLR: pin 1 common, pin 2 Data-, pin 3 Data+. Periksa label A/B pada modul karena bisa berbeda antarprodusen.

CARA PAKAI
1. Upload firmware dengan Arduino IDE, board ESP32S3 Dev Module, Arduino-ESP32 Core 3.x, esp_dmx 4.1.0.
2. Host seluruh isi folder di HTTPS (misalnya GitHub Pages). Jangan hanya upload index.html; sw.js dan manifest harus berada di folder yang sama.
3. Buka URL HTTPS di Chrome Android. Muat ulang sekali dan tunggu pesan "Offline cache siap".
4. Hubungkan BLE. Tekan Auto Scan + GET untuk discovery sekaligus baca alamat fixture.
5. Beri nama, pilih jenis fixture, dan isi jumlah channel. Simpan Nama untuk menyimpan metadata.
6. Lihat DMX Universe Patch untuk memeriksa rentang alamat fixture yang sudah tersimpan.
7. Ekspor backup JSON secara berkala.

PENTING / BATASAN
- Patch Universe adalah tampilan satu jalur DMX fisik (maksimum 512 slot), bukan Art-Net multi-universe.
- Deteksi UID ganda hanya mendeteksi UID yang muncul lebih dari sekali dalam hasil scan. Ini bukan diagnosis pasti; periksa kabel, terminasi, dan perangkat.
- Auto Scan + GET hanya membaca Start Address. Firmware/protokol V2.0 tidak mengambil model/manufacturer/personality atau label asli fixture; nama dan tipe diisi pengguna.
- Pemeriksaan overlap hanya menggunakan data fixture yang tersimpan di browser ini. Fixture yang belum tercatat tidak dapat diperhitungkan.
- Batch SET mengikuti urutan hasil discovery. Periksa preview dan konfirmasi sebelum menjalankan.
- PWA offline hanya meng-cache antarmuka. Koneksi BLE membutuhkan ESP32 hidup dan Bluetooth aktif. Web Bluetooth memerlukan secure context (HTTPS) dan browser yang mendukungnya.
- Penyimpanan profil/riwayat memakai localStorage browser. Ekspor backup secara berkala.
- MAX485 biasa tidak terisolasi. Untuk pemakaian lapangan pertimbangkan transceiver RS485 terisolasi dan proteksi ESD/surge.
- Sketch firmware dipertahankan agar protokol tetap sama dan belum diuji kompilasi ulang atau uji fisik untuk paket ini. Verifikasi Arduino IDE dan uji di fixture sebelum pemakaian lapangan.
