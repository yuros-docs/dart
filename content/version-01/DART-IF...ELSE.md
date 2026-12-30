---
date: 2026-12-27T11:00:00+07:00
title: "DART IF...ELSE"
group: "DART"
sorts: 26
terms: "programing, DART, DART If..Else"
owner: Habil Aditya Darmawan
description: "dokumentasi penjelasan If...Else dalam DART"
---

## General

### DART IF...ELSE
Sebuah program sering kali harus membuat pilihan. Pernyataan if memungkinkan Dart untuk menjalankan blok kode hanya ketika suatu kondisi bernilai benar (true). Kondisi adalah ekspresi yang menghasilkan nilai bool, yaitu true atau false. Anda sering kali menyusun kondisi menggunakan operator perbandingan, seperti <, >, ==, dan !=. Dart memiliki pernyataan kondisional berikut:

if menjalankan blok kode ketika suatu kondisi bernilai benar (true)
else menjalankan blok kode ketika kondisi yang sama bernilai salah (false)
else if menguji kondisi baru ketika kondisi pertama bernilai salah (false)

## Attribute
DART If...Else berfungsi untuk menjalankan blok kode berdasarkan kondisi bernilai `bool`. Kata kunci yang digunakan meliputi `if`, `else`, dan `else if`, serta operator `?:` dan `&&`.

## Example

### code snippet 1
 
Menguji apakah 20 lebih besar daripada 18:
 
```
void main() {
  if (20 > 18) {
    print('20 is greater than 18');
  }
}
```
 
Hasil:
 
```
20 is greater than 18
```
 
### code snippet 2
 
Kondisi `if` juga dapat menguji nilai variabel:
 
```
void main() {
  final x = 20;
  final y = 18;
  if (x > y) {
    print('x lebih daripada y');
  }
}
```
 
Hasil:
 
```
x lebih daripada y
```
 
### code snippet 3
 
Kondisi harus bernilai `bool`. Angka tidak dianggap *true* atau *false*, sehingga kode berikut menghasilkan kesalahan:
 
```
void main() {
  final count = 1; 
  if (count) {
    print('count tidak bernilai nol'); 
  }
}
```
 
Hasil:
 
```
main.dart:3:7: Error: A value of type 'int' can't be assigned to a variable of type 'bool'.
  if (count) {
      ^
```
 
### code snippet 4
 
Blok `else` dijalankan ketika kondisi bernilai *false*. Nilai `time` adalah 20, sehingga `time < 18` bernilai *false* dan Dart melewati blok pertama.
 
```
void main() {
  final time = 20;
  if (time < 18) {
    print('Good day.');
  } else {
    print('Good evening.');
  }
}
```
 
Hasil:
 
```
Good evening.
```
 
### code snippet 5
 
Gunakan `else if` untuk menguji kondisi baru. Dart memeriksa kondisi dari atas ke bawah dan hanya menjalankan blok pertama yang bernilai *true*.
 
```
void main() {
  final time = 16;
  if (time < 10) {
    print('Good morning.');
  } else if (time < 18) {
    print('Good day.');
  } else {
    print('Good evening.');
  }
}
```
 
Hasil:
 
```
Good day.
```
 
### code snippet 6
 
Bagian `else if` dapat digunakan sebanyak yang diperlukan:
 
```
void main() {
  final score = 72;
  if (score >= 90) {
    print('Grade A');
  } else if (score >= 80) {
    print('Grade B');
  } else if (score >= 70) {
    print('Grade C');
  } else {
    print('Grade F');
  }
}
```
 
Hasil:
 
```
Grade C
```
 
### code snippet 7
 
*Nested if* atau `if` bersarang adalah pernyataan `if` yang ditempatkan di dalam pernyataan `if` lain:
 
```
void main() {
  final age = 25;
  final hasTicket = true;
  if (age >= 18) {
    print('You are an adult.');
    if (hasTicket) {
      print('You can enter the concert.');
    } else {
      print('You need a ticket.');
    }
  }
}
```
 
Hasil:
 
```
You are an adult.
You can enter the concert.
```
 
### code snippet 8
 
Dua pemeriksaan dapat digabungkan dengan operator logika `&&`:
 
```
void main() {
  final age = 25;
  final hasTicket = true;
  if (age >= 18 && hasTicket) {
    print('You can enter the concert.');
  }
}
```
 
Hasil:
 
```
You can enter the concert.
```
 
### code snippet 9
 
Memilih nilai variabel `greeting` menggunakan `if...else`:
 
```
void main() {
  final time = 20;
  String greeting;
  if (time < 18) {
    greeting = 'Good day.';
  } else {
    greeting = 'Good evening.';
  }
  print(greeting);
}
```
 
Hasil:
 
```
Good evening.
```
 
### code snippet 10
 
Penulisan yang sama dalam bentuk lebih singkat menggunakan operator ternary:
 
```
void main() {
  final time = 20;
  final greeting = time < 18 ? 'Good day.' : 'Good evening.';
  print(greeting);
}
```
 
Hasil:
 
```
Good evening.
```

## Security and Privacy
Dokumentasi sumber tidak menjelaskan dampak khusus penggunaan DART If...Else terhadap keamanan maupun privasi data. Oleh karena itu, tidak ada ketentuan keamanan atau privasi khusus yang dapat dicantumkan berdasarkan sumber tersebut.

## Technical Summary
Pernyataan `if`, `else if`, dan `else` digunakan untuk mengambil keputusan berdasarkan kondisi bernilai `bool`. Operator ternary menyingkat pemilihan di antara dua nilai.

## Spesifications
Tidak ada spesifikasi khusus yang di berikan oleh sumber

## Compability
| Fitur atau Teknologi | Kompatibilitas | Keterangan |
|----|----|----|
| `if`, `else if`, `else` | Didukung | Kondisi harus bernilai `bool`. |
| Operator ternary `?:` | Didukung | Dipakai untuk memilih satu dari dua nilai. |
| `if-case` | Dart 3.0 ke atas | Mencocokkan nilai dengan sebuah pola. |
| Flutter | Didukung | Menggunakan bahasa Dart sehingga percabangan yang sama dapat dipakai. |

## Reference

- W3Schools. (n.d.). DART If...Else.
  https://www.w3schools.com/dart/dart_if_else.php
