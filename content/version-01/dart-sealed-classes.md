---
date: 2026-12-27T09:00:00+07:00
title: "Dart Sealed Classes"
group: "Dart"
sorts: 68
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh sealed class pada Dart"
---

## General

### Dart Sealed Classes
- Dart Sealed Classes adalah class dengan daftar subclass yang tetap. Semua subclass langsungnya ditulis dalam library yang sama, sehingga Dart bisa memeriksa apakah switch sudah menangani semuanya. Sealed class tidak bisa dibuat objeknya secara langsung.

## Attribute

### Dart Sealed Classes
- `sealed class`:	Membuat class dengan subclass tetap
- `extends`: Membuat subclass
- `Circle()`:	Pola objek untuk mencocokkan subclass di switch
  
## Example

### Dart Sealed Classes
#### Code Snipet 1: Sealed class shape
```
sealed class Shape {}

class Circle extends Shape {
  final double radius;
  Circle(this.radius);
}

class Square extends Shape {
  final double side;
  Square(this.side);
}

void main() {
  Shape a = Circle(2);
  Shape b = Square(3);
  print(a is Circle);
  print(b is Square);
}
```
#### Code Snipet 2: Status proses pengambilan data
```
sealed class Status {}

class Loading extends Status {}

class Berhasil extends Status {
  final String data;
  Berhasil(this.data);
}

class Gagal extends Status {
  final String pesan;
  Gagal(this.pesan);
}

String tampilkan(Status status) => switch (status) {
      Loading() => 'Memuat...',
      Berhasil(:var data) => 'Data: $data',
      Gagal(:var pesan) => 'Error: $pesan',
    };

void main() {
  print(tampilkan(Loading()));
  print(tampilkan(Berhasil('10 produk')));
  print(tampilkan(Gagal('Tidak ada koneksi')));
}
};

void main() {
  print(luas(Persegi(4))); // 16
}
```
#### Code Snipet 3: Sealed class dipakai dengan switch statement
```
sealed class Kendaraan {}

class Mobil extends Kendaraan {}

class Motor extends Kendaraan {}

void cekRoda(Kendaraan k) {
  switch (k) {
    case Mobil():
      print('Mobil: 4 roda');
    case Motor():
      print('Motor: 2 roda');
  }
}

void main() {
  cekRoda(Mobil());
  cekRoda(Motor());
}
```
#### Code Snipet 4: Object pattern dengan guard when
```
sealed class Akun {}

class Tamu extends Akun {}

class Anggota extends Akun {
  final String nama;
  final int poin;
  Anggota(this.nama, this.poin);
}

String level(Akun akun) => switch (akun) {
      Tamu() => 'Silakan daftar',
      Anggota(:var nama, :var poin) when poin >= 100 => '$nama: Gold',
      Anggota(:var nama) => '$nama: Reguler',
    };

void main() {
  print(level(Tamu()));
  print(level(Anggota('Sari', 150)));
  print(level(Anggota('Doni', 20)));
}
```
#### Code Snipet 5: Sealed class untuk menghitung ekspresi bertingkat
```
sealed class Ekspresi {}

class Angka extends Ekspresi {
  final int nilai;
  Angka(this.nilai);
}

class Tambah extends Ekspresi {
  final Ekspresi kiri, kanan;
  Tambah(this.kiri, this.kanan);
}

class Kali extends Ekspresi {
  final Ekspresi kiri, kanan;
  Kali(this.kiri, this.kanan);
}

int hitung(Ekspresi e) => switch (e) {
      Angka(:var nilai) => nilai,
      Tambah(:var kiri, :var kanan) => hitung(kiri) + hitung(kanan),
      Kali(:var kiri, :var kanan) => hitung(kiri) * hitung(kanan),
    };

void main() {
  final e = Tambah(Angka(2), Kali(Angka(3), Angka(4)));
  print(hitung(e));
}
```

## Security and Privacy
- Data sensitif. Jangan mencetak password, token, atau data pribadi yang disimpan di field subclass ke log.
## Technical Summary
- Sealed class sifatnya abstrak
- Menambah subclass pada sealed class membuat switch yang belum menanganinya menjadi error.


## Spesifications
- Bahasa: Dart

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Dart 3+ | Didukung | 
| Dart 2 | Tidak didukung | 
| Flutter | Didukung jika memakai Dart 3+ | 

## Reference
- W3Schools. (n.d.). Dart sealed classes. https://www.w3schools.com/dart/dart_sealed_classes.php








