---
date: 2026-12-27T15:00:00+07:00
title: "Dart Constructors"
group: "Dart"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan Constructor pada bahasa pemrograman Dart"
---

## General

*Constructor* adalah method khusus di dalam sebuah *class* yang dipakai untuk menginisialisasi objek. Nama *constructor* selalu sama dengan nama *class*-nya dan tidak punya *return type*.

Setiap kali kita membuat objek baru dari sebuah *class*, *constructor* akan otomatis dijalankan. Kalau kita nggak menulis *constructor* sama sekali, Dart bakal otomatis membuatkan *default constructor* tanpa parameter.

## Attribute

Berikut sintaks dasar *constructor* pada Dart:

- **Sintaks Dasar:**
  ```dart
  class ClassName {
    ClassName(parameters) {
      // isi constructor
    }
  }

- Shorthand Parameter (this.properti): ClassName(this.nama, this.umur); — cara singkat buat langsung mengisi properti class tanpa harus nulis this.nama = nama; di dalam kurung kurawal.

- Default & Named Parameter: ClassName({this.nama = 'Tanpa Nama', this.umur = 0});

**Code snipet 1**

Constructor dasar dengan shorthand parameter untuk mengisi properti name dan age:
```
class Person {
  String name;
  int age;

  Person(this.name, this.age);
}

void main() {
  var p = Person("Meta", 20);
  print("${p.name} -${p.age}");
}

```
**Code snipet 2**

Constructor yang punya blok kode di dalamnya untuk mencetak pesan saat objek dibuat:

```
class Car {
  String brand;

  Car(this.brand) {
    print("Mobil $brand berhasil dibuat.");
  }
}

void main() {
  var c = Car("Honda");
}

```
**Code snipet 3**

Constructor dengan named parameter dan nilai default:

```
class Student {
  String name;
  String major;

  Student({this.name = "Anonim", this.major = "Ilmu Perpustakaan"});
}

void main() {
  var s = Student(name: "Nabila");
  print("${s.name} -${s.major}");
}

```
**Code snipet 4**

Constructor dengan parameter opsional posisional memakai tanda kurung siku ([]):

```
class Book {
  String title;
  int year;

  Book(this.title, [this.year = 2026]);
}

void main() {
  var b1 = Book("Algoritma Dasar");
  var b2 = Book("Struktur Data", 2025);
  print("${b1.title} (${b1.year})");
  print("${b2.title} (${b2.year})");
}
```
**Code snipet 5**

Constant constructor (const) supaya nilai properti objek nggak bisa diubah setelah dibuat:

```
class Point {
  final int x;
  final int y;

  const Point(this.x, this.y);
}

void main() {
  const pt = Point(3, 4);
  print("Titik: (${pt.x},${pt.y})");
}
```

## Security and Privacy
- Validasi Input: Sebaiknya nilai yang masuk lewat parameter constructor divalidasi dulu (misal pakai assert atau pengecekan angka negatif) supaya objek nggak terbentuk dengan data yang salah.

- Data Tetap Aman dengan final dan const: Memakai final dan const constructor mencegah perubahan nilai properti penting secara tidak sengaja setelah objek selesai dibuat.

## Technical Summary
- Constructor tidak mengembalikan nilai (no return type) dan namanya wajib sama dengan nama class.
- Shorthand this.field di daftar parameter bikin penulisan kode jauh lebih ringkas.
- Constructor tidak otomatis diwariskan ke subclass; kalau butuh memanggil milik parent class, gunakan super(...).

## Spesifications
- Kategori: Object-Oriented Programming (OOP) — Object Initialization.
- Bahasa: Dart (Dart SDK 3.x dengan sound null safety).
- Jenis yang didukung: Default constructor, Parameterized constructor, Named constructor, Redirecting constructor, Constant constructor, dan Factory constructor.

## Compability

| Fitur | Dart | Java | Python | JavaScript |
| :--- | :--- | :--- | :--- | :--- |
| Nama constructor sama dengan class | Ya | Ya | Tidak (`__init__`) | Tidak (`constructor`) |
| Shorthand `this.prop` di parameter | Ya | Tidak | Tidak | Tidak |
| `const` immutable constructor | Ya | Tidak | Tidak | Tidak |

## Reference

- W3Schools. (2026). *Dart Constructors*. Diambil 27 Desember 2026, dari [https://www.w3schools.com/dart/dart_constructors.php]
