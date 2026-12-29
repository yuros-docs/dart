---
Date: 2026-12-28
Title: "Dart Break/Continue"
Group: "Dart"
Sorts: 28
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan pernyataan kontrol alur break dan continue untuk mengatur eksekusi perulangan di Dart."
---

## General
Pernyataan `break` dan `continue` dalam bahasa pemrograman Dart digunakan untuk mengubah alur eksekusi normal di dalam struktur perulangan (`for`, `while`, dan `do-while`). Perintah `break` menghentikan perulangan secara menyeluruh, sedangkan `continue` melewati satu iterasi tertentu dan langsung melanjutkan ke iterasi berikutnya.

## Attribute
Beberapa pernyataan dan mekanisme kontrol dalam modul Dart Break/Continue meliputi:<br>
• break: Menghentikan eksekusi blok perulangan secara seketika dan memindahkan kontrol program ke baris kode setelah blok perulangan.<br>
• continue: Mengabaikan sisa pernyataan pada iterasi saat ini dan langsung melompat ke evaluasi iterasi berikutnya.<br>
• Label Loop (Opsional): Penanda khusus pada perulangan bersarang (*nested loop*) yang memungkinkan `break` atau `continue` menargetkan perulangan terluar.<br>

## Example

Conain of example of code

###  Contoh 1
![Dart-Break-Continue 1](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-break-continue1.png)

###  Contoh 2
![Dart-Break-Continue 2](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-break-continue2.png)

###  Contoh 3
![Dart-Break-Continue 3](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-break-continue3.png)

###  Contoh 4
![Dart-Break-Continue 4](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-break-continue4.png)

###  Contoh 5
![Dart-Break-Continue 5](https://github.com/fais-lib/remed-algo/blob/main/dart/images/dart-break-continue5.png)

## Spesifications
• Dart Language Specification (ECMA-408) — Mendefinisikan aturan *jump statements* (`break` dan `continue`) serta cakupan target perulangan atau `switch` yang valid.<br>
• Dart Analyzer Lints — Menyediakan aturan pemeriksaan statis untuk mendeteksi kode tidak terjangkau (*dead code*) setelah pernyataan `break` atau `continue`.

## Compability

| Fitur / Lingkungan | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Dart VM (JIT & AOT) | Didukung Penuh | Mendukung `break`, `continue`, dan *labeled loops* di semua versi Dart. |
| Flutter Framework | Didukung Penuh | Berjalan normal untuk penyaringan dan penghentian proses iterasi data. |
| Dart Web (`dart2js` / Wasm) | Didukung Penuh | Diterjemahkan secara akurat ke struktur kontrol alur JavaScript dan Wasm. |

## Reference
• Refsnes Data. (2026). Dart Break and Continue. W3Schools. w3schools.com<br>