---
date: 2026-12-24T09:00:00+07:00
title: "Dart Anonymous Function"
group: "Dart"
sorts: 47
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas Dart Anonymous Function."
---

## General
 Anonymous function (fungsi anonim) itu adalah fungsi yang tidak punya nama. Bentuknya mirip fungsi biasa, tapi return type (tipe kembalian) dan namanya dihilangkan. Jadi langsung ditulis (parameter) { kode } buat dipakai langsung sebagai argumen di fungsi lain. Karena fungsi di Dart diperlakukan seperti nilai, kita bisa menyimpannya ke variabel, mengirimnya ke `forEach()`, `map()`, atau `where()`, maupun menjadikannya tipe parameter lewat `Function` atau `typedef`.

- Block body `(param) { ... }`: dipakainya kalau logikanya lebih dari satu baris, diakhiri titik koma jika disimpan ke variabel.
- Arrow syntax `(param) => ekspresi`: ringkasan untuk satu ekspresi kembalian.
- `forEach`, `map`, `where`: memproses tiap elemen `Iterable` , bisa gunain `.toList()` kalau mau hasilnya berupa `List`.
- Function type & `typedef`: ngejelasin bentuk fungsi parameter biar lebih ringkas dibaca.

## Attribute
| Komponen | Jenis | Peran dalam dokumentasi | Keterangan |
|---|----|-----|------|
| `(parameter)` | Daftar argumen | Nerima input saat fungsi dijalankan | tipenya bisa ditulis eksplisit atau disimpulkan |
| `=>` | Arrow token | Mengembalikan hasil satu ekspresi langsung | Tidak pakai `return` dan kurung kurawal |
| `Function` | Tipe fungsi | Nandain parameter berupa fungsi | Lebih aman pakai tanda tangan spesifik seperti `int Function(int, int)` |
| `typedef` | Alias tipe | Ngasih nama singkat untuk tipe fungsi | Mudahin pembacaan kode berulang |

## Example
### Code snippet 1
```
void main() {
  var sapa = (String nama) {
    return 'Halo, $nama!';
  };
  print(sapa('Jennie'));
  print(sapa('Ezi'));
}
```
Di contoh 1 ini fungsi tanpa nama ditaruh di variabel sapa, lalu dipanggil kayak fungsi biasa. Hasilnya Halo, Jennie! dan Halo, Ezi!.
### Code snippet 2
```
void main() {
  var kaliDua = (int angka) => angka * 2;
  print(kaliDua(5));
  print(kaliDua(12));
}
```
Di contoh 2 ini cara ringkas kalau isinya cuma satu baris rumus. Hasilnya 10 dan 24.
### Code snippet 3
```
void main() {
  var warna = ['Krem', 'Biru', 'Putih'];
  warna.forEach((item) {
    print('Warna: $item');
  });
}
```
Di contoh 3 ini ngelakuin aksi yang sama ke tiap isi list satu per satu. Hasilnya cetak tiap warna.
### Code snippet 4
```
void main() {
  var angka = [1, 2, 3, 4, 5];
  var genap = angka.where((n) => n % 2 == 0).toList();
  var kuadrat = angka.map((n) => n * n).toList();
  print(genap);
  print(kuadrat);
}
```
Di contoh 4 ini where() nyaring angka genap ([2, 4]), map() ngubah tiap angka jadi kuadrat ([1, 4, 9, 16, 25]).
### Code snippet 5
```
typedef Hitung = int Function(int, int);

int proses(int a, int b, Hitung aturan) {
  return aturan(a, b);
}

void main() {
  print(proses(10, 4, (x, y) => x - y));
  print(proses(10, 4, (x, y) => x * y));
}
```
Di contoh 5 ini typedef bikin nama singkat buat tipe fungsi, terus aturan hitungnya tinggal dimasukin pas manggil proses(). Hasilnya 6 dan 40.

## Security and Privacy
- Jangan langsung ngejalanin callback atau ekspresi dari input pengguna tanpa validasi biar tidak memicu perilaku tidak terduga.
- Fungsi anonim yang menangkap variabel luar (closure) bisa nyimpan data sensitif lebih lama dari yang diinginkan, habis itu bersihin referensi setelah selesai.
- Hindari mencetak data pribadi atau token ke konsol lewat forEach() atau print() pada build produksi.

## Technical Summary
- Fungsi anonim di Dart adalah first-class object yang nurunin Function dan bisa ngebentuk closure atas variabel di sekitarnya 
- map() dan where() bersifat males karena ngembalikan Iterable, jadi baru dievaluasi penuh kalau diiterasi atau dipanggil .toList()
- typedef pada Dart modern fungsinya sebagai alias tipe yang dicek saat kompilasi

## Spesifications
- Bentuk block body: (parameter) { kode }.
- Bentuk arrow: (parameter) => ekspresi.
- Bisa disimpan ke variabel, dikirim sebagai argumen, atau dikembalikan dari fungsi.
- Tipe fungsi bisa diberi alias pakai typedef.

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| Dart SDK (CLI/Server) | Tersedia | Mendukung penuh fungsi anonim, arrow syntax, dan typedef |
| Flutter (Android / iOS / Desktop) | Tersedia | dipakainya buat callback widget dan event handler |
| Dart Web (dart2js / dartdevc) | Tersedia | digabunginn ke JavaScript dengan kode closure yang setara |
| DartPad | Tersedia | Cocok untuk nguji potongan main() langsung di browser |

## Reference
- ref 1: W3Schools. (n.d.). *Dart anonymous functions*. W3Schools Online Web Tutorials. https://www.w3schools.com/dart/dart_anonymous_functions.php
