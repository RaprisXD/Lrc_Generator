# LRC Generator (Termux CLI)

Aplikasi terminal (CLI) untuk membuat dan menyelaraskan file lirik **`.lrc`** dari file audio dan teks lirik secara otomatis menggunakan **Gemini AI Audio Alignment** maupun secara manual (*offline*) dengan fitur **Tap-to-Sync**.

---

## Fitur Utama

* **Input Audio Lengkap:** Mendukung format `MP3`, `WAV`, `FLAC`, `M4A`, dan `OGG`.
* **Dua Pilihan Sumber Lirik:**
  1. Baca langsung dari file `.txt` / `.lrc`.
  2. *Paste* / tempel teks lirik langsung di terminal.
* **Dua Metode Sinkronisasi:**
  1. **Auto-Sync Otomatis (Gemini AI):** Kompresi audio otomatis via `ffmpeg`, lalu menyelaraskan *timestamp* tiap baris lirik dengan *auto-retry* dan *fallback* antar-model Gemini Flash (`gemini-3.5-flash-lite`, `gemini-3.5-flash`, `gemini-2.5-flash-lite`).
  2. **Tap-to-Sync Manual (Offline):** Putar lagu langsung di Termux (`mpv`) dan tekan `Enter` setiap kali baris lirik mulai dinyanyikan.
* **Header LRC Otomatis:** Tag `[ar:...]` dan `[ti:...]` otomatis terisi jika nama file lagu berformat `Nama Artis - Judul Lagu.mp3`.
* **Pilihan Lokasi Simpan:** Folder yang sama dengan lagu, folder `Download`, atau *path* folder manual.

---

## Persyaratan Sistem

* **Perangkat:** Android (`aarch64` / ARM64)
* **Aplikasi:** [Termux](https://github.com/termux/termux-app/releases) (disarankan versi GitHub/F-Droid, bukan Play Store)
* **Python:** Versi **3.14** *(wajib cocok dengan modul biner `lrc.cpython-314-aarch64-linux-android.so`)*
* **Koneksi Internet:** Hanya diperlukan untuk mode **Auto-Sync (Gemini AI)**; mode **Tap-to-Sync** berjalan 100% *offline*.

> **Penting:** Repository ini **wajib** di-*clone* dan dijalankan dari dalam direktori Home Termux (`~/`), **bukan** dari penyimpanan internal (`/storage/emulated/0/`), karena Android membatasi eksekusi file biner `.so` di penyimpanan internal.

---

## Cara Install di Termux

Jalankan perintah berikut secara berurutan di Termux:

### 1. Update Termux & instal paket yang dibutuhkan
```bash
pkg update && pkg upgrade -y
pkg install python git ffmpeg mpv -y
```
*(Paket `ffmpeg` wajib untuk kompresi audio, sedangkan `mpv` digunakan untuk memutar lagu di mode Tap-to-Sync Offline.)*

### 2. Instal library Python
```bash
pip install requests
```

### 3. Aktifkan izin penyimpanan Android
```bash
termux-setup-storage
```
Tekan **Izinkan / Allow** saat muncul permintaan izin di layar HP agar skrip dapat membaca file lagu/lirik dan menyimpan file `.lrc` ke folder `Download`.

### 4. Install script
```bash
git clone https://github.com/RaprisXD/Lrc_Generator
```

## Cara Menjalankan

```bash
cd ~/Lrc_Generator
python run.py
```


## Alur Penggunaan Singkat

1. Masukkan *path* file audio lagu (contoh: `/storage/emulated/0/Download/Artis - Judul.mp3`).
2. Pilih sumber lirik:
   * **`1`** — Masukkan *path* file lirik `.txt` atau `.lrc` (otomatis terbaca tanpa mengetik `SELESAI`).
   * **`2`** — Tempel teks lirik langsung, lalu ketik `SELESAI` di baris baru.
3. Pilih metode sinkronisasi:
   * **`1`** — **Auto-Sync Otomatis (Gemini AI)**.
   * **`2`** — **Tap-to-Sync Manual (Offline)**:
     * `Enter` : Tandai *timestamp* baris aktif & lanjut
     * `b` + `Enter` : Mundur 1 baris jika kecepatan menekan
     * `s` + `Enter` : Sisipkan jeda instrumental kosong
     * `q` + `Enter` : Selesai & simpan `.lrc` sekarang
4. Pilih lokasi penyimpanan hasil file `.lrc`.

---

## Update Script

Untuk mengambil pembaruan terbaru dari GitHub:

```bash
cd ~/Lrc_Generator
git pull
```

---

## Troubleshooting

* **`ModuleNotFoundError: No module named 'lrc'` atau `ImportError`:**
  * Cek versi Python dan arsitektur perangkat:
    ```bash
    python --version
    uname -m
    ```
    Output harus **Python 3.14.x** dan **`aarch64`**. Jika versi Python berbeda, modul `.so` tidak akan kompatibel.
* **`Permission denied` saat membaca lagu atau menyimpan ke Download:**
  * Jalankan `termux-setup-storage` dan pastikan izin penyimpanan Termux aktif di pengaturan Android.
* **`ffmpeg: command not found`:**
  * Instal ulang dengan `pkg install ffmpeg -y`.
* **Error `503` / `429` pada Gemini API:**
  * Skrip otomatis mencoba ulang dan berpindah ke model Flash cadangan. Jika semua model sedang sibuk, tunggu beberapa saat atau gunakan **Mode 2 (Tap-to-Sync Manual)**<img width="1080" height="2400" alt="1000423183" src="https://github.com/user-attachments/assets/1694be0d-9847-4bbb-a10f-24c930acb4ea" />
