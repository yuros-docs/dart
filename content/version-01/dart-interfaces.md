---
date: 2026-12-24T09:00:00+07:00.
title: "Dart Interfaces"
group: "Dart"
sorts: 60
terms: "Programing"
owner: "Mutia Irzaini Rahma"
description: "Dokumentasi lengkap mengenai penggunaan Interface dalam bahasa pemrograman Dart untuk mendefinisikan kontrak kelas menggunakan kata kunci implements."
---

## General
Dalam bahasa pemrograman Dart, tidak terdapat kata kunci khusus `interface` terpisah pada versi terdahulu karena **setiap kelas secara implisit mendefinisikan sebuah *interface***. Sebuah *interface* bertindak sebagai kontrak yang mewajibkan kelas lain yang menggunakannya (dengan kata kunci `implements`) untuk menyediakan implementasi ulang bagi seluruh metode dan properti yang ada di dalamnya. Mulai Dart 3.0, tersedia *modifier* `interface class` untuk mempertegas bahwa suatu kelas dirancang khusus sebagai *interface*.

## Attribute
Berikut adalah atribut dan elemen utama yang digunakan dalam *interface* di Dart:
- **implements**: Kata kunci yang digunakan oleh sebuah kelas untuk mengadopsi satu atau lebih *interface* dan mewajibkan implementasi ulang seluruh anggotanya.
- **@override**: Anotasi yang menandakan bahwa metode atau *getter/setter* pada kelas pengimplementasi menimpa definisi dari *interface*.
- **interface class** *(Dart 3.0+)*: Pengubah kelas (*class modifier*) yang mencegah kelas diperluas (`extends`) dari luar *library*, tetapi tetap dapat diimplementasikan (`implements`).
- **Implicit Interface**: Karakteristik bawaan Dart di mana semua deklarasi `class` otomatis memiliki *interface* yang berisi semua anggota instansinya.

## Example
Berikut adalah 5 contoh penggunaan *interface* pada Dart:

### code snipet 1
Mengimplementasikan sebuah kelas biasa sebagai *interface*:
```dart
class Animal {
  void makeSound() {
    print('Suara hewan');
  }
}

class Cat implements Animal {
  @override
  void makeSound() {
    print('Meow!');
  }
}

void main() {
  Cat myCat = Cat();
  myCat.makeSound();
}
```

### code snipet 2
Mengimplementasikan lebih dari satu *interface* (*multiple interfaces*) secara bersamaan:
```dart
class Printer {
  void printDoc() {}
}

class Scanner {
  void scanDoc() {}
}

class AllInOne implements Printer, Scanner {
  @override
  void printDoc() => print('Mencetak...');

  @override
  void scanDoc() => print('Memindai...');
}

void main() {
  AllInOne device = AllInOne();
  device.printDoc();
  device.scanDoc();
}
```

### code snipet 3
Mengimplementasikan *interface* yang memiliki properti (*field*):
```dart
class Person {
  String name = '';
  int age = 0;
}

class Student implements Person {
  @override
  String name = 'Budi';
  @override
  int age = 20;
}

void main() {
  Student s = Student();
  print('${s.name}, ${s.age} tahun');
}
```

### code snipet 4
Menggunakan `abstract interface class` (fitur Dart 3.0+):
```dart
abstract interface class Payment {
  void pay(double amount);
}

class CreditCard implements Payment {
  @override
  void pay(double amount) {
    print('Membayar Rp$amount dengan kartu kredit.');
  }
}

void main() {
  Payment payment = CreditCard();
  payment.pay(50000);
}
```

### code snipet 5
Menggunakan *interface* untuk polimorfisme dalam sebuah daftar (*list*):
```dart
abstract class Drawable {
  void draw();
}

class Circle implements Drawable {
  @override
  void draw() => print('Menggambar lingkaran');
}

class Triangle implements Drawable {
  @override
  void draw() => print('Menggambar segitiga');
}

void main() {
  List<Drawable> shapes = [Circle(), Triangle()];
  for (var shape in shapes) {
    shape.draw();
  }
}
```

## Security and Privacy
- **Pemisahan Kontrak dan Implementasi**: Dengan menggunakan *interface*, kode pemanggil hanya berinteraksi dengan kontrak publik tanpa perlu mengetahui detail logika sensitif di balik implementasi kelas aslinya.
- **Perlindungan Anggota Privat**: Anggota kelas yang diawali dengan garis bawah (`_`) tidak termasuk dalam kontrak *interface* di luar *library* tempat kelas tersebut didefinisikan, sehingga membantu menjaga privasi data internal.
- **Keamanan Tipe (*Type Safety*)**: Penggunaan *interface* memastikan bahwa objek yang dilewatkan ke suatu fungsi pasti memiliki metode yang dibutuhkan, meminimalkan risiko galat saat aplikasi berjalan (*runtime*).

## Technical Summary
Saat sebuah kelas menggunakan `implements`, kelas tersebut tidak mewarisi kode atau implementasi dari kelas target (berbeda dengan `extends`), melainkan hanya mewarisi tipe dan tanda tangan (*signature*) anggotanya. Kompilator Dart memverifikasi secara statis (*compile-time*) bahwa seluruh metode, *getter*, dan *setter* publik telah diimplementasikan ulang.

## Spesifications
- **Paradigma**: *Object-Oriented Programming* (OOP)
- **Kata Kunci Utama**: `implements`, `@override`, `interface class` (Dart 3.0+)
- **Pewarisan Implementasi**: Tidak ada (wajib menulis ulang seluruh anggota).
- **Multi-Implementasi**: Didukung penuh (dapat mengimplementasikan banyak *interface* sekaligus, dipisahkan dengan koma).

## Compability
| Platform / Teknologi | Dukungan Standar | Catatan Kompatibilitas |
| :--- | :---: | :--- |
| Dart SDK 2.x | Ya | Mendukung *implicit interface* menggunakan `implements`. |
| Dart SDK 3.x | Ya | Menambahkan *modifier* eksplisit `interface class` dan `abstract interface class`. |
| Flutter (Android / iOS) | Ya | Sangat umum digunakan untuk *dependency injection* dan *clean architecture*. |
| Dart Web (JS / Wasm) | Ya | Sepenuhnya didukung dalam proses kompilasi ke JavaScript maupun WebAssembly. |
| Dart Backend (Server-side) | Ya | Kompatibel penuh untuk merancang kontrak layanan (*service*) dan *repository*. |

## Reference
- W3Schools. (n.d.). *Dart Interfaces*. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/dart/dart_interfaces.php
- Dart Team. (n.d.). *Classes — Implicit interfaces*. Diakses pada 28 Desember 2026, dari https://dart.dev/language/classes#implicit-interfaces
