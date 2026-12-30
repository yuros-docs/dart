---
date: 2026-12-24T09:00:00+07:00
title: "Dart For Loop"
group: "Dart"
sorts: 27
terms: "programing"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi penggunaan struktur perulangan for dan for-in dalam bahasa pemrograman Dart."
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

###  code snipet 1
```dart
void main() {
  for (var i = 0; i < 5; i++) {
    print('For dasar: $i');
  }
}
```

###  code snipet 2
```dart
void main() {
  for (int i = 0; i <= 10; i += 2) {
    print('Bilangan genap: $i');
  }
}
```

###  code snipet 3
```dart
void main() {
  for (int i = 5; i >= 1; i--) {
    print('Mundur: $i');
  }
}
```

###  code snipet 4
```dart
void main() {
  for (int baris = 1; baris <= 3; baris++) {
    String bintang = '';
    for (int kolom = 1; kolom <= baris; kolom++) {
      bintang += '* ';
    }
    print(bintang);
  }
}
```

###  code snipet 5
```dart
void main() {
  var daftarBuku = ['Algoritma', 'Basis Data', 'Pemrograman Web'];
  for (var buku in daftarBuku) {
    print('Buku: $buku');
  }
}
```

## Security and Privacy
• Pencegahan Out-of-Bounds Error: Saat melakukan iterasi indeks pada koleksi data, batas kondisi harus disesuaikan dengan panjang koleksi (`.length`) agar tidak memicu pengecualian *RangeError*.<br>
• Kompleksitas Komputasi: Penggunaan *nested for loop* pada data berukuran besar berpotensi meningkatkan kompleksitas waktu menjadi $O(n^2)$ yang dapat memperlambat respons aplikasi.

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
- Refsnes Data. (2026). Dart For Loop. W3Schools. w3schools.com
