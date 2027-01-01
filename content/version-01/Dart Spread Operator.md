---
date: 2026-12-24T09:00:00+07:00
title: "Dart Spread Operator"
group: "Dart"
sorts: 41
terms: "programing"
owner: Shanaya Maudy Ayunda 
description: "Dokumentasi sederhana tentang penggunaan spread operator untuk memasukkan isi koleksi ke koleksi lain."
---

## General

### Pengertian
**Spread operator** adalah operator tiga titik (`...`) yang digunakan untuk mengambil semua isi sebuah koleksi, lalu memasukkannya satu per satu ke koleksi lain.

Spread operator dapat digunakan pada `List`, `Set`, dan `Map`.

Contoh:
```dart
var angkaA = [1, 2];
var angkaB = [...angkaA, 3];
```
Hasil `angkaB` adalah `[1, 2, 3]`. Isi `angkaA` tetap seperti semula.

## Attribute

| Operator | Kegunaan |
|---|---|
| `...` | Memasukkan semua isi koleksi ke koleksi lain. |
| `...?` | Memasukkan isi koleksi hanya jika koleksi tersebut tidak null. |
| `[...]` | Membuat List. |
| `{...}` | Dapat digunakan untuk menggabungkan Set atau Map. |

Hal yang perlu diperhatikan:
- Pada `Set`, nilai yang sama hanya disimpan satu kali.
- Pada `Map`, jika ada key yang sama, nilai dari data yang ditulis belakangan akan menggantikan nilai sebelumnya.
- `...?` digunakan jika koleksi yang akan disebarkan mungkin bernilai `null`.

## Example

### Contoh 1  Menggabungkan Dua List
Menggabungkan daftar buku fiksi dan nonfiksi menjadi satu List.

**Source Code**
```dart
void main() {
  var bukuFiksi = ['Laskar Pelangi', 'Bumi'];
  var bukuNonFiksi = ['Sejarah Indonesia', 'Biografi'];

  var semuaBuku = [
    ...bukuFiksi,
    ...bukuNonFiksi,
  ];

  print(semuaBuku);
}
```
**Output**
```text
[Laskar Pelangi, Bumi, Sejarah Indonesia, Biografi]
```
**Penjelasan:** `...bukuFiksi` dan `...bukuNonFiksi` mengambil semua isi kedua List, lalu memasukkannya satu per satu ke List `semuaBuku`.

### Contoh 2  Menyalin List
Membuat List baru berdasarkan isi List sebelumnya.

**Source Code**
```dart
void main() {
  var daftarAwal = ['Pensil', 'Buku', 'Penghapus'];

  var daftarSalinan = [...daftarAwal];

  daftarSalinan.add('Penggaris');

  print('Daftar awal: $daftarAwal');
  print('Daftar salinan: $daftarSalinan');
}
```
**Output**
```text
Daftar awal: [Pensil, Buku, Penghapus]
Daftar salinan: [Pensil, Buku, Penghapus, Penggaris]
```
**Penjelasan:** Spread operator memasukkan isi `daftarAwal` ke List baru. Ketika item ditambahkan ke salinan, List awal tidak ikut berubah.

### Contoh 3  Menggabungkan Set
Menggabungkan dua Set yang memiliki beberapa data sama.

**Source Code**
```dart
void main() {
  var angkaA = {1, 2, 3};
  var angkaB = {3, 4, 5};

  var semuaAngka = {
    ...angkaA,
    ...angkaB,
  };

  print(semuaAngka);
}
```
**Output**
```text
{1, 2, 3, 4, 5}
```
**Penjelasan:** Spread operator memasukkan isi kedua Set. Angka 3 hanya muncul satu kali karena Set menyimpan elemen unik.

### Contoh 4  Menggabungkan Map
Menggabungkan dua Map data barang.

**Source Code**
```dart
void main() {
  var stokAwal = {
    'Pensil': 10,
    'Buku': 5,
  };

  var stokTambahan = {
    'Buku': 8,
    'Penghapus': 4,
  };

  var semuaStok = {
    ...stokAwal,
    ...stokTambahan,
  };

  print(semuaStok);
}
```
**Output**
```text
{Pensil: 10, Buku: 8, Penghapus: 4}
```
**Penjelasan:** Kedua Map digabungkan. Key `Buku` ada di kedua Map. Karena `stokTambahan` ditulis belakangan, nilai `Buku` menjadi 8 dan menggantikan nilai 5.

### Contoh 5  Null-Aware Spread (`...?`)
Memasukkan daftar buku tambahan jika datanya tersedia. Jika nilainya `null`, tidak ada item tambahan yang dimasukkan.

**Source Code**
```dart
void main() {
  List<String>? bukuTambahan = null;

  var semuaBuku = [
    'Laskar Pelangi',
    'Bumi',
    ...?bukuTambahan,
  ];

  print(semuaBuku);
}
```
**Output**
```text
[Laskar Pelangi, Bumi]
```
**Penjelasan:** `...?` digunakan karena `bukuTambahan` bisa bernilai `null`. Jika null, tidak ada item tambahan. Jika berisi List, semua item di dalamnya akan dimasukkan.

## Security and Privacy

Spread operator hanya memasukkan isi koleksi ke koleksi lain. Operator ini tidak menyaring informasi pribadi secara otomatis. Pastikan data sensitif seperti kata sandi atau nomor identitas tidak ikut disebarkan tanpa alasan yang jelas.

## Technical Summary

- `...` memasukkan isi koleksi satu per satu ke koleksi lain.
- Spread operator dapat digunakan pada List, Set, dan Map.
- Set otomatis menyimpan elemen unik.
- Pada Map, key yang sama menggunakan nilai dari kemunculan terakhir.
- `...?` digunakan untuk koleksi yang mungkin bernilai null.

## Spesifications

| Spesifikasi | Keterangan |
| --- | --- |
| Bahasa | Dart |
| Fitur | Spread dan null-aware spread |
| Sintaks | `...koleksi` dan `...?koleksi` |
| Versi minimum | Dart 2.3 (`?` pada tipe: Dart 2.12) |

## Compability

| Teknologi | Dukungan | Keterangan |
| --- | --- | --- |
| List | Didukung | Menggabungkan dan menyalin |
| Set | Didukung | Duplikat hanya disimpan sekali |
| Map | Didukung | Key terakhir yang dipakai |
| Flutter | Didukung | Lazim pada daftar widget 

## Reference

W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/dart/dart_spread.php



