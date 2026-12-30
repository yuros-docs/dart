---
date: 2026-12-29T09.00+07.00
title: Dart Final and Const
group: Dart
sorts: 7
terms: final, const, constant, compile-time constant, runtime, immutable
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai penggunaan final dan const untuk membuat variabel yang nilainya tidak dapat diganti dalam bahasa pemrograman Dart
---


# General
Dalam Dart, `final` dan `const` merupakan kata kunci yang digunakan untuk membuat variabel yang nilainya tidak dapat diberikan nilai baru setelah ditetapkan. Keduanya memiliki fungsi yang hampir sama, tetapi terdapat perbedaan pada waktu penentuan nilainya.

## 2. Dart Final
Final adalah kata kunci yang digunakan untuk buat variabel yang cuma bisa diisi satu kali. Setelah diisi, nilainya ga bisa diganti lagi
### Fungsi
Final berfungsi untuk menjaga data supaya ga terganti, misalnya tahun lahir atau ID pengguna

### Sintaks
final namaVariabel = nilai;
final tipeData namaVariabel = nilai;

Keterangan:
- final: digunakan untuk membuat variabel yang cuma bisa diisi sekali
- tipeData: jenis nilai,(String,int,double, atau bool)
- namaVariabel: nama buat manggil nilai
- nilai: data yang disimpan

## 3. Dart Const
 Const adalah kata kunci yang digunakan untuk membuat nilai tetap. Nilainya udah harus tau sebelum program dijalanin
### Fungsi
Const berfungsi untuk nyimpen nilai yang pasti dan ga pernah berubah, kaya nilai pi atau jumlah hari

## 4. Perbedaan Final dan Const
Final:
- nilainya cuma ditetapkan 1 kali
- nilai bisa diketahui pas program berjalan
- bisa menggunakan nilai dari proses runtime
Const:
- nilainya gak bisa diganti
- nilai harus diketahui pas kompilasi
- gabisa menggunakan nilai yang baru diketahui runtime

## 5. Const list
Dart juga memungkinkan penggunaan const pada list. Ada perbedaan antara final list dan const list

### Final list
Variabel final yang berisi list tidak bisa diganti sama list baru, tapi isi list masih bisa ditambah atau diubah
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

### Const list
Const list gabisa ditambah, diapus, atau diubah isinya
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
- final: membuat variabel yang cuma bisa ditetapkan 1 kali
- const: membuat nilai konstan yang ditentukan saat komplikasi
- constant: nilai yang gabisa diubah
- compile time constant: nilai yang udah diketahui pas proses komplikasi
- runtime: waktu pas program lagi dijalanin
- datetime.now(): ngambil waktu pas program dijalanin
- list: struktur data buat nyimpen beberapa nilai
- immutable: gabisa diubah
- final list: list gabisa diganti, tapi isinya masih bisa diubah
- const list: list dan isinya gabisa diubah

## Example

### Code Snipet 1 
Menggunakan final

void main() {
  final birthYear = 1995;

  print(birthYear);
}

### Code Snipet 2 
Final dengan tipe data

void main() {
  final String country = 'Norway';
  final int population = 5500000;

  print(country);
  print(population);
}

### Code Snipet 3
Menggunakan const

void main() {
  const pi = 3.14159;
  const daysInWeek = 7;

  print(pi);
  print(daysInWeek);
}

### Code Snipet 4
Perhitungan dengan const

void main() {
  const minutesPerHour = 60;
  const hoursPerDay = 24;

  const minutesPerDay = minutesPerHour * hoursPerDay;

  print(minutesPerDay);
}

### Code Snipet 5
Menggunakan final list

void main() {
  final fruits = ['Apple', 'Banana'];

  fruits.add('Cherry');

  print(fruits);
}

## Security and Privacy

Penggunaan final dan const dapat membantu menjaga konsistensi nilai dalam program

Beberapa hal yang perlu diperhatikan:
1. gunain final buat data yang cuma perlu ditetapkan satu kali
2. gunakan const buat nilai tetap yang sudah diketahui pas kompilasi
3. hindari menyimpan informasi sensitif dalam kode program secara langsung
4. jangan menganggap final dan const sebagai mekanisme perlindungan kata sandi atau data pribadi
5. perhatikan penggunaan List karena final List masih memungkinkan perubahan pada isi datanya

## Technical Summary
Final dan const itu kata kunci dalam Dart yang digunakan untuk membuat nilai yang tidak dapat diberikan nilai baru setelah ditetapkan

Final memungkinkan nilai ditentukan pas program berjalan, kalo const mengharuskan nilai sudah diketahui ketika kompilasi

Keduanya juga dapat digunakan pada List, tetapi final List masih memungkinkan perubahan isi, sedangkan const List tidak dapat dimodifikasi

## Specifications

| Ketentuan | Final | Const |
|---|---|---|
| Nilai bisa ditetapkan satu kali | Ya | Ya |
| Bisa menggunakan nilai runtime | Ya | Tidak |
| Harus diketahui saat kompilasi | Tidak | Ya |
| Bisa digunakan untuk variabel | Ya | Ya |
| Isi List dapat diubah | Ya, kalo list nya tidak konstan | Tidak |
| Dapat dikasih nilai baru setelah deklarasi | Tidak setelah sudah ditetapkan | Tidak |

## Compatibility
| No. | Final dan const dapat digunakan bersama berbagai fitur Dart |
|---|---|
| 1. | Dart Variables: untuk membuat variabel yang nilainya tidak dapat diberikan nilai baru |
| 2. | Dart Data Types: untuk menentukan tipe data nilai |
| 3. | Dart Lists: untuk mengelola kumpulan data yang tetap atau tidak dapat diganti |
| 4. | Dart Classes: untuk membuat properti objek yang tidak dapat diberikan nilai baru |
| 5. | Flutter: untuk mengelola nilai tetap dan konfigurasi aplikasi |
| 6. | Dart Functions: untuk mengelola nilai yang digunakan dalam fungsi. |

## Reference
W3Schools. (n.d.). *Dart Final and Const*. Retrieved December 27, 2026, from https://www.w3schools.com/dart/dart_final_const.php
