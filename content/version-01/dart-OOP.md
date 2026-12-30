---
date: 2026-12-24T09:00:00+07:00
title: "Dart OOP"
group: Dart
sorts: 51
terms: "programing"
owner: Alifia Bunga Humaira
description: "Konsep pemrograman berorientasi objek di Dart"
---

## General
OOP merupakan pemograman prosedural yang berfokus pada penulisan fungsi yang memproses data. Berfungsi untuk membuat objek yang berisi data dan fungsi
Classes adalah template untuk membuat struktur data dan perilaku, sedangkan object adalah wujud nyata yang dibuat dari kelas tersebut.

## Attribute
Dart OOP
- Encapsulation: menyembunyikan data diawali `_`
- Inheritance: mewarisi class lain dengan `extends`
- Polymorphins: method sama, perilaku berbeda `@override`
- Abstraction: kerangka tanpa detail dengan `abstract`
- Interface dan mixin: `implements` dan `with`

## Example

Conain of example of code

###  Encapsulation
```
class Dompet {
   int _saldo = 0;
   int get saldo => _saldo;
   void isi(int jumlah) {
     if (jumlah > 0) _saldo += jumlah;
   }
}
```

###  Inheritance
```
class Orang {
   String nama;
   Orang(this.nama);
   void sapa() => print('Halo, $nama');
}

class Mahasiswa extends Orang {
   Mahasiswa(super.nama);
  }

  void main() {
    Mahasiswa('Mulan').sapa();
  }
  ```

###  Polymorphism
```
class Pengguna {
  void peran() => print('Pengguna kampus');
}

class Mahasiswa extends Pengguna {
  @override
  void peran() => print ('Mahasiswa')
}

class Mahasiswa extends Pengguna {
  @override
  void peran() => print ('Staf')
}

void main() {
  List<Pengguna> daftar =[Mahasiswa(), Staf()];
  for (var p in daftar) {
    p.peran();
}
```

###  Abstraction
```
abstract class Pembayaran {
 void bayar(int jumlah);
}

class bayarUKT extends Pembayaran{
  @override
  void bayar(int jumlah) => print('UKT dinayar: Rp$jumlah');
}

void main() {
  bayarUKT().bayar(5000000);
}
```

### Interface dan mixin
```
abstract interface class Presensi {
  void hadir();
}

mixin UKM {
  void rapat() => print('Ikut rapat');
}

class Pengurus with UKM implements Presensi {
  @override
  void hadir() => print('Hadir');
}

void main() {
  Pengurus()
  ..hadir()
  ..rapat();
}
```

## Security and Privacy
Privasi `_` berlaku per library, bukan per class, dan bukan fitur enkripsi. Jangan menyimpan kata sandi atau kunci rahasia langsung di dalam kode.

## Technical Summary
Dart memakai class dengan pewarisan tunggal. Kemampuan dari beberapa sumber dapat digabung lewat mixin.

## Spesifications
memakai Dart 3

## Compability

| Teknologi | Keterangan |
|-----------|------------|
| flutter | Memakai bahasa Dart, widget dibuat sebagai class
| Dart 3 | Mendukung class modifier seperti `interface` |
| Dart versi sebelum 3 | Belum mendukung abstract interface class |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: Dart. (n.d.-a). Classes. https://dart.dev/language/classes
- ref 2: Dart. (n.d.-b). Mixins. https://dart.dev/language/mixins
