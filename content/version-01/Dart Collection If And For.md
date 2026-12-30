---
date: 2026-12-24T09:00:00+07:00
title: "Dart Collection If and For"
group: "Dart"
sorts: 40
terms: "programing"
owner: Shanaya Maudy Ayunda
description: "Dokumentasi sederhana tentang penggunaan if dan for langsung di dalam collection literal Dart."
---

## General

### Pengertian
Dart memiliki fitur **collection if** dan **collection for**. Keduanya memungkinkan kita menambahkan data ke koleksi seperti `List`, `Set`, atau `Map` secara langsung saat koleksi dibuat.

- **Collection if** memasukkan item hanya jika kondisi tertentu terpenuhi.
- **Collection for** memasukkan item dari setiap putaran perulangan.

Dengan fitur ini, kita bisa membuat koleksi tanpa harus memanggil `add()` berkali-kali.

Contoh collection literal:
```dart
var angka = [1, 2, 3];
var data = {'nama': 'Andi'};
```

## Attribute

| Fitur | Kegunaan |
|---|---|
| `if (kondisi) item` | Memasukkan item jika kondisi bernilai `true`. |
| `if (kondisi) item else itemLain` | Memilih item berdasarkan kondisi. |
| `for (var item in koleksi)` | Mengambil item dari koleksi satu per satu. |
| `for (var i = ...; kondisi; perubahan)` | Menggunakan perulangan dengan penghitung. |
| `if` di dalam `for` | Menyaring item yang ingin dimasukkan ke koleksi baru. |

Collection if dan for ditulis langsung di dalam tanda koleksi: `[]` untuk List dan `{}` untuk Set atau Map.

## Example

### Contoh 1 — Collection If untuk Menampilkan Menu
Menu profil hanya dimasukkan jika pengguna sudah login.

**Source Code**
```dart
void main() {
  var sudahLogin = true;

  var menu = [
    'Beranda',
    'Katalog Buku',
    if (sudahLogin) 'Profil Saya',
  ];

  print(menu);
}
```
**Output**
```text
[Beranda, Katalog Buku, Profil Saya]
```
**Penjelasan:** `if (sudahLogin)` memeriksa status login. Karena nilainya `true`, item `Profil Saya` ikut dimasukkan ke List.

### Contoh 2 — Collection If dan Else
Memilih pesan berdasarkan status keanggotaan.

**Source Code**
```dart
void main() {
  var anggota = false;

  var pesan = [
    'Selamat datang',
    if (anggota) 'Diskon anggota'
    else 'Daftar menjadi anggota',
  ];

  print(pesan);
}
```
**Output**
```text
[Selamat datang, Daftar menjadi anggota]
```
**Penjelasan:** Jika `anggota` bernilai `true`, List berisi `Diskon anggota`. Karena nilainya `false`, yang dimasukkan adalah `Daftar menjadi anggota`.

### Contoh 3 — Collection For untuk Mengolah Angka
Membuat List baru yang berisi angka dari daftar awal dikalikan dua.

**Source Code**
```dart
void main() {
  var angka = [1, 2, 3, 4];

  var hasil = [
    for (var nilai in angka) nilai * 2,
  ];

  print(hasil);
}
```
**Output**
```text
[2, 4, 6, 8]
```
**Penjelasan:** `for` mengambil angka satu per satu. Setiap angka dikalikan dua, lalu hasilnya dimasukkan ke List `hasil`.

### Contoh 4 — Menggabungkan Collection For dan If
Hanya memasukkan nilai yang lebih besar atau sama dengan 50.

**Source Code**
```dart
void main() {
  var nilai = [45, 82, 67, 91, 38];

  var nilaiLulus = [
    for (var angka in nilai)
      if (angka >= 50) angka,
  ];

  print(nilaiLulus);
}
```
**Output**
```text
[82, 67, 91]
```
**Penjelasan:** `for` memeriksa setiap nilai. `if` menyaring nilai yang lebih besar atau sama dengan 50. Nilai yang tidak memenuhi syarat tidak dimasukkan.

### Contoh 5 — Collection If dan For pada Map
Membuat Map berisi nama dan panjang nama. Email hanya ditambahkan jika kondisinya `true`.

**Source Code**
```dart
void main() {
  var nama = ['Andi', 'Siti', 'Budi'];
  var tampilkanEmail = true;

  var dataMahasiswa = {
    for (var orang in nama) orang: orang.length,
    if (tampilkanEmail) 'email': 'admin@example.com',
  };

  print(dataMahasiswa);
}
```
**Output**
```text
{Andi: 4, Siti: 4, Budi: 4, email: admin@example.com}
```
**Penjelasan:** `for` membuat pasangan key dan value untuk setiap nama. Key-nya adalah nama, sedangkan value-nya jumlah karakter nama. `if` menambahkan data email hanya jika kondisinya `true`.

## Security and Privacy

Collection if dan collection for dapat digunakan untuk memasukkan data ke dalam List, Set, atau Map berdasarkan kondisi tertentu. Fitur ini dapat membantu mengatur data yang ingin ditampilkan, tetapi tidak secara otomatis melindungi informasi pribadi.Jika digunakan untuk menampilkan data pengguna, pastikan kondisi yang dibuat sudah sesuai agar informasi yang bersifat pribadi tidak ikut dimasukkan atau ditampilkan kepada pihak yang tidak berwenang.

## Technical Summary
- Collection if menambahkan item berdasarkan kondisi.
- Collection if dapat menggunakan `else` untuk memilih item lain.
- Collection for menghasilkan item dari setiap putaran perulangan.
- `if` dapat digabungkan dengan `for` untuk menyaring data.
- Fitur ini dapat digunakan pada List, Set, dan Map.

## Spesifications

| Spesifikasi | Keterangan |
| --- | --- |
| Bahasa | Dart |
| Fitur | Collection if dan collection for |
| Sintaks | `if (kondisi) ite

## Compability

Collection if dan collection for merupakan fitur dalam bahasa Dart yang dapat digunakan bersama berbagai jenis collection, seperti List, Set, dan Map. Fitur ini juga dapat diterapkan dalam pengembangan aplikasi menggunakan Flutter, terutama ketika ingin menampilkan atau menyusun beberapa widget berdasarkan kondisi dan perulangan.

| Teknologi atau Fitur | Hubungan dengan Collection If and For |
| --- | --- |
| Dart | Menjadi bahasa yang menyediakan fitur collection if dan collection for. |
| List | Digunakan untuk menyimpan beberapa data secara berurutan dengan collection if dan collection for. |
| Set | Memungkinkan penambahan data berdasarkan kondisi atau perulangan tanpa menyimpan elemen duplikat. |
| Map | Dapat digunakan untuk menyusun data dalam bentuk pasangan key dan value. |
| Flutter | Collection if dan collection for dapat digunakan untuk menyusun daftar widget secara dinamis. |
| Null Safety | Membantu menangani kemungkinan nilai null ketika fitur collection digunakan bersama tipe data nullable. |
  
## Reference

list of reference for documentation compilation, Use APA Style of citation
W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/dart/dart_collection_if_for.php


