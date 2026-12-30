---
date: 2026-12-24T09:00:00+07:00
title: "Dart Classes/Object"
group: Dart
sorts: 52
terms: "programing"
owner: Alifia Bunga Humaira
description: "Membuat class dan object di Dart"
---

## General
Classes adalah template untuk membuat struktur data dan perilaku, sedangkan object adalah wujud nyata yang dibuat dari kelas tersebut.

## Attribute
- `class`: cetakan untuk membuat objek
- object: wujud dari class
- field: data milik objek
- method: fungsi milik objek
- constructor: dijalankan saat objek dibuat
- `this`: merujuk pada objek itu sendiri
- setter: membaca atau mengubah nilai
- `static`: milik class, bukan milik object

## Example

Conain of example of code

###  Class and object
```
class Mahasiswa {
  String nama = '';
  String nim = '';
}

void main() {
  var m = Mahasiswa();
  m.nama = 'Budi';
  m.nim = '2301';
  print('${m.nama} - ${m.nim}');
}
```

###  Constructure
```
class Buku {
  String judul;
  String penulis;
  Buku(this.judul, this.penulis);
}

void main() {
  var b = Buku('Basis Data', 'Andi');
  print('${b.judul} oleh ${b.penulis}');
}
```

###  Method
```
class Nilai {
  double tugas, uas;
  Nilai(this.tugas, this.uas);
  double rataRata() => (tugas + uas) / 2;
}

void main() {
  print(Nilai(80, 90).rataRata()); // 85.0
}
```

###  Name constructure and getter
```
class MataKuliah {
  String nama;
  int sks;
  MataKuliah(this.nama, this.sks);
  MataKuliah.praktikum(this.nama) : sks = 1;
  String get info => '$nama ($sks SKS)';
}

void main() {
  print(MataKuliah.praktikum('Praktikum Jaringan').info);
}
```

###  Static
```
class Anggota {
  static int jumlah = 0;
  String nama;
  Anggota(this.nama) {
    jumlah++;
  }
}

void main() {
  Anggota('Sari');
  Anggota('Dewi');
  print(Anggota.jumlah); // 2
}
```

## Security and Privacy
Gunakan `_` untuk membatasi akses dari library lain. Jangan mencetak data pribadi ke log tanpa perlu.

## Technical Summary
Setiap object adalah instance dari sebuah class.

## Spesifications

Contoh memakai Dart 3.

## Compability

| Teknologi | Keterangan |
|-----------|------------|
| Flutter | Widget dibuat sebagai class |
| Dart 3 | Null safety wajib |

## Reference
list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3School. *Dart Classes and Object* (https://www.w3schools.com/dart/dart_classes.php)
