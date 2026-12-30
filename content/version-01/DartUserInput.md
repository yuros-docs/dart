---
date: 2026-12-29T09:00:00+07:00
title: "Dart user input"
group: "Dart"
sorts: 33
terms: programing
owner: Naura Tsabita
description: "Penjelasan pada bahasa pemrograman "Dart" mengenai Dart user input
---

## General
Dart User Input merupakan proses ketika program konsol meminta pengguna untuk memasukkan suatu data dengan cara mengetiknya, data yang dimasukkan bisa berupa nama atau angka. untuk membaca apa yang pengguna ketik, dart menyediakan stdin.readLineSync() yang berasal dari pustaka dart:io. pada bagian stdin fungsi nya sebagai tempat masuknya data dari pengguna kalo readLineSync() merupakan metode yang digunakan untuk membaca teks yang diketik oleh pengguna. 

saat pengguna memasukkan data, program akan menunggu sampai pengguna menekan tombol enter. lalu, teks yang sudah diketik akan dibaca oleh program.

## Attribute
1. **dart:io**: Library yang digunakan agar program bisa menerima input dan menampilkan teks melalui terminal.
2. **stdin.readLineSync()**: Digunakan untuk membaca data yang diketik pengguna.
3. **String?**: Tipe data untuk menampung hasil input yang bisa berupa teks atau null.
4. **stdout.write()**: Menampilkan teks tanpa langsung berpindah ke baris berikutnya.
5. **int.tryParse()**: Mengubah input teks menjadi angka bulat. Jika input bukan angka, hasilnya null.
6. **??**: Memberikan nilai pengganti jika input yang diterima bernilai null.

## Example

### code snipet 1
```
import 'dart:io';

void main() {
  print('Masukkan nama kamu:');
  String? nama = stdin.readLineSync();

  print('Selamat datang, $nama!');
}
```

### code snipet 2
```
import 'dart:io';

void main() {
  print('Siapa nama kamu?');
  String nama = stdin.readLineSync() ?? 'Pengunjung';

  print('Halo, $nama');
}
```

### code snipet 3
```
import 'dart:io';

void main() {
  stdout.write('Kamu tinggal di kota mana? ');
  String kota = stdin.readLineSync() ?? 'Tidak diketahui';

  print('Kota tempat tinggal kamu adalah $kota');
}
```

### code snipet 4
```
import 'dart:io';

void main() {
  print('Masukkan warna favorit:');
  String warna = stdin.readLineSync()?.trim() ?? '';

  if (warna.isEmpty) {
    print('Kamu belum memilih warna.');
  } else {
    print('Warna favorit kamu adalah $warna');
  }
}
```

### code  snipet 5
```
import 'dart:io';

void main() {
  print('Berapa umur kamu sekarang?');
  String inputUmur = stdin.readLineSync() ?? '';

  int? umur = int.tryParse(inputUmur);

  if (umur == null) {
    print('Input yang kamu masukkan bukan angka.');
  } else {
    print('Umur kamu tahun depan adalah ${umur + 1} tahun.');
  }
}
```

## Security and Privacy

Pada Dart User Input, ketikan yang dibaca stdin.readLineSync() terlihat di layar, jadi untuk password atau PIN matikan dulu tampilannya dengan stdin.echoMode = false, lalu nyalakan lagi. Input juga perlu dicek sebelum dipakai, dan data pribadi cukup diminta seperlunya serta dijaga jika disimpan atau dikirim. Kalau hal ini diabaikan, password bisa terbaca orang lain, hasil program bisa salah, dan data pengguna bisa bocor atau disalahgunakan.

## Technical Summary

memakai stdin.readLineSync() dari library dart:io untuk membaca satu baris ketikan pengguna. Hasilnya bertipe String?, jadi nilainya bisa berupa teks atau null, dan kalau dibutuhkan sebagai bilangan bulat, ubah dulu dengan int.tryParse().

## Spesifications

Dart User Input tidak memiliki spesifikasi teknis khusus karena penggunaannya bergantung pada kebutuhan program. Fitur input dapat diterapkan sesuai jenis data yang ingin dimasukkan oleh pengguna.

## Compability

| Teknologi | Compatibility |
|---|---|
| Windows | Didukung dengan Dart SDK. |
| macOS | Didukung dengan Dart SDK. |
| Linux | Didukung dengan Dart SDK. |

## Reference

- W3Schools. (n.d.). *Dart user input*. https://www.w3schools.com/dart/dart_user_input.php
