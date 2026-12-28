---
date: 2026-12-28T09:00:00+07:00
title: "Dart Assignment Operators"
group: "Dart"
sorts: 20
terms: "programing"
owner: Wafa Azizah
description: "Operator penugasan di Dart"
---

## General

Operator penugasan dipakai untuk memberi atau memperbarui nilai variabel.

## Attribute

- `=` mengisi nilai.
- `+=`, `-=`, `*=`, `/=`, `~/=`, `%=` menghitung sekaligus menyimpan.
- `??=` mengisi hanya jika variabel bernilai `null`.

## Example

Contoh dengan tema perpustakaan.

###  code snipet 1

Mengisi nilai dengan `=`.

```dart
void main() {
  String judul = 'Laskar Pelangi';
  print(judul); // Laskar Pelangi
}
```

###  code snipet 2

Menambah stok dengan `+=`.

```dart
void main() {
  int stok = 10;
  stok += 5;
  print(stok); // 15
}
```

###  code snipet 3

Mengurangi stok dengan `-=`.

```dart
void main() {
  int stok = 10;
  stok -= 3;
  print(stok); // 7
}
```

###  code snipet 4

Mengalikan dengan `*=`.

```dart
void main() {
  int denda = 1000;
  denda *= 3;
  print(denda); // 3000
}
```

###  code snipet 5

Mengisi nilai yang `null` dengan `??=`.

```dart
void main() {
  String? rak;
  rak ??= 'A1';
  print(rak); // A1
}
```

## Security and Privacy

Operator tidak mengumpulkan data pengguna. Namun, input dari pengguna perlu diperiksa sebelum diolah.

## Technical Summary

`x += 5` sama artinya dengan `x = x + 5`.

## Spesifications

Operator merupakan bagian dari bahasa Dart.

## Compability

| Teknologi | Penggunaan |
|---|---|
| Dart SDK | Dijalankan langsung |
| DartPad | Dicoba lewat browser |
| Flutter | Dipakai dalam kode aplikasi Flutter |

## Reference

- W3Schools. (n.d.). *Dart assignment operators*. https://www.w3schools.com/dart/dart_operators_assignment.php
