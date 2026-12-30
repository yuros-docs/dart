---
date: 2026-12-24T09:00:00+07:00
title: "Dart Break/Continue"
group: "Dart"
sorts: 28
terms: "programing"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi penggunaan pernyataan kontrol alur break dan continue untuk mengatur eksekusi perulangan di Dart."
---

## General
Pernyataan `break` dan `continue` dalam bahasa pemrograman Dart digunakan untuk mengubah alur eksekusi normal di dalam struktur perulangan (`for`, `while`, dan `do-while`). Perintah `break` menghentikan perulangan secara menyeluruh, sedangkan `continue` melewati satu iterasi tertentu dan langsung melanjutkan ke iterasi berikutnya.

## Attribute
Beberapa pernyataan dan mekanisme kontrol dalam modul Dart Break/Continue meliputi:<br>
• break: Menghentikan eksekusi blok perulangan secara seketika dan memindahkan kontrol program ke baris kode setelah blok perulangan.<br>
• continue: Mengabaikan sisa pernyataan pada iterasi saat ini dan langsung melompat ke evaluasi iterasi berikutnya.<br>
• Label Loop (Opsional): Penanda khusus pada perulangan bersarang (*nested loop*) yang memungkinkan `break` atau `continue` menargetkan perulangan terluar.<br>

## Example

###  code snipet 1
```dart
void main() {
  for (var i = 0; i < 10; i++) {
    if (i == 4) {
      break;
    }
    print('Break for: $i');
  }
}
```

###  code snipet 2
```dart
void main() {
  final buah = ['apel', 'pisang', 'ceri', 'mangga'];
  for (final item in buah) {
    if (item == 'ceri') {
      print('Ditemukan: $item');
      break;
    }
  }
}
```

###  code snipet 3
```dart
void main() {
  int counter = 1;
  while (counter <= 10) {
    if (counter == 3) {
      break;
    }
    print('Break while: $counter');
    counter++;
  }
}
```

###  code snipet 4
```dart
void main() {
  for (var i = 1; i <= 5; i++) {
    if (i == 3) {
      continue;
    }
    print('Continue for: $i');
  }
}
```

###  code snipet 5
```dart
void main() {
  int n = 0;
  while (n < 6) {
    n++;
    if (n % 2 == 0) {
      continue;
    }
    print('Ganjil (continue while): $n');
  }
}
```

## Security and Privacy
• Menghindari Infinite Loop pada `while`: Saat menggunakan `continue` di dalam `while` atau `do-while`, pembaruan variabel penghitung (`i++`) harus ditempatkan sebelum pernyataan `continue` agar kondisi tidak terjebak pada nilai yang sama selamanya.<br>
• Kejelasan Alur Kontrol: Penggunaan `break` dan `continue` yang terlalu bertingkat tanpa kondisi jelas dapat menyulitkan proses audit logika program.

## Technical Summary
• Optimasi Pencarian Data: Pernyataan `break` meningkatkan efisiensi eksekusi ketika mencari data dalam daftar besar karena iterasi langsung dihentikan segera setelah elemen yang dicari ditemukan.<br>
• Perilaku Lompatan Iterasi: Pada `for` loop, `continue` langsung menjalankan ekspresi pembaruan (*Statement 3*), sedangkan pada `while` loop, `continue` langsung kembali memeriksa ekspresi kondisi.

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
- Refsnes Data. (2026). Dart Break and Continue. W3Schools. w3schools.com
