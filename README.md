# Repository Praktikum Mobile Programming

## Identitas Mahasiswa

- Nama             : Delta Putra Bagaskara
- NIM              : 2305101001
- Kelas            : 7B
- Program Studi    : Teknik Informatika
- Mata Kuliah      : Mobile Programming
- Tahun Akademik   : 2026/2027

## Deskripsi

Repository ini berisi source code, dokumentasi,
dan screenshot hasil praktikum Mobile Programming
selama satu semester.

## Daftar Praktikum

| Pertemuan | Topik | Source Code dan Screenshot |
|---|---|---|
| 01 | Arsitektur Android | [modul-01](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-01) |
| 02 | Layout Android | [modul-02](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-02) |
| 03 | Gaya dan Tema Android | [modul-03](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-03) |
| 04 | Activity Android | [modul-04](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-04) |
| 05 | Intent Android | [modul-05](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-05) |
| 06 | Fragment Android | [modul-06](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-06) |
| 07 | Database Android | [modul-07](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-07) |
| 08 | Web service Android | [modul-08](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-08) |
| 09 | Publikasi Android | [modul-09](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-09) |
| 10 | Sensor Android | [modul-10](https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B/tree/main/modul-10) |

## Cara Menjalankan Aplikasi

Proyek ini dikembangkan menggunakan **Android Studio** dengan sistem build **Gradle 9.6.0 (Kotlin DSL)**, bahasa pemrograman **Java & Kotlin**, serta menargetkan **Android SDK 37**. 

Ikuti langkah-langkah berikut untuk menjalankan aplikasi di perangkat lokal Anda:

### 1. Prasyarat (Prerequisites)
Pastikan perangkat komputer Anda telah terinstal:
- **Android Studio** (versi terbaru).
- **Java Development Kit (JDK)** minimal versi 17.
- **Android SDK Platform 37** (dapat diunduh melalui *SDK Manager* di Android Studio).
- **Git**.

### 2. Clone Repositori
Buka terminal atau Git Bash, lalu jalankan perintah berikut untuk mengunduh proyek:
```bash
git clone https://github.com/DeltaPutraBagaskara1213/2305101001_DeltaPutra_7B.git
cd 2305101001_DeltaPutra_7B
```

### 3. Buka Proyek di Android Studio
Setiap modul merupakan proyek Android mandiri. Buka proyek sesuai modul yang ingin dijalankan:
1. Buka **Android Studio**, lalu pilih menu **File > Open**.
2. Arahkan ke salah satu folder proyek modul di dalam repositori:
   - `modul-01/prak_modul_1` *(Kotlin & Jetpack Compose - Min SDK 26)*
   - `modul-02/prak_modul_2` *(Kotlin/Java & XML Layout - Min SDK 28)*
   - `modul-03/prak_modul_3` *(Java & XML Views - Min SDK 28)*
   - `modul-04/prak_modul_4` *(Java & XML Views - Min SDK 28)*
   - `modul-05/prak_modul_5` *(Java & XML Views - Min SDK 28)*
3. Klik **OK** dan tunggu hingga proses **Gradle Sync** selesai mengunduh seluruh *dependencies* (pastikan terhubung ke internet).

### 4. Siapkan Perangkat (Emulator / Perangkat Fisik)
- **Menggunakan Emulator (AVD):**
  1. Buka **Tools > Device Manager** di Android Studio.
  2. Buat atau jalankan *Virtual Device* dengan minimal **Android 9.0 (API 28)**.
- **Menggunakan Perangkat Fisik (HP Android):**
  1. Aktifkan **Opsi Pengembang (Developer Options)** dan **USB Debugging** di pengaturan ponsel Anda.
  2. Hubungkan ponsel ke komputer menggunakan kabel USB, lalu izinkan akses *debugging*.

### 5. Build dan Jalankan Aplikasi
1. Pastikan modul **`app`** dan perangkat tujuan sudah terpilih pada *toolbar* bagian atas Android Studio.
2. Klik tombol **Run 'app'** (ikon segitiga hijau ▶️) atau tekan **`Shift + F10`** (Windows/Linux) / **`Ctrl + R`** (macOS).
3. Tunggu proses kompilasi selesai hingga aplikasi terbuka secara otomatis di perangkat Anda.

## Referensi
