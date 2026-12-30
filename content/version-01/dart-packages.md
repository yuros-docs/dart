---
date: 2026-12-27T09:00:00+07:00
title: "dart packages"
group: "dart libraries"
sorts: 78
terms: "programming"
owner: laras Kinanthi Annanto
description: "cara memakai package di Dart"
---

## General
Package itu kumpulan kode dart yang telah dibagikan seseorang, jadi orang lain pun bisa menggunakan juga packagenya. Package membuat hemat waktu karena tidak perlu lagi menulis semuanya sendiri. 
Sebagian package dart ada di pub.dev. Alat yang nerima package disebut **pub**, yang menggunakannya **dart pub**.

#### File pubspec.yaml
Setiap proyek dart punya file bernama `pubspec.yaml`. Berisi nama proyek, versi dart yang dibutuhkan, dan package yang digunakan.
Ini file yang dibuat `dart create my_app`

**pubspec.yaml**
```yaml
name: my_app
description: A sample command-line application.
version: 1.0.0

environment:
  sdk: ^3.14.1

dependencies:
  path: ^1.9.0

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6
```
- dependencies adalah package yang digunakan program kita saat dijalankan
- dev_dependencies adalah package yang hanya kita gunakan saat menulis kode, seperti pakei uji
#### Add a Package
Package `intl` nerfungsi untuk memformat tanggal dan angka.
Buka terminal di folder proyek, lalu tambahkan package dengan `dart pub add`:
```bash
dart pub add intl
```

hasil:
```
Resolving dependencies...
Downloading Packages...
+ clock 1.1.3
+ intl 0.20.3
Changed 2 dependencies!
```

Pub mengunduh `intl`, dan juga `clock` karena `intl` membutuhkannya.
Pub juga menambahkan package itu ke `pubspec.yaml`:
`pubspec.yaml`
```yaml
dependencies:
  intl: ^0.20.3
  path: ^1.9.0
```
#### Use a Package
Untuk menggunakan package, impor dengan `package:`, nama package, dan nama file.

`bin/my_app.dart`
```dart
import 'package:intl/intl.dart';

void main() {
  var date = DateTime(2026, 3, 14);
  print(DateFormat('d MMMM yyyy').format(date));
  print(DateFormat('EEEE').format(date));

  var price = NumberFormat('#,##0.00');
  print(price.format(1234567.891));
}
```
Jalankan proyek dengan `dart run`.

hasil:
``` 
14 March 2026
Saturday
1,234,567.89
```
`DateFormat` dan `NumberFormat` berasal dari package `intl`. Bab Imports menjelaskan `import` lebih rinci.
#### Other pub Commands
- dart pub add name, menambahkan package ke `dependencies` dan mengunduhnya |
- dart pub add dev:name, menambahkan package ke `dev_dependencies` |
- dart pub remove name, mengunduh package dari proyek |
- dart pub get, mengunduh semua package di `pubspec.yaml` |
- dart pub upgrade, memperbarui package ke versi terbaru yang dizinkan `pubspec.yaml` |
- dart pub outdated, menampilkan package yang memiliki versi terbaru |

Misalnya, ini menghapus paket : `path`

```bash
dart pub remove path
```
hasil:
```
Resolving dependencies...
Downloading packages...
  path 1.9.1 (from direct dependency to transitive dependency)
Changed 1 dependency!
```

Package `path` masih diunduh, karena package lain di proyek membutuhkannya. Tapi `path` sudah bukan dependency proyek kita lagi, jadi kode kita sebaiknya tidak mengimpornya.
#### Choose a Good Package
Siapapun bisa membagikan package di pub.dev, jadi periksa paket sebelum digunakan.
Di halaman package di pub.dev, lihat:
- **Likes** dan **downloads**: berapa banyak orang menggunakan package ini
- **Pub points**: skor kualitas kode dan dokumentasi
- **Publisher**: penerbit terverifikasi, seperti atau, menunjukkan siapa yang membuat package `dart.dev google.dev`
- **Last updated**: package yang sering diperbarui biasanya lebih aman

## Attribute
- `pubspec.yaml`
- `dart pub add`
- `dart pub remove`
- `dart pub get`
- `import 'package:...'`
## Example

Conain of example of code

###  code snipet 1: 

format tanggal
```dart
import 'package:intl/intl.dart';

void main() {
  print(DateFormat('dd/MM/yyyy'.format(DateTime(2026, 12, 30)));
}
```
###  code snipet 2

nama hari
```dart
import 'package:intl/intl.dart';

void main() {
  print(DateFormat('EEEE').format(DateTime(2026, 12, 30)));
}
```
###  code snipet 3

bulan dan tahun
```dart
import 'package:intl/intl.dart';

void main() {
  print(DateFormat('MMMM yyyy'.format(DateTime(2026, 12, 30)));
}
```
###  code snipet 4:

pemisah ribuan
```dart
import 'package:intl/intl.dart';

void main() {
  print(DateFormat('#,##0'.format(200000));
}
```
###  code snipet 5: 

persen
```dart
import 'package:intl/intl.dart';

void main() {
  print(NumberFormat.percentPattern().format(0.75));
}
```
## Security and Privacy
Periksa package di pub.dev sebelum pakai, terutama pada publisher dan tanggal pembaruannya.

## Technical Summary
Package didaftarkan di `pubspec.yaml`, diunduh dengan `dart pub`, lalu diimpor pembaruannya.

## Spesifications
Bahasa Dart, package manager `pub`, dan file konfigurasi `pubspec.yaml.`

## Compability
| Teknologi | Keterangan |
| --- | --- |
| Proyek Dart | bisa, ditambahkan lewat `pubspec.yaml` |
| Proyek Flutter | Bisa, ditambahkan lewat `pubspec.yaml` |
| Platform (web, mobile, dekstop) | tergantung package |

## Reference
- ref 1 : W3Schools. (n.d.). *Dart packages*. https://www.w3schools.com/dart/dart_packages.php
- ref 2 : Dart. (n.d.). *How to use packages*. https://dart.dev/guides/packages.html
