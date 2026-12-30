---
date: 2026-12-24T09:00:00+07:00
title: "Dart GET STARTED"
group: "Dart Programming"
sorts: 3
terms: "programming"
owner: Ideta Aicida Nurhaliza
description: "Panduan langkah awal memulai pemrograman Dart melalui instalasi Dart SDK, pengecekan versi, pembuatan file main.dart, dan eksekusi program."
---

## General
Jika ingin menjalankan Dart pada komputer sendiri, pengguna perlu menginstal Dart SDK (*Software Development Kit*). SDK merupakan kumpulan alat yang diperlukan untuk menjalankan dan membangun program Dart.

Instalasi Dart dapat dilakukan melalui beberapa cara:
- **Windows:** menggunakan Winget.
- **macOS:** menggunakan Homebrew.
- **Linux:** mengikuti petunjuk instalasi sesuai distribusi sistem operasi.

Setelah instalasi selesai, pengguna dapat memeriksa versi Dart melalui terminal dengan perintah `dart --version`. Program Dart pertama dapat dibuat dalam file bernama `main.dart`, kemudian dijalankan menggunakan perintah `dart run main.dart`.

## Attribute
- **Dart SDK:** Paket lengkap alat pengembangan, kompiler, dan *runtime* Dart.
- **Winget / Homebrew:** Manajer paket untuk mempermudah instalasi SDK pada Windows dan macOS.
- **`dart --version`:** Perintah CLI untuk memastikan Dart SDK sudah terpasang dengan benar.
- **`dart run`:** Perintah CLI untuk mengeksekusi berkas kode sumber `.dart`.

## Example

### code snippet 1
Program sederhana untuk menguji apakah Dart dapat dijalankan.
```dart
void main() {
  print('Hello World');
}
```

### code snippet 2
Menampilkan versi Dart SDK yang telah terinstal.

```dart --version```

### code snippet 3
Menjalankan program yang tersimpan dalam file main.dart.

```dart run main.dart```

### code snippet 4
Membuat program sederhana untuk menampilkan identitas mahasiswa.
```
void main() {
  print('Nama: Aicida');
  print('Kelas: 3C');
  print('Jurusan: Ilmu Perpustakaan');
}
```

### code snippet 5
Menjalankan operasi penjumlahan menggunakan Dart.
```
void main() {
  int angka1 = 15;
  int angka2 = 10;

  print(angka1 + angka2);
}
```

## Security and Privacy
- Unduh dan pasang Dart SDK hanya melalui saluran resmi (dart.dev), Winget, atau Homebrew untuk memastikan integritas berkas instalasi.
- Lakukan pembaruan SDK secara berkala guna memperoleh perbaikan keamanan dan stabilitas terbaru dari tim Dart.

## Technical Summary
Alur kerja dasar menjalankan Dart secara lokal dilakukan langsung melalui antarmuka baris perintah (terminal):

1. Pastikan SDK terdeteksi dengan menjalankan ```dart --version.```
2. Simpan kode program di dalam berkas berekstensi ```.dart``` (contoh: ```main.dart```).
3. Jalankan berkas tersebut menggunakan ```dart run main.dart``` tanpa harus melakukan langkah kompilasi manual terpisah saat tahap pengembangan.

## Spesifications
- Perangkat Lunak Wajib: Dart SDK
- Metode Instalasi: Winget (Windows), Homebrew (macOS), Package Manager/Manual (Linux)
- Antarmuka Eksekusi: Terminal / Command Prompt / PowerShell
- Nama File Contoh: ```main.dart```
- Perintah Eksekusi: ```dart run main.dart```

## Compability
|Sistem Operasi / Alat	|Status Kompatibilitas|	Keterangan|
|---------|--------|---------|
|Windows|	Didukung	|Instalasi mudah menggunakan Winget|
|macOS|	Didukung	|Instalasi mudah menggunakan Homebrew|
|Linux	|Didukung	|Mengikuti panduan resmi sesuai distro|
|Terminal / Command Prompt	|Didukung|	Menjalankan perintah ```dart --version``` dan ```dart run```|

## Reference
- Google. (2024). Get the Dart SDK. Dart Documentation. https://dart.dev/get-dart
- Google. (2024). dart run command. Dart Documentation. https://dart.dev/tools/dart-run
