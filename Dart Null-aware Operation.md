---
date: 2026-12-27 21:00:00 +07:00
title: Dart Null-aware Operation
group: 3C
sorts: 1
terms: programming
owner: Aliffia Fitri Syaqillah
description: Cara menangani nilai null di Dart dengan operator null-aware
---

## General
Operator Null-aware digunakan untuk menangani nilai yang bersifat nullable, yaitu nilai yang memungkinkan berisi null. Operator ini membantu kita menangani nilai null dengan cara yang lebih singkat dan aman, tanpa harus menggunakan pernyataan if. Berikut beberapa jenis operator yang digunakan pada null-aware operation yaitu:
- Operator ??: Operator ?? digunakan untuk memberikan nilai default (nilai pengganti) ketika nilai di sebelah kiri bernilai null.
- Operator ??=: Operator ??= digunakan untuk memberikan nilai kepada sebuah variabel, tetapi hanya jika variabel tersebut bernilai null.
- Operator ?.: Operator ?. digunakan sebagai pengganti operator titik (.) untuk membaca properti atau memanggil metode dari sebuah nilai yang memungkinkan bernilai null. Jika nilainya null, hasilnya juga null dan program tidak mengalami kesalahan hanya karena akses tersebut.
- Menggabungkan ?. dan ??: Kedua operator tersebut dapat digabungkan untuk memberikan nilai default ketika suatu objek bernilai null.
- Operator ?[]: Operator ?[] digunakan untuk mengakses elemen dari sebuah List yang memungkinkan bernilai null. List merupakan kumpulan beberapa nilai yang ditulis menggunakan tanda kurung siku ([]).
- Operator ?..: Operator ?.. merupakan versi Null-aware dari operator Cascade (..). Cascade digunakan untuk menjalankan beberapa metode pada objek yang sama secara berurutan. Operator ?.. hanya menjalankan rangkaian perintah Cascade jika objek tidak bernilai null.

## Attribute
| Operator | Nama | Fungsi |
|---|---|---|
| `a ?? b` | If-null | Menghasilkan nilai a, atau b jika a bernilai null. |
| `a ??= b` | Null-aware assignment | Memberikan nilai b kepada a, hanya jika a bernilai null. |
| `a?.b` | Null-aware access | Mengakses properti b, atau menghasilkan null jika a bernilai null. |
| `a?..b()` | Null-aware cascade | Menjalankan Cascade hanya jika a tidak bernilai null. |
| `a?[i]` | Null-aware index | Mengakses elemen ke-i, atau menghasilkan null jika a bernilai null. |

## Example
##  code snipet 1
Operator ??
```dart
void main() {
  int? age = int.tryParse('abc');
  int? semester = int.tryParse('4');

  print(age ?? 18);
  print(semester ?? 1);
}
```
Hasil: 18 dan 4

### **Penjelasan**

Pada kode tersebut, `void main()` merupakan fungsi utama yang pertama kali dijalankan ketika program Dart dimulai. Selanjutnya, `int? age` digunakan untuk membuat variabel bernama age dengan tipe data integer yang dapat menyimpan nilai `null`. Perintah `int.tryParse('abc')` berfungsi untuk mengubah teks menjadi angka, tetapi karena teks `'abc'` bukan merupakan angka, hasilnya adalah `null`. Kemudian, `int? semester` digunakan untuk membuat variabel semester yang juga dapat menyimpan nilai integer atau `null`, sedangkan `int.tryParse('4')` berfungsi mengubah teks `'4'` menjadi angka 4. Pada bagian `print(age ?? 18)`, program akan menampilkan nilai age jika tersedia. Namun, karena age bernilai `null`, program menggunakan angka 18 sebagai nilai pengganti. Sementara itu, `print(semester ?? 1)` menampilkan angka 4 karena variabel semester sudah memiliki nilai sehingga tidak memerlukan nilai pengganti.

##  code snipet 2
Operator ??=
```dart
void main() {
  int? stock = null;
  int? quantity = 25;

  stock ??= 50;
  quantity ??= 10;

  print(stock);
  print(quantity);
}
```
Hasil: 50 dan 25.

### **Penjelasan**

Pada kode tersebut, `void main()` merupakan fungsi utama yang menjalankan seluruh perintah program. Selanjutnya, `int? stock = null` digunakan untuk membuat variabel stock dengan nilai awal `null`, sedangkan `int? quantity = 25` membuat variabel quantity dengan nilai awal 25. Perintah `stock ??= 50` digunakan untuk memberikan nilai 50 kepada variabel stock karena sebelumnya bernilai `null`. Sementara itu, `quantity ??= 10` tidak mengubah nilai quantity karena variabel tersebut sudah memiliki nilai 25. Terakhir, `print(stock)` digunakan untuk menampilkan nilai stock, yaitu 50, dan `print(quantity)` digunakan untuk menampilkan nilai quantity, yaitu 25.

##  code snipet 3
Operator ?.
```dart
String? food = 'Noodles';
String? drink;

void main() {
  print(food?.toUpperCase());
  print(drink?.toUpperCase());
}
```
Hasil: Nooodles dan null

### **Penjelasan**

Pada kode tersebut, `String? food = 'Noodles'` digunakan untuk membuat variabel food bertipe String yang dapat menyimpan teks atau `null`, dengan nilai awal Noodles. Selanjutnya, `String? drink` digunakan untuk membuat variabel drink yang juga dapat menyimpan teks atau `null`. Karena belum diberikan nilai, variabel drink secara otomatis bernilai `null`. Kemudian, `void main()` merupakan fungsi utama yang menjalankan program. Perintah `print(food?.toUpperCase())` digunakan untuk menampilkan isi variabel food dalam huruf kapital karena metode `toUpperCase()` berfungsi mengubah seluruh huruf menjadi huruf besar. Sementara itu, `print(drink?.toUpperCase())` mencoba mengubah isi variabel drink menjadi huruf kapital, tetapi karena nilainya `null`, hasil yang ditampilkan juga `null`.

##  code snipet 4
Menggabungkan ?. dan ??
```dart
String? username;

void main() {
  int total = username?.length ?? 5;
  print(total);
}
```
Hasil: 5

### **Penjelasan**

Pada kode tersebut, `String? username` digunakan untuk membuat variabel username yang dapat menyimpan teks atau `null`. Selanjutnya, `int total` membuat variabel total dengan tipe data integer untuk menyimpan hasil perhitungan. Perintah `username?.length` digunakan untuk menghitung jumlah karakter pada variabel username jika memiliki nilai. Namun, karena username masih bernilai `null`, operator `?? 5` memberikan nilai pengganti berupa angka 5. Terakhir, `print(total)` digunakan untuk menampilkan hasil akhir dari variabel total, yaitu 5.

##  code snipet 5
Operator ?[]
```dart
List<String>? animals = ['Cat', 'Rabbit', 'Bird'];
List<String>? vehicles;

void main() {
  print(animals?[1]);
  print(vehicles?[1]);
}
```
Hasil: Rabbit dan null

### **Penjelasan**

Pada kode tersebut, `List<String>? animals` digunakan untuk membuat variabel animals yang bertipe List dan berisi kumpulan data berupa teks. Data `['Cat', 'Rabbit', 'Bird']` merupakan kumpulan nilai yang dimasukkan ke dalam List animals. Selanjutnya, `List<String>? vehicles` digunakan untuk membuat variabel vehicles yang dapat menyimpan List berisi teks atau bernilai `null`. Perintah `print(animals?[1])` digunakan untuk menampilkan elemen pada indeks ke-1 dari List animals. Hasilnya adalah Rabbit karena indeks pada List dimulai dari angka 0. Sementara itu, `print(vehicles?[1])` digunakan untuk mencoba mengakses elemen pada indeks ke-1 dari vehicles, tetapi karena variabel vehicles bernilai `null`, hasil yang ditampilkan juga `null`.

## code snipet 6
Operator ?..
```dart
StringBuffer? message = StringBuffer();
StringBuffer? note;

void main() {
  message
    ?..write('Good')
    ..write(' Morning');

  print(message);

  note
    ?..write('Good')
    ..write(' Morning');

  print(note);
}
```
Hasil: Good Morning dan null

### **Penjelasan**

Pada kode tersebut, `StringBuffer? message = StringBuffer()` digunakan untuk membuat variabel message yang menggunakan objek StringBuffer untuk menyusun teks secara bertahap. Selanjutnya, `StringBuffer? note` digunakan untuk membuat variabel note yang dapat menyimpan objek StringBuffer atau bernilai `null`. Karena belum diberikan objek, variabel note secara otomatis bernilai `null`. Kemudian, `void main()` merupakan fungsi utama yang menjalankan seluruh perintah program. Perintah `message?..write('Good')` digunakan untuk menambahkan teks Good ke dalam objek message melalui metode `write()`, selama objek tersebut tidak bernilai `null`. Selanjutnya, `..write(' Morning')` merupakan operator Cascade yang digunakan untuk menambahkan teks Morning ke objek yang sama setelah perintah sebelumnya dijalankan. Perintah `print(message)` digunakan untuk menampilkan isi objek message, yaitu Good Morning. Sementara itu, `note?..write('Good')` mencoba menambahkan teks Good ke dalam objek note, tetapi karena note bernilai `null`, perintah tersebut tidak dijalankan. Begitu pula dengan `..write(' Morning')` yang tidak dijalankan karena objek note tidak tersedia. Terakhir, `print(note)` digunakan untuk menampilkan nilai variabel note, yaitu `null`.

## Security and Privacy
Null-aware Operators tidak memiliki dampak langsung terhadap keamanan dan privasi. Operator ini berfungsi untuk menangani nilai null dalam program Dart, bukan untuk melindungi data atau mengatur keamanan informasi.

## Technical Summary
Null-aware Operators digunakan untuk menangani nilai nullable, yaitu nilai yang memungkinkan berisi `null`, dengan cara yang lebih singkat dan aman tanpa pernyataan `if`. Terdapat beberapa jenis operator pada null-aware yaitu:
- `??` memberikan nilai pengganti ketika nilai di sebelah kiri bernilai `null`.
- `??=` memberikan nilai kepada variabel hanya jika variabel tersebut bernilai `null`.
- `?.` mengakses properti atau metode, dan menghasilkan `null` jika objeknya `null`.
- `?[]` mengakses elemen List, dan menghasilkan `null` jika List bernilai `null`.
- `?..` menjalankan rangkaian Cascade hanya jika objek tidak bernilai `null`.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang perlu dicantumkan dalam dokumentasi ini karena pembahasan berfokus pada fungsi dan penggunaan Null-aware Operators dalam bahasa pemrograman Dart.

## Compability
Null-aware Operators merupakan fitur bawaan bahasa pemrograman Dart sehingga dapat digunakan dalam pengembangan aplikasi berbasis Dart. Fitur ini juga dapat digunakan dalam Flutter karena Flutter menggunakan Dart sebagai bahasa pemrograman utamanya.

## Reference
list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. (n.d.). Dart null-aware operators. https://www.w3schools.com/dart/dart_operators_null.php 
  


