---
date: 2026-12-27 T09:00:00+07:00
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
#### Code Snipet 1: Sealed class basic
```
sealed class Hewan {}
class Kucing extends Hewan {}
class Anjing extends Hewan {}

String suara(Hewan h) => switch (h) {
  Kucing() => 'Meow',
  Anjing() => 'Woof',
};

void main() {
  print(suara(Kucing())); // Meow
}
```
#### Code Snipet 2: Subclass yang menyimpan data
```
sealed class Bentuk {}
class Persegi extends Bentuk {
  final int sisi;
  Persegi(this.sisi);
}
class PersegiPanjang extends Bentuk {
  final int p, l;
  PersegiPanjang(this.p, this.l);
}

int luas(Bentuk b) => switch (b) {
  Persegi(sisi: var s) => s * s,
  PersegiPanjang(p: var p, l: var l) => p * l,
};

void main() {
  print(luas(Persegi(4))); // 16
}
```
#### Code Snipet 3: Hasil pembayaran
```
sealed class Pembayaran {}
class Berhasil extends Pembayaran {}
class Gagal extends Pembayaran {
  final String alasan;
  Gagal(this.alasan);
}

void main() {
  Pembayaran p = Gagal('Saldo kurang');
  print(switch (p) {
    Berhasil() => 'Lunas',
    Gagal(:var alasan) => 'Gagal: $alasan',
  });
}
```
#### Code Snipet 4: Sealed class dengan `when`
```
sealed class Pengguna {}
class Admin extends Pengguna {}
class Siswa extends Pengguna {
  final int nilai;
  Siswa(this.nilai);
}

String status(Pengguna u) => switch (u) {
  Admin() => 'Admin',
  Siswa(:var nilai) when nilai >= 75 => 'Lulus',
  Siswa() => 'Remed',
};

void main() {
  print(status(Siswa(60))); // Remed
}
```
#### Code Snipet 5: Memproses daftar objek
```
sealed class Kendaraan {}
class Motor extends Kendaraan {}
class Mobil extends Kendaraan {}

void main() {
  List<Kendaraan> daftar = [Motor(), Mobil()];
  for (var k in daftar) {
    print(switch (k) { Motor() => '2 roda', Mobil() => '4 roda' });
  }
}
```
## Security and Privacy

## Technical Summary
- Sealed class sifatnya abstrak
- Menambah subclass pada sealed class membuat switch yang belum menanganinya menjadi error.


## Spesifications

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Dart 3+ | Didukung | 
| Dart 2 | Tidak didukung | 
| Flutter | Didukung jika memakai Dart 3+ | 

## Reference
- W3Schools. (n.d.). Dart sealed classes. https://www.w3schools.com/dart/dart_sealed_classes.php







