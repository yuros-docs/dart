---
date: 2026-12-24T09:00:00+07:00
title: "regexp"
group: "dart"
sorts: 37
terms: "programing"
owner: Aston Kelana Untara
description: "dokumentasi dart RegExp"
---

## General

Regular Expression (RegExp) adalah sebuah pola (pattern) yang digunakan
untuk mendeskripsikan teks, memeriksa format string (seperti email atau
nomor telepon), serta mencari dan mengganti bagian tertentu dari string.
Di Dart, RegExp adalah bagian dari library bawaan `dart:core` sehingga
tidak memerlukan `import`.

Fungsi / Method Utama RegExp & RegExpMatch:
- RegExp(pattern, {caseSensitive}): Membuat objek pola regular expression
  (biasanya ditulis dengan raw string r'...').
- hasMatch(string): Mengembalikan nilai `true` jika pola ditemukan di
  dalam string, dan `false` jika tidak.
- firstMatch(string): Mengembalikan kecocokan (match) pertama dalam bentuk
  objek `RegExpMatch?`, atau `null` jika tidak ada yang cocok.
- allMatches(string): Menemukan seluruh kecocokan pola di dalam string
  (mengembalikan Iterable<RegExpMatch>).
- group(n): Mengembalikan teks yang cocok berdasarkan indeks grup.
  `group(0)` adalah seluruh teks yang cocok, `group(1)` grup pertama, dst.
- namedGroup(name): Mengembalikan teks yang cocok berdasarkan nama grup
  yang ditentukan dengan sintaks `(?<nama>...)`.
- start: Properti pada `RegExpMatch` yang menunjukkan indeks awal posisi
  kecocokan teks.

Method String yang Mendukung RegExp:
- replaceAll(RegExp, replacement): Mengganti semua bagian yang cocok
  dengan teks baru.
- replaceFirst(RegExp, replacement): Mengganti kecocokan pertama dengan
  teks baru.
- split(RegExp): Memecah string menjadi List berdasarkan pola pemisah.
- contains(RegExp): Mengecek apakah string mengandung pola tertentu.

## Attribute

Atribut / Parameter Konstruktor yang dibahas:
- caseSensitive (bool): Mengatur apakah pencocokan membedakan huruf besar
  dan kecil (default: true; gunakan `caseSensitive: false` untuk mengabaikan).

Atribut / Properti pada RegExpMatch:
- start (int): Indeks dimulainya kecocokan di dalam string.

Pola Dasar (Common Patterns):
- \d     : Satu digit angka (0 sampai 9)
- \w     : Satu huruf, angka, atau underscore (_)
- \s     : Satu spasi, tab, atau baris baru
- .      : Karakter apa saja (kecuali baris baru)
- [abc]  : Salah satu karakter dari a, b, atau c
- +      : Bagian sebelumnya, 1 kali atau lebih
- *      : Bagian sebelumnya, 0 kali atau lebih
- {3}    : Bagian sebelumnya, tepat 3 kali
- ^      : Awal dari string
- $      : Akhir dari string
- (...)  : Group untuk menangkap bagian tertentu dari match
- (?<name>...) : Named group untuk memberi nama pada grup

## Example

[Snippet 1: Membuat RegExp dan hasMatch()]
```
void main() {
  RegExp digits = RegExp(r'\d');
  print(digits.hasMatch('Room 12'));   // Output: true
  print(digits.hasMatch('Kitchen'));   // Output: false
}
```
[Snippet 2: Pola Validasi PIN & Opsi caseSensitive]
```
void main() {
  RegExp pin = RegExp(r'^\d{4}$');
  print(pin.hasMatch('1234'));         // Output: true
  print(pin.hasMatch('12345'));        // Output: false
  print(pin.hasMatch('12a4'));         // Output: false

  RegExp cat = RegExp(r'cat', caseSensitive: false);
  print(cat.hasMatch('My CAT is black')); // Output: true
}
```
[Snippet 3: Mencari Kecocokan dengan firstMatch() dan allMatches()]
```
void main() {
  RegExp number = RegExp(r'\d+');
  RegExpMatch? match = number.firstMatch('Order 45 has 3 items');
  if (match != null) {
    print(match.group(0));             // Output: 45
    print(match.start);                // Output: 6
  }

  RegExp word = RegExp(r'\w+');
  String text = 'red, green, blue';
  List colors = word.allMatches(text).map((m) => m.group(0)!).toList();
  print(colors);                       // Output: [red, green, blue]
}
```
[Snippet 4: Mengambil Bagian Teks dengan Groups & Named Groups]
```
void main() {
  RegExp datePattern = RegExp(r'(\d{4})-(\d{2})-(\d{2})');
  RegExpMatch? dateMatch = datePattern.firstMatch('The party is on 2026-12-24.');
  if (dateMatch != null) {
    print('Year: ${dateMatch.group(1)}');  // Output: Year: 2026
    print('Month: ${dateMatch.group(2)}'); // Output: Month: 12
    print('Day: ${dateMatch.group(3)}');   // Output: Day: 24
  }

  RegExp email = RegExp(r'(?<user>\w+)@(?<domain>[\w.]+)');
  RegExpMatch? emailMatch = email.firstMatch('Write to anna@example.com today');
  if (emailMatch != null) {
    print(emailMatch.namedGroup('user'));   // Output: anna
    print(emailMatch.namedGroup('domain')); // Output: example.com
  }
}
```
[Snippet 5: Mengganti dan Memecah Teks (replaceAll, split, contains)]
```
void main() {
  String phone = 'Call 555-123-4567 now';
  String hidden = phone.replaceAll(RegExp(r'\d'), '*');
  print(hidden); // Output: Call ***-***-**** now

  String fruits = 'apple, banana;cherry kiwi';
  print(fruits.split(RegExp(r'[,;\s]+'))); // Output: [apple, banana, cherry, kiwi]
  print(fruits.contains(RegExp(r'\d')));   // Output: false
}
```
## Security and Privacy

Dalam konteks materi teknis Dart RegExp di W3Schools:
- Materi ini membahas pengolahan string murni di sisi kode (client/runtime)
  tanpa pengumpulan data pribadi atau transmisi jaringan oleh fungsi RegExp.
- Di sisi privasi data dalam kode, RegExp dapat digunakan untuk *masking*
  atau menyembunyikan data sensitif (seperti contoh menyamarkan nomor
  telepon menjadi `***-***-****` menggunakan `replaceAll()`).
- Di sisi situs W3Schools itu sendiri, halaman tersebut memiliki kebijakan
  privasi dan persetujuan cookie (Terms of Use, Cookies, and Privacy Policy)
  yang mengatur penyimpanan cookie, personalisasi iklan, dan analitik.

## Technical Summary

- Class         : RegExp & RegExpMatch
- Library       : dart:core (bawaan, tidak perlu import)
- Syntax        : Menggunakan raw string `r'pattern'` agar backslash (\)
                  diperlakukan sebagai karakter normal.
- Return Types  :
  * hasMatch()     -> bool
  * firstMatch()   -> RegExpMatch? (nullable)
  * allMatches()   -> Iterable<RegExpMatch>
  * group()        -> String?
  * namedGroup()   -> String?
  * start          -> int
  * split()        -> List<String>
  * replaceAll()   -> String
  * contains()     -> bool
- Catatan       : Halaman W3Schools ini merupakan tutorial pengantar yang
                  disederhanakan untuk kemudahan belajar dan latihan.

## Spesifications
```
• Mendukung multi-paradigma, utamanya berorientasi objek (Object-Oriented Programming / OOP) berbasis kelas di mana semua hal (termasuk angka dan fungsi) adalah objek, serta mendukung gaya pemrograman fungsional dan imperatif.
• Bersifat statically typed (pengecekan tipe saat kompilasi) namun dilengkapi type inference (penentuan tipe otomatis seperti kata kunci var).
• Mencegah error akibat nilai null secara default sejak waktu kompilasi, kecuali variabel secara eksplisit ditandai dapat bernilai null (misalnya String? atau int?).
• Menggunakan Automatic Garbage Collection (pengumpul sampah otomatis) berkecepatan tinggi yang dioptimalkan untuk alokasi objek antarmuka pengguna (UI) yang cepat.
• Menggunakan sintaksis bergaya C (C-style syntax) yang mirip dengan Java, C++, dan JavaScript, serta distandarisasi di bawah spesifikasi ECMA-408.
• Eksekusi kode Dart berjalan di atas event loop yang mendukung pemrograman asinkron secara bawaan menggunakan Future, async/await, dan Stream.
• Pemrosesan paralel di Dart menggunakan Isolates—unit pekerja independen yang masing-masing memiliki memori dan event loop sendiri, serta berkomunikasi melalui pengiriman pesan (message passing).
```
## Compability

| Aspek | Detail | Catatan Kompatibilitas |
| --- | --- | --- |
| Cakupan API | `RegExp`, `RegExpMatch`, dan method `String` terkait | Bagian bawaan dari `dart:core` |
| Platform & Dependensi | VM, Web/JS, AOT, serta Flutter (Android, iOS, Web, Desktop) | Kompatibel di semua platform Dart SDK tanpa dependensi eksternal |
| Null Safety | `RegExpMatch?` (nullable) dan operator null-assertion (`!`) | Sesuai dengan Dart Null Safety (Dart 2.12+ hingga Dart 3) |

## Reference

W3Schools. (n.d.). *Dart RegExp*. https://www.w3schools.com/dart/dart_regex.php
