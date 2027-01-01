---
date: 2026-12-29T09:00:00+07:00
title: "dart generics"
group: "dart"
sorts: 64
terms: "programming"
owner: Susilawati
description: "Pengertian dan cara penggunaan Generics pada bahasa pemrograman Dart."
---

## General
### 1. Pengertian Dart Generics
`Generics` memungkinkan untuk menulis kode yang dapat bekerja dengan banyak tipe data, tetapi tetap aman secara tipe (*type-safe*). Artinya, Dart akan memeriksa tipe data dan menghentikan program jika kita menggunakan tipe yang salah.
Tipe data di dalam tanda kurung sudut `<>` disebut **type argument**, misalnya pada `List<String>` atau `Map<String, int>`. Jika kita mencoba memasukkan tipe data yang salah (misalnya angka ke dalam `List<String>`), Dart akan menampilkan *error*.

### 2. Generic Classes
Kita dapat membuat *class* generik sendiri dengan meletakkan parameter tipe di dalam `<>` setelah nama *class*. Berdasarkan konvensi, parameter tipe ditulis dengan satu huruf kapital seperti `T` (singkatan dari *type*). Di dalam *class*, `T` mewakili tipe data asli yang baru ditentukan saat objek dibuat.

### 3. Several Type Parameters
Sebuah *class* dapat memiliki lebih dari satu parameter tipe yang dipisahkan dengan tanda koma, seperti pada `Map<K, V>`.

### 4. Generic Functions
Sebuah fungsi juga dapat memiliki parameter tipe dengan menuliskannya di dalam tanda `<>` setelah nama fungsi.

### 5. Bounded Types
Terkadang parameter tipe perlu dibatasi agar hanya menerima tipe data tertentu. Kita dapat menggunakan kata kunci `extends` untuk menetapkan batas (*bound*), misalnya `T extends num` yang berarti `T` harus berupa `num`, `int`, atau `double`.

## Attributes

- `<>`: tanda kurung sudut untuk menuliskan *type argument* atau *type parameter*.
- `T`: konvensi nama parameter tipe (*type*) pada *class* atau fungsi generik.
- `extends`: kata kunci untuk membatasi tipe data yang diizinkan (*bounded types*).
- `List<T>` dan `Map<K, V>`: contoh koleksi bawaan Dart yang menggunakan `Generics`.

## Example
### code snipet 1: Generics pada List dan Map
```dart
void main() {
  List<String> fruits = ['apple', 'banana'];
  Map<String, int> ages = {'John': 36, 'Anna': 28};

  fruits.add('cherry');
  ages['Linus'] = 41;

  print(fruits);
  print(ages);
}
```
**Hasil:**
```text
[apple, banana, cherry]
{John: 36, Anna: 28, Linus: 41}
```
**Penjelasan:** `List<String>` hanya boleh menyimpan teks, sedangkan `Map<String, int>` menyimpan pasangan kunci bertipe teks dan nilai bertipe angka bulat.

### code snipet 2: Generic Class
```dart
class Box<T> {
  T content;
  Box(this.content);

  T open() {
    return content;
  }
}

void main() {
  var stringBox = Box<String>('A gift');
  var intBox = Box<int>(100);

  print(stringBox.open());
  print(intBox.open());
}
```
**Hasil:**
```text
A gift
100
```
**Penjelasan:** Satu *class* `Box<T>` dapat digunakan untuk menyimpan teks (`Box<String>`) maupun angka (`Box<int>`).

### code snipet 3: Several Type Parameters
```dart
class Pair<A, B> {
  A first;
  B second;
  Pair(this.first, this.second);

  void show() {
    print('$first and $second');
  }
}

void main() {
  var p1 = Pair<String, int>('Apples', 5);
  var p2 = Pair<bool, double>(true, 3.14);

  p1.show();
  p2.show();
}
```
**Hasil:**
```text
Apples and 5
true and 3.14
```
**Penjelasan:** *Class* `Pair<A, B>` menerima dua parameter tipe sekaligus sehingga dapat menampung dua tipe data berbeda dalam satu objek.

### code snipet 4: Generic Function
```dart
T firstItem<T>(List<T> items) {
  return items[0];
}

void main() {
  var names = ['Liam', 'Olivia', 'Noah'];
  var numbers = [7, 3, 9];

  String name = firstItem(names);
  int number = firstItem(numbers);

  print(name);
  print(number);
}
```
**Hasil:**
```text
Liam
7
```
**Penjelasan:** Fungsi `firstItem<T>` mengembalikan elemen pertama dari sebuah *list*. Untuk *list* teks hasilnya `String`, dan untuk *list* angka hasilnya `int`.

### code snipet 5: Bounded Types
```dart
T biggest<T extends num>(List<T> values) {
  var max = values[0];
  for (var value in values) {
    if (value > max) {
      max = value;
    }
  }
  return max;
}

void main() {
  print(biggest([4, 12, 7]));
  print(biggest([2.5, 1.5, 9.75]));
}
```
**Hasil:**
```text
12
9.75
```
**Penjelasan:** Karena `T extends num` memastikan `T` selalu berupa angka, operator `>` dapat digunakan untuk mencari nilai terbesar dari daftar. Jika diisi teks seperti `['cat', 'dog']`, Dart akan menampilkan *error*.

## Security and Privacy
`Generics` menjaga keamanan tipe data (*type safety*) dengan menolak nilai yang tidak sesuai sejak proses pemeriksaan kode, misalnya memasukkan angka ke dalam `List<String>` atau teks ke dalam `Box<int>`.

## Technical Summary
`Generics` menggunakan parameter tipe di dalam tanda `<>` untuk membangun koleksi, *class*, dan fungsi yang dapat digunakan ulang bagi berbagai tipe data, termasuk pembatasan tipe menggunakan `extends`.

## Compability
Didukung pada bahasa pemrograman **Dart** dan *framework* **Flutter** untuk pengembangan aplikasi *mobile*, *web*, dan *desktop*.

## Referensi
W3Schools. (n.d.). Dart Generics. Retrieved December 28, 2026, from https://www.w3schools.com/dart/dart_generics.php

