---
date: 2026-12-28
title: Dart Variable
group: "3"
sorts: 1
terms: "Variable"
owner: SITI NUR HANIFAH
description: Dokumentasi Penggunaan Dart variable
---

## General
Dart variable merupakan sebuah operqator yang digunakan untuk menyimpan sebuah referensike dalam bentuk sebuah nilai memori agar dapat digunakan ketika ingin menjalankan sebuah program

## Attribute
Ada beberapa hal yang bisa diperhatikan dalam penggunaan operator dart variable;

1. Susun nama dari huruf, angka, _, atau $. Jangan awali dengan angka, dan jangan pakai kata cadangan seperti class atau if.
2. Perhatikan huruf besar dan kecil: nama berbeda dengan Nama.
3. Tulis nama dengan gaya lowerCamelCase, misalnya namaLengkap.
4. Jaga tipenya. Setelah var umur = 20;, Anda tidak bisa mengisi umur dengan teks.
5. Pakai final atau const untuk nilai yang tidak akan Anda ganti.
6. Tambahkan ? jika variabel boleh berisi null, contohnya String? hobi;.

## Example

###  code snipet 1

Menghitung total belanja
```
void main() {
  const hargaKopi = 18000;
  var jumlah = 3;
  final total = hargaKopi * jumlah;

  print('Total: Rp$total'); // Total: Rp54000
}
```
###  code snipet 2

Mengubah skor permainan
```
void main() {
  var skor = 0;
  skor += 10;
  skor += 5;

  print('Skor akhir: $skor'); // Skor akhir: 15
}
```
###  code snipet 3

Menentukan kelulusan
```
void main() {
  double nilai = 82.5;
  bool lulus = nilai >= 75;

  print('Lulus: $lulus'); // Lulus: true
}
```
###  code snipet 4

Menangani data yang belum diisi
```
void main() {
  String? namaPanggilan;

  print(namaPanggilan ?? 'Tamu'); // Tamu
}
```
###  code snipet 5

mengitung sisa saldo
```
void main() {
  var saldo = 100000;
  const hargaPulsa = 25000;

  if (saldo >= hargaPulsa) {
    saldo -= hargaPulsa;
  }

  print('Sisa saldo: Rp$saldo'); // Sisa saldo: Rp75000
}
```
## Security and Privacy

Demi keamanan, jangan simpan rahasia di kode aplikasi atau mencetaknya ke log, jangan selalu mengandalkan `_` dan `final` sebagai pelindung data, tetapi gunakanlah `const` atau `List.unmodifiable()` untuk membuat daftar tetap, dan periksa input pengguna sebelum memakainya.

## Technical Summary
Contain of information about tecnical things

## Spesifications

tidak ada spesifikasi khusus

## Compability

variable dart memiliki fungsi yaitu agar dapat mengunakan fitur inti bahasa di device berbeda

## Reference

- [Variables (Dokumentasi Resmi Dart)](https://dart.dev/language/variables)



