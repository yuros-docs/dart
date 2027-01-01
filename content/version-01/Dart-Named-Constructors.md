---
date: 2026-12-27T15:33:00+07:00
title: "Dart Named Constructors"
group: "Dart"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan Named Constructor pada bahasa pemrograman Dart"
---

## General

Di Dart, sebuah *class* tidak mendukung *constructor overloading* (membuat beberapa *constructor* dengan nama yang sama tapi parameter berbeda). Sebagai gantinya, Dart menyediakan **Named Constructors** yang memungkinkan kita membuat lebih dari satu *constructor* di dalam satu *class* dengan nama yang berbeda-beda.

Dengan memberi nama khusus pada tiap *constructor*, kode jadi jauh lebih mudah dibaca karena tujuan pembuatan objeknya langsung kelihatan jelas.

## Attribute

Berikut sintaks dasar *named constructor* pada Dart:

- **Sintaks Dasar:**
```dart
class ClassName {
  ClassName.constructorName(parameters) {
    // isi constructor
  }
}
```
- **Initializer List:** `ClassName.nama() : prop1 = nilai1, prop2 = nilai2;` — dipakai untuk mengisi nilai properti sebelum isi *constructor* dijalankan.

## Example

### code snipet 1

*Named constructor* untuk membuat objek `User` langsung sebagai tamu (*guest*):

```dart
class User {
  String name;
  String role;

  User(this.name, this.role);
  User.guest() : name = "Guest", role = "Viewer";
}

void main() {
  var u = User.guest();
  print("${u.name} - ${u.role}");
}
```

### code snipet 2

*Named constructor* untuk membuat objek `Product` dari data `Map` (misalnya hasil parsing JSON):

```dart
class Product {
  String name;
  int price;

  Product(this.name, this.price);
  Product.fromMap(Map<String, dynamic> map)
      : name = map['name'],
        price = map['price'];
}

void main() {
  var p = Product.fromMap({'name': 'Buku', 'price': 45000});
  print("${p.name}: Rp${p.price}");
}
```

### code snipet 3

*Named constructor* pada class `Point` untuk titik awal `(0, 0)`:

```dart
class Point {
  double x, y;

  Point(this.x, this.y);
  Point.origin() : x = 0, y = 0;
}

void main() {
  var p = Point.origin();
  print("Origin: (${p.x}, ${p.y})");
}
```

### code snipet 4

*Redirecting named constructor* yang meneruskan pemanggilan ke *constructor* utama memakai `this(...)`:

```dart
class Rectangle {
  double width, height;

  Rectangle(this.width, this.height);
  Rectangle.square(double size) : this(size, size);
}

void main() {
  var sq = Rectangle.square(5);
  print("Luas persegi: ${sq.width * sq.height}");
}
```

### code snipet 5

*Named constructor* yang juga menjalankan logika tambahan di dalam kurung kurawal:

```dart
class Account {
  String owner;
  double balance;

  Account(this.owner, this.balance);
  Account.empty(this.owner) : balance = 0 {
    print("Akun baru untuk $owner dimulai dengan saldo 0.");
  }
}

void main() {
  var acc = Account.empty("Meta");
}
```

## Security and Privacy

- **Validasi Data `fromMap` / `fromJson`:** Saat memakai *named constructor* untuk membaca data dari luar (`Map`/JSON), pastikan tipe data dan kuncinya dicek dulu agar terhindar dari error saat aplikasi berjalan atau data yang tidak sesuai.
- **Membatasi Akses Instance:** Kita bisa membuat *named constructor* privat dengan awalan garis bawah (`ClassName._internal()`) agar objek hanya bisa dibuat dari dalam file yang sama.

## Technical Summary

- Dart memakai *named constructor* sebagai pengganti *constructor overloading*.
- *Initializer list* (`:`) dieksekusi lebih dulu sebelum *body constructor*, dan wajib dipakai kalau kita mau mengisi properti `final`.
- Penamaan seperti `fromMap()`, `origin()`, atau `guest()` membantu orang lain langsung paham fungsi *constructor* tersebut tanpa harus baca seluruh isinya.

## Spesifications

- Kategori: Object-Oriented Programming (OOP) — Named Constructors.
- Bahasa: Dart (Dart SDK 3.x).
- Pola umum yang sering dipakai: `fromJson`, `fromMap`, `empty`, `origin`, `guest`, `_internal`.

## Compability

| Fitur | Dart | Java | Kotlin | Python |
| :--- | :--- | :--- | :--- | :--- |
| Named Constructor bawaan | Ya (`Class.name()`) | Tidak (pakai *static factory*) | Tidak (pakai *companion object*) | Ya (`@classmethod`) |
| Constructor Overloading | Tidak | Ya | Ya | Tidak |

## Reference

- W3Schools. (2026). *Dart Named Constructors*. Diambil 27 Desember 2026, dari https://www.w3schools.com/dart/dart_named_constructors.php
