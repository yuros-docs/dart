---
date: 2026-12-28T00:05:00+07:00
title: Dart Late
group: Dart
sorts: 17
terms: "programing"
owner: Raihan Ahmad Priyono
description: menjelaskan penggunaan kata kunci late untuk menunda pengisian nilai variabel non-nullable
---

## General
Kata kunci late pada bahasa pemrograman Dart digunakan untuk memberi tahu Dart bahwa sebuah variabel yang tidak boleh bernilai null (non-nullable) akan diisi nilainya nanti, sebelum variabel tersebut pertama kali digunakan

## Attribute
late : Menunda kewajiban pengisian nilai awal pada variabel non-nullable hingga sebelum pertama kali digunakan

late final : Variabel hanya boleh diisi nilainya satu kali saja, tetapi waktu pengisiannya bisa ditunda hingga nanti

LateInitializationError : Kesalahan yang terjadi saat program berjalan jika Anda membaca variabel late sebelum nilainya sempat diisi

Lazy Initialization : Ekspresi pengisi nilai pada variabel late baru akan dieksekusi saat variabel tersebut pertama kali diakses

## Example
 
###  code snipet 1
Mendeklarasikan variabel late terlebih dahulu, lalu mengisi nilainya di baris berikutnya sebelum dicetak
```
void main() {
  late String name; // Belum diisi nilainya, tidak error karena ada 'late'

  name = 'Andi';    // Nilai diisi sebelum digunakan
  print(name);      // Hasil: Andi
}
```
###  code snipet 2
Menggunakan late final untuk variabel yang nilainya baru diketahui belakangan, tetapi setelah diisi tidak boleh diubah lagi
```
void main() {
  late final String city;

  city = 'Jakarta'; // Pengisian pertama berhasil
  print(city);      // Hasil: Jakarta
  // city = 'Bandung'; // Akan error jika diaktifkan karena 'final' hanya boleh diisi 1 kali
}
```
###  code snipet 3
Contoh lazy initialization: fungsi hitungNilai() baru akan dijalankan saat variabel total benar-benar dipanggil di print(total)
```
int hitungNilai() {
  print('Fungsi dijalankan!');
  return 100;
}

void main() {
  late int total = hitungNilai(); // Fungsi belum jalan di sini
  print('Program mulai');
  print(total); // Fungsi baru jalan di sini. Output: "Fungsi dijalankan!" lalu "100"
}
```
###  code snipet 4
Menggunakan late di dalam sebuah class untuk properti yang nilainya diisi melalui metode terpisah setelah objek dibuat
```
class User {
  late String username;

  void setUsername(String name) {
    username = name;
  }
}

void main() {
  User user = User();
  user.setUsername('budi_99');
  print(user.username); // Hasil: budi_99
}
```
###  code snipet 5
Contoh kesalahan logika yang harus dihindari: membaca variabel late sebelum diisi akan memicu LateInitializationError
```
void main() {
  late String message;

  // Baris di bawah ini akan menyebabkan runtime error: LateInitializationError
  // karena 'message' dibaca sebelum sempat diberi nilai.
  print(message);
}
```
## Security and Privacy
Penggunaan kata kunci late harus dipakai dengan hati-hati untuk menjaga kestabilan dan keamanan
1. Risiko Aplikasi Berhenti Mendadak (Crash / DoS): Karena Dart menunda pemeriksaan pengisian nilai hingga saat program berjalan (runtime), kelalaian dalam mengisi variabel late akan menyebabkan LateInitializationError yang langsung menghentikan aplikasi pengguna

2. Pengganti yang Lebih Aman: Jika ada kemungkinan sebuah variabel memang belum memiliki nilai saat program berjalan, lebih aman menggunakan tipe nullable (misalnya String?) dibandingkan memaksakan penggunaan late

## Technical Summary
Kata kunci late memindahkan tanggung jawab pemeriksaan inisialisasi variabel dari tahap compile-time ke tahap runtime

Dengan lazy initialization, late dapat menghemat memori dan waktu eksekusi jika variabel tersebut menyimpan hasil proses berat yang ternyata tidak selalu dipakai

Kombinasi late final sangat berguna untuk properti objek yang hanya dihitung sekali saat pertama kali dibutuhkan

## Spesifications
Bahasa Pemrograman: Dart

Tipe Kata Kunci: Modifier deklarasi variabel

Penanganan Error: Melempar runtime error LateInitializationError jika variabel diakses sebelum diinisialisasi atau jika variabel late final diisi lebih dari satu kali

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
| Flutter (Android & iOS) | didukung penuh| Sering digunakan untuk AnimationController atau variabel yang diinisialisasi di initState() |
| Dart Web (JavaScript) | didukung penuh | Berjalan normal saat dikompilasi ke JavaScript untuk aplikasi webv |
| Dart Server / CLI | didukung penuh | Berjalan optimal di Dart VM untuk aplikasi backend maupun command linee |
| Flutter Desktop |didukung penuh| Kompatibel penuh untuk aplikasi Windows, macOS, dan Linuxy |

## Reference
W3Schools. (n.d.). Dart late keyword. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/dart/dart_late.php
