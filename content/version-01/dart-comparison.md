---
date: 2026-12-28T22:24:35+07:00
title: dart-comparison-operators
group: dart
sorts: 21
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator perbandingan di Dart untuk membandingkan dua nilai
---
 
## General
 
jadi operator comparison adalah Operator perbandingan yang dipakai buat membandingkan dua nilai. Hasilnya cuma true atau false. Biasanya dipakai di if dan perulangan.

Contohnya umur >= 18 itu seperti bertanya, apakah umurnya sudah 18 atau lebih? Jawabannya cuma ya (true) atau tidak (false). Jawaban ini bisa langsung dipakai atau disimpan dulu di variabel.

Ada enam operatornya: ==, !=, >, <, >=, dan <=. Nilai int dan double yang sama dianggap setara, jadi 10 == 10.0 hasilnya true. Untuk teks, == dan != membedakan huruf besar dan kecil. Operator lebih besar dan lebih kecil tidak bisa dipakai pada String, jadi untuk mengurutkan teks dipakai compareTo().
 
## Attribute
 
| Operator | Arti | Contoh |
|---|---|---|
| `==` | Sama dengan | `x == y` |
| `!=` | Tidak sama dengan | `x != y` |
| `>` | Lebih besar dari | `x > y` |
| `<` | Lebih kecil dari | `x < y` |
| `>=` | Lebih besar atau sama dengan | `x >= y` |
| `<=` | Lebih kecil atau sama dengan | `x <= y` |
 
## Example
 
Ini lima contohnya
 
### Code snippet 1
 
Membandingkan dua bilangan bulat.
 
```dart
void main() {
  int x = 5;
  int y = 3;
 
  print(x == y); // false
  print(x != y); // true
  print(x > y);  // true
  print(x < y);  // false
}
```
 
### Code snippet 2
 
Menyimpan hasil perbandingan ke variabel `bool`.
 
```dart
void main() {
  int age = 16;
  bool canVote = age >= 18;
 
  print('Can vote: $canVote'); // Can vote: false
}
```
 
### Code snippet 3
 
Membandingkan `int` dengan `double`. Nilai yang sama dianggap setara.
 
```dart
void main() {
  int a = 10;
  double b = 10.0;
 
  print(a == b);   // true
  print(a < 10.5); // true
}
```
 
### Code snippet 4
 
Membandingkan teks dengan `==` dan `!=`. Huruf besar dan kecil dibedakan.
 
```dart
void main() {
  String fruit = 'apple';
 
  print(fruit == 'apple');  // true
  print(fruit == 'Apple');  // false
  print(fruit != 'banana'); // true
}
```
 
### Code snippet 5
 
Operator `<`, `>`, `<=`, dan `>=` tidak bisa dipakai pada `String`. Untuk mengurutkan teks, aku pakai `compareTo()`. Hasilnya negatif kalau teks pertama berada lebih dulu, nol kalau sama, dan positif kalau berada sesudahnya.
 
```dart
void main() {
  print('apple'.compareTo('banana'));  // -1
  print('apple'.compareTo('apple'));   // 0
  print('cherry'.compareTo('banana')); // 1
}
```
 
## Security and Privacy
 
Operator ini tidak mengubah nilai yang dibandingkan. Input dari user sebaiknya dicek dulu. dan iya Ingat juga huruf besar dan kecil dianggap beda. Untuk urusan password, lebih aman pakai layanan atau library autentikasi.
 
## Technical Summary
 
`compareTo()` membandingkan kode karakter, jadi huruf kapital selalu lebih dulu, misalnya `'Zebra'` sebelum `'apple'`. Untuk `double`, `0.1 + 0.2 == 0.3` hasilnya `false` karena soal presisi. Untuk `List` dan objek buatan sendiri, `==` biasanya cuma mengecek apakah objeknya sama, bukan isinya.
 
## Specifications
 
Aturannya ada di Dart Language Specification. `==` dimiliki semua objek dan bisa di-*override*. Sementara `<`, `>`, `<=`, `>=` cuma bisa untuk tipe yang punya operator itu, contohnya `int` dan `double`.
 
## Compatibility
 
| Platform | Mendukung | Catatan |
|---|---|---|
| Dart VM (desktop dan server) | Ya | Perilaku sesuai contoh |
| Android dan iOS (Flutter) | Ya | Perilaku sesuai contoh |
| Web (kompilasi ke JavaScript) | Ya | Representasi angka mengikuti JavaScript |
 
## Reference
 
- Dart. (n.d.-a). *compareTo method - String class*. https://api.dart.dev/dart-core/String/compareTo.html
- Dart. (n.d.-b). *Operators*. https://dart.dev/language/operators
- W3Schools. (n.d.). *Dart comparison operators*. https://www.w3schools.com/dart/dart_operators_comparison.php
 
