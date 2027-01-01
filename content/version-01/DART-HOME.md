---
date: 2026-12-24T09:00:00+07:00
title: "Dart HOME"
group: "Dart Programming"
sorts: 1
terms: "programming"
owner: Ideta Aicida Nurhaliza
description: "Dokumentasi pengenalan dasar bahasa pemrograman Dart, keterkaitannya dengan Flutter, serta contoh kode sederhana."
---

## General
Dart adalah bahasa pemrograman yang digunakan oleh Flutter untuk membangun aplikasi Android, iOS, web, dan desktop dari satu basis kode (*single codebase*). Sintaks Dart mudah dibaca jika pengguna sudah terbiasa dengan JavaScript, Java, C#, atau Kotlin.

Selain itu, Dart dilengkapi dengan fitur *null safety* dan sistem tipe yang kuat (*strong type system*) yang mampu menemukan banyak kesalahan sebelum program dijalankan.

## Attribute
- **Cross-Platform (Flutter):** Mendukung pembangunan aplikasi Android, iOS, web, dan desktop dari satu basis kode.
- **Null Safety:** Mencegah penggunaan nilai `null` secara tidak sengaja pada waktu kompilasi.
- **Strong Type System:** Membantu mendeteksi kesalahan tipe data lebih awal sebelum eksekusi.
- **Familiar Syntax:** Mudah dipelajari bagi pengguna bahasa keluarga C (Java, JavaScript, C#, Kotlin).

## Example

### code snippet 1
Menampilkan tulisan Hello World.

```dart
void main() {
  print('Hello World');
}
```

### code snippet 2
Menampilkan nama ke layar.
```
void main() {
  print('Nama saya Aicida');
}
```

### code snippet 3
Menampilkan hasil penjumlahan 10 dan 5.
```
void main() {
  print(10 + 5);
}
```

### code snippet 4
Menyimpan nama dalam variabel dan menampilkannya.
```void main() {
  var nama = 'Alya';
  print(nama);
}
```

### code snippet 5
Menampilkan beberapa informasi secara berurutan.
```
void main() {
  print('Program Studi Ilmu Perpustakaan');
  print('Fakultas Adab dan Humaniora');
  print('UIN Jakarta');
}
```
## Security and Privacy
- Fitur sound null safety pada Dart meningkatkan keandalan aplikasi dengan mencegah galat referensi kosong (null reference exceptions) yang sering menyebabkan crash.
- Karena tipe data diperiksa secara ketat saat kompilasi, potensi celah logika akibat kesalahan tipe data dapat diminimalkan sebelum aplikasi dirilis.

## Technical Summary
Setiap program Dart dimulai dari fungsi utama ```void main()```. Fungsi ```print()``` digunakan untuk mencetak teks atau hasil ekspresi ke konsol standar. Variabel dapat dideklarasikan menggunakan kata kunci var yang tipenya disimpulkan otomatis oleh kompiler (type inference).

## Spesifications
- Paradigma: Berorientasi Objek (Object-Oriented Programming)
- Ekstensi File Sumber: ```.dart```
- Fungsi Utama: ```void main()```
- Output Standar: ```print()```
- Tipe Kompilasi: Kompilasi ke kode native, JavaScript, dan WebAssembly

## Compability
|Platform / Teknologi|Status Kompatibilitas|Keterangan|
|---------|----------|---------|
|Android & iOS|Didukung|Melalui framework Flutter|
|Web Browser|Didukung|Dikompilasi ke JavaScript / WebAssembly|
|Windows, macOS, Linux|Didukung|Aplikasi desktop dan CLI|
|Java / JS / C# / Kotlin|Kompatibel secara konseptual|Kemiripan sintaks memudahkan adaptasi|

## Reference
- Google. (2024). Dart overview. Dart Documentation. https://dart.dev/overview
- Google. (2024). Flutter documentation. Flutter Dev. https://docs.flutter.dev/
