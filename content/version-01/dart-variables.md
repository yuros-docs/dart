---
date: 2026-12-29T09:00:00+07:00
title: Dart Variables
group: Dart
sorts: 6
terms: programming
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai variabel dalam bahasa pemrograman Dart, termasuk deklarasi, tipe data, perubahan nilai, dan aturan penamaan variabel
---

## General
Variabel adalah wadah yang digunakan untuk menyimpan nilai di dalam program, misalnya teks atau angka. Setiap variabel punya nama, biar nilai yang disimpan bisa dipanggil lagi. Jadi, variabel cocok digunakan ketika kita mau menyimpan data yang akan dipake di dalam program.

**Fungsi Variabel**

Variabel berfungsi untuk menyimpan data biar bisa dipake berkali-kali. Kalo datanya berubah, kita cukup ganti isi variabelnya aja


Variabel adalah wadah yang digunakan untuk menyimpan nilai di dalam program, misalnya teks atau angka. Setiap variabel punya nama, biar nilai yang disimpan bisa dipanggil lagi. Jadi, variabel cocok digunakan ketika kita mau menyimpan data yang akan dipake di dalam program.
Fungsi Variabel untuk menyimpan data biar bisa dipake berkali-kali. Kalo datanya berubah, kita cukup ganti isi variabel nya aja.

## Attribute

- **Variable:** Tempat menyimpan nilai.
- **var:** Kata kunci untuk deklarasi variabel dengan tipe yang disimpulkan Dart.
- **String:** Tipe data untuk menyimpan teks.
- **int:** Tipe data untuk bilangan bulat.
- **double:** Tipe data untuk angka desimal.
- **bool:** Tipe data untuk nilai benar atau salah.
- **Assignment Operator:** Operator `=` untuk memberikan nilai.
- **Type Inference:** Proses penentuan tipe data secara otomatis.
- **runtimeType:** Properti untuk mengetahui tipe data nilai.
- **Identifier:** Nama yang digunakan untuk mengidentifikasi variabel.
- **camelCase:** Gaya penulisan nama variabel.
- **Case-sensitive:** Pembedaan huruf besar dan kecil.

## Example
### Code Snipet 1: 
**Menggunakan var**

```dart
void main() {
  var nama = 'Budi';
  print(nama);
}
```

### Code Snipet 2
**Menulis tipe data**

```dart
void main() {
  int umur = 20;
  double tinggi = 1.75;
  print('$umur, $tinggi');
}
```

### Code Snipet 3: 
**Mengubah nilai**

```dart
void main() {
  var skor = 70;
  skor = 90;
  print(skor);
}
```

### Code Snipet 4:
**Isi nilai belakang**

```dart
void main() {
  String kota;
  kota = 'Bandung';
  print(kota);
}
```


### Code Snipet 5: 
**Tipe boolean**

```dart
void main() {
  bool isMahasiswa = true;
  print(isMahasiswa);
}
```

## Security and Privacy

Penggunaan variabel dalam Dart dapat berkaitan dengan pengelolaan informasi pengguna, sehingga perlu memperhatikan keamanan dan privasi.

Beberapa hal yang perlu diperhatikan:

1. Hindari menyimpan informasi pribadi yang tidak diperlukan.
2. Jangan menampilkan data sensitif seperti kata sandi dan informasi akun secara sembarangan.
3. Periksa nilai yang diberikan pengguna sebelum digunakan dalam program.
4. Gunakan penamaan variabel yang jelas agar pengelolaan data lebih mudah dipahami.
5. Jangan menganggap penggunaan tipe data tertentu sudah cukup untuk melindungi informasi pribadi.

## Technical Summary

Variabel dalam Dart digunakan untuk menyimpan nilai yang dapat diproses oleh program.

Variabel dapat dibuat menggunakan `var` atau dengan menuliskan tipe data secara langsung seperti String, int, double, dan bool.

Dart memiliki fitur Type Inference yang memungkinkan tipe data ditentukan secara otomatis. Variabel yang dibuat menggunakan var dapat diubah nilainya, tetapi tidak dapat diubah menjadi tipe data lain.

Penamaan variabel mengikuti aturan identifier dan umumnya menggunakan gaya camelCase.

## Specifications

Beberapa ketentuan teknis dalam penggunaan variabel Dart:

- **Deklarasi:** Menggunakan var atau tipe data secara langsung.
- **Assignment:** Menggunakan operator `=`.
- **Type inference:** Tipe datanya ditentuin berdasarkan nilai awal.
- **Perubahan nilai:** Boleh asal tipe data tetap sama.
- **Penamaan:** Menggunakan aturan identifier.
- **Case-sensitive:** Huruf besar dan kecil dibedakan.
- **Nilai awal:** Variabel harus memiliki nilai sebelum digunakan.

## Compatibility

Variabel Dart bisa digunakan bersama berbagai fitur dan teknologi dalam pengembangan aplikasi, seperti:

| Fitur atau Teknologi | Fungsi |
|---|---|
| Dart Data Types | Menentukan jenis nilai yang disimpan. |
| Dart Operators | Melakukan operasi terhadap nilai variabel. |
| Dart Conditions | Menggunakan variabel untuk pengujian kondisi. |
| Dart Functions | Menggunakan variabel dalam fungsi. |
| Flutter | Menggunakan variabel untuk mengelola data dan tampilan aplikasi. |
| Dart Lists | Menyimpan kumpulan nilai dalam satu variabel. |

## Reference

W3Schools. (n.d.). *Dart Variables*. Retrieved December 27, 2026, from https://www.w3schools.com/dart/dart_variables.php
