---
date: 2026-12-27T20:00:00+07:00
title: "DART SWITCH"
group: "DART"
sorts: 27
terms: "programing, DART, DART Switch"
owner: Habil Aditya Darmawan
description: "dokumentasi penjelasan Switch dalam DART"
---

## General

### DART SWITCH
Alih-alih menulis banyak pernyataan if...else, kita dapat menggunakan pernyataan switch. Pernyataan switch memilih satu dari sekian banyak blok kode untuk dijalankan:

```
switch (value) {
  case a:
    // code block
  case b:
    // code block
  default:
    // code block
}
```

Beginilah cara kerjanya: Dart membaca nilai switch satu kali. Dart membandingkan nilai tersebut dengan setiap case, dari atas ke bawah. Jika ditemukan kecocokan, Dart akan menjalankan kode dalam case tersebut, lalu keluar dari switch. Jika tidak ada case yang cocok, Dart akan menjalankan kode default (jika ada).

## Attribute
DART Switch berfungsi untuk memilih satu blok kode berdasarkan kecocokan suatu nilai dengan `case`. Kata kunci yang digunakan meliputi `switch`, `case`, dan `default`, serta operator `||`.

## Example

### code snippet 1
 
Menggunakan nomor hari untuk mencetak nama hari. Hanya *case* yang cocok yang dijalankan, sehingga `break` tidak diperlukan.
 
```
void main() {
  final day = 4;
  switch (day) {
    case 1:
      print('Monday');
    case 2:
      print('Tuesday');
    case 3:
      print('Wednesday');
    case 4:
      print('Thursday');
    case 5:
      print('Friday');
    case 6:
      print('Saturday');
    case 7:
      print('Sunday');
  }
}
```
 
Hasil:
 
```
Thursday
```
 
### code snippet 2
 
Kata kunci `default` dijalankan jika tidak ada *case* yang cocok, dan harus diletakkan paling akhir:
 
```
void main() {
  final day = 9;
  switch (day) {
    case 6:
      print('Today is Saturday');
    case 7:
      print('Today is Sunday');
    default:
      print('Looking forward to the weekend');
  }
}
 
```
 
Hasil:
 
```
Looking forward to the weekend
```
 
### code snippet 3
 
*Case* kosong akan menggunakan kode dari *case* berikutnya, sehingga beberapa nilai dapat berbagi kode yang sama:
 
```
void main() {
  final day = 'Sunday';
  switch (day) {
    case 'Saturday':
    case 'Sunday':
      print('Weekend');
    default:
      print('Weekday');
  }
}
```
 
Hasil:
 
```
Weekend
```
 
### code snippet 4
 
Beberapa nilai dapat ditempatkan dalam satu `case` menggunakan `||`, yang berarti "atau":
 
```
void main() {
  final fruit = 'lemon';
  switch (fruit) {
    case 'apple' || 'cherry' || 'strawberry':
      print('$fruit is red');
    case 'banana' || 'lemon':
      print('$fruit is yellow');
    default:
      print('I do not know the color of $fruit');
  }
}
```
 
Hasil:
 
```
lemon is yellow
```
 
### code snippet 5
 
Nilai `switch` dapat berupa *string*, dan setiap `case` dapat menjalankan lebih dari satu pernyataan:
 
```
void main() {
  final command = 'start';
  switch (command) {
    case 'start':
      print('Starting the engine...');
      print('The car is running.');
    case 'stop':
      print('Stopping the engine...');
      print('The car is parked.');
    default:
      print('Unknown command: $command');
  }
}
```
 
Hasil:
 
```
Starting the engine...
The car is running.
```

## Security and Privacy
Dokumentasi sumber tidak menjelaskan dampak khusus penggunaan DART Switch terhadap keamanan maupun privasi data. Oleh karena itu, tidak ada ketentuan keamanan atau privasi khusus yang dapat dicantumkan berdasarkan sumber tersebut.

## Technical Summary
Pernyataan `switch` membandingkan satu nilai dengan beberapa `case` dan hanya menjalankan blok yang cocok, tanpa memerlukan `break`.

## Spesifications
Tidak ada spesifikasi khusus yang di berikan oleh sumber

## Compability

| Fitur atau Versi | Kompatibilitas | Keterangan |
|----|----|----|
| `switch`, `case`, `default` | Didukung | Tersedia dalam Dart. |
| `case` berisi tanpa `break` | Dart 3.0 ke atas | Versi bahasa sebelumnya memerlukan `break` atau pernyataan keluar lain. |
| Pola `\|\|` pada `case` | Dart 3.0 ke atas | Menggabungkan beberapa pola dalam satu `case`. |
| `switch` expression | Dart 3.0 ke atas | Bentuk `switch` yang menghasilkan nilai. |
| Flutter | Didukung | Mengikuti versi bahasa Dart yang digunakan proyek. |

## Reference

- W3Schools. (n.d.). DART Switch.
  https://www.w3schools.com/dart/dart_switch.php
