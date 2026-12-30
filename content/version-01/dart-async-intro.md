---
date: 2026-12-28T09:00:00+07:00
title: "Dart Async Intro"
group: "Dart"
sorts: 72
terms: "programming"
owner: "shalwa hilma"
description: "Pengenalan kode asynchronous, synchronous, dan event loop pada Dart."
---

## General

Ada pekerjaan yang membutuhkan waktu, misalnya membaca file, mengunduh data dari internet, atau menunggu timer. Kalau program berhenti total setiap menunggu, aplikasi akan macet: tombol tidak merespons dan animasi berhenti.

Kode asynchronous (async) mengatasi hal ini. Pekerjaan yang lama dimulai terlebih dahulu, program melanjutkan pekerjaan lain, lalu kembali saat pekerjaan tersebut selesai.

### Kode Synchronous

Kode yang biasa ditulis sejauh ini bersifat synchronous. Perintah dijalankan satu per satu dari atas ke bawah, dan satu perintah harus selesai sebelum perintah berikutnya dimulai.

### Menunggu Tanpa Menghentikan Program

`Future.delayed()` menjalankan kode setelah jeda tertentu. Lama jedanya ditulis dengan `Duration`, misalnya `Duration(seconds: 1)`.

### Event Loop

Dart menjalankan kode di satu thread. Thread bisa dibayangkan sebagai pekerja yang mengerjakan satu langkah dalam satu waktu.

Untuk mengatur pekerjaan yang menunggu, Dart memakai event loop. Cara kerjanya mirip daftar tugas:

1. Semua kode biasa di `main()` dijalankan dari atas ke bawah sampai selesai.
2. Saat pekerjaan yang ditunggu selesai, misalnya timer, kodenya dimasukkan ke daftar.
3. Ketika Dart sedang tidak mengerjakan apa pun, tugas berikutnya di daftar diambil dan dijalankan.

Karena itu, kode yang ditunda berjalan setelah kode biasa, walaupun jedanya nol.

### Urutan Output

Kalau ada beberapa pekerjaan yang ditunda, yang jedanya paling pendek selesai lebih dulu. Urutan penulisannya di kode tidak berpengaruh.

## Attribute

| Alat | Kegunaan |
| --- | --- |
| Future | Satu nilai yang akan tersedia nanti |
| `async` dan `await` | Cara menulis kode yang menunggu future dengan lebih sederhana |
| Stream | Banyak nilai yang datang satu per satu |

## Example

### Contoh 1: Kode Synchronous

```dart
void main() {
  print('Bangun tidur');
  print('Mandi');
  print('Berangkat sekolah');
}
```

**Output:**

```text
Bangun tidur
Mandi
Berangkat sekolah
```

**Penjelasan:**

Perintah `print()` dijalankan secara berurutan dari atas ke bawah. Oleh karena itu, output mengikuti urutan kode.

### Contoh 2: Menunggu Tanpa Menghentikan Program

```dart
void main() {
  print('Nyalakan mesin cuci');

  Future.delayed(Duration(seconds: 1), () {
    print('Cucian selesai');
  });

  print('Menyapu lantai');
}
```

**Output:**

```text
Nyalakan mesin cuci
Menyapu lantai
Cucian selesai
```

**Penjelasan:**

Timer dimulai tanpa menghentikan program. `Menyapu lantai` dicetak terlebih dahulu, lalu `Cucian selesai` muncul setelah satu detik.

### Contoh 3: Event Loop dengan Jeda Nol

```dart
void main() {
  print('Baris pertama');

  Future.delayed(Duration.zero, () {
    print('Kode dengan jeda nol');
  });

  print('Baris terakhir');
}
```

**Output:**

```text
Baris pertama
Baris terakhir
Kode dengan jeda nol
```

**Penjelasan:**

Walaupun jedanya nol, kode di dalam `Future.delayed()` tetap dijalankan setelah kode biasa selesai.

### Contoh 4: Urutan Output Berdasarkan Jeda

```dart
void main() {
  Future.delayed(Duration(seconds: 3), () {
    print('Pelari C sampai (3 detik)');
  });
  Future.delayed(Duration(seconds: 1), () {
    print('Pelari A sampai (1 detik)');
  });
  Future.delayed(Duration(seconds: 2), () {
    print('Pelari B sampai (2 detik)');
  });

  print('Lomba dimulai');
}
```

**Output:**

```text
Lomba dimulai
Pelari A sampai (1 detik)
Pelari B sampai (2 detik)
Pelari C sampai (3 detik)
```

**Penjelasan:**

Ketiga timer dimulai tanpa saling menunggu. Pelari dengan jeda paling pendek muncul lebih dahulu, sehingga total waktu sekitar tiga detik.

### Contoh 5: Menjalankan Kode Setelah Jeda

```dart
void main() {
  print('Belajar dimulai');

  Future.delayed(Duration(seconds: 2), () {
    print('Waktunya istirahat');
  });

  print('Materi dibaca');
}
```

**Output:**

```text
Belajar dimulai
Materi dibaca
Waktunya istirahat
```

**Penjelasan:**

Program mencetak pesan pertama dan terakhir terlebih dahulu. Pesan pengingat muncul setelah jeda dua detik.

## Security and Privacy

- Penanganan Error: Pastikan kesalahan yang terjadi selama proses asynchronous ditangani dengan baik agar tidak mengganggu jalannya program.
- Perlindungan Data: Hindari menampilkan informasi pribadi atau data sensitif melalui output program.
- Pengelolaan Proses: Pastikan pekerjaan asynchronous dikelola dengan baik agar tidak menimbulkan proses yang tidak diperlukan.
- Pengelolaan Waktu: Gunakan jeda waktu sesuai kebutuhan agar proses yang berjalan tidak mengganggu kinerja aplikasi.

## Technical Summary
Dart mendukung kode synchronous dan asynchronous. Kode synchronous dijalankan secara berurutan dari atas ke bawah, sedangkan kode asynchronous memungkinkan program menjalankan pekerjaan lain sambil menunggu proses tertentu selesai.

Dart menggunakan Future.delayed() untuk menjalankan kode setelah jeda waktu tertentu dan event loop untuk mengatur pekerjaan yang menunggu. Dengan demikian, kode yang ditunda dapat dijalankan setelah kode biasa selesai.

## Spesifications

- Bahasa pemrograman: Dart.
- Jenis pemrograman: Synchronous dan asynchronous.
- Pengelolaan proses: Event loop.
- Future: Menyimpan satu nilai yang akan tersedia nanti.
- Async dan await: Digunakan untuk menulis kode yang menunggu Future dengan lebih sederhana.
- Stream: Digunakan untuk menangani banyak nilai yang datang satu per satu.
- Pengaturan jeda: Menggunakan Future.delayed() dan Duration.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Dart | Mendukung kode synchronous dan asynchronous. |
| Flutter | Menggunakan Dart untuk menjalankan kode asynchronous dalam aplikasi. |

## Reference

- W3Schools. (n.d.). *Dart async*. https://www.w3schools.com/dart/dart_async.php
