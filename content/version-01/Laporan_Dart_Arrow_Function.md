---
date: 2026-12-29
title: Dart, Arrow Function 
group: Dart
sorts: 46
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi Dart bagian Arrow Function. Berisi fitur-fitur/properti yang dimiliki   serta penjelasan dan juga contoh.
---

## General
Dart Arrows Function adalah sintaks khusus untuk badan fungsi yang hanya terdiri dari satu baris. Fungsi panah direpresentasikan oleh simbol (=>)
Sintaks panah hanya berfungsi dengan satu ekspresi. Anda tidak dapat meletakkan pernyataan seperti if, foratau deklarasi variabel setelah tanda panah.

Jika suatu fungsi membutuhkan lebih dari satu pernyataan, gunakan fungsi biasa dengan tanda kurung kurawal
- Fungsi panah memiliki tipe kembalian, nama, parameter, panah, dan satu ekspresi.Ekspresi adalah bagian kode yang memberikan nilai. Nilai ekspresi akan dikembalikan secara otomatis.
- Fungsi Panah bisa menerima lebih dari satu parameter. Panah bisa mengembalikan string,nilai boolean,menggunakan operator kondisional "?" / ":" untuk memilih di antara dua nilai dalam satu ekspresi.
- Fungsi Panah Kosong : Fungsi panah juga dapat memiliki tipe kembalian void. Hal ini umum terjadi ketika fungsi tersebut hanya memanggil print():

## Attribute
Contain attribute of documentation.

## Example
Contain of example of code

### Code Snipet 1
Contoh Kode Fungsi Normal Panah Dart :
int square(int x) => x * x;
void main() {
print(square(8));
}

###  Code Snipet 2
Contoh Kode Dart lebih dari 1 parameter:

int add(int a, int b) => a + b;
void main() {
print(add(7, 2));
print(add(6, 4));
}

###  Code Snipet 3
Contoh Kode Void Arrow Function:

void sayHello(String name) => print('Hello, $name');
void main() {
sayHello('Anton');
sayHello('Jean');
}

###  Code Snipet 4
Contoh Kode Arrow Function Hanya Satu Ekspresi :

String check(int x) {
  if (x > 0) {
    return 'positive';
  }
  return 'zero or negative';
}
void main() {
  print(check(-7));
  print(check(20));
  print(check(0));
}

###  Code Snipet 5
Contoh Kode gagal karena menulis return setelah tanda anak panah => :

int add(int a, int b) "=> return" a + b;
void main() {
  print(add(3, 4));
}

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification
- Dart Programming Language Spesification (berada di web dart nya)
- 
## Compability
Contain of compability of subject to another technology, using table for this kind of informtion.
Tidak ditemukan kompatibilitas.
## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools - Dart Arrow Functions : https://www.w3schools.com/dart/dart_arrow_functions.php
- Dart Language Specification : https://dart.dev/resources/language/spec
