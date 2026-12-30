---
date: 2026-12-28T00:05:00+07:00
title: Dart Null  Safety
group: Dart
sorts: 16
terms: "programing"
owner: Raihan Ahmad Priyono
description: menjelaskan bagaimana pencegahan error akibat nilai null
---

## General
Null Safety adalah fitur di bahasa pemrograman Dart yang membantu mencegah error akibat nilai null (data kosong atau belum diisi)

## Attribute
? (Nullable Type) : Diletakkan setelah tipe data (misal: String?) untuk menandakan bahwa variabel boleh bernilai null

?? (If-Null) : Memberikan nilai cadangan (default) jika variabel di sebelah kirinya bernilai null

??= (Null-Aware Assignment) : engisi nilai ke sebuah variabel hanya jika variabel tersebut saat ini masih bernilai null

?. (Null-Aware Access) : Mengakses properti atau metode dari suatu variabel hanya jika nilainya tidak null. Jika null, hasilnya langsung null tanpa error

! (Null Assertion) : Memberi tahu Dart bahwa Anda yakin 100% variabel tersebut tidak null. Hati-hati, jika ternyata null, program akan crash

late : Menandakan variabel non-nullable akan diisi nilainya nanti sebelum pertama kali digunakan

## Example
 
###  code snipet 1
Membuat variabel yang boleh bernilai null (nullable) dengan menambahkan tanda tanya (?)
```
void main() {
  String name = 'Budi';     // Tidak boleh null
  String? nickname = null;  // Boleh null karena ada tanda ?

  print(name);     // Hasil: Budi
  print(nickname); // Hasil: null
}
```
###  code snipet 2
Menggunakan operator ?? untuk memberikan nilai cadangan jika data kosong (null)
```
void main() {
  String? username;
  String displayName = username ?? 'Tamu';

  print(displayName); // Hasil: Tamu (karena username masih null)
}
```
###  code snipet 3
Menggunakan operator ??= untuk mengisi nilai hanya saat variabel masih bernilai null
```
void main() {
  String? city;
  city ??= 'Jakarta';  // Diisi karena city masih null
  city ??= 'Bandung';  // Diabaikan karena city sudah ada isinya

  print(city); // Hasil: Jakarta
}
```
###  code snipet 4
Menggunakan operator ?. untuk mengakses properti (seperti .length) dengan aman tanpa menyebabkan error
```
void main() {
  String? message;
  print(message?.length); // Hasil: null (tidak crash)

  message = 'Halo';
  print(message?.length); // Hasil: 4
}
```
###  code snipet 5
Menggunakan kata kunci late untuk menunda pengisian nilai variabel, dan operator ! saat yakin nilainya tidak kosong
```
void main() {
  late String greeting;
  greeting = 'Selamat pagi!';
  print(greeting); // Hasil: Selamat pagi!

  String? text = 'Dart';
  print(text!.toUpperCase()); // Hasil: DART
}
```
## Security and Privacy
Penerapan null memberikan dampak positif bagi keamanan, diantaranya adalah:
1. Mencegah Aplikasi Berhenti Mendadak (Crash / DoS): Banyak aplikasi mengalami crash di perangkat pengguna karena mencoba membaca data yang ternyata kosong (NullPointerException). Null Safety menangkap masalah ini sejak tahap penulisan kode

2. Waspada Penggunaan Operator !: Menggunakan tanda seru (!) secara sembarangan pada data dari pengguna atau internet tetap berisiko membuat aplikasi berhenti mendadak jika data tersebut ternyata null

3. Mitigasi: Lebih baik gunakan operator ?? atau pengecekan if (variabel != null) daripada memaksa menggunakan operator

## Technical Summary
Dart menerapkan Sound Null Safety, artinya jaminan keamanan dari nilai null diperiksa secara ketat oleh compiler baik saat pengembangan maupun saat aplikasi dijalankan

Variabel yang tidak ditandai dengan ? dijamin tidak pernah bernilai null, sehingga compiler Dart dapat menghasilkan kode yang lebih kecil dan berjalan lebih cepat

Kata kunci late harus digunakan dengan hati-hati karena jika variabel dibaca sebelum sempat diisi, program akan memunculkan LateInitializationError

## Spesifications
Bahasa Pemrograman: Dart

Tipe Sistem: Sound Null Safet

Penanganan Error: Memunculkan kesalahan kompilasi jika variabel non-nullable diberi nilai null, atau runtime error jika operator ! digunakan pada nilai null

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
| Flutter (Android & iOS) | didukung penuh| Wajib aktif pada versi Flutter modern dan Dart 3 |
| Dart Web (JavaScript) | didukung penuh | Membantu menghasilkan kode JavaScript yang lebih aman dan minim error |
| Dart Server / CLI | didukung penuh | Berjalan optimal di Dart VM untuk aplikasi backend maupun command linee |
| Flutter Desktop |didukung penuh| Kompatibel penuh untuk aplikasi Windows, macOS, dan Linuxy |

## Reference
W3Schools. (n.d.). Dart null safety. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/dart/dart_null_safety.php
