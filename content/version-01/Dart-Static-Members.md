---
date: 2026-12-24T09:00:00+07:00
title: "Dart Static Members"
group: "Dart"
sorts: 1
terms: "programming-language"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh penggunaan static members pada bahasa Dart"
---

## General
Kata kunci static digunakan untuk mendeklarasikan variabel atau metode yang menjadi milik kelas itu sendiri, bukan milik objek (instance).Dapat diakses langsung melalui nama kelas dan nilainya dipakai bersama. Method static tidak bisa langsung mengakses anggota non-static.

## Attribute
- `static` (variabel dan metode milik kelas)
- `static const` (konstanta tingkat kelas)
- Akses langsung lewat `NamaKelas.anggota`
- 
## Example
###  code snipet 1
Variabel static
```
class Sekolah {  
  static String nama = 'SMK Nusantara';  
}

void main() {  
  print(Sekolah.nama);  
} 
```
###  code snipet 2
Menghitung jumlah objek 
```
class Siswa {
  static int jumlah = 0;
  Siswa() {
    jumlah++;
  }
}

void main() {
  Siswa();
  Siswa();
  print(Siswa.jumlah); // 2
}
```
###  code snipet 3
Method static  
```
class Hitung {
  static int kuadrat(int x) => x * x;
}

void main() {
  print(Hitung.kuadrat(5)); // 25
}
```
###  code snipet 4
Konstanta static 
```
class Lingkaran {
  static const double pi = 3.14159;
  static double luas(double r) => pi * r * r;
}

void main() {
  print(Lingkaran.luas(7));
}
```
###  code snipet 5
Method static untuk fungsi utilitas 
```
class Matematika {
  static int tambah(int a, int b) => a + b;
}
void main() => print(Matematika.tambah(5, 3));
```
## Security and Privacy
Hindari menyimpan kredensial, token API, atau rahasia aplikasi pada `static` field yang dapat terbaca lintas modul atau saat proses debugging.

## Technical Summary
Anggota `static` diinisialisasi saat dibutuhkan dan dibagikan di seluruh instance kelas tersebut, sehingga cocok untuk penghitung bersama, konstanta, dan fungsi utilitas.

## Spesifications
- Bahasa: Dart
- Kategori: Object-Oriented Programming (Class Members)

## Compability
| Fitur / Konsep | Dart | Flutter | Catatan |
| :--- | :--- | :--- | :--- |
| `static` field & method | Didukung | Didukung | Diakses lewat nama kelas |
| `static const` | Didukung | Didukung | Nilai waktu kompilasi |
| Akses langsung ke instance member | Tidak didukung | Tidak didukung | Butuh objek terlebih dahulu |

## Reference
Dart Static Members. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/dart/dart_static.php
