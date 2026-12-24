# Riri Boneka AI (ESP32-S3)

Firmware boneka AI berbahasa Indonesia untuk ESP32-S3 karya **Muhammad Arif Triyana**
(Universitas Catur Insan Cendekia, Cirebon).

Riri dapat diajak bicara, menjawab pertanyaan tentang Universitas Catur Insan
Cendekia, mencari informasi terbaru dari internet, memutar lagu, menyajikan
portal konfigurasi Wi-Fi Light/Dark, dan bereaksi lewat suara serta lampu RGB
saat delapan titik sensor sentuh di tubuhnya disentuh.

**[Unduh paket flash v1.1.1](https://github.com/hairift/Riri-Boneka-v1.1-main/releases/download/v1.1.1/riri-boneka-v1.1.1-esp32s3.zip)** · [Petunjuk pemasangan](#flash-esp32-s3)

## Casing cetak 3D

[Riri-Boneka-3D di GitHub](https://github.com/hairift/Riri-Boneka-3D) memuat model Blender, [komponen STL](https://github.com/hairift/Riri-Boneka-3D/tree/main/STL) dan [panduan bengkel](https://github.com/hairift/Riri-Boneka-3D/blob/main/docs/Panduan.md). Kotak elektronik berukuran 160 × 122 × 54 mm. Cocokkan posisi konektor USB dan mikrofon dengan perangkat yang akan dipasang di dalam boneka.

| Rakitan casing | Penempatan komponen |
|:---:|:---:|
| ![Casing Riri terpasang](docs/boneka_riri/rakitan.png) | ![Bagian dalam casing Riri](docs/boneka_riri/interior.png) |

Sebelum mencetak bodi dan tutup, gunakan [sampel uji](https://github.com/hairift/Riri-Boneka-3D/tree/main/STL/Uji) untuk memeriksa bukaan USB, panel, indikator dan foil sentuh. Ikuti [peta pin](#peta-pin) saat menyambungkan delapan sensor.

## Pratinjau Perangkat

<div align="center">
  <img src="docs/boneka_riri/Boneka%20Riri.png" width="380" alt="Riri Boneka AI">
</div>

## Arsitektur Sistem MCP

<div align="center">
  <img src="docs/boneka_riri/riri-architecture.png" width="760" alt="Diagram Arsitektur MCP Riri Boneka AI">
</div>

## Portal Konfigurasi Wi-Fi (Mode Terang & Gelap)

Saat masuk mode konfigurasi hotspot (`Riri-XXXX`), boneka menyajikan portal
konfigurasi offline dengan logo Riri Boneka AI, tombol ganti tema Terang/Gelap,
pilihan bahasa Indonesia/Inggris, serta tab **Lanjutan** (`esp-wifi-connect` 4.0.0).

<div align="center">

| Mode Terang (Light) | Mode Gelap (Dark) |
|:---:|:---:|
| <img src="docs/boneka_riri/portal-wifi-light.png" width="320" alt="Portal Wi-Fi Riri Mode Terang"> | <img src="docs/boneka_riri/portal-wifi-dark.png" width="320" alt="Portal Wi-Fi Riri Mode Gelap"> |

</div>

## Perangkat Keras

| Komponen | Keterangan |
|---|---|
| Papan utama | ESP32-S3 dengan PSRAM 8 MB dan flash 16 MB |
| Mikrofon | INMP441 lewat I2S |
| Penguat suara | MAX98357 I2S 3 W |
| Pengeras suara | 8 ohm 3 W |
| Layar | OLED SSD1306 0,96 inci lewat I2C, sifatnya opsional |
| Lampu indikator | LED RGB WS2812 bawaan papan, ditambah satu LED RGB status |
| Penunjuk baterai | Modul penunjuk kapasitas baterai lithium yang berdiri sendiri |
| Sensor sentuh | Foil tembaga pada delapan bagian tubuh |
| Daya | Modul powerbank dengan penaik tegangan 5 V |
| Pendingin | Kipas DC 5 V, tersambung langsung ke jalur 5 V |

## Skema Rangkaian

[![Skema rangkaian Riri Boneka AI dari Cirkit Designer](docs/boneka_riri/skema-rangkaian.png)](docs/boneka_riri/skema-rangkaian.png)

[Buka skema Riri Boneka AI dalam ukuran penuh](docs/boneka_riri/skema-rangkaian.png?raw=true)

Delapan jalur berwarna di bagian bawah gambar menghubungkan foil tembaga ke ESP32-S3. Dari kiri ke kanan, urutannya adalah kepala, hidung, perut, ekor, tangan kanan, tangan kiri, kaki kanan dan kaki kiri.

> **Perbedaan dengan firmware v1.1.1**
>
> Gambar belum menampilkan OLED. Firmware memakai SDA di `GPIO10` dan SCL di `GPIO9`. Lihat [peta pin](#peta-pin) dan [konfigurasi papan](main/boards/bread-compact-wifi/config.h) untuk mencocokkan setiap sambungan.

## Peta Pin

| Fungsi | GPIO |
|---|---|
| INMP441 WS | `GPIO4` |
| INMP441 SCK | `GPIO5` |
| INMP441 SD | `GPIO6` |
| MAX98357 DIN | `GPIO7` |
| MAX98357 BCLK | `GPIO15` |
| MAX98357 LRC | `GPIO16` |
| OLED SDA | `GPIO10` |
| OLED SCL | `GPIO9` |
| LED RGB | `GPIO48` |
| Tombol BOOT | `GPIO0` |
| Foil kepala | `GPIO1` |
| Foil hidung | `GPIO2` |
| Foil perut | `GPIO3` |
| Foil ekor | `GPIO8` |
| Foil tangan kanan | `GPIO11` |
| Foil tangan kiri | `GPIO12` |
| Foil kaki kanan | `GPIO13` |
| Foil kaki kiri | `GPIO14` |

Foil hidung memakai `GPIO2` dan bukan `GPIO5`, karena `GPIO5` sudah dipakai
sebagai jalur bit clock mikrofon INMP441. Satu pin hanya boleh punya satu
fungsi; memindahkan foil ke `GPIO5` akan membuat mikrofon berhenti bekerja.

Pembacaan baterai lewat ADC dimatikan karena `GPIO2` dipakai foil hidung.

## Fitur Riri

- **Kata pemicu lokal** `"hai hai"` dengan rekaman audio respons bahasa Indonesia kustom.
- **Hotspot konfigurasi Wi-Fi** bernama `Riri-XXXX` dengan portal Light/Dark kustom di `components/esp-wifi-connect/`.
- **Bahasa dibatasi** ke **Indonesia (`id-ID`)** dan **Inggris (`en-US`)** saja.
- **RAG data kampus UCIC**, tersedia lokal di dalam firmware dan lewat server. Nominal biaya kuliah yang fluktuatif diarahkan langsung ke PMB UCIC (`https://pmb.cic.ac.id` / WhatsApp `0812 1670 0519`).
- **Pencarian web** untuk data terkini, tersedia lokal dan lewat server.
- **Pemutar musik** yang mencari lagu lewat YouTube Data API.
- **Sensor sentuh foil tembaga** pada delapan bagian tubuh dengan audio reaksi kustom (`main/assets/tambahan/`).
- **Lampu indikator RGB** sebagai penanda status tanpa perlu layar.
- **Penyesuaian buffer Wi-Fi & UDP LwIP** untuk streaming audio yang lebih stabil.

## Dokumentasi

| Dokumen | Isi |
|---|---|
| [Panduan build dan flash](docs/riri-build.md) | Cara membangun dan mengunggah firmware dengan ESP-IDF 6.0.2 |
| [Sensor sentuh foil tembaga](docs/riri-touch.md) | Pemasangan, cara kerja, dan pemecahan masalah foil |
| [Lampu indikator RGB](docs/riri-led.md) | Arti setiap warna lampu bawaan papan |
| [LED status dan penunjuk baterai](docs/riri-rgb-indikator.md) | Pin, resistor, arti warna, dan penyambungan modul kapasitas baterai |
| [Server Riri](docs/riri-server.md) | RAG kampus, pencarian web, dan musik di sisi server |
| [Pemutar musik](docs/riri-music.md) | Alur pemutaran lagu dari server sampai pengeras suara |
| [Data kampus dan pencarian web](docs/riri-rag.md) | Alat MCP, prioritas jawaban, dan aturan anti mengarang |
| [Pembaruan OTA dan aktivasi](docs/ota.md) | Protokol pembaruan OTA dan aktivasi perangkat |
| [Uji probe MQTT dan UDP](docs/mqtt-udp-probe.md) | Utilitas diagnostik jalur MQTT dan UDP |

## Ringkasan Cepat

Membangun dan mengunggah firmware:

```powershell
$env:IDF_TOOLS_PATH = "C:\Espressif"
& "C:\Users\riana\esp-idf-v6.0.2\export.ps1"
cd "D:\Riri-Boneka-V0.1\Riri-Boneka-v1.1-main"
idf.py set-target esp32s3
idf.py build
idf.py -p COM7 -b 460800 flash monitor
```

### Flash ESP32-S3

Untuk ESP32-S3 dengan flash **16 MB** dan PSRAM **8 MB**, ekstrak [paket Riri Boneka AI](https://github.com/hairift/Riri-Boneka-v1.1-main/releases/download/v1.1.1/riri-boneka-v1.1.1-esp32s3.zip). Jalankan dari folder hasil ekstraksi di terminal ESP-IDF 6.0.2. Ganti `COM3` dengan port perangkat. Skrip memeriksa SHA-256 sebelum menulis lima bagian firmware dan melewati partisi NVS.

```powershell
.\flash.ps1 -Port COM3
```

Untuk pemasangan bersih, [berkas gabungan](https://github.com/hairift/Riri-Boneka-v1.1-main/releases/download/v1.1.1/riri-boneka-v1.1.1-esp32s3-merged.bin) ditulis mulai **0x0**. Cara ini menimpa NVS termasuk pengaturan Wi-Fi. Simpan konfigurasi terlebih dahulu.

```powershell
python -m esptool --chip esp32s3 -p COM3 -b 460800 write-flash 0x0 riri-boneka-v1.1.1-esp32s3-merged.bin
```

Menjalankan server Riri di komputer sendiri:

```powershell
cd server
docker compose up -d --build
```

Menerapkan server ke Google Cloud Run, lihat
[panduan lengkapnya](server/DEPLOY_CLOUDRUN.md):

```powershell
cd server
gcloud run deploy riri-server --source . --region asia-southeast2 --allow-unauthenticated
```

Cermin kode servernya juga tersedia di
**https://github.com/hairift/Server-Python-IoT**

Rincian lengkap ada di [panduan build dan flash](docs/riri-build.md).

## Prioritas Jawaban AI

1. Data kampus lokal yang tertanam di dalam firmware.
2. Server RAG kampus bila `CONFIG_RIRI_SERVER_URL` diisi.
3. Pencarian web untuk data terbaru yang dapat berubah.
4. Pengetahuan bawaan model untuk pertanyaan umum.

Urutan ini membuat pertanyaan tentang kampus selalu punya jawaban walaupun
server sedang mati atau internet sedang bermasalah.

## Versi

Proyek ini adalah **V1.1**. Baris berikut muncul paling awal di monitor:

```text
I main: Riri Boneka AI V1.1
```

Tag paket **v1.1.1** membedakan rilis GitHub. Monitor tetap menampilkan V1.1 dan `App version` 2.6.0 untuk kompatibilitas OTA.

## Catatan Rilis

Berkas di dalam `managed_components/` adalah dependensi pihak ketiga. Portal
konfigurasi Wi-Fi kustom ditempatkan di `components/esp-wifi-connect/` agar
tetap aman saat komponen hulu diperbarui.

## Lisensi & Atribusi

**Hak Cipta © 2026 Muhammad Arif Triyana (Universitas Catur Insan Cendekia, Cirebon).**

Seluruh hak cipta atas modifikasi, perangkat keras, aset visual, audio reaksi,
dan dokumentasi **Riri Boneka AI** dilindungi di bawah lisensi hak milik —
**bukan perangkat lunak sumber terbuka**. Lihat [LICENSE](LICENSE) untuk ketentuan
lengkap serta [NOTICE](NOTICE) untuk atribusi komponen pihak ketiga dan proyek hulu.
