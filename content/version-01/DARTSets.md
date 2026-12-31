---
date: 2026-12-28
title: "Dart Sets"
group: "Dart"
sorts: 35
terms: "Programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi struktur data Set di Dart untuk menyimpan koleksi elemen unik tanpa duplikasi."
---

## General
`Set` dalam bahasa pemrograman Dart adalah koleksi objek tidak berurutan yang hanya menyimpan elemen-elemen unik. Jika elemen yang sama dimasukkan lebih dari satu kali ke dalam `Set`, Dart secara otomatis mengabaikan nilai duplikat tersebut sehingga setiap item di dalamnya dijamin berbeda.

## Attribute
Beberapa metode dan properti utama dalam modul Dart Sets meliputi:<br>
• `{}` atau `<T>{}`: Sintaksis literal untuk membuat `Set` dengan elemen awal atau `Set` kosong bertipe spesifik.<br>
• add(value) & addAll(elements): Menambahkan satu elemen baru atau beberapa elemen sekaligus ke dalam `Set`.<br>
• remove(value): Menghapus elemen tertentu dari dalam `Set`.<br>
• contains(value): Memeriksa apakah suatu nilai ada di dalam `Set` (mengembalikan `true` atau `false`).<br>
• union(other) & intersection(other): Operasi himpunan untuk menggabungkan dua `Set` atau mencari elemen irisan yang sama di antara keduanya.<br>

## Example

### code snipet 1
```dart
// Membuat Set dasar (elemen duplikat otomatis diabaikan)
void main() {
  var buah = {'apel', 'pisang', 'jeruk', 'apel'};
  print(buah); // Output: {apel, pisang, jeruk}
}
```
### code snipet 2
```dart
// Membuat Set kosong dengan tipe data eksplisit
void main() {
  var angka = <int>{};
  angka.add(10);
  angka.add(20);
  print(angka); // Output: {10, 20}
}
```

### code snipet 3
```dart
// Menambah banyak item sekaligus dengan addAll()
void main() {
  var warna = {'merah', 'biru'};
  warna.addAll({'hijau', 'kuning'});
  print(warna); // Output: {merah, biru, hijau, kuning}
}
```

### code snipet 4
```dart
// Menghapus item dengan remove() dan mengecek keberadaan dengan contains()
void main() {
  var warna = {'merah', 'biru', 'hijau'};
  warna.remove('biru');
  print(warna.contains('merah')); // Output: true
}
```

### code snipet 5
```dart
// Operasi himpunan: union (gabungan) dan intersection (irisan)
void main() {
  var setA = {1, 2, 3};
  var setB = {3, 4, 5};
  print(setA.union(setB));        // Output: {1, 2, 3, 4, 5}
  print(setA.intersection(setB)); // Output: {3}
}
```
## Security and Privacy

- **Validasi data unik**: `Set` memang mencegah duplikasi elemen secara otomatis, namun tidak memvalidasi keamanan isi data (seperti input berbahaya atau karakter injeksi) sebelum dimasukkan ke dalam koleksi.
- **Immutability saat berbagi data**: Jika `Set` berisi daftar izin (*role/permissions*), bungkus dengan `Set.unmodifiable(...)` agar tidak bisa diubah secara tidak sengaja maupun oleh modul lain di runtime.
- **Jangan simpan data sensitif di log**: Memanggil `.toString()` pada `Set` yang menyimpan token, email, atau ID pengguna berisiko membocorkan data pribadi ke file log atau konsol debug.

## Technical Summary
• Kurung Kurawal Kosong `{}`: Dalam Dart, penulisan `var x = {};` tanpa tipe data akan dianggap sebagai `Map` kosong, bukan `Set`, sehingga `Set` kosong wajib ditulis dengan tipe eksplisit seperti `var x = <String>{};`.<br>
• Pencarian Cepat: Struktur `LinkedHashSet` bawaan Dart menyimpan urutan penyisipan elemen sekaligus memberikan waktu pencarian elemen (`contains`) yang sangat cepat ($O(1)$).

## Spesifications
• Dart Language Specification (ECMA-408) — Mengatur sintaksis literal koleksi (`Set` literals) dan tipe generik `Set<E>`.<br>
• Dart Core Library (`dart:core` — `Set<E>` class) — Menyediakan antarmuka standar operasi himpunan pada Dart SDK.

## Compability

| Lingkungan / Fitur | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Dart SDK (2.2 – 3.x) | Didukung Penuh | Dukungan penuh literal `{}` untuk `Set` sejak Dart 2.2. |
| Flutter Framework | Didukung Penuh | Digunakan untuk menyaring daftar data unik sebelum dirender ke widget. |
| Dart Web (`dart2js` / Wasm) | Didukung Penuh | Kompatibel di seluruh browser modern. |

## Reference
• Refsnes Data. (2026). Dart Sets. W3Schools. w3schools.com<br>
