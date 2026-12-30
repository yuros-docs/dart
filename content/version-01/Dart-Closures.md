---
date: 2026-12-24T09:00:00+07:00
title: "Dart Closures"
group: "Dart"
sorts: 48
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas Dart Closures"
---

## General
Dengan closure, sebuah fungsi tetap bisa pakai atau ngubah variabel yang ada di sekitarnya. Karena itu, kita juga bisa bikin fungsi pembuat misalnya buat penghitung atau pengali yang ngehasilin fungsi baru lengkap dengan nilainya itu sendiri. Setiap kali fungsi pembuat itu dipanggil, fungsi itu bakal nyiapin tempat variabel yang terpisah biar hitungannya tidak saling nyampur. closure jg langsung ngeliat ke variabel aslinya, jadi kalau isi variabel itu berubah, closure otomatis ikut pakai nilai yang paling baru, bukan nilai lama pas pertama kali dibuat.
 
## Attribute
| Komponen | Jenis | Peran dalam dokumentasi | Keterangan |
|---|----|-----|------|
| Variabel luar | Variabel atau input dari fungsi pembungkus | Bahan nilai yang diingat sama closure | Tidak dihapus dulu selama fungsinya masih dipakai |
| Fungsi balikan | `return () { ... }` atau `=>` | Ngeluarin fungsi baru dari fungsi pembuat | Biasanya bareng tipe kayak `int Function()` |
| Tanda pengubah | `++`, `*=`, `=` | Ngubah isi variabel yang dipegang | Efeknya langsung ada pas di panggilan berikutnya |

## Example
### Code snippet 1
```
void main() {
  var prefix = 'ID-';
  var formatId = (int angka) => '$prefix$angka';

  print(formatId(101));
  print(formatId(205));
}
```
Di contoh 1 ini variabel prefix dibuat di luar formatId, tapi closure tetap bisa memakainya buat nempelin awalan 'ID-' ke tiap angka. Makanya pas dipanggil dua kali, hasilnya ID-101 dan ID-205.
### Code snippet 2
```
int Function() buatPenghitung() {
  var nilai = 0;
  return () {
    nilai++;
    return nilai;
  };
}

void main() {
  var hitung = buatPenghitung();
  print(hitung());
  print(hitung());
  print(hitung());
}
```
Di contoh 2 ini biasanya variabel lokal nilai hilang kalau buatPenghitung() udah selesai running. Karena fungsi di dalamnya masih pakai nilai, Dart ngejaga variabel itu tetap jalan, sehingga tiap hitung() dipanggil angkanya naik terus jadi 1, 2, lalu 3.
### Code snippet 3
```
int Function() buatPenghitung() {
  var nilai = 0;
  return () {
    nilai++;
    return nilai;
  };
}

void main() {
  var klikA = buatPenghitung();
  var klikB = buatPenghitung();

  print(klikA());
  print(klikA());
  print(klikB());
}
```
Di contoh 3 ini tiap kali buatPenghitung() dipanggil, Dart ngebuat variabel nilai baru yang terpisah. Jadi klikA naik jadi 1 lalu 2, sementara klikB punya hitungannya sendiri dan mulai dari 1, mereka tidak saling nyampur
### Code snippet 4
```
int Function(int) buatPengali(int pengali) {
  return (int angka) => angka * pengali;
}

void main() {
  var kaliLima = buatPengali(5);
  var kaliSepuluh = buatPengali(10);

  print(kaliLima(4));
  print(kaliSepuluh(4));
}
```
Di contoh 4 ini parameter pengali dari fungsi luar ikut dikunci di dalam closure yang dibalikin. Jadi kaliLima selalu mengalikan input dengan 5 (hasilnya 20), kalau kaliSepuluh selalu mengalikan dengan 10 (hasilnya 40).
### Code snippet 5
```
void main() {
  var status = 'Draft';
  var cetakStatus = () => print('Status: $status');

  cetakStatus();
  status = 'Published';
  cetakStatus();
}
```
Di contoh 5 ini Closure tidak menyimpan salinan isi status saat pertama kali dibuat, tapi mengarah ke variabel aslinya. Saat status diubah menjadi 'Published', panggilan cetakStatus() kedua otomatis mencetak Status: Published, berubah setelah tadinya Status: Draft

## Security and Privacy
- Jangan simpan rahasia di closure jangka panjang, karena variabel yang tertangkap bisa bertahan di memori selama referensi fungsinya masih aktif.
- Hati-hati sama mutasi bersama, karena kalau beberapa closure berbagi referensi ke objek yang sama, perubahan di satu tempat bisa memengaruhi alur lain.
- Batasi data lognya, hindari mencetak nilai sensitif di dalam print() atau callback saat aplikasinya lagi running.

## Technical Summary
- Closure nempel langsung ke variabel di sekitarnya, bukan nyalin angkanya pas pertama kali ditulis
- Tiap kali buatPenghitung() atau buatPengali() dipanggil, Dart bikin kotak variabel baru yang beda-beda
- Kalau isi variabel luar diubah, closure langsung pakai nilai yang baru pas dijalanin

## Spesifications
- Closure adalah fungsi yang mengakses variabel dari lingkup leksikal di sekitarnya.
- Variabel yang ditangkap berupa referensi, bukan salinan nilai.
- Tipe fungsi balikan bisa ditulis, contohnya int Function().

## Compability
| Sistem/Database | Status | Catatan singkat |
|---|---|---|
| Dart SDK (CLI/Server) | Tersedia | Closure dan fungsi pembuat jalan penuh |
| Flutter (Android/iOS/Desktop) | Tersedia | Sering dipakai buat nyimpan state kecil di callback |
| Dart Web (dart2js/dartdevc) | Tersedia | Hasil compile ke JavaScript perilakunya sama |
| DartPad | Tersedia | Enak buat coba potongan main() langsung dibrowser |

## Reference
- ref 1: W3Schools. (n.d.). Dart closures. W3Schools Online Web Tutorials. https://www.w3schools.com/dart/dart_closures.php
