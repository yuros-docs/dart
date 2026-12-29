---
date: 2026-12-28T21:23:00+07:00
title: "Dart Access List Items"
group: "Dart"
sorts: 32
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Accessing and searching items in a Dart list"
---

## General

Setiap elemen dalam list memiliki nomor urut yang disebut indeks. Elemen pertama berindeks 0, elemen kedua berindeks 1, dan seterusnya.

Elemen diambil dengan menuliskan indeksnya di dalam kurung siku setelah nama list. Elemen terakhir selalu berindeks panjang list dikurangi 1.

Item pertama dan terakhir dapat diambil dengan properti `first` dan `last`.

Sebagian elemen dapat diambil dengan `sublist()`. 

Item dapat dicari dengan `contains()`, `indexOf()`, dan `lastIndexOf()`.

**Properti dan metode**

- `first`: Mengambil item pertama
- `last`: Mengambil item terakhir
- `sublist()`: Membuat list baru berisi sebagian elemen; list asli tidak berubah
- `contains()`: Mengembalikan `true` jika item ada, `false` jika tidak
- `indexOf()`: Mengembalikan indeks item pertama yang cocok, atau `-1` jika tidak ada
- `lastIndexOf()`: Sama seperti `indexOf()`, tetapi mencari mulai dari akhir

**Indeks awal dan akhir pada sublist()**

Elemen pada indeks awal ikut diambil, sedangkan elemen pada indeks akhir tidak. Jika indeks akhir tidak dicantumkan, elemen diambil sampai akhir list.

**Index Out of Range**

Menggunakan indeks yang tidak ada di dalam list akan memunculkan `RangeError` saat program dijalankan. Dart juga tidak mendukung indeks negatif seperti `fruits[-1]` gunakanlah `last` untuk mengambil elemen terakhir.

## Attribute
---

## Example

### code snipet 1

**Mengambil item dengan indeks.** Indeks dimulai dari 0.

```dart
void main() {
  final buah = ['apel', 'pisang', 'ceri'];
  print(buah[0]); // apel
  print(buah[2]); // ceri
}
```

### code snipet 2

**Item pertama dan terakhir.**

```dart
void main() {
  final mobil = ['Volvo', 'BMW', 'Ford'];
  print(mobil.first); // Volvo
  print(mobil.last); // Ford
}
```

### code snipet 3

**Mengambil sebagian list.** Indeks akhir tidak ikut diambil.

```dart
void main() {
  final angka = [10, 20, 30, 40, 50];
  print(angka.sublist(1, 4)); // [20, 30, 40]
}
```

### code snipet 4

**Mengecek isi list.**

```dart
void main() {
  final warna = ['merah', 'hijau', 'biru'];
  print(warna.contains('hijau')); // true
  print(warna.contains('kuning')); // false
}
```

### code snipet 5

**Mencari posisi item.** Hasil -1 berarti item tidak ada.

```dart
void main() {
  final buah = ['apel', 'pisang', 'ceri'];
  print(buah.indexOf('pisang')); // 1
  print(buah.indexOf('mangga')); // -1
}
```

## Security and Privacy

---

## Technical Summary

Akses elemen menggunakan indeks yang dimulai dari 0. Indeks di luar jangkauan memunculkan `RangeError`.

## Spesifications

---

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference

W3Schools. (nd). Daftar akses Dart . W3Schools. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/dart/dart_lists_access.php
Koleksi . (2024). Dart.Dev. https://dart.dev/language/collections
