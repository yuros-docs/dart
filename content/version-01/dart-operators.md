---
date: 2026-12-28T09:00:00+07:00
title: "Dart Operators"
group: "Dart"
sorts: 18
terms: "programing"
owner: Wafa Azizah
description: "Pengenalan operator di Dart"
---

## General

Operator adalah simbol untuk melakukan operasi pada nilai dan variabel.

## Attribute

- Aritmetika untuk berhitung, misalnya `+` dan `-`.
- Penugasan untuk memberi nilai, misalnya `=` dan `+=`.
- Perbandingan untuk membandingkan, misalnya `==` dan `>`.
- Logika untuk menggabungkan kondisi: `&&`, `||`, dan `!`.

## Example

Contoh dengan tema perpustakaan.

###  code snipet 1

Operator aritmetika.

```dart
void main() {
  print(12 + 8); // 20
}
```

###  code snipet 2

Operator penugasan.

```dart
void main() {
  int stok = 10;
  stok += 2;
  print(stok); // 12
}
```

###  code snipet 3

Operator perbandingan.

```dart
void main() {
  int stok = 3;
  print(stok > 0); // true
}
```

###  code snipet 4

Operator logika `&&`.

```dart
void main() {
  bool anggota = true;
  bool adaDenda = false;
  print(anggota && !adaDenda); // true
}
```

###  code snipet 5

Operator logika `||`.

```dart
void main() {
  bool novel = false;
  bool kamus = true;
  print(novel || kamus); // true
}
```

## Security and Privacy

Operator tidak mengumpulkan data pengguna. Namun, input dari pengguna perlu diperiksa sebelum diolah.

## Technical Summary

Perbandingan dan operator logika menghasilkan nilai `bool`.

## Spesifications

Operator merupakan bagian dari bahasa Dart.

## Compability

| Teknologi | Penggunaan |
|---|---|
| Dart SDK | Dijalankan langsung |
| DartPad | Dicoba lewat browser |
| Flutter | Dipakai dalam kode aplikasi Flutter |

## Reference

- W3Schools. (n.d.). *Dart operators*. https://www.w3schools.com/dart/dart_operators.php
