---
date: 2026-12-24T09:00:00+07:00
title: "Dart Dates"
group: "Dart"
sorts: 2
terms: "programming"
owner: An Nissa Aulia Hidayat
description: "Operasi matematika serta pengolahan tanggal dan waktu di Dart"
---

## General

Materi ini membahas library dart:math dan class DateTime.

## Attribute

Bahasa dokumen: Indonesia. Tingkat: pemula. Topik: Dart Dates.

## Example

### Dart Dates

**Sumber:** https://www.w3schools.com/dart/dart_dates.php

Tanggal dan waktu di Dart diolah dengan class `DateTime` dan `Duration`.

#### Contoh 1 — Waktu sekarang

```dart
void main() {
  print(DateTime.now());
}
```

> Penjelasan: Menampilkan tanggal dan waktu saat ini.

#### Contoh 2 — Membuat tanggal

```dart
void main() {
  var tgl = DateTime(2026, 12, 30);
  print(tgl);
}
```

> Penjelasan: Membuat tanggal tertentu.

#### Contoh 3 — Mengambil bagian

```dart
void main() {
  var tgl = DateTime(2026, 12, 30);
  print(tgl.year);
}
```

> Penjelasan: Mengambil tahun dari tanggal.

#### Contoh 4 — Menambah hari

```dart
void main() {
  var tgl = DateTime(2026, 12, 30);
  print(tgl.add(Duration(days: 7)));
}
```

> Penjelasan: Menambah 7 hari.

#### Contoh 5 — Selisih tanggal

```dart
void main() {
  var a = DateTime(2026, 12, 1);
  var b = DateTime(2026, 12, 30);
  print(b.difference(a).inDays);
}
```

> Penjelasan: Menghitung selisih hari.

## Security and Privacy

Random() biasa tidak aman untuk kata sandi atau token. Gunakan Random.secure().

## Technical Summary

dart:math untuk perhitungan, DateTime dan Duration untuk waktu.

## Spesifications

Dart SDK dan editor kode.

## Compability

Dapat dijalankan di Windows, macOS, dan Linux.

## Reference

- https://www.w3schools.com/dart/dart_math.php
- https://www.w3schools.com/dart/dart_dates.php
