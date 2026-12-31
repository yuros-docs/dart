---
date: 2026-12-29T09:00:00+07:00
title: Dart Final and Const
group: Dart
sorts: 7
terms: programming
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai penggunaan final dan const untuk membuat variabel yang nilainya tidak dapat diganti dalam bahasa pemrograman Dart
---

## General

Dalam Dart, `final` dan `const` merupakan kata kunci yang digunakan untuk membuat variabel yang nilainya tidak dapat diberikan nilai baru setelah ditetapkan. Keduanya memiliki fungsi yang hampir sama, tetapi terdapat perbedaan pada waktu penentuan nilainya.

**Dart Final**

Final adalah kata kunci yang digunakan untuk buat variabel yang cuma bisa diisi satu kali. Setelah diisi, nilainya ga bisa diganti lagi.

**Fungsi**

Final berfungsi untuk menjaga data supaya ga terganti, misalnya tahun lahir atau ID pengguna.

**Sintaks**

```dart
final namaVariabel = nilai;
final tipeData namaVariabel = nilai;
```

**Keterangan:**
- **final:** Digunakan untuk membuat variabel yang cuma bisa diisi sekali.
- **tipeData:** Jenis nilai (String, int, double, atau bool).
- **namaVariabel:** Nama buat manggil nilai.
- **nilai:** Data yang disimpan.

**Dart Const**

Const adalah kata kunci yang digunakan untuk membuat nilai tetap. Nilainya udah harus tau sebelum program dijalanin.

**Fungsi**

Const berfungsi untuk nyimpen nilai yang pasti dan ga pernah berubah, kaya nilai pi atau jumlah hari.

**Perbedaan Final dan Const**

**Final:**
- Nilainya cuma ditetapkan 1 kali.
- Nilai bisa diketahui pas program berjalan.
- Bisa menggunakan nilai dari proses runtime.

**Const:**
- Nilainya gak bisa diganti.
- Nilai harus diketahui pas kompilasi.
- Gabisa menggunakan nilai yang baru diketahui runtime.

**Const List**

Dart juga memungkinkan penggunaan const pada list. Ada perbedaan antara final list dan const list.

**Final List**

Variabel final yang berisi list tidak bisa diganti sama list baru, tapi isi list masih bisa ditambah atau diubah.

Contoh:

```dart
void main() {
  final fruits = ['Apple', 'Banana'];

  fruits.add('Cherry');

  print(fruits);
}
```

Hasil keluaran:

```text
[Apple, Banana, Cherry]
```

**Const List**

Const list gabisa ditambah, diapus, atau diubah isinya.

Contoh:

```dart
void main() {
  const fruits = ['Apple', 'Banana'];

  print(fruits);
}
```

Hasil keluaran:

```text
[Apple, Banana]
```

## Attribute

- **final:** Membuat variabel yang cuma bisa ditetapkan 1 kali.
- **const:** Membuat nilai konstan yang ditentukan saat kompilasi.
- **constant:** Nilai yang gabisa diubah.
- **compile time constant:** Nilai yang udah diketahui pas proses kompilasi.
- **runtime:** Waktu pas program lagi dijalanin.
- **datetime.now():** Ngambil waktu pas program dijalanin.
- **list:** Struktur data buat nyimpen beberapa nilai.
- **immutable:** Gabisa diubah.
- **final list:** List gabisa diganti, tapi isinya masih bisa diubah.
- **const list:** List dan isinya gabisa diubah.

## Example

### Code Snipet 1: 
**Menggunakan final**

```dart
void main() {
  final birthYear = 1995;

  print(birthYear);
}
```

### Code Snipet 2: 
**Final dengan tipe data**

```dart
void main() {
  final String country = 'Norway';
  final int population = 5500000;

  print(country);
  print(population);
}
```

### Code Snipet 3: 
**Menggunakan const**

```dart
void main() {
  const pi = 3.14159;
  const daysInWeek = 7;

  print(pi);
  print(daysInWeek);
}
```

### Code Snipet 4: 
**Perhitungan dengan const**

```dart
void main() {
  const minutesPerHour = 60;
  const hoursPerDay = 24;

  const minutesPerDay = minutesPerHour * hoursPerDay;

  print(minutesPerDay);
}
```

### Code Snipet 5: 
**Menggunakan final list**

```dart
void main() {
  final fruits = ['Apple', 'Banana'];

  fruits.add('Cherry');

  print(fruits);
}
```

## Security and Privacy

Penggunaan final dan const dapat membantu menjaga konsistensi nilai dalam program.

Beberapa hal yang perlu diperhatikan:

1. Gunain final buat data yang cuma perlu ditetapkan satu kali.
2. Gunakan const buat nilai tetap yang sudah diketahui pas kompilasi.
3. Hindari menyimpan informasi sensitif dalam kode program secara langsung.
4. Jangan menganggap final dan const sebagai mekanisme perlindungan kata sandi atau data pribadi.
5. Perhatikan penggunaan List karena final List masih memungkinkan perubahan pada isi datanya.

## Technical Summary

Final dan const itu kata kunci dalam Dart yang digunakan untuk membuat nilai yang tidak dapat diberikan nilai baru setelah ditetapkan.

Final memungkinkan nilai ditentukan pas program berjalan, kalo const mengharuskan nilai sudah diketahui ketika kompilasi.

Keduanya juga dapat digunakan pada List, tetapi final List masih memungkinkan perubahan isi, sedangkan const List tidak dapat dimodifikasi.

## Specifications

| Ketentuan | Final | Const |
|---|---|---|
| Nilai bisa ditetapkan satu kali | Ya | Ya |
| Bisa menggunakan nilai runtime | Ya | Tidak |
| Harus diketahui saat kompilasi | Tidak | Ya |
| Bisa digunakan untuk variabel | Ya | Ya |
| Isi List dapat diubah | Ya, kalo list-nya tidak konstan | Tidak |
| Dapat dikasih nilai baru setelah deklarasi | Tidak setelah sudah ditetapkan | Tidak |

## Compatibility

Final dan const dapat digunakan bersama berbagai fitur Dart:

| No. | Fitur | Kegunaan |
|---|---|---|
| 1. | Dart Variables | Untuk membuat variabel yang nilainya tidak dapat diberikan nilai baru. |
| 2. | Dart Data Types | Untuk menentukan tipe data nilai. |
| 3. | Dart Lists | Untuk mengelola kumpulan data yang tetap atau tidak dapat diganti. |
| 4. | Dart Classes | Untuk membuat properti objek yang tidak dapat diberikan nilai baru. |
| 5. | Flutter | Untuk mengelola nilai tetap dan konfigurasi aplikasi. |
| 6. | Dart Functions | Untuk mengelola nilai yang digunakan dalam fungsi. |

## Reference

W3Schools. (n.d.). *Dart Final and Const*. Retrieved December 27, 2026, from https://www.w3schools.com/dart/dart_final_const.php
