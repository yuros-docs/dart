---
date: 2026-12-26 02:06:00 +0700
title: dart-logical
group: dart
sorts: 22
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi operator logika di Dart untuk menggabungkan nilai true dan false
---
 
## General
 
Operator logika dipakai buat menggabungkan atau membalik nilai true dan false. Cuma bisa untuk bool, hasilnya juga bool. dan berguna kalau syaratnya lebih dari satu.

Contohnya, boleh masuk bioskop kalau sudah cukup umur dan punya tiket. Dua syarat itu digabung pakai &&. Kalau cukup salah satu saja, pakai ||.

Ada tiga operatornya. && hasilnya true kalau kedua sisi true, || hasilnya true kalau salah satu true, dan ! membalik nilai. Ketiganya bisa digabung dengan tanda kurung. Dart juga memakai short-circuit evaluation, yaitu berhenti mengecek kalau hasilnya sudah pasti, dan ini berguna untuk nilai yang bisa null.

## Attribute
 
| Operator | Nama | Arti | Contoh |
|---|---|---|---|
| `&&` | Logical AND | `true` jika kedua sisi `true` | `x < 5 && x < 10` |
| `\|\|` | Logical OR | `true` jika salah satu sisi `true` | `x < 5 \|\| x < 4` |
| `!` | Logical NOT | Membalik hasil | `!(x < 5)` |
 
## Example
 
Ini misal lima contohnya
 
### Code snippet 1
 
Operator `&&` hanya menghasilkan `true` kalo kedua syarat terpenuhi.
 
```dart
void main() {
  int age = 25;
  bool hasTicket = true;
 
  print(age >= 18 && hasTicket); // true
  print(age >= 30 && hasTicket); // false
}
```
 
### Code snippet 2
 
Operator `||` cukup membutuhkan satu syarat yang `true`.
 
```dart
void main() {
  bool isWeekend = false;
  bool isHoliday = true;
 
  print(isWeekend || isHoliday); // true
  print(isWeekend || false);     // false
}
```
 
### Code snippet 3
 
Operator `!` membalik nilai `true` menjadi `false`, begitu juga sebaliknya.
 
```dart
void main() {
  bool isRaining = true;
 
  print(!isRaining); // false
  print(!(5 > 3));   // false
}
```
 
### Code snippet 4
 
Ketiga operator bisa digabung. dan Tanda kurung membuat urutannya lebih jelas.
 
```dart
void main() {
  int temperature = 22;
  bool isRaining = false;
 
  bool goOutside = (temperature > 15 && temperature < 30) && !isRaining;
  print(goOutside); // true
}
```
 
### Code snippet 5
 
*Short-circuit evaluation* berguna untuk nilai yang bisa `null`. Sisi kanan hanya diperiksa kalau `age` tidak `null`.
 
```dart
void main() {
  int? age = int.tryParse('abc');
  print(age != null && age > 18); // false
 
  int? age2 = int.tryParse('42');
  print(age2 != null && age2 > 18); // true
}
```
 
## Security and Privacy
 
Operator ini sering dipakai untuk cek hak akses, jadi syaratnya harus teliti. Kalau `&&` tertukar dengan `||`, orang yang tidak berhak bisa ikut lolos. Pakai tanda kurung dan coba semua kemungkinannya.
 
## Technical Summary
 
Dart membaca dari kiri ke kanan dan berhenti kalau hasilnya sudah ketahuan. Di `&&`, kalau kiri `false`, kanan dilewati. Di `||`, kalau kiri `true`, nah kanan dilewati. Urutan yang dikerjakan: `!`, lalu `&&`, baru `||`.
 
## Specifications
 
Dart membaca dari kiri ke kanan dan berhenti kalau hasilnya sudah ketahuan. Di `&&`, kalau kiri `false`, kanan dilewati. Di `||`, kalau kiri `true`, kanan dilewati. Urutan yang dikerjakan: `!`, lalu `&&`, baru `||`.
 
*Short-circuit* juga menghemat kerja program, karena bagian yang tidak perlu tidak dijalankan. Urutan syarat jadi penting, misalnya cek `null` harus ditaruh di kiri.

## Compatibility
 
| Platform | Mendukung | Catatan |
|---|---|---|
| Dart VM (desktop dan server) | Ya | Perilaku sesuai contoh |
| Android dan iOS (Flutter) | Ya | Perilaku sesuai contoh |
| Web (kompilasi ke JavaScript) | Ya | Perilaku sesuai contoh |
 
## Reference
 
- Dart. (n.d.). *Operators*. https://dart.dev/language/operators
- W3Schools. (n.d.). *Dart logical operators*. https://www.w3schools.com/dart/dart_operators_logical.php
 
