---
date: 2026-12-27T09:00:00+07:00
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
#### Code Snipet 1: base class
```
base class Vehicle {
  void move() => print('Moving');
}

base class Car extends Vehicle {}

void main() {
  Car().move();
}
```
#### Code Snipet 2: interface class
```
interface class Notifikasi {
  void kirim() => print('Kirim notifikasi');
}

class EmailNotifikasi implements Notifikasi {
  @override
  void kirim() => print('Kirim email');
}

void main() {
  Notifikasi().kirim();
  EmailNotifikasi().kirim();
}
```
#### Code Snipet 3: final class
```
final class Dompet {
  int saldo = 0;

  void isi(int jumlah) {
    if (jumlah > 0) saldo += jumlah;
  }
}

void main() {
  final dompet = Dompet();
  dompet.isi(50000);
  dompet.isi(-1000);
  print(dompet.saldo);
}
```
#### Code Snipet 4: mixin class
```
mixin class Pencatat {
  void catat(String pesan) => print('LOG: $pesan');
}

class Aplikasi with Pencatat {}

void main() {
  Aplikasi().catat('Mulai');
  Pencatat().catat('Selesai');
}
```
#### Code Snipet 5: abstract interface class
```
abstract interface class Pembayaran {
  void bayar(int jumlah);
}

class Qris implements Pembayaran {
  @override
  void bayar(int jumlah) => print('Bayar Rp$jumlah via QRIS');
}

void main() {
  Pembayaran p = Qris();
  p.bayar(25000);
}
```
## Security and Privacy
- Data sensitif. Jangan mencetak password, token, atau data pribadi ke log.
  
## Technical Summary
- Modifier paling berguna saat membuat library atau package untuk dipakai orang lain.

## Spesifications
- Bahasa: Dart
  
## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Dart 3+ | Didukung | 
| Dart 2 | Tidak didukung | 
| Flutter | Didukung jika memakai Dart 3+ | 

## Reference
- W3Schools. (n.d.). Dart class modifiers. https://www.w3schools.com/dart/dart_class_modifiers.php







