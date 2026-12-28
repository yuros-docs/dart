---
date: 2026-12-28T21:23:00+07:00
title: Dart Lists
group: Dart
sorts: 31
terms: programing
owner: Alisa Andini Berliana Fitri
description: Creating and using lists to store multiple values in a single Dart variable
---

## General

List menyimpan banyak nilai dalam satu variabel. Nilai-nilai di dalamnya disebut item atau elemen.
List dibuat dengan menuliskan item di dalam kurung siku `[]` yang dipisahkan koma. Elemen disimpan secara berurutan dan boleh berisi nilai yang sama lebih dari satu kali. Di banyak bahasa pemrograman lain, struktur ini disebut array.

Setiap list memiliki tipe untuk elemennya. Dart dapat menentukan tipe secara otomatis, atau tipenya ditulis sendiri dengan `List<Type>`. 
Properti `length` menunjukkan jumlah item, sedangkan `isEmpty` dan `isNotEmpty` menunjukkan apakah list berisi item atau tidak.

List yang dibuat dengan `[]` dapat diperluas (growable). List dengan panjang tetap dibuat dengan `List.filled()`: elemennya bisa diubah, tetapi tidak bisa ditambah atau dihapus. List `const` sama sekali tidak dapat diubah.

**Jenis list**

| Jenis | Cara membuat | Ubah elemen | Tambah atau hapus elemen |
| --- | --- | --- | --- |
| Growable | `[]` | Bisa | Bisa |
| Fixed-length | `List.filled()` | Bisa | Tidak bisa |
| Unmodifiable | `const` atau `List.unmodifiable()` | Tidak bisa | Tidak bisa |

**List kosong**

Untuk membuat list kosong, tuliskan tipenya sebelum tanda kurung, misalnya `<String>[]`. Metode `add()` menambahkan item baru di bagian akhir list.

### Perbedaan final dan const

Variabel `final` tidak dapat menunjuk ke list baru, tetapi elemen di dalam list tetap dapat diubah. List `const` sama sekali tidak dapat diubah. Jika nilainya baru diketahui saat program dijalankan, gunakan `List.unmodifiable()` untuk membuat salinan yang tidak dapat diubah.

**Pesan kesalahan**

| Kesalahan | Pesan |
| --- | --- |
| Menambahkan angka ke `List<String>` | `The argument type 'int' can't be assigned to the parameter type 'String'.` |
| Menambah item ke list fixed-length | `Unsupported operation: Cannot add to a fixed-length list` |
| Menambah item ke list `const` | `Unsupported operation: Cannot add to an unmodifiable list` |

## Attribute
---

## Example

### code snipet 1

**Membuat list.**

```dart
void main() {
  final buah = ['apel', 'pisang', 'ceri'];
  print(buah); // [apel, pisang, ceri]
}
```

### code snipet 2

**List dengan nilai yang sama.**

```dart
void main() {
  final nilai = [80, 90, 80, 70];
  print(nilai); // [80, 90, 80, 70]
}
```

### code snipet 3

**List dengan tipe.**

```dart
void main() {
  List<String> mobil = ['Volvo', 'BMW', 'Ford'];
  print(mobil); // [Volvo, BMW, Ford]
}
```

### code snipet 4

**Panjang list.**

```dart
void main() {
  final hewan = ['kucing', 'ayam'];
  print(hewan.length); // 2
  print(hewan.isEmpty); // false
}
```

### code snipet 5

**List dengan panjang tetap.**

```dart
void main() {
  final kursi = List.filled(3, 'kosong');
  kursi[1] = 'terisi';
  print(kursi); // [kosong, terisi, kosong]
}
```

## Security and Privacy

---

## Technical Summary

List di Dart adalah kumpulan elemen berurutan dan bertipe. Kemampuan untuk diubah bergantung pada jenisnya: growable, fixed-length, atau unmodifiable.

## Spesifications

---

## Compability

---

## Reference

W3Schools. (nd). Daftar Dart . W3Schools. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/dart/dart_lists.php
Pemrograman Dart - daftar . (2024). Tutorialspoint.Com. https://www.tutorialspoint.com/dart_programming/dart_programming_lists.htm
