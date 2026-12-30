---
date: 2026-12-27T23:45:00+07:00
title: Dart Type Convertion
group: Dart
sorts: 15
terms: "programing"
owner: Raihan Ahmad Priyono
description: menjelaskan bagaimana cara mengubah tipe data
---

## General
Pernyataan Konversi tipe berarti mengubah nilai dari satu tipe ke tipe lain. Bahasa pemrograman Dart tidak mengubah tipe data secara otomatis. Jika Anda mencoba menggabungkan teks dan angka secara langsung dengan tanda +, program akan mengalami error dan tidak bisa berjalan

## Attribute
int.parse() : Mengubah teks (String) menjadi angka bulat (int). Akan error jika teksnya bukan angka bulat

double.parse() : Mengubah teks (String) menjadi angka desimal (double)

tryParse() : Sama seperti parse(), tetapi lebih aman karena tidak membuat program berhenti (crash). Akan mengembalikan null jika gagal

bool.parse() : Mengubah teks 'true' atau 'false' (huruf kecil semua) menjadi nilai boolean (bool)

toString() : Mengubah angka menjadi teks (String) agar bisa digabungkan dengan teks lainnya

toStringAsFixed() : Mengubah angka desimal menjadi teks dengan jumlah angka di belakang koma yang bisa diatur

toDouble() : Mengubah angka bulat (int) menjadi angka desimal (double)

toInt() : Mengubah angka desimal (double) menjadi angka bulat (int) dengan cara membuang angka di belakang koma (bukan dibulatkan)

round() / ceil() / floor() : Membulatkan angka desimal ke angka bulat terdekat (round), ke atas (ceil), atau ke bawah (floor)

## Example
 
###  code snipet 1
Mengubah teks (String) menjadi angka bulat (int) dan desimal (double) menggunakan parse()
```
void main() {
  int age = int.parse('25');
  double price = double.parse('9.99');

  print(age + 1);     // Hasil: 26
  print(price * 2);   // Hasil: 19.98
}
```
###  code snipet 2
Mengubah teks menjadi angka secara aman menggunakan tryParse(). Jika teks tidak valid, program tetap jalan dan memberikan hasil null
```
void main() {
  print(int.tryParse('42'));       // Hasil: 42
  print(int.tryParse('abc'));      // Hasil: null
  print(double.tryParse('2.5'));   // Hasil: 2.5
  print(double.tryParse('hello')); // Hasil: null
}
```
###  code snipet 3
Mengubah teks menjadi boolean (true atau false)
```
void main() {
  bool isMember = bool.parse('true');
  bool isAdmin = bool.parse('false');

  print(isMember);               // Hasil: true
  print(isAdmin);                // Hasil: false
  print(bool.tryParse('yes'));   // Hasil: null
}
```
###  code snipet 4
Mengubah angka menjadi teks (String) dengan toString(), atau membatasi angka di belakang koma dengan toStringAsFixed()
```
void main() {
  int score = 95;
  String text = 'Score: ' + score.toString();
  print(text); // Hasil: Score: 95

  double price = 4.5678;
  print(price.toStringAsFixed(2)); // Hasil: 4.57
  print(price.toStringAsFixed(0)); // Hasil: 5
}
```
###  code snipet 5
Mengubah antara int dan double, serta membulatkan angka desimal
```
void main() {
  int apples = 5;
  double weight = 7.9;
  print(apples.toDouble()); // Hasil: 5.0
  print(weight.toInt());    // Hasil: 7 (angka .9 langsung dibuang)

  double x = 7.5;
  print(x.round()); // Hasil: 8 (bulat terdekat)
  print(x.ceil());  // Hasil: 8 (bulat ke atas)
  print(x.floor()); // Hasil: 7 (bulat ke bawah)
}
```
## Security and Privacy
Saat mengubah tipe data dalam aplikasi, ada beberapa hal penting terkait keamanan (security) yang perlu diperhatikan:

1. Mencegah Aplikasi Berhenti Mendadak (Crash / DoS): Menggunakan int.parse() atau bool.parse() secara langsung pada input dari pengguna sangat berisiko. Jika pengguna mengetik huruf pada kolom angka, aplikasi akan crash karena error FormatException.

2. Validasi Input Pengguna: Selalu gunakan tryParse() ketika data berasal dari ketikan pengguna (user input) atau sumber luar. Ini memastikan aplikasi tetap aman berjalan meskipun data yang masuk tidak sesuai harapan.

## Technical Summary
Dart adalah bahasa dengan sistem tipe data yang kuat (strongly typed), sehingga konversi tipe harus dilakukan secara eksplisit oleh programmer.

Metode tryParse() sangat cocok dipadukan dengan fitur Null Safety di Dart karena hasil yang gagal akan dikembalikan sebagai nilai null.

## Spesifications
Bahasa Pemrograman: Dart

Library: Bagian dari core library

Penanganan Error: Metode parse() melempar pengecualian (exception) FormatException jika format teks tidak valid, sedangkan tryParse() mengembalikan null.

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
| Flutter (Android & iOS) | didukung penuh| Dapat langsung digunakan untuk mengolah input teks dari pengguna di aplikasi mobile |
| Dart Web (JavaScript) | didukung penuh | Berjalan normal saat dikompilasi ke JavaScript untuk aplikasi web |
| Dart Server / CLI | didukung penuh | Berjalan di Dart VM untuk aplikasi backend maupun command line |
| Flutter Desktop |didukung penuh| Kompatibel penuh untuk aplikasi Windows, macOS, dan Linuxy |

## Reference
W3Schools. (n.d.). Dart type conversion. Diakses pada 27 Desember 2026, dari https://www.w3schools.com/dart/dart_type_conversion.php
