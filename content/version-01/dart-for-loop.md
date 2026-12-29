---
Date: 2026-12-27
Title: "Dart For Loop"
Group: "Dart"
Sorts: 27
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan struktur perulangan for dan for-in dalam bahasa pemrograman Dart."
---

## General
Perulangan `while` dalam bahasa pemrograman Dart digunakan untuk mengeksekusi blok kode secara berulang selama kondisi yang ditentukan bernilai `true`. Selain `while`, Dart juga menyediakan varian `do-while` yang memastikan blok kode dijalankan minimal satu kali sebelum kondisi diperiksa.

## Attribute
Beberapa komponen dan jenis perulangan utama dalam modul Dart While Loop meliputi:<br>
• while (condition): Mengevaluasi kondisi boolean terlebih dahulu sebelum mengeksekusi blok kode di dalamnya.<br>
• do { ... } while (condition): Menjalankan blok kode satu kali terlebih dahulu, kemudian mengulanginya selama kondisi bernilai `true`.<br>
• Variabel Penghitung (Counter): Variabel bertipe `var` atau `int` (bukan `final`/`const`) yang nilainya diubah di dalam loop agar kondisi berhenti dapat tercapai.<br>

## Example

Conain of example of code

###  Contoh 1
![Dart-While-Loop 1](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-for-loop1.png)

###  Contoh 2
![Dart-While-Loop 2](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-for-loop2.png)

###  Contoh 3
![Dart-While-Loop 3](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-for-loop3.png)

###  Contoh 4
![Dart-While-Loop 4](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-for-loop4.png)

###  Contoh 5
![Dart-While-Loop 5](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-for-loop5.png)


## Technical Summary
• Block Scope Variabel: Variabel penghitung yang dideklarasikan di dalam kurung `for (var i = 0; ...)` hanya berlaku di dalam cakupan (*scope*) blok perulangan tersebut.<br>
• Iterasi Koleksi dengan `for-in`: Lebih aman dan mudah dibaca dibandingkan `for` berbasis indeks saat hanya membutuhkan nilai elemen tanpa memodifikasi struktur koleksi.

## Spesifications
• Dart Language Specification (ECMA-408) — Mengatur perilaku standar `for` loop klasik serta protokol `Iterable` untuk perulangan `for-in`.<br>
• Dart Core Library (`dart:core`) — Menyediakan antarmuka `Iterable` dan `Iterator` yang menjadi dasar kerja perulangan pada objek koleksi.

## Compability

| Fitur / Lingkungan | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Dart VM (JIT & AOT) | Didukung Penuh | Mendukung `for`, *nested loop*, dan `for-in` secara optimal. |
| Flutter Framework | Didukung Penuh | Sering digunakan bersama *collection-for* untuk merender daftar widget dinamis. |
| Dart Web (`dart2js` / Wasm) | Didukung Penuh | Kompatibel penuh di seluruh browser modern melalui kompilasi web Dart. |

## Reference
• Refsnes Data. (2026). Dart For Loop. W3Schools. w3schools.com<br>