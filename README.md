# Interface Palang Parkir Pintu Keluar (ESP32) (relay ACTIVE LOW)

> **Khusus modul relay active LOW** (diam = HIGH, buka = LOW 1 detik). Jangan dipasang di alat
> dengan modul relay active HIGH: relay akan menyala terus dan palang bisa terbuka terus.

Firmware siap upload untuk **ESP32 DevKit (ESP32-WROOM-32)** sebagai interface palang parkir
pintu keluar. Fungsinya hanya dua:

1. **Setting** WiFi, server, dan PIN lewat Bluetooth (BLE) atau Serial Monitor (USB).
2. **Buka palang**: server memanggil `http://IP-ESP32/open-gate/?sn=SN`, relay aktif 1 detik.

ESP32 melaporkan IP dan SN-nya ke server (`/api/gate/update-ip`), jadi server tahu alamat
yang harus dipanggil. Tidak ada audio, loop detector, tombol, reader kartu, atau status palang.

Versi firmware: lihat [`firmware/VERSI.txt`](firmware/VERSI.txt). Versi yang terpasang tampil
sebagai `FIRMWARE:` di log saat boot dan di perintah `status`.

## Isi folder

| Folder / file | Isi |
|---------------|-----|
| `upload.sh` | Upload firmware (Linux) |
| `firmware/` | File firmware (`*.bin`) dan `VERSI.txt` |
| `tools/` | esptool (dipakai otomatis oleh `upload.sh`) |

## Upload firmware

Upload dari komputer **Linux 64-bit** (Ubuntu, Debian, Mint, dll). Tidak perlu Arduino IDE
dan tidak perlu memasang apa pun. Yang dibutuhkan hanya kabel USB **data** (kabel yang hanya
untuk charge tidak bisa dipakai).

Colokkan ESP32, buka terminal di folder ini, lalu jalankan:

```
bash upload.sh
```

Tunggu sampai muncul `SELESAI`, ESP32 restart sendiri.
Jika muncul `Tidak punya izin ke /dev/ttyUSB0`, jalankan sekali
`sudo usermod -aG dialout $USER`, lalu logout dan login lagi.

| Perintah | Kegunaan |
|----------|----------|
| `bash upload.sh` | Update firmware. Setting WiFi, server, dan PIN Bluetooth **tetap**. |
| `bash upload.sh --erase` | ESP32 **baru** / reset total. Semua setting terhapus, PIN kembali `123456`. |
| `bash upload.sh /dev/ttyUSB1` | Pilih port jika ada lebih dari satu. |
| `BAUD=115200 bash upload.sh` | Langsung upload pelan. Biasanya tidak perlu: jika gagal, `upload.sh` otomatis mengulang di 115200. |

| Pesan | Solusi |
|-------|--------|
| `ESP32 tidak terdeteksi` | Ganti kabel USB (harus kabel data), coba port USB lain. |
| `Failed to connect` / `No serial data received` | Tahan tombol **BOOT** di ESP32 saat upload, lepas setelah muncul `Writing`. |
| `This chip is ESP32-S3, not ESP32` (atau chip lain) | Board salah, firmware ini hanya untuk ESP32-WROOM-32. |
| `UPLOAD GAGAL` (setelah diulang otomatis di 115200) | Ganti kabel USB yang lebih pendek / bagus, colok langsung ke laptop (tanpa hub USB). |
| Karakter aneh `����` di Serial Monitor sesaat setelah restart | Normal, abaikan. |

## Setting

Kirim satu baris, akhiri dengan Enter:

```
ssid;password;domain;apikey;pin
```

Contoh: `ParkirWiFi;rahasia123;192.168.1.10:3000;APIKEY_DARI_SERVER;482913`

- `domain` = alamat server, boleh tanpa `http://`.
- `apikey` = API key perangkat Interface pintu keluar (menu Perangkat di aplikasi).
- `pin` = PIN Bluetooth baru (6 angka). Kosong (`...;apikey;`) atau tidak ditulis = PIN tidak diubah.
- SSID dan password tidak boleh mengandung tanda `;`.

ESP32 menyimpan setting lalu restart. Baris itu bisa dikirim lewat salah satu cara:

- **Serial Monitor (USB)**: 115200 baud, akhiran *Newline*. Paling mudah saat setting di meja.
- **Bluetooth**: aplikasi **Serial Bluetooth Terminal** (mode BLE) di HP, sambungkan ke
  `HYBRID-KELUAR`, masukkan PIN pairing (awal `123456`). Jika PIN diganti, hapus
  `HYBRID-KELUAR` dari daftar Bluetooth HP lalu pairing ulang dengan PIN baru.

Setelah restart, ketik `status`. Baris `WIFI:` harus menampilkan IP, dan `UPDATE IP:` harus
`DITERIMA SERVER`.

**Wajib ganti PIN dari `123456`.** Siapa pun yang tahu PIN bisa mengubah setting dan membuka
palang lewat Bluetooth. Jika lupa PIN, sambungkan USB, lalu di Serial Monitor ketik
`pin 654321`.

## Perintah Serial / Bluetooth

Perintah yang sama berlaku di Serial Monitor dan di aplikasi Bluetooth. Selama HP terhubung,
semua log tampil di aplikasi.

| Perintah | Fungsi |
|----------|--------|
| `status` | versi firmware, SN, WiFi, domain, hasil lapor IP, alamat open-gate |
| `open gate` | buka palang (tes relay, tanpa server) |
| `pin 123456` | ganti PIN Bluetooth (HP harus pairing ulang) |
| `ssid;password;domain;apikey;pin` | simpan setting lalu restart |

Hasil `UPDATE IP:` di `status`:

| Teks | Arti |
|------|------|
| `DITERIMA SERVER` | normal, server sudah tahu IP dan SN |
| `SERVER TIDAK MENJAWAB, DIULANG` | server mati / domain salah alamat; dicoba lagi tiap 15 detik |
| `DITOLAK (CEK DOMAIN / APIKEY)` | apikey salah / bukan jaringan lokal server / domain kosong; kirim setting yang benar |

## Daftar barang (1 unit)

Barrier gate sudah ada di lokasi, tidak termasuk daftar ini.

| Barang | Spesifikasi | Jumlah | Dipakai untuk |
|--------|-------------|:------:|---------------|
| ESP32 DevKit | chip **ESP32-WROOM-32**, USB CP2102 | 1 | WiFi, Bluetooth, kendali relay |
| Modul relay | 1 channel 5V **active LOW** | 1 | buka palang (jika ada jumper H/L, pasang di **L**) |
| Modul step down | LM2596 DC-DC, 12V → **5,0V** (atur trimpot sebelum dipasang) | 1 | ESP32 + relay |
| Adaptor | 12V 2A | 1 | catu daya |
| Socket DC | jack female sesuai colokan adaptor (umumnya 5,5 × 2,1 mm), dipasang di box | 1 | colokan adaptor ke box |
| Box project | plastik / ABS | 1 | wadah |
| Kabel | jumper female-female, kabel daya 2 core, UTP / FTP Cat5e ke barrier | secukupnya | sambungan |

## Sambungan

| Dari | Ke |
|------|----|
| ESP32 **GPIO2** | IN modul relay **active LOW** (jumper **L** jika ada). LOW = buka (pulsa 1 detik), diam = HIGH |
| Step down 5,0V **OUT+** | pin **5V** ESP32 + DC+ modul relay |
| Step down **OUT−** | **GND** ESP32 + DC− modul relay |
| Adaptor 12V (lewat socket DC) | IN+ / IN− step down |
| Relay **COM** dan **NO** | input **OPEN** barrier (satu pasang kabel UTP; shield ke GND di sisi box saja) |

Atur tegangan step down dengan multimeter **sebelum** disambung ke ESP32. Lebih dari 5,5 V
bisa merusak ESP32.

Jangan pasang resistor dari GPIO2 ke GND (relay active LOW justru menyala) dan jangan pull-up di
GPIO2 (upload bisa gagal). Jika palang sempat bergerak sendiri saat ESP32 dinyalakan, pindahkan
relay ke GPIO27 + resistor 10k dari GPIO27 ke 3V3, lalu ubah `PIN_RELAY` di source dan build ulang.

## Uji

1. Ketik `open gate` di Serial Monitor → log `GATE: OPEN`, relay klik, palang naik; 1 detik
   kemudian `GATE: CLOSE`.
2. Dari komputer server: `curl "http://<IP>/open-gate/?sn=<SN>"` → `GATE OPEN` dan palang
   naik. IP dan SN ada di `status`.
3. Buka palang dari aplikasi kasir (Interface ini dipilih sebagai perangkat kasir di menu
   Pengguna) → palang naik.
