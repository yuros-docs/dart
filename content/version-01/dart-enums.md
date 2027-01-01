---
date: 2026-12-28T09:00:00+07:00
title: "dart enums"
group: "dart"
sorts: 63
terms: "programming"
owner: Susilawati
description: "Pengertian dan cara penggunaan Enums pada bahasa pemrograman Dart."
---

## General
### 1. Pengertian Dart Enums
`Enum` (singkatan dari *enumeration*) adalah tipe data di Dart yang memiliki daftar nilai tetap. Menggunakan `enum` saat suatu nilai hanya boleh berupa salah satu dari beberapa pilihan yang sudah diketahui, seperti hari dalam seminggu, ukuran kaus, atau level dalam permainan.
`Enum` dibuat dengan kata kunci `enum`, dan setiap nilainya dipisahkan dengan koma. Nilai `enum` diambil dengan menulis nama enum, titik, lalu nama nilainya (contoh: `Level.medium`). Variabel bertipe `Level` hanya bisa menyimpan salah satu dari nilai tersebut.

### 2. `name` dan `index`
Setiap nilai `enum` memiliki dua properti bawaan:
- `name`: nama nilai dalam bentuk teks (*string*).
- `index`: posisi urutan nilai di dalam `enum`, dimulai dari `0`.

### 3. Perulangan dan Perbandingan Enum
Properti `values` berisi daftar semua nilai dalam `enum` sesuai urutan penulisannya. Selain itu, nilai `enum` juga dapat dibandingkan menggunakan operator `==`.

### 4. Enums dalam `switch`
`Enum` sangat cocok digunakan bersama pernyataan `switch`. Di Dart, `switch` akan memeriksa apakah setiap nilai `enum` sudah ditangani. Jika ada nilai yang terlewat, Dart akan menampilkan *error* sehingga memudahkan saat menambahkan nilai baru di kemudian hari.

### 5. Enhanced Enums
`Enum` juga dapat memiliki *field*, *constructor*, dan *method*—fitur ini disebut **Enhanced Enum**. Aturannya:
- *Field* harus menggunakan `final`.
- *Constructor* biasanya ditulis sebagai `const`.
- Setelah nilai terakhir, gunakan titik koma (`;`), bukan koma.
- `Enhanced Enum` juga bisa memiliki beberapa *field* dan *getter*, tetapi kita tidak bisa membuat nilai `enum` baru menggunakan *constructor*.

## Attributes
- `enum`: kata kunci untuk membuat tipe enumerasi.
- `name`: menampilkan nama nilai sebagai *string*.
- `index`: menampilkan posisi urutan nilai (dimulai dari `0`).
- `values`: daftar berisi semua nilai dalam `enum`.
- `==`: operator untuk membandingkan nilai `enum`.
- `switch`: percabangan yang memeriksa seluruh nilai `enum`.
- `final` dan `const`: digunakan pada `Enhanced Enum` untuk *field* dan *constructor*.

## Example
### code snipet 1: Membuat dan Menggunakan Enum
```dart
enum Level { low, medium, high }
void main() {
  var myLevel = Level.medium;
  print(myLevel);
}
```
**Hasil:**
```text
Level.medium
```
**Penjelasan:** Membuat `enum` `Level` dengan tiga pilihan nilai (`low`, `medium`, `high`), lalu menyimpan `Level.medium` ke dalam variabel `myLevel` dan menampilkannya.

### 2. code snipet 2: Mengakses `name` dan `index`
```dart
enum Size { small, medium, large }

void main() {
  var shirt = Size.large;
  print(shirt.name);
  print(shirt.index);
}
```
**Hasil:**
```text
large
2
```
**Penjelasan:** `shirt.name` menampilkan teks `large`, sedangkan `shirt.index` menampilkan `2` karena posisi dihitung mulai dari `0`.

### code snipet 3: Perulangan dengan `values` dan Perbandingan `==`
```dart
enum Day { monday, tuesday, wednesday, thursday, friday }

void main() {
  print(Day.values.length);
  for (var day in Day.values) {
    print('${day.index}: ${day.name}');
  }

  var today = Day.friday;
  if (today == Day.friday) {
    print('It is almost the weekend!');
  }
}
```
**Hasil:**
```text
5
0: monday
1: tuesday
2: wednesday
3: thursday
4: friday
It is almost the weekend!
```
**Penjelasan:** `Day.values` menampilkan jumlah dan seluruh daftar nilai `Day` beserta indeksnya, sementara operator `==` membandingkan apakah `today` sama dengan `Day.friday`.

### code snipet 4: Enums dalam `switch`
```dart
enum TrafficLight { red, yellow, green }

void main() {
  var light = TrafficLight.yellow;
  switch (light) {
    case TrafficLight.red:
      print('Stop');
    case TrafficLight.yellow:
      print('Get ready');
    case TrafficLight.green:
      print('Go');
  }
}
```
**Hasil:**
```text
Get ready
```
**Penjelasan:** Pernyataan `switch` menangani setiap nilai dari `TrafficLight`. Karena `light` bernilai `TrafficLight.yellow`, output yang tampil adalah `Get ready`.

### code snipet 5: Enhanced Enum
```dart
enum Planet {
  mercury(0.38),
  earth(1.0),
  mars(0.38),
  jupiter(2.53);

  final double gravity;
  const Planet(this.gravity);

  double weightOn(double earthWeight) => earthWeight * gravity;
}

void main() {
  print(Planet.jupiter.gravity);
  print(Planet.mars.weightOn(50));
}
```
**Hasil:**
```text
2.53
19.0
```
**Penjelasan:** Setiap nilai `Planet` memanggil *constructor* dengan nilai gravitasi masing-masing. Daftar nilai ditutup dengan titik koma (`;`), lalu di bawahnya terdapat *field* `gravity` dan *method* `weightOn`.

---

## Security and Privacy
Penggunaan `enum` meningkatkan keamanan tipe data (*type safety*) karena membatasi nilai variabel hanya pada pilihan yang sudah ditentukan. Pada `switch`, Dart juga memeriksa secara menyeluruh dan menampilkan *error* apabila ada nilai `enum` yang belum ditangani.

---

## Technical Summary
`Enum` merepresentasikan daftar nilai tetap dengan dukungan properti bawaan (`name`, `index`, `values`), pemeriksaan menyeluruh di `switch`, serta dukungan *field*, *constructor*, *method*, dan *getter* melalui `Enhanced Enum`.

---

## Compability
Didukung pada bahasa pemrograman **Dart** dan *framework* **Flutter** untuk pengembangan aplikasi *mobile*, *web*, dan *desktop*.

---

## Referensi
W3Schools. (n.d.). Dart Enums. Retrieved December 28, 2026, from https://www.w3schools.com/dart/dart_enums.php

---

