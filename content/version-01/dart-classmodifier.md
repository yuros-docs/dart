---
date: 2026-12-27 T09:00:00+07:00
title: "Dart Class Modifiers"
group: "Dart"
sorts: 69
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh class modifiers pada Dart"
---

## General

### Dart Class Modifiers
- Class modifier adalah kata kunci sebelum class yang mengatur apa yang boleh dilakukan kode lain terhadap class tersebut. Sebagian besar batasannya berlaku untuk library lain (di Dart, setiap file .dart adalah satu library). Pengecualiannya, turunan dari base class harus base, final, atau sealed, meskipun di file yang sama.

## Attribute

### Dart Class Modifiers
- `abstract`:	Tidak bisa dibuat objeknya
- `base`:	Bisa di-extends, tidak bisa di-implements
- `interface`: Bisa di-implements, tidak bisa di-extends
- `final`: Tidak bisa di-extends maupun di-implements
- `sealed`: Daftar subclass tetap
- `mixin`:	mixin class bisa dipakai sebagai class dan mixin
  
## Example

### Dart Class Modifiers 
#### Code Snipet 1: `abstract` class
```
abstract class Hewan {
  void suara();
}
class Kucing extends Hewan {
  @override
  void suara() => print('Meow');
}

void main() {
  Kucing().suara();
}
```
#### Code Snipet 2: `base` class
```
base class Kendaraan {
  void jalan() => print('Berjalan');
}
base class Mobil extends Kendaraan {}

void main() {
  Mobil().jalan();
}
```
#### Code Snipet 3: `interface` class
```
interface class Printer {
  void cetak() {}
}
class PrinterKu implements Printer {
  @override
  void cetak() => print('Mencetak');
}

void main() {
  PrinterKu().cetak();
}
```
#### Code Snipet 4: `final` class
```
final class Akun {
  final String pemilik;
  Akun(this.pemilik);
}

void main() {
  print(Akun('Budi').pemilik);
}
```
#### Code Snipet 5: `mixin` class
```
mixin class Berenang {
  void renang() => print('Berenang');
}
class Bebek with Berenang {}

void main() {
  Bebek().renang();
}
```
## Security and Privacy
- Class modifiers membatasi cara kode untuk dipakai, tetapi tidak mengenkripsi data atau melindunginya

## Technical Summary

## Spesifications

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Dart 3+ | Didukung | 
| Dart 2 | Tidak didukung | 
| Flutter | Didukung jika memakai Dart 3+ | 

## Reference
W3Schools. (n.d.). Dart class modifiers. https://www.w3schools.com/dart/dart_class_modifiers.php







