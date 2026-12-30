---
date: 2026-12-28T22:24:35+07:00
title: dart-type-test-operators
group: dart
sorts: 23
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator is, is!, dan as untuk memeriksa tipe nilai di Dart
---
 
## General
 
Operator ini dipakai buat mengecek tipe suatu nilai saat program jalan. Di contoh aku pakai tipe Object, yang bisa diisi apa saja selain null.

Ini berguna karena variabel Object bisa berisi apa saja, jadi program perlu tahu isinya dulu sebelum memakai fungsi khusus seperti toUpperCase().

Ada tiga operatornya: is mengecek apakah nilai bertipe tertentu, is! kebalikannya, dan as memperlakukan nilai sebagai tipe tertentu. Setelah dicek dengan is di dalam if, Dart otomatis mengenali tipenya di blok itu (type promotion). Kalau as dipakai pada tipe yang salah, program error saat dijalankan.
 
## Attribute
 
| Operator | Arti | Contoh |
|---|---|---|
| `is` | `true` jika nilai bertipe tersebut | `x is int` |
| `is!` | `true` jika nilai tidak bertipe tersebut | `x is! int` |
| `as` | Memperlakukan nilai sebagai tipe tertentu (*type cast*) | `x as String` |
 
## Example
 
lima contoh:
 
### Code snippet 1
 
Memeriksa tipe dengan `is`. `value is num` bernilai `true` karena setiap `int` juga merupakan `num`.
 
```dart
void main() {
  Object value = 42;
 
  print(value is int);    // true
  print(value is String); // false
  print(value is num);    // true
}
```
 
### Code snippet 2
 
Operator `is!` adalah kebalikan dari `is`.
 
```dart
void main() {
  Object value = 'Hello';
 
  print(value is! int);    // true
  print(value is! String); // false
}
```
 
### Code snippet 3
 
Setelah diperiksa dengan `is` di dalam `if`, Dart menganggap variabel itu bertipe `String` di dalam blok. Ini disebut *type promotion*.
 
```dart
void main() {
  Object value = 'dart';
 
  if (value is String) {
    print(value.toUpperCase()); // DART
    print(value.length);        // 4
  }
}
```
 
### Code snippet 4
 
Mengubah cara Dart memperlakukan nilai dengan `as`.
 
```dart
void main() {
  Object value = 'dart';
  String text = value as String;
 
  print(text.toUpperCase()); // DART
}
```
 
### Code snippet 5
 
Kalo tipenya tidak sesuai, `as` menimbulkan error saat program berjalan.
 
```dart
void main() {
  Object value = 42;
  String text = value as String; // error: int bukan String
  print(text);
}
```
 
## Security and Privacy
 
Data dari luar, misalnya JSON atau input user, sebaiknya dicek dulu pakai `is`. Kalau langsung dipaksa pakai `as`, program bisa berenti. Pesan errornya juga jangan ditampilkan mentah ke user.
 
## Technical Summary
 
`is` lebih aman dari `as` karena hasilnya cuma `true` atau `false`. `as` tidak mengubah nilai, jadi untuk mengubah `'42'` jadi angka pakai `int.parse()`. Kalau `toUpperCase()` dipanggil di `Object` tanpa dicek, program gagal dikompilasi.
 
## Specifications
 
Aturan `is`, `is!`, dan `as` ada di Dart Language Specification. Prioritasnya sama dengan `<` dan `>`.
 
## Compatibility
 
| Platform | Mendukung | Catatan |
|---|---|---|
| Dart VM (desktop dan server) | Ya | Perilaku sesuai contoh |
| Android dan iOS (Flutter) | Ya | Perilaku sesuai contoh |
| Web (kompilasi ke JavaScript) | Ya | Pemeriksaan `int` dan `double` bisa berbeda, misalnya `10.0 is int` bernilai `true` |
 
## Reference
 
- Dart. (n.d.). *Operators*. https://dart.dev/language/operators
- W3Schools. (n.d.). *Dart type test operators*. https://www.w3schools.com/dart/dart_operators_type_test.php
 
