---
date: 2026-12-24T09:00:00+07:00
title: "Dart INTRO"
group: "Dart Programming"
sorts: 2
terms: "programming"
owner: Ideta Aicida Nurhaliza
description: "Dokumentasi mengenai sejarah singkat, kegunaan utama, hubungan Dart dengan Flutter, alasan penggunaannya, serta contoh tipe data dasar."
---

## General
Dart adalah bahasa pemrograman yang dibuat oleh Google. Google pertama kali menampilkan Dart pada tahun 2011. Dart 1.0 dirilis pada tahun 2013, dan Dart 3 dirilis pada tahun 2023. Dart bersifat gratis dan *open-source*.

Dart digunakan untuk:
- Aplikasi mobile untuk Android dan iOS (dengan Flutter)
- Aplikasi web
- Aplikasi desktop untuk Windows, macOS, dan Linux
- Alat dan server baris perintah (*command-line tools & servers*)

### Dart dan Flutter
Flutter adalah *toolkit* dari Google untuk membangun aplikasi. Dengan Flutter, pengembang menulis satu aplikasi yang dapat berjalan di ponsel, browser, dan desktop. Semua aplikasi Flutter ditulis dengan Dart, yang menjadi alasan utama mengapa banyak orang mempelajari Dart.

### Alasan Menggunakan Dart
- Dart mudah dibaca dan sintaksnya mirip JavaScript, Java, dan C#.
- Memiliki *null safety*: kompiler mencegah penggunaan nilai yang hilang (`null`) secara tidak sengaja.
- Memiliki sistem tipe yang kuat sehingga banyak kesalahan ditemukan sebelum program berjalan.
- Dapat mengompilasi ke kode *native* yang cepat, JavaScript, dan WebAssembly.
- Memiliki koleksi paket gratis yang besar di `pub.dev`.

## Attribute
- **Pengembang:** Google
- **Tahun Rilis:** Diperkenalkan 2011, Dart 1.0 (2013), Dart 3 (2023)
- **Lisensi:** Gratis dan *open-source*
- **Repositori Paket:** `pub.dev`
- **Tipe Data Dasar yang Dicontohkan:** `String`, `int`, `double`, `String?` (*nullable*), dan `bool`

## Example

### code snippet 1
Menggunakan tipe data `String` untuk menyimpan teks.

```
dart
void main() {
  String nama = 'Aicida';
  print(nama);
}
```

### code snippet 2
Menggunakan tipe data int untuk menyimpan bilangan bulat.
```
void main() {
  int umur = 20;
  print(umur);
}
```

### code snippet 3
Menggunakan double untuk menyimpan angka desimal.
```
void main() {
  double tinggi = 160.5;
  print(tinggi);
}
```

### code snippet 4
Tanda ? memungkinkan variabel ```String``` memiliki nilai ``null``.
```
void main() {
  String? alamat;
  print(alamat);
}
```

### code snippet 5
Menggunakan variabel String dan bool untuk menyimpan informasi.
```
void main() {
  String aplikasi = 'Perpustakaan Digital';
  bool aktif = true;

  print(aplikasi);
  print(aktif);
}
```

## Security and Privacy
- Null safety secara bawaan pada Dart mencegah variabel bernilai ```null``` kecuali ditandai secara eksplisit dengan operator ```?``` (seperti``` String?```), sehingga mengurangi bug saat aplikasi berjalan.
- Manajemen paket melalui ```pub.dev``` menyediakan mekanisme verifikasi penerbit (verified publishers) untuk membantu pengembang memilih pustaka yang tepercaya.

## Technical Summary
Dart menggunakan tipe data statis yang tegas. Setiap variabel dapat diberi tipe spesifik seperti ```String```(teks), ```int``` (bilangan bulat), ```double```(desimal), dan ```bool``` (benar/salah). Untuk variabel yang memang diperbolehkan kosong, pengembang harus menambahkan tanda ```?``` setelah nama tipe datanya.

## Spesifications
- Tipe Data Teks: ```String```
- Tipe Data Numerik: ```int``` (bulat) dan ```double``` (desimal)
- Tipe Data Logika: ```bool``` (```true / false```)
- Nullable Type: Menggunakan akhiran ```? ```(contoh: ```String?```)
- Package Manager: ```pub.dev```

## Compability
|Teknologi / Target|Status Kompatibilitas|Keterangan|
|--------|--------|--------|
|Flutter|Didukung Penuh|Bahasa pemrograman utama Flutter|
|Android & iOS|Didukung|Melalui Flutter ke kode native|
|Web (JS / WebAssembly)|Didukung|Kompilasi langsung untuk browse|
|rWindows, macOS, Linux|Didukung|Kompilasi ke native desktop / CLI|
|Server / Backend|Didukung|Alat baris perintah dan server HTTP|

## Reference
- Google. (2024). Introduction to Dart. Dart Documentation. https://dart.dev/language
- Google. (2024). Sound null safety. Dart Documentation. https://dart.dev/null-safety
