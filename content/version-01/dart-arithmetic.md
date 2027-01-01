---
date: 2026-12-28T09:00:00+07:00
title: "Dart Arithmetic Operators"
group: "Dart"
sorts: 19
terms: "programing"
owner: Wafa Azizah
description: "Operator aritmetika di Dart"
---

## General

Operator aritmetika dipakai untuk melakukan perhitungan.

## Attribute

- `+` tambah, `-` kurang, `*` kali.
- `/` bagi, `~/` bagi bulat, `%` sisa bagi.
- `++` tambah satu, `--` kurang satu.

## Example

Contoh dengan tema perpustakaan.

###  code snipet 1

Penjumlahan dan pengurangan.

```dart
void main() {
  print(17 + 5); // 22
  print(17 - 5); // 12
}
```

###  code snipet 2

Perkalian.

```dart
void main() {
  print(17 * 5); // 85
}
```

###  code snipet 3

Pembagian biasa dan bagi bulat.

```dart
void main() {
  print(17 / 5);  // 3.4
  print(17 ~/ 5); // 3
}
```

###  code snipet 4

Sisa bagi.

```dart
void main() {
  print(17 % 5); // 2
}
```

###  code snipet 5

Menambah dan mengurangi satu.

```dart
void main() {
  int buku = 10;
  buku++;
  print(buku); // 11
  buku--;
  print(buku); // 10
}
```

## Security and Privacy

Operator tidak mengumpulkan data pengguna. Namun, input dari pengguna perlu diperiksa sebelum diolah.

## Technical Summary

Operator `/` menghasilkan `double`, sedangkan `~/` menghasilkan `int`.

## Spesifications

Operator merupakan bagian dari bahasa Dart.

## Compability

| Teknologi | Penggunaan |
|---|---|
| Dart SDK | Dijalankan langsung |
| DartPad | Dicoba lewat browser |
| Flutter | Dipakai dalam kode aplikasi Flutter |

## Reference

- W3Schools. (n.d.). *Dart arithmetic operators*. https://www.w3schools.com/dart/dart_operators_arithmetic.php
