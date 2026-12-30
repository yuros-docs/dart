---
date: 2026-12-24T09:00:00+07:00
title: Dart async await
group: Dart
sorts: 2
terms: programing
owner: Selly Chandra Kirana
description: Penjelasan dan 5 contoh penggunaan async dan await di Dart untuk menangani operasi asinkron.
---

## General

`async` dan `await` adalah kata kunci di Dart untuk menulis kode asinkron (seperti ambil data dari server, baca file, atau query database) agar lebih mudah dibaca karena alurnya terlihat seperti kode sinkron.

Saat sebuah fungsi diberi tanda `async`, fungsi itu otomatis mengembalikan `Future`. Kata kunci `await` dipakai untuk menunggu sampai `Future` selesai tanpa memblokir keseluruhan program, karena *event loop* Dart tetap bisa menjalankan tugas lain selama menunggu.

## Attribute

Beberapa komponen utama yang dipakai pada materi ini:

- `async`: diletakkan sebelum badan fungsi untuk menandai fungsi tersebut sebagai fungsi asinkron.
- `await`: digunakan di dalam fungsi `async` untuk menunggu hasil dari `Future`.
- `Future<T>`: objek yang mewakili nilai (atau error) yang akan tersedia nanti.
- `Future<void>`: tipe kembalian untuk fungsi `async` yang tidak mengembalikan nilai.
- `try-catch`: blok untuk menangkap error pada proses asinkron.
- `Future.wait()`: metode untuk menunggu beberapa `Future` selesai bersamaan.
- `await for`: perulangan asinkron untuk membaca nilai dari `Stream` satu per satu.

## Example

### code snipet 1

Fungsi `async` dan `await` dasar menggunakan `Future.delayed`:

```dart
Future<String> ambilPesan() async {
  await Future.delayed(Duration(seconds: 2));
  return 'Halo, data berhasil dimuat';
}

Future<void> main() async {
  print('Memuat data...');
  String pesan = await ambilPesan();
  print(pesan);
}
```

### code snipet 2

Membandingkan alur eksekusi agar terlihat mana yang jalan duluan:

```dart
Future<String> buatPesanan() async {
  var pesanan = await ambilDataPesanan();
  return 'Pesanan kamu: $pesanan';
}

Future<String> ambilDataPesanan() {
  return Future.delayed(Duration(seconds: 2), () => 'Es Kopi Susu');
}

Future<void> main() async {
  print('Mengambil pesanan...');
  print(await buatPesanan());
}
```

### code snipet 3

Menangani error pada proses asinkron dengan `try-catch`:

```dart
Future<void> cekLogin(bool berhasil) async {
  await Future.delayed(Duration(seconds: 1));
  if (!berhasil) {
    throw Exception('Password salah');
  }
  print('Login berhasil');
}

Future<void> main() async {
  try {
    await cekLogin(false);
  } catch (e) {
    print('Terjadi error: $e');
  }
}
```

### code snipet 4

Menunggu beberapa `Future` selesai sekaligus memakai `Future.wait()`:

```dart
Future<String> ambilProfil() async {
  await Future.delayed(Duration(seconds: 2));
  return 'Selly';
}

Future<int> ambilNilai() async {
  await Future.delayed(Duration(seconds: 1));
  return 90;
}

Future<void> main() async {
  var hasil = await Future.wait([ambilProfil(), ambilNilai()]);
  print('Nama: ${hasil[0]}, Nilai: ${hasil[1]}');
}
```

### code snipet 5

Membaca data bertahap dari `Stream` menggunakan `await for`:

```dart
Stream<int> hitungMundur(int awal) async* {
  for (int i = awal; i >= 1; i--) {
    await Future.delayed(Duration(seconds: 1));
    yield i;
  }
}

Future<void> main() async {
  await for (final angka in hitungMundur(3)) {
    print(angka);
  }
  print('Selesai!');
}
```

## Security and Privacy

- Error dari `Future` yang tidak di-`await` atau tidak dibungkus `try-catch` bisa menjadi *uncaught error* dan menghentikan program.
- Saat mengambil data dari luar (API atau input user) secara asinkron, tetap validasi data sebelum dipakai dan jangan tampilkan pesan error sensitif ke pengguna.

## Technical Summary

- Dart memakai model *single-threaded event loop*. `async`/`await` tidak otomatis membuat *thread* baru.
- Kode di dalam fungsi `async` sebelum `await` pertama tetap berjalan langsung secara sinkron.
- Eksekusi fungsi baru dijeda sementara saat menyentuh `await`, lalu dilanjutkan lagi setelah `Future` selesai.
- Kata kunci `await` hanya bisa dipakai di dalam fungsi yang ditandai `async`.

## Spesifications

- Bahasa pemrograman: Dart
- Library inti: `dart:async` (sudah bawaan, tidak perlu install paket tambahan untuk `Future`, `async`, dan `await`)
- Status `Future`: *Uncompleted* (belum selesai) dan *Completed* (selesai dengan nilai atau error)

## Compability

| Lingkungan | Dukungan `async`/`await` | Keterangan |
| :--- | :--- | :--- |
| Dart CLI / Server | Didukung penuh | Bawaan, tanpa library tambahan |
| Dart Web | Didukung penuh | Bawaan, tanpa library tambahan |
| Flutter | Didukung penuh | Bawaan, tanpa library tambahan |
| DartPad | Didukung penuh | Bawaan, tanpa library tambahan |

## Reference

- Dart. (n.d.). *Asynchronous programming*. https://dart.dev/language/async
- Dart. (n.d.). *Asynchronous programming: futures, async, await*. https://dart.dev/libraries/async/async-await
- W3Schools. (n.d.). *Dart async/await*. https://www.w3schools.com/dart/dart_async_await.php
