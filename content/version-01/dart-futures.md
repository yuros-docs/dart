---
date: 2026-12-28T09:40:00+07:00
title: "dart futures"
group: "Dart"
sorts: 73
terms: "programing"
owner: "shalwa hilma"
description: "penggunaan Future dalam Dart untuk mengelola hasil pekerjaan asynchronous"
---

# Dart Futures

## General

`Future` adalah nilai yang belum tersedia sekarang, tetapi akan tersedia nanti. Mirip struk pesanan di restoran: makanannya belum ada, tetapi akan datang saat sudah siap.

Sebuah future selalu berada di salah satu keadaan ini:

| Keadaan | Arti |
|---------|------|
| Uncompleted | Pekerjaan masih berjalan |
| Completed with a value | Pekerjaan berhasil dan hasilnya siap |
| Completed with an error | Pekerjaan gagal |

Tipe future menunjukkan jenis nilai yang dihasilkan. `Future<String>` menghasilkan `String`, sedangkan `Future<int>` menghasilkan `int`.

## Attribute

| Kode | Fungsi |
| --- | --- |
| `Future.delayed()` | Membuat Future yang selesai setelah jeda tertentu. |
| `Future.value()` | Membuat Future yang nilainya sudah ada. |
| `Future.wait()` | Menunggu beberapa Future sekaligus. |
| `then()` | Mengolah nilai saat berhasil. |
| `catchError()` | Menangani error saat gagal. |

## Example

### Code snipet 1: Membuat Future

`Future.delayed()` membuat future yang selesai setelah jeda tertentu. Nilai yang dikembalikan fungsinya menjadi nilai future tersebut.

```dart
void main() {
  Future<String> paket = Future.delayed(Duration(seconds: 1), () {
    return 'Buku';
  });

  print(paket);
}
```

**Output:**

```text
Instance of '_Future<String>'
```

Kalau future langsung dicetak, yang muncul adalah tipenya, bukan nilainya. Tulisan persisnya bisa sedikit berbeda, misalnya di W3Schools tertulis `Instance of 'Future<String>'` tanpa garis bawah.

### Code snipet 2: Mengambil Nilai dengan then()

`then()` menjalankan fungsi ketika future selesai. Hasilnya dikirim ke fungsi itu sebagai parameter.

```dart
void main() {
  Future<String> paket = Future.delayed(Duration(seconds: 1), () {
    return 'Buku';
  });

  paket.then((isi) {
    print('Paket berisi $isi sudah diterima');
  });

  print('Menunggu kurir...');
}
```

**Output:**

```text
Menunggu kurir...
Paket berisi Buku sudah diterima
```

Kode setelah `then()` tidak ikut menunggu, jadi `Menunggu kurir...` tercetak lebih dulu.

`then()` juga bisa disambung. Nilai yang dikembalikan satu `then()` diteruskan ke `then()` berikutnya:

```dart
void main() {
  Future.delayed(Duration(seconds: 1), () => 15000)
      .then((harga) => harga * 3)
      .then((total) => print('Total belanja: Rp$total'));
}
```

**Output:**

```text
Total belanja: Rp45000
```

### Code snipet 3: Menangani Error dengan catchError()

Kalau pekerjaan melempar exception, future selesai dengan error. `catchError()` menjalankan fungsi saat itu terjadi.

```dart
void main() {
  Future<String> data = Future.delayed(Duration(seconds: 1), () {
    throw Exception('Koneksi terputus');
  });

  data.then((isi) {
    print('Data: $isi');
  }).catchError((error) {
    print('Terjadi masalah: $error');
  });
}
```

**Output:**

```text
Terjadi masalah: Exception: Koneksi terputus
```

Fungsi di dalam `then()` tidak dijalankan karena future tidak menghasilkan nilai. Kalau error tidak ditangani sama sekali, program berhenti dengan pesan error.

### Code snipet 4: Future yang Sudah Selesai

`Future.value()` membuat future yang nilainya sudah ada. Ini berguna saat sebuah fungsi harus mengembalikan future, padahal hasilnya sudah diketahui.

```dart
void main() {
  Future<int> nilai = Future.value(95);

  nilai.then((n) => print('Nilai ujian: $n'));

  print('Baris ini tercetak lebih dulu');
}
```

**Output:**

```text
Baris ini tercetak lebih dulu
Nilai ujian: 95
```
Walaupun nilainya sudah siap, fungsi di `then()` tetap dijalankan setelah kode biasa selesai.

### Code snipet 5: Menunggu Banyak Future

`Future.wait()` menerima daftar future dan menghasilkan satu future baru. Future baru itu selesai setelah semuanya selesai. Hasilnya berupa list dengan urutan yang sama seperti daftar awal.

```dart
void main() {
  Future<String> video = Future.delayed(Duration(seconds: 2), () => 'video.mp4');
  Future<String> gambar = Future.delayed(Duration(seconds: 1), () => 'foto.jpg');

  Future.wait([video, gambar]).then((hasil) {
    print(hasil);
    print('Semua file selesai diunduh');
  });
}
```
**Output:**

```text
[video.mp4, foto.jpg]
Semua file selesai diunduh
```

`foto.jpg` selesai lebih dulu, tetapi posisinya di hasil tetap kedua sesuai urutan daftar. Kedua future berjalan bersamaan, jadi total waktunya sekitar 2 detik, bukan 3 detik.

### Code snipet 6: Memesan Makanan

```dart
Future<String> pesanMakanan(String menu, int detik) {
  return Future.delayed(Duration(seconds: detik), () {
    if (menu == 'Sate') {
      throw Exception('Sate habis');
    }
    return '$menu siap disajikan';
  });
}

void main() {
  print('Pesanan dicatat');

  pesanMakanan('Nasi goreng', 2).then((hasil) => print(hasil));

  pesanMakanan('Sate', 1)
      .then((hasil) => print(hasil))
      .catchError((error) => print('Gagal: $error'));

  print('Sambil menunggu, pelanggan minum teh');
}
```

**Output:**

```text
Pesanan dicatat
Sambil menunggu, pelanggan minum teh
Gagal: Exception: Sate habis
Nasi goreng siap disajikan
```

**Penjelasan:**

- Dua baris `print` biasa muncul lebih dulu karena Dart tidak menunggu future selesai.
- Pesanan sate muncul sebelum nasi goreng walaupun ditulis belakangan, karena jedanya 1 detik, sedangkan nasi goreng 2 detik.
- Pesanan sate melempar exception, jadi yang berjalan adalah `catchError()`, bukan `then()`.

### Catatan

| Kode | Fungsi |
|------|--------|
| `Future.delayed()` | Membuat future yang selesai setelah jeda |
| `Future.value()` | Membuat future yang nilainya sudah ada |
| `Future.wait()` | Menunggu beberapa future sekaligus |
| `then()` | Mengolah nilai saat berhasil |
| `catchError()` | Menangani error saat gagal |

## Security and Privacy

Keamanan dan privasi dalam penggunaan Dart Futures:

- **Penanganan Error:** Gunakan `catchError()` untuk menangani kesalahan yang terjadi selama proses asynchronous.
- **Perlindungan Data:** Hindari menampilkan informasi pribadi atau data sensitif dalam pesan error.
- **Keamanan Komunikasi:** Gunakan koneksi HTTPS ketika Future digunakan untuk mengambil data melalui internet.
- **Validasi Data:** Periksa hasil yang diterima sebelum digunakan oleh program.

## Technical Summary

Future merupakan fitur dalam Dart yang digunakan untuk menangani proses asynchronous. Future menghasilkan nilai setelah suatu proses selesai atau error apabila proses mengalami kegagalan. Future memiliki beberapa fungsi, seperti `Future.delayed()`, `Future.value()`, `Future.wait()`, `then()`, dan `catchError()` untuk mengatur hasil serta penanganan kesalahan dalam proses asynchronous.

## Spesifications

- Bahasa pemrograman: Dart.
- Library: dart:async.
- Jenis proses: Asynchronous.
- Tipe data: Future<T>.
- Status: Uncompleted, Completed with a value, dan Completed with an error.
- Pengambilan hasil: then().
- Penanganan error: catchError().
- Pengelolaan beberapa Future: Future.wait().
- Pengaturan jeda waktu: Future.delayed().
- Pembuatan Future dengan nilai: Future.value().

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| Dart | `Future` merupakan bagian dari pustaka inti Dart dan dapat digunakan untuk menangani hasil asynchronous. |

## Reference
W3Schools. (n.d.). Dart futures. https://www.w3schools.com/dart/dart_futures.php
