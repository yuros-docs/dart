---
date: 2026-12-24T09:00:00+07:00
title: "Dart While Loop"
group: "Dart"
sorts: 26
terms: "programing"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi penggunaan struktur perulangan while dan do-while dalam bahasa pemrograman Dart."
---

## General
Perulangan `while` dalam bahasa pemrograman Dart digunakan untuk mengeksekusi blok kode secara berulang selama kondisi yang ditentukan bernilai `true`. Selain `while`, Dart juga menyediakan varian `do-while` yang memastikan blok kode dijalankan minimal satu kali sebelum kondisi diperiksa.

## Attribute
Beberapa komponen dan jenis perulangan utama dalam modul Dart While Loop meliputi:<br>
• while (condition): Mengevaluasi kondisi boolean terlebih dahulu sebelum mengeksekusi blok kode di dalamnya.<br>
• do { ... } while (condition): Menjalankan blok kode satu kali terlebih dahulu, kemudian mengulanginya selama kondisi bernilai `true`.<br>
• Variabel Penghitung (Counter): Variabel bertipe `var` atau `int` (bukan `final`/`const`) yang nilainya diubah di dalam loop agar kondisi berhenti dapat tercapai.<br>

## Example

###  code snipet 1
```dart
void main() {
  var i = 0;
  while (i < 5) {
    print('While dasar: $i');
    i++;
  }
}
```

###  code snipet 2
```dart
void main() {
  int hitungMundur = 3;
  while (hitungMundur > 0) {
    print('Hitung mundur: $hitungMundur');
    hitungMundur--;
  }
}
```

###  code snipet 3
```dart
void main() {
  int angka = 1;
  int total = 0;
  while (angka <= 5) {
    total += angka;
    angka++;
  }
  print('Total penjumlahan: $total');
}
```

###  code snipet 4
```dart
void main() {
  int x = 0;
  do {
    print('Do-While ke-$x');
    x++;
  } while (x < 3);
}
```

###  code snipet 5
```dart
void main() {
  int nilai = 10;
  do {
    print('Tetap jalan sekali meski nilai = $nilai');
    nilai++;
  } while (nilai < 5);
}
```

## Security and Privacy
• Pencegahan Infinite Loop (Denial of Service): Kondisi perulangan yang tidak pernah bernilai `false` akan menyebabkan *infinite loop* yang menghabiskan memori dan CPU perangkat hingga aplikasi mengalami *hang* atau *crash*.<br>
• Validasi Batas Iterasi: Ketika kondisi perulangan bergantung pada input eksternal, wajib diterapkan batas maksimum iterasi untuk mencegah penyalahgunaan sumber daya.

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
- Refsnes Data. (2026). Dart While Loop. W3Schools. w3schools.com
