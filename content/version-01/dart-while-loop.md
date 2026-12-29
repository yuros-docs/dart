---
Date: 2026-12-27
Title: "Dart While Loop"
Group: "Dart"
Sorts: 26
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan struktur perulangan while dan do-while dalam bahasa pemrograman Dart."
---

## General
Perulangan `for` dalam bahasa pemrograman Dart digunakan ketika jumlah iterasi atau perulangan sudah diketahui secara pasti. Dart juga mendukung perulangan bersarang (*nested loop*) serta perulangan `for-in` untuk menelusuri setiap elemen di dalam koleksi data seperti `List` atau `Set`.

## Attribute
Beberapa bagian dan variasi utama dalam modul Dart For Loop meliputi:<br>
• Statement 1 (Inisialisasi): Dijalankan satu kali sebelum blok perulangan dimulai untuk mendeklarasikan variabel penghitung.<br>
• Statement 2 (Kondisi): Dievaluasi sebelum setiap iterasi dijalankan; perulangan berhenti jika bernilai `false`.<br>
• Statement 3 (Increment/Decrement): Dijalankan setiap kali blok kode selesai dieksekusi untuk memperbarui nilai variabel penghitung.<br>
• for-in Loop: Bentuk ringkas perulangan untuk membaca elemen koleksi (`Iterable`) secara berurutan tanpa indeks manual.<br>


## Example

Conain of example of code

###  Contoh 1
![Dart-For-Loop 1](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-while-loop1.png)

###  Contoh 2
![Dart-For-Loop 2](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-while-loop2.png)

###  Contoh 3
![Dart-For-Loop 3](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-while-loop3.png)

###  Contoh 4
![Dart-For-Loop 4](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-while-loop4.png)

###  Contoh 5
![Dart-For-Loop 5](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-while-loop5.png)

## Technical Summary
• Pre-Test vs Post-Test Loop: Perulangan `while` merupakan *pre-test loop* (memeriksa kondisi di awal), sedangkan `do-while` merupakan *post-test loop* (memeriksa kondisi di akhir iterasi).<br>
• Mutabilitas Variabel: Variabel kontrol perulangan wajib dideklarasikan menggunakan `var` atau tipe eksplisit seperti `int` karena nilainya terus diperbarui setiap iterasi.

## Spesifications
• Dart Language Specification (ECMA-408) — Standar resmi yang mengatur sintaksis serta semantik evaluasi ekspresi boolean pada pernyataan `while` dan `do-while`.<br>
• Dart SDK (Sound Null Safety) — Mewajibkan kondisi di dalam `while (...)` bertipe `bool` non-nullable untuk mencegah kesalahan *runtime*.

## Compability

| Fitur / Lingkungan | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Dart VM (JIT & AOT) | Didukung Penuh | Mendukung `while` dan `do-while` pada kompilasi *native* maupun *development*. |
| Flutter Framework | Didukung Penuh | Digunakan untuk pemrosesan logika latar belakang dan iterasi data. |
| Dart Web (`dart2js` / Wasm) | Didukung Penuh | Ditranspilasi langsung menjadi konstruksi `while` standar JavaScript/Wasm. |

## Reference
• Refsnes Data. (2026). Dart While Loop. W3Schools. w3schools.com<br>