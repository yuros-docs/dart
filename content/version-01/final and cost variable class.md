---
date: 2026-12-28
title:  dart variable final and const
group: "3"
sorts: 1
terms: "programing"
owner: SITI NUR HANIFAH
description: Dokumentasi Penggunaan VARIABEL FINAL DAN CONST
---

## General
DART FINAL merupakan sebuah variabel yang bisa digunakan sekali dan hanya digunakan untuk mengimput nilai yang baru saja diketahui saat menjalankan pemrograman. 

Dart variable merupakan sebuah operator yang digunakan untuk menyimpan sebuah referensike dalam bentuk sebuah nilai memori agar dapat digunakan ketika ingin menjalankan sebuah program


## Attribute
1. Isi variabel final satu kali saja.
2. Dapat memberikan  nilai saat program berjalan, misalnya final sekarang = DateTime.now();.
3. Tulis tipe atau biarkan Dart menebak 
4. tidak bisa mengganti referensinya, tetapi masih bisa mengubah isi List atau Map biasa.
5. Pakai late final untuk mengisinya belakangan. Program akan error jika Anda membacanya sebelum terisi atau mengisinya dua kali. Pada variabel lokal, compiler bisa menolaknya lebih awal.

1. Susun nama dari huruf, angka, _, atau $. Jangan awali dengan angka, dan jangan pakai kata cadangan seperti class atau if.
2. Perhatikan huruf besar dan kecil: nama berbeda dengan Nama.
3. Tulis nama dengan gaya lowerCamelCase, misalnya namaLengkap.
4. Jaga tipenya. Setelah var umur = 20, Anda tidak bisa mengisi umur dengan teks.
5. Pakai final atau const untuk nilai yang tidak akan Anda ganti.
6. Tambahkan "?" jika variabel boleh berisi null
   
## Example

Conain of example of code

###  code snipet 1

Menyimpan teks, bilangan bulat, desimal, dan boolean, lalu mencetaknya memakai *string interpolation*.
```
void main() {
 Pakai var (tipe ditentukan otomatis)
  var nama = 'Anifa';
  var kelas = '3C';

 Pakai tipe data eksplisit
  int nomorAbsen = 3;
  double nilaiUts = 87.5;
  bool aktifKuliah = true;

  print('Nama   : $nama');
  print('Kelas  : $kelas (Absen $nomorAbsen)');
  print('Nilai  : $nilaiUts');
  print('Aktif  : $aktifKuliah');
}

```
###  code snipet 2

Memperlihatkan variabel yang nilainya diubah, variabel nullable (`int?`) yang bernilai awal `null`, serta variabel `late` yang diisi belakangan sebelum dibaca.
```
void main() {
  Pakai var (tipe ditentukan otomatis)
  var nama = 'Anifa';
  var kelas = '3C';

  Pakai tipe data eksplisit
  int nomorAbsen = 3;
  double nilaiUts = 87.5;
  bool aktifKuliah = true;

  print('Nama   : $nama');
  print('Kelas  : $kelas (Absen $nomorAbsen)');
  print('Nilai  : $nilaiUts');
  print('Aktif  : $aktifKuliah');
}

void main() {
  final tahun = [2007, 2017, 2037];
  final tahunIni = DateTime.now().year;
  final masaLalu = tahun.where((t) => t < tahunIni).toList();

  print(masaLalu);
}
```
###  code snipet 3

Menyimpan waktu saat program dijalankan lewat `DateTime.now()` serta menunjukkan bahwa isi `List` bertipe `final` masih bisa ditambah item baru meskipun variabelnya tidak bisa diganti ke list lain.
```
void main() {
  final String kampus = 'Universitas Contoh';
  final waktuAkses = DateTime.now();
  final daftarHadir = ['Anifa', 'Bintang'];

  Isi list final masih boleh ditambah
  daftarHadir.add('Citra');

  print('Kampus       : $kampus');
  print('Waktu akses  : $waktuAkses');
  print('Daftar hadir : $daftarHadir');

  Error kalau variabelnya diarahkan ke nilai/list baru:
  daftarHadir = ['Dimas'];
}
```
###  code snipet 4
 ```
final di dalam perulangan

void main() {
  for (final kota in ['Bogor', 'Bandung', 'Depok']) {
    if (kota.startsWith('B')) {
      print(kota); // Bogor, lalu Bandung
    }
  }
}
```
###  code snipet 5

menggabungkan `const` (aturan tetap), `final` (data transaksi saat jalan), dan `var` (total belanja yang bertambah).
```
void main() {
  const: nilai tetap sejak kode ditulis
  const String namaKantin = 'Kantin Kampus 3C';
  const double tarifPajak = 0.10;

  final: baru diketahui saat transaksi berjalan lalu tidak diubah lagi
  final String pembeli = 'Anifa';
  final DateTime tanggalTransaksi = DateTime.now();

   var: nilainya berubah selama item ditambahkan
  var subtotal = 0;
  subtotal += 15000; // Nasi goreng
  subtotal += 5000;  // Es teh manis

  final double pajak = subtotal * tarifPajak;
  final double totalBayar = subtotal + pajak;

  print('=== $namaKantin ===');
  print('Pembeli  : $pembeli');
  print('Tanggal  : $tanggalTransaksi');
  print('Subtotal : Rp$subtotal');
  print('Pajak    : Rp${pajak.toInt()}');
  print('Total    : Rp${totalBayar.toInt()}');
}
```

## Security and Privacy

Gunakan final agar variabel tidak bisa Anda isi ulang, atau const jika nilainya sudah diketahui saat kompilasi dan isi objeknya juga tidak boleh berubah.

## Technical Summary

Variabel final, baik lokal, instance, maupun statis, hanya bisa di isi satu kali sebelum dipakai, sehingga referensinya tetap meski isi objek mutable masih bisa berubah.

## Spesifications

tidak ada spesifikasi khusus

## Compability

Kata kunci final sudah ada sejak Java 1.0, dikenali oleh javac di JDK, dan bisa Anda pakai di IntelliJ IDEA, Eclipse, maupun NetBeans, dengan catatan bahwa program harus berjalan pada runtime yang sesuai dengan target kompilasinya dan compiler akan menolak kode yang mengisi variabel final lebih dari sekali, termasuk kode lama yang masih mengubah nilai variabel setelah Anda menjadikannya final.

list of reference for documentation compilation, Use APA Style of citation

- [Variables (Dokumentasi Resmi Dart)](https://dart.dev/language/variables)
