---
date: 2026-12-24T09:00:00+07:00
title: "Dart Loop Maps"
group: "Dart"
sorts: 39
terms: "programing"
owner: Shanaya Maudy Ayunda
description: "Dokumentasi sederhana tentang perulangan pada Map di Dart"
---

## General

### Pengertian
`Map` adalah kumpulan data yang menyimpan pasangan **key** (kunci) dan **value** (nilai). Contohnya, nama mahasiswa menjadi key dan program studi menjadi value.

Perulangan pada Map dapat dilakukan dengan `for-in`. Bagian yang sering digunakan:
- `.keys` untuk mengambil semua key.
- `.values` untuk mengambil semua value.
- `.entries` untuk mengambil key dan value sekaligus.
- `forEach()` untuk menjalankan fungsi pada setiap pasangan key dan value.

Urutan perulangan Map mengikuti urutan data dimasukkan.

## Attribute

| Bagian | Kegunaan |
|---|---|
| `keys` | Mengambil semua kunci dari Map. |
| `values` | Mengambil semua nilai dari Map. |
| `entries` | Mengambil pasangan key dan value. |
| `forEach()` | Menjalankan fungsi untuk setiap pasangan key dan value. |
| `entry.key` | Mengambil key dari satu entry. |
| `entry.value` | Mengambil value dari satu entry. |

Tanda `!` seperti pada `data[key]!` disebut *null check operator*. Tanda ini memberi tahu Dart bahwa nilai tidak null. Gunakan hanya jika kita yakin key tersedia dan nilainya tidak null.

## Example

### Contoh 1  Mengambil Semua Key dengan `.keys`
Menampilkan nama mahasiswa yang menjadi key di dalam Map.

**Source Code**
```dart
void main() {
  var mahasiswa = {
    'Andi': 'Ilmu Perpustakaan',
    'Siti': 'Ilmu Komunikasi',
    'Budi': 'Sistem Informasi',
  };

  for (var nama in mahasiswa.keys) {
    print(nama);
  }
}
```
**Output**
```text
Andi
Siti
Budi
```
**Penjelasan:** `.keys` mengambil semua kunci di dalam Map. Perulangan `for-in` menampilkan nama satu per satu.

### Contoh 2  Mengambil Semua Value dengan `.values`
Menjumlahkan nilai ujian beberapa mahasiswa.

**Source Code**
```dart
void main() {
  var nilai = {
    'Andi': 85,
    'Siti': 90,
    'Budi': 80,
  };

  var total = 0;
  for (var angka in nilai.values) {
    total += angka;
  }

  print('Total nilai: $total');
}
```
**Output**
```text
Total nilai: 255
```
**Penjelasan:** `.values` mengambil nilai 85, 90, dan 80. Setiap nilai ditambahkan ke `total`, sehingga hasil akhirnya 255.

### Contoh 3  Mengambil Key dan Value dengan `.entries`
Menampilkan nama barang dan jumlah stoknya.

**Source Code**
```dart
void main() {
  var stokBarang = {
    'Pensil': 10,
    'Buku': 5,
    'Penghapus': 0,
  };

  for (var barang in stokBarang.entries) {
    print('${barang.key}: ${barang.value}');
  }
}
```
**Output**
```text
Pensil: 10
Buku: 5
Penghapus: 0
```
**Penjelasan:** `.entries` mengambil pasangan key dan value sekaligus. `barang.key` mengambil nama barang, sedangkan `barang.value` mengambil jumlah stok.

### Contoh 4  Memeriksa Data dengan `.entries` dan `if`
Menampilkan barang yang stoknya habis.

**Source Code**
```dart
void main() {
  var stokBarang = {
    'Pensil': 10,
    'Buku': 0,
    'Penghapus': 0,
  };

  for (var barang in stokBarang.entries) {
    if (barang.value == 0) {
      print('${barang.key} stok habis');
    }
  }
}
```
**Output**
```text
Buku stok habis
Penghapus stok habis
```
**Penjelasan:** Program memeriksa jumlah stok satu per satu. Jika nilainya 0, nama barang ditampilkan sebagai barang yang stoknya habis.

### Contoh 5  Menggunakan `forEach()`
Menampilkan nama mahasiswa dan program studinya.

**Source Code**
```dart
void main() {
  var mahasiswa = {
    'Andi': 'Ilmu Perpustakaan',
    'Siti': 'Ilmu Komunikasi',
    'Budi': 'Sistem Informasi',
  };

  mahasiswa.forEach((nama, jurusan) {
    print('$nama mengambil jurusan $jurusan');
  });
}
```
**Output**
```text
Andi mengambil jurusan Ilmu Perpustakaan
Siti mengambil jurusan Ilmu Komunikasi
Budi mengambil jurusan Sistem Informasi
```
**Penjelasan:** `forEach()` menjalankan fungsi untuk setiap pasangan data. `nama` menerima key dan `jurusan` menerima value.

## Security and Privacy

Perulangan pada Map dapat digunakan untuk menampilkan data berdasarkan key dan value. Karena itu, perlu diperhatikan data apa saja yang ditampilkan melalui perulangan. Jika Map berisi informasi pribadi, seperti alamat email, nomor telepon, atau data pengguna lainnya, pastikan informasi tersebut hanya ditampilkan kepada pihak yang memiliki izin.

Penggunaan null check operator (`!`) juga perlu diperhatikan. Operator ini sebaiknya digunakan ketika kita yakin bahwa nilai yang diakses tidak bernilai null agar tidak menimbulkan error saat program dijalankan.

## Technical Summary

- `.keys` mengambil semua key.
- `.values` mengambil semua value.
- `.entries` mengambil key dan value sekaligus.
- `forEach()` menjalankan fungsi untuk setiap pasangan data.
- `for-in` cocok jika kita membutuhkan kontrol seperti `break` dan `continue`.

## Spesifications

| Spesifikasi | Keterangan |
| --- | --- |
| Bahasa | Dart |
| Fitur | Perulangan Map |
| Sintaks | `for (var e in map.entries)` atau `map.forEach((k, v) {})` |
| Urutan | Map literal mengikuti urutan data dimasukkan |

## Compability

| Teknologi | Dukungan | Keterangan |
| --- | --- | --- |
| `for-in` | Didukung | Dapat memakai `break` dan `continue` |
| `forEach()` | Didukung | Tidak mendukung `break` |
| Flutter | Didukung | Fitur bawaan bahasa Dart |

## Reference

W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, https://www.w3schools.com/dart/dart_maps_loop.php


