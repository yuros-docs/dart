---
date: 2026-12-29
title: "Dart Abstract Classes"
group: "Dart"
sorts: 59
terms: "programing"
owner: "Mutia Irzaini Rahma"
description: "Dokumentasi lengkap mengenai Abstract Class dalam bahasa pemrograman Dart untuk menerapkan konsep abstraksi dan pewarisan."
---

## General
Dalam bahasa pemrograman Dart, *abstract class* adalah kelas yang tidak dapat diinstansiasi secara langsung menjadi sebuah objek. Kelas abstrak berfungsi sebagai cetak biru (*blueprint*) atau kerangka dasar bagi kelas lain (*subclass*) yang mewarisinya menggunakan kata kunci `extends` atau mengimplementasikannya menggunakan `implements`. Kelas ini dapat berisi *abstract method* (metode tanpa isi/implementasi) maupun *concrete method* (metode dengan implementasi lengkap).

## Attribute
Berikut adalah atribut dan elemen utama yang digunakan dalam *abstract class* di Dart:
- **abstract**: Kata kunci (*keyword*) yang diletakkan sebelum deklarasi `class` untuk menandai bahwa kelas tersebut tidak dapat dibuat objeknya secara langsung.
- **extends**: Kata kunci yang digunakan oleh kelas turunan (*subclass*) untuk mewarisi sifat dan perilaku dari kelas abstrak.
- **implements**: Kata kunci untuk menggunakan kelas abstrak sebagai *interface*, yang mewajibkan kelas pengimplementasi menulis ulang seluruh metode dan propertinya.
- **@override**: Anotasi yang menandakan bahwa metode pada kelas turunan sedang menimpa atau mengimplementasikan metode dari kelas abstrak.
- **Abstract Method**: Metode yang hanya dideklarasikan nama dan parameternya tanpa blok isi `{ ... }`.

## Example
Berikut adalah 5 contoh pendek penggunaan *abstract class* pada Dart:

### code snipet 1
Mendefinisikan *abstract class* dasar dengan satu *abstract method*:
```dart
abstract class Animal {
  void makeSound(); // Abstract method
}

class Dog extends Animal {
  @override
  void makeSound() {
    print('Woof!');
  }
}

void main() {
  Dog myDog = Dog();
  myDog.makeSound();
}
```

### code snipet 2
*Abstract class* yang menggabungkan metode abstrak dan metode biasa (*concrete method*):
```dart
abstract class Vehicle {
  void start(); // Wajib di-override

  void stop() {
    print('Kendaraan berhenti.');
  }
}

class Car extends Vehicle {
  @override
  void start() {
    print('Mesin mobil menyala.');
  }
}

void main() {
  Car car = Car();
  car.start();
  car.stop();
}
```

### code snipet 3
Menggunakan *abstract class* dengan properti/atribut dan konstruktor:
```dart
abstract class Shape {
  String color;
  Shape(this.color);

  double getArea();
}

class Square extends Shape {
  double side;
  Square(String color, this.side) : super(color);

  @override
  double getArea() => side * side;
}

void main() {
  Square sq = Square('Merah', 5);
  print('Luas: ${sq.getArea()}, Warna: ${sq.color}');
}
```

### code snipet 4
Menggunakan *abstract class* sebagai *interface* dengan kata kunci `implements`:
```dart
abstract class Printer {
  void printData();
}

class PDFPrinter implements Printer {
  @override
  void printData() {
    print('Mencetak dokumen PDF...');
  }
}

void main() {
  PDFPrinter printer = PDFPrinter();
  printer.printData();
}
```

### code snipet 5
Mewarisi lebih dari satu *abstract class* (sebagai *interface*) sekaligus:
```dart
abstract class Flyable {
  void fly();
}

abstract class Swimmable {
  void swim();
}

class Duck implements Flyable, Swimmable {
  @override
  void fly() => print('Bebek terbang.');

  @override
  void swim() => print('Bebek berenang.');
}

void main() {
  Duck duck = Duck();
  duck.fly();
  duck.swim();
}
```

## Security and Privacy
- **Enkapsulasi dan Kontrak Kode**: Penggunaan *abstract class* membatasi akses langsung ke instansiasi objek mentah dan memaksa kelas turunan mematuhi kontrak metode tertentu, sehingga mengurangi risiko galat logika (*runtime error*).
- **Pembatasan Visibilitas**: Pada Dart, gunakan awalan garis bawah (`_`) untuk anggota kelas (metode/variabel) yang bersifat *private* di tingkat *library* agar data sensitif di dalam kelas dasar tidak diakses sembarangan dari luar.
- **Pencegahan Manipulasi Struktur**: Dengan memisahkan definisi abstrak dan implementasi nyata, detail internal proses bisnis dapat disembunyikan dari modul eksternal.

## Technical Summary
Secara teknis, Dart memeriksa kepatuhan terhadap *abstract class* pada waktu kompilasi (*compile-time*). Jika sebuah kelas turunan non-abstrak tidak mengimplementasikan seluruh *abstract method* dari kelas induknya, kompilator Dart akan menolak kode tersebut. Selain itu, sejak Dart 3.0, tersedia *class modifiers* tambahan seperti `abstract interface class` dan `abstract base class` untuk kontrol pewarisan yang lebih ketat.

## Spesifications
- **Paradigma**: *Object-Oriented Programming* (OOP)
- **Kata Kunci Utama**: `abstract`, `extends`, `implements`, `@override`
- **Instansiasi Langsung**: Tidak diizinkan (menghasilkan *compile-time error*).
- **Pewarisan Ganda**: Tidak didukung melalui `extends`, namun didukung melalui `implements`.

## Compability
| Platform / Teknologi | Dukungan Standar | Catatan Kompatibilitas |
| :--- | :---: | :--- |
| Dart SDK 2.x | Ya | Mendukung `abstract class` standar dan *Null Safety* (mulai Dart 2.12). |
| Dart SDK 3.x | Ya | Mendukung *class modifiers* baru seperti `abstract interface class` dan `sealed class`. |
| Flutter (Android / iOS) | Ya | Digunakan secara luas untuk arsitektur *state management* dan *repository pattern*. |
| Dart Web (JS / Wasm) | Ya | Dikompilasi dengan baik ke JavaScript dan WebAssembly tanpa kehilangan kontrak OOP. |
| Dart Backend (Server-side) | Ya | Kompatibel penuh untuk pengembangan API menggunakan `shelf`, `dart_frog`, dll. |

## Reference
- W3Schools. (n.d.). *Dart Abstract Classes*. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/dart/dart_abstract_classes.php
- Dart Team. (n.d.). *Class modifiers — Dart Documentation*. Diakses pada 28 Desember 2026, dari https://dart.dev/language/class-modifiers
