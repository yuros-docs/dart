---
date: 2026-12-24T09:00:00+07:00
title: "Dart Inheritance"
group: "Dart"
sorts: 2
terms: "programming-language"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh penggunaan inheritance pada bahasa Dart"
---

## General
Dart Inheritance merupakan mekanisme di mana sebuah kelas (subclass / kelas anak) mewarisi properti dan metode dari kelas lain (superclass / kelas induk) menggunakan kata kunci extends. super merujuk ke induk, dan @override menandai method yang ditulis ulang. Satu class hanya bisa extends satu class.

## Attribute
- `extends` (pewarisan dari satu kelas induk)
- `super` (mengakses konstruktor atau metode induk)
- `@override` (menandai penulisan ulang metode induk)

## Example
###  code snipet 1
Pewarisan dasar dengan extends
```
class Hewan {
  void makan() => print('Hewan sedang makan...');
}
class Kucing extends Hewan {
  void mengeong() => print('Meong!');
}
```
###  code snipet 2
Method Overriding @override
```
class Kendaraan {
  void klakson() => print('Tin tin!');
}
class Motor extends Kendaraan {
  @override
  void klakson() => print('Pim pim!');
}
```
###  code snipet 3
Menggunakan kata kunci super pada konstruktor 
```
class Pegawai {
  String nama;
  Pegawai(this.nama);
}
class Manajer extends Pegawai {
  String divisi;
  Manajer(String nama, this.divisi) : super(nama);
}
```
###  code snipet 4
Memanggil metode kelas induk dengan super 
```
class Bentuk {
  void gambar() => print('Menggambar bentuk');
}
class Persegi extends Bentuk {
  @override
  void gambar() {
    super.gambar();
    print('...lebih spesifik: Persegi');
  }
}
```
###  code snipet 5
Pewarisan bertingkat (multilevel inheritance) 
```
class MakhlukHidup { void bernapas() {} }
class Manusia extends MakhlukHidup { void berbicara() {} }
class Programmer extends Manusia { void koding() {} }
```
## Security and Privacy
Pastikan metode atau properti sensitif di kelas induk tidak terekspos secara berlebihan ke subclass yang tidak relevan, dan jaga validasi data pada konstruktor turunan.

## Technical Summary
Mendukung single inheritance dan multilevel inheritance melalui rantai `extends`, dengan delegasi perilaku dan inisialisasi ke kelas induk memakai `super`.

## Spesifications
- Bahasa: Dart
- Kategori: Object-Oriented Programming (Inheritance)

## Compability
| Fitur / Konsep | Dart | Flutter | Catatan |
| :--- | :--- | :--- | :--- |
| `extends` (single inheritance) | Didukung | Didukung | Hanya 1 superclass |
| `@override` | Didukung | Didukung | Menimpa method/getter induk |
| `super` constructor & method | Didukung | Didukung | Wajib jika induk punya ctor berparameter |

## Reference
Dart Inheritance. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/dart/dart_inheritance.php
