---
date: 2026-12-27 21:52:00 +07:00
title: Dart Cascade Notation
group: 3C
sorts: 1
terms: programming
owner: Aliffia Fitri Syaqillah
description: Mengenal Cascade Notation di Dart, cara menulis beberapa perintah pada satu objek tanpa mengulang nama variabel, mulai dari penggunaan pada StringBuffer dan List hingga penanganan objek yang bernilai null
---

## General
Cascade Notation merupakan fitur dalam bahasa pemrograman Dart yang memungkinkan kita menjalankan beberapa operasi atau metode pada objek yang sama secara berurutan tanpa harus menuliskan nama variabel berulang kali. Objek adalah nilai yang memiliki metode sendiri, seperti String, List, atau StringBuffer. Dengan menggunakan Cascade, penulisan kode menjadi lebih singkat dan mudah dibaca. Berikut beberapa jenis operator pada cascade notation yaitu:
- Cascade Tanpa Operator: Tanpa menggunakan Cascade, nama variabel harus dituliskan berulang kali untuk menjalankan beberapa metode pada objek yang sama.
- Operator .. (Cascade Operator): Operator .. digunakan untuk menjalankan beberapa operasi pada objek yang sama secara berurutan. Dengan operator ini, nama objek cukup dituliskan satu kali, kemudian setiap operasi berikutnya diawali dengan operator ..
- Cascades dengan List: Operator Cascade juga dapat digunakan pada List, yaitu kumpulan beberapa nilai yang ditulis menggunakan tanda kurung siku ([]). Dengan Cascade, kita dapat menambahkan atau menghapus beberapa elemen dalam List secara berurutan.
- Cascade Mengembalikan Objek: Cascade memiliki fungsi untuk mengembalikan objek itu sendiri, bukan hasil dari metode yang dijalankan. Hal ini berbeda dengan pemanggilan metode biasa yang dapat menghasilkan nilai tertentu. Contohnya, metode sort() digunakan untuk mengurutkan elemen dalam List. Jika metode tersebut dipanggil secara langsung, hasilnya tidak dapat digunakan sebagai nilai variabel karena sort() tidak mengembalikan nilai. Namun, dengan operator Cascade (..sort()), objek List yang sudah diurutkan tetap dapat digunakan.
- Operator ?.. (Null-aware Cascade): Operator ?.. merupakan bentuk Null-aware dari operator Cascade (..). Operator ini digunakan ketika sebuah objek memungkinkan bernilai null. Jika objek memiliki nilai, seluruh rangkaian perintah Cascade akan dijalankan. Namun, jika objek bernilai null, seluruh rangkaian perintah tersebut akan dilewati.

## Attribute
- .. (Cascade Operator)
- ?.. (Null-aware Cascade)

## Example
##  code snipet 1
Cascade tanpa operator
```dart
void main() {
  var text = StringBuffer();

  text.write('Good');
  text.write(' ');
  text.write('Afternoon');

  print(text);
}
```
Hasil: Good Afternoon.

### **Penjelasan**

Pada kode tersebut, void main() merupakan fungsi utama yang pertama kali dijalankan ketika program Dart dimulai. Selanjutnya, var text = StringBuffer() digunakan untuk membuat variabel text dengan objek StringBuffer yang berfungsi menyusun teks secara bertahap. Perintah text.write('Good') digunakan untuk menambahkan teks Good ke dalam objek text, sedangkan text.write(' ') menambahkan spasi di antara kata. Kemudian, text.write('Afternoon') digunakan untuk menambahkan teks Afternoon setelah kata sebelumnya. Terakhir, print(text) digunakan untuk menampilkan seluruh teks yang telah digabungkan, yaitu Good Afternoon.

##  code snipet 2
Operator ..
```dart
void main() {
  var text = StringBuffer()
    ..write('Good')
    ..write(' ')
    ..write('Evening');

  print(text);
}
```
Hasil: Good Evening.

### **Penjelasan**

Pada kode tersebut, void main() merupakan fungsi utama yang menjalankan seluruh perintah program. Selanjutnya, var text = StringBuffer() digunakan untuk membuat variabel text dengan objek StringBuffer yang berfungsi menyusun teks secara bertahap. Perintah ..write('Good') digunakan untuk menambahkan teks Good ke dalam objek text. Kemudian, ..write(' ') menambahkan spasi, sedangkan ..write('Evening') menambahkan teks Evening setelah spasi. Penggunaan operator Cascade membuat seluruh perintah tersebut dijalankan pada objek yang sama tanpa harus menuliskan nama variabel text berulang kali. Terakhir, print(text) digunakan untuk menampilkan hasil gabungan teks, yaitu Good Evening. Pada penggunaan Cascade, tanda titik koma (;) hanya ditulis pada akhir seluruh rangkaian perintah karena Cascade dianggap sebagai satu pernyataan.

##  code snipet 3
Cascade dengan List
```dart
void main() {
  var books = ['Novel']
    ..add('Comic')
    ..add('Dictionary')
    ..remove('Novel');

  print(books);
}
```
Hasil: [Comic, Dictionary].

### **Penjelasan**

Pada kode tersebut, void main() merupakan fungsi utama yang menjalankan seluruh perintah program. Selanjutnya, var books = ['Novel'] digunakan untuk membuat variabel books yang berisi List dengan satu elemen, yaitu Novel. Perintah ..add('Comic') digunakan untuk menambahkan elemen Comic ke dalam List books, sedangkan ..add('Dictionary') menambahkan elemen Dictionary. Kemudian, ..remove('Novel') digunakan untuk menghapus elemen Novel dari List tersebut. Terakhir, print(books) digunakan untuk menampilkan isi List setelah mengalami penambahan dan penghapusan data, sehingga hasilnya adalah Comic dan Dictionary.

##  code snipet 4
Cascade mengembalikan objek
```dart
void main() {
  var scores = [85, 60, 95, 70]..sort();

  print(scores);
}
```
Hasil: [60, 70, 85, 95].

### **Penjelasan**

Pada kode tersebut, void main() merupakan fungsi utama yang menjalankan seluruh perintah program. Selanjutnya, var scores = [85, 60, 95, 70] digunakan untuk membuat variabel scores yang berisi kumpulan angka dalam sebuah List. Perintah ..sort() digunakan untuk mengurutkan seluruh angka dalam List dari nilai terkecil hingga terbesar. Dengan menggunakan operator Cascade, variabel scores tetap menyimpan objek List yang sudah diurutkan, bukan hasil kembalian dari metode sort(). Terakhir, print(scores) digunakan untuk menampilkan isi List setelah diurutkan, yaitu 60, 70, 85, dan 95.

##  code snipet 5
Operator ?..
```dart
StringBuffer? activity = StringBuffer();
StringBuffer? history;

void main() {
  activity
    ?..write('Study')
    ..write(' Session');

  print(activity);

  history
    ?..write('Study')
    ..write(' Session');

  print(history);
}
```
Hasil: Study Session dan null

### **Penjelasan**

Pada kode tersebut, StringBuffer? activity = StringBuffer() digunakan untuk membuat objek activity yang berfungsi menyusun teks, sedangkan StringBuffer? history membuat variabel history yang bernilai null karena belum diberikan objek. Kemudian, void main() merupakan fungsi utama yang menjalankan program. Perintah activity?..write('Study') dan ..write(' Session') digunakan untuk menambahkan teks ke dalam objek activity selama tidak bernilai null, sehingga menghasilkan Study Session. Sementara itu, history?..write('Study') dan ..write(' Session') tidak dijalankan karena history bernilai null. Terakhir, print(activity) menampilkan Study Session, sedangkan print(history) menampilkan null. Pada penggunaan Null-aware Cascade, operator ?.. cukup ditulis pada operasi pertama. Operasi berikutnya tetap menggunakan operator .. karena seluruh rangkaian Cascade akan dilewati jika objek bernilai null.

## Security and Privacy
Cascade notation tidak memiliki dampak langsung terhadap keamanan dan privasi. 

## Technical Summary
- Cascade Notation menjalankan beberapa operasi pada objek yang sama tanpa menuliskan nama variabel berulang kali.
- Cascade mengembalikan objek itu sendiri, bukan hasil dari metode yang dijalankan.
- Tanda titik koma (;) hanya ditulis pada akhir rangkaian Cascade.
- ?.. cukup ditulis pada operasi pertama, dan seluruh rangkaian dilewati jika objek bernilai null.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang perlu dicantumkan dalam dokumentasi ini karena pembahasan berfokus pada fungsi dan penggunaan Cascade notation dalam bahasa pemrograman Dart.

## Compability
Cascade notation merupakan fitur bawaan bahasa pemrograman Dart sehingga dapat digunakan dalam pengembangan aplikasi berbasis Dart. Fitur ini juga dapat digunakan dalam Flutter karena Flutter menggunakan Dart sebagai bahasa pemrograman utamanya.

## Reference
list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. (n.d.). Dart cascade notation. https://www.w3schools.com/dart/dart_cascade.php
  

