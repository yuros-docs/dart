---
date: 2026-12-29T09:00:00+07:00
title: Dart Return Values
group: Dart
sorts: 45
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi Dart bagian Return Values. Berisi fitur-fitur/properti yang dimiliki Dart Return Values serta penjelasan dan juga contoh.
---

## General
Dart Return adalah suatu fungsi dart yang dapat berfungsi mengirimkan nilai kembali ke kode yang memanggilnya dengan memasukkan kata kunci 'return'. 

Tipe-Tipe Return :

- Early Return :
Return menghentikan suatu fungsi seketika dan kode setelahnya tidak dijalankan. Fungsi ini memungkinkan pengguna untuk return lebih awal jika pengguna itu sudah mengetahui jawabannya. 

- Returning Nothing (Void) :
Fungsi dengan tipe pengembalian void tidak dapat mengembalikan nilai.
Pengguna masih bisa menggunakan return; tanpa nilai, untuk menghentikan fungsi lebih awal. Pengguna juga tidak dapat menggunakan hasil dari suatu fungsi void, karena tidak ada hasilnya.

- Return Several Values :
Suatu fungsi hanya dapat mengembalikan satu nilai. Untuk mengembalikan beberapa nilai, Pengguna dapat memasukkannya ke dalam sebuah daftar dan mengembalikan daftar tersebut

## Attribute
return  : Untuk mengirimkan nilai kembali ke kode yang memanggilnya.

## Example

### Code Snipet 1
Contoh kode Dart Return :

```
int multiplyByFive(int x) {
  return x * 7;
}
void main() {
  print(multiplyByFive(3));
  print(multiplyByFive(5));
  print(multiplyByFive(9));
}
```

###  Code Snipet 2
Contoh kode Dart Return :

```
double area(double width, double height) {
  return width * height;
}
void main() {
  double kitchen = area(3.5, 4.0);
  double bedroom = area(3.0, 3.0);
  print('Total: ${kitchen + bedroom} square meters');
}

```

### Code Snipet 3
Contoh Kode Early Return:

```
String grade(int score) {
  if (score >= 86) {
    return 'A';
  }
  if (score >= 70) {
    return 'B';
  }
  if (score >= 55) {
    return 'C';
  }
  return 'Failed';
}
void main() {
  print(grade(95));
  print(grade(72));
  print(grade(30));
}
```

### Code Snipet 4
Contoh Kode Void Return :

```
void checkAge(int age) {
  if (age < 0) {
    print('Not a valid age');
    return;
  }
  print('Age is $age');
}
void main() {
  checkAge(25);
  checkAge(-3);
}
``` 

###  Code Snipet 5
Contoh kode yang gagal running karena mengembalikan nilai dengan tipe yang salah:

```
int getScore() {
  return 'ten';
}
void main() {
  print(getScore());
}
```

## Security and Privacy 
- Gunakan Unmodifiable View: Bungkus koleksi dengan List.unmodifiable() atau Map.unmodifiable() sebelum mengembalikannya.
## Technical Summary
- return  : Untuk mengirimkan nilai kembali ke kode yang memanggilnya.
## Spesifications
- Dart Programming Language Specification
  
## Compability
| Versi | Dukungan | Keterangan|
| ----------- | ----------- | ----------- |
| Typejs V3| Didukung  | Return didukung sejak versi tersebut |

## Reference
- W3Schools.(2026). Dart Return. https://www.w3schools.com/dart/dart_return.php
- Dart. (2026). Dart Language Specification. https://dart.dev/resources/language/spec
- API. (2026). dartcollectionUnmodifiableListView class. https://api.dart.dev/dart-collection/UnmodifiableListView-class.html
