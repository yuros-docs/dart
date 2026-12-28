---
date: 2026-12-27 T09:00:00+07:00
title: "Dart Switch Expressions, Sealed Classes, Class Modifiers"
group: "Dart"
sorts: 1
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh switch expression, sealed class, dan class modifiers pada Dart"
---

## General
### Dart Switch Expressions
- Selain switch biasa, Dart 3 punya switch expression, yaitu switch yang menghasilkan nilai. Hasilnya bisa disimpan ke variabel, di-return, atau dicetak. Tiap cabang ditulis pola => hasil dan dipisahkan koma, tanpa case, titik dua, dan break.
  
### Dart Sealed Classes
- Dart Sealed Classes adalah class dengan daftar subclass yang tetap. Semua subclass langsungnya ditulis dalam library yang sama, sehingga Dart bisa memeriksa apakah switch sudah menangani semuanya. Sealed class tidak bisa dibuat objeknya secara langsung.

### Dart Class Modifiers
- Class modifier adalah kata kunci sebelum class yang mengatur apa yang boleh dilakukan kode lain terhadap class tersebut. Sebagian besar batasannya berlaku untuk library lain (di Dart, setiap file .dart adalah satu library). Pengecualiannya, turunan dari base class harus base, final, atau sealed, meskipun di file yang sama.

## Attribute
### Dart Switch Expressions
- `_`: Menangkap nilai lainnya
- `||`:	Beberapa pola dengan hasil yang sama
`>=, <, ==`: Pola perbandingan
`&&`: Menggabungkan dua pola menjadi rentang
`when`: Syarat tambahan

### Dart Sealed Classes
- `sealed class`:	Membuat class dengan subclass tetap
- `extends`: Membuat subclass
- `Circle()`:	Pola objek untuk mencocokkan subclass di switch

### Dart Class Modifiers
- `abstract`:	Tidak bisa dibuat objeknya
- `base`:	Bisa di-extends, tidak bisa di-implements
- `interface`: Bisa di-implements, tidak bisa di-extends
- `final`: Tidak bisa di-extends maupun di-implements
- `sealed`: Daftar subclass tetap
- `mixin`:	mixin class bisa dipakai sebagai class dan mixin
  
## Example

### Dart Switch Expressions
#### Code Snipet 1: Switch exprexxion basic
```
void main() {
  var hari = 1;
  var nama = switch (hari) { 1 => 'Senin', 2 => 'Selasa', _ => 'Lainnya' };
  print(nama); // Senin
}
```
#### Code Snipet 2: Pola perbandingan
```
void main() {
  var nilai = 80;
  var huruf = switch (nilai) { >= 90 => 'A', >= 75 => 'B', _ => 'C' };
  print(huruf); // B
}
```
#### Code Snipet 3: Beberapa nilai sekaligus dengan `||`
```
void main() {
  var hari = 'Minggu';
  var jenis = switch (hari) { 'Sabtu' || 'Minggu' => 'Libur', _ => 'Masuk' };
  print(jenis); // Libur
}
```
#### Code Snipet 4: Tambahan dengan `when`
```
void main() {
  var angka = 8;
  var hasil = switch (angka) {
    var n when n % 2 == 0 => '$n genap',
    var n => '$n ganjil',
  };
  print(hasil); // 8 genap
}
```
#### Code Snipet 5: Mengubah nomor berikutnya
```
void main() {
  var punyaAkun = true;
  var sudahLogin = false;
  var pesan = switch ((punyaAkun, sudahLogin)) {
    (true, true) => 'Selamat datang',
    (true, false) => 'Silakan login',
    _ => 'Silakan daftar',
  };
  print(pesan); // Silakan login
}
```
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
- Switch expression harus semua kemungkinan tertangani (exhaustive)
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
- W3Schools. (n.d.). Dart switch expressions. https://www.w3schools.com/dart/dart_switch_expressions.php
- W3Schools. (n.d.). Dart sealed classes. https://www.w3schools.com/dart/dart_sealed_classes.php
- W3Schools. (n.d.). Dart class modifiers. https://www.w3schools.com/dart/dart_class_modifiers.php







