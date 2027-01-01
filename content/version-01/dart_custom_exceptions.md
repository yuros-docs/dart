---
date: 2026-12-29T09:00:00+07:00
title: "Dart Custom Exceptions"
group: "Dart"
sorts: 72
terms: "programming"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari Dart Custom Exceptions."
---

## General

Meskipun bahasa pemrograman Dart sudah menyediakan berbagai eksepsi bawaan seperti `FormatException`, sering kali sebuah aplikasi menghadapi masalah yang sangat spesifik terhadap logika bisnisnya sendiri—misalnya kondisi "saldo tidak mencukupi" atau "stok barang habis". Untuk menangani kasus khusus seperti ini, pengembang dapat membuat **Custom Exception** (eksepsi kustom), yaitu kelas eksepsi buatan sendiri.

Di Dart, *Custom Exception* hanyalah sebuah kelas biasa yang mengimplementasikan antarmuka `Exception` menggunakan kata kunci `implements Exception`. Dengan membuat eksepsi kustom, proses validasi data dapat dipisahkan secara rapi dari logika penanganan kesalahan, sehingga kode menjadi lebih terstruktur, mudah dibaca, dan lebih mudah dikelola.

## Attribute

Beberapa prinsip, konvensi, dan atribut penting dalam merancang *Custom Exceptions* di Dart meliputi:

* **Konvensi Penamaan:** Secara standar, nama kelas eksepsi kustom sebaiknya selalu diakhiri dengan kata `Exception` (contoh: `BatasKecepatanException`, `LoginGagalException`).
* **Implementasi `Exception` (Bukan `Error`):** Kelas eksepsi kustom harus menggunakan `implements Exception`, bukan `extends Error`. Dalam ekosistem Dart, `Error` menandakan *bug* pada kode program, sedangkan `Exception` menandakan kondisi kesalahan yang dapat diantisipasi dan ditangani oleh program.
* **Metode `toString()`:** Sangat disarankan untuk selalu menimpa (`@override`) metode `toString()`. Tanpa `toString()`, Dart hanya akan mencetak pesan bawaan yang kurang informatif seperti `Instance of 'NamaException'`. Pesan dari `toString()` juga akan ditampilkan jika eksepsi tidak tertangkap dan menghentikan program.
* **Properti Tambahan (*Extra Fields*):** Kelas eksepsi kustom dapat menyimpan properti tambahan (seperti nilai batas, kode kesalahan, atau data input yang salah) agar blok `on ... catch (e)` dapat membaca detail masalah secara spesifik.
* **Hierarki Eksepsi (*Family of Exceptions*):** Beberapa eksepsi yang saling berkaitan dapat mewarisi satu kelas induk (*parent class*) yang sama. Saat menangkapnya, letakkan blok `on` untuk tipe yang paling spesifik di urutan paling atas, diikuti oleh kelas induknya di bawah.

## Example

Berikut adalah lima contoh implementasi *Custom Exceptions* di Dart yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Membuat Custom Exception Sederhana dengan `toString()`**

```dart
class BateraiLemahException implements Exception {
  final String pesan;

  BateraiLemahException(this.pesan);

  @override
  String toString() => 'BateraiLemahException: $pesan';
}

void main() {
  try {
    throw BateraiLemahException('Daya baterai tersisa di bawah 5%');
  } catch (e) {
    print(e);
  }
}
```

### code snipet 2

**Menyimpan Properti Tambahan dan Menangkapnya dengan `on`**

```dart
class KelebihanMuatanException implements Exception {
  final int batasMaksimal;
  final int beratSaatIni;

  KelebihanMuatanException(this.batasMaksimal, this.beratSaatIni);

  @override
  String toString() =>
      'KelebihanMuatanException: Berat $beratSaatIni kg melebihi batas $batasMaksimal kg';
}

void cekLift(int berat) {
  int batas = 500;
  if (berat > batas) {
    throw KelebihanMuatanException(batas, berat);
  }
  print('Lift aman digunakan dengan beban $berat kg.');
}

void main() {
  try {
    cekLift(620);
  } on KelebihanMuatanException catch (e) {
    print(e);
    print('Kurangi beban sebesar ${e.beratSaatIni - e.batasMaksimal} kg.');
  }
}
```

### code snipet 3

**Membuat Hierarki (*Family*) Custom Exceptions**

```dart
class LoginException implements Exception {
  final String pesan;
  LoginException(this.pesan);

  @override
  String toString() => '$runtimeType: $pesan';
}

class AkunTerkunciException extends LoginException {
  AkunTerkunciException(String user) : super('Akun "$user" sedang terkunci');
}

class SandiSalahException extends LoginException {
  SandiSalahException() : super('Kata sandi yang dimasukkan salah');
}

void masuk(String user, String sandi) {
  if (user == 'admin_lama') throw AkunTerkunciException(user);
  if (sandi != '12345') throw SandiSalahException();
  print('Selamat datang, $user!');
}

void main() {
  var percobaan = [('budi', '12345'), ('admin_lama', '12345'), ('siti', '00000')];

  for (var (user, sandi) in percobaan) {
    try {
      masuk(user, sandi);
    } on AkunTerkunciException catch (e) {
      print('Hubungi admin! $e');
    } on LoginException catch (e) {
      print('Gagal masuk. $e');
    }
  }
}
```

### code snipet 4

**Validasi Input Pengguna Menggunakan Custom Exception**

```dart
class UsernamePendekException implements Exception {
  final String username;
  UsernamePendekException(this.username);

  @override
  String toString() =>
      'UsernamePendekException: "$username" terlalu pendek (minimal 4 karakter)';
}

String validasiUsername(String nama) {
  if (nama.length < 4) {
    throw UsernamePendekException(nama);
  }
  return nama;
}

void main() {
  for (var nama in ['dimas', 'ai', 'raka']) {
    try {
      print('Username "${validasiUsername(nama)}" valid.');
    } on UsernamePendekException catch (e) {
      print(e);
    }
  }
}
```

### code snipet 5

**Custom Exception dengan Pesan Bawaan (*Default Message*)**

```dart
class KoneksiTerputusException implements Exception {
  final String pesan;

  KoneksiTerputusException([this.pesan = 'Tidak ada koneksi internet']);

  @override
  String toString() => 'KoneksiTerputusException: $pesan';
}

void unduhData(bool online) {
  if (!online) {
    throw KoneksiTerputusException();
  }
  print('Data berhasil diunduh.');
}

void main() {
  try {
    unduhData(false);
  } on KoneksiTerputusException catch (e) {
    print(e);
  }
}
```

## Security and Privacy

Penggunaan *Custom Exceptions* turut mendukung praktik keamanan dan privasi yang baik dalam pengembangan aplikasi:

* **Kontrol Pesan Kesalahan:** Pengembang dapat menentukan secara persis informasi apa saja yang boleh ditampilkan pada metode `toString()`, sehingga detail sensitif (seperti kata sandi, token sesi, atau struktur internal basis data) tidak ikut tercetak saat eksepsi terjadi.
* **Validasi Terpusat:** Dengan melempar eksepsi kustom pada fungsi validasi, aplikasi dapat memastikan tidak ada data tidak valid atau berbahaya yang lolos ke lapisan logika bisnis maupun penyimpanan data.
* **Pemisahan Konteks:** Menggunakan properti tambahan memungkinkan sistem mencatat detail teknis secara internal sambil menampilkan pesan yang ramah dan aman kepada pengguna akhir.

## Technical Summary

Secara teknis, `Exception` di Dart adalah kelas abstrak (*abstract interface class*) yang berada di pustaka `dart:core`. Karena bersifat antarmuka, kelas kustom cukup menggunakan kata kunci `implements Exception` tanpa perlu memanggil konstruktor `super()`.

Saat blok `on NamaException catch (e)` dieksekusi, sistem tipe statis Dart secara otomatis mengenali (*type promotion*) bahwa variabel `e` bertipe `NamaException`, sehingga seluruh properti dan metode khusus di dalam kelas tersebut dapat diakses secara langsung dengan aman. Pada skenario pewarisan (*inheritance*), Dart mengevaluasi blok `on` secara berurutan dari atas ke bawah dan hanya menjalankan blok pertama yang cocok dengan tipe objek eksepsi.

## Spesifications

* **Kategori Teknologi:** Pemrograman Berorientasi Objek (OOP) & Penanganan Kesalahan pada Bahasa Pemrograman Dart.
* **Antarmuka Dasar:** `Exception` dari pustaka inti `dart:core`.
* **Mekanisme Pewarisan:** Menggunakan `implements Exception` untuk kelas dasar kustom, dan `extends` untuk membuat sub-kelas dalam satu keluarga eksepsi.
* **Metode Standar:** `@override String toString()` untuk representasi teks eksepsi.

## Compability

Tabel berikut merangkum kompatibilitas *Custom Exceptions* Dart pada berbagai platform dan versi lingkungan eksekusi:

| Platform / Lingkungan | Dukungan Custom Exceptions | Dukungan Hierarki (`on Parent`) | Keterangan |
| :--- | :--- | :--- | :--- |
| **Dart VM (CLI / Server)** | Penuh | Penuh | Mendukung seluruh fitur OOP dan pencetakan `toString()` secara native. |
| **Flutter (Android & iOS)** | Penuh | Penuh | Umum digunakan untuk memisahkan kesalahan validasi formulir, jaringan, dan logika bisnis. |
| **Flutter Web (JS / Wasm)** | Penuh | Penuh | Dikompilasi dengan mempertahankan tipe kelas sehingga pencocokan blok `on` tetap akurat. |
| **Flutter Desktop (Windows, macOS, Linux)** | Penuh | Penuh | Berjalan secara native dengan dukungan penuh dari pustaka `dart:core`. |

## Reference

- W3Schools. (2026). *Dart Custom Exceptions*. W3Schools Online Web Tutorials. https://www.w3schools.com/dart/dart_custom_exceptions.php
