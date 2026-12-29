---
date: 2026-12-28T20:38:00+07:00
title: "Dart Change List Items"
group: "Dart"
sorts: 33
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Changing, adding, inserting and removing items in a Dart list"
---

## General
Dalam Dart, item pada `List` dapat diubah, ditambahkan, disisipkan, maupun dihapus menggunakan indeks atau method tertentu. Berikut penjelasan masing-masing operasi.

**1. Mengubah Item (Update)**

Nilai item dalam `List` dapat diubah dengan memberikan nilai baru pada indeks yang ingin diganti.

**Contoh:**
```dart
void main() {
  final fruits = ['apple', 'banana', 'cherry'];
  fruits[1] = 'blackcurrant';
  print(fruits);
}

```

**Output:**

```text
[apple, blackcurrant, cherry]

```
Penjelasan: Item pada indeks `1`, yaitu `banana`, diganti menjadi `blackcurrant`. Indeks lainnya tidak berubah.

**2. Menambahkan Item (Add)**

Dart menyediakan dua method untuk menambahkan item ke dalam `List`:

* `add()`: Menambahkan satu item ke bagian akhir `List`.
* `addAll()`: Menambahkan seluruh item dari `List` lain ke bagian akhir `List`.

**Contoh `add()`:**

```dart
void main() {
  final fruits = ['apple', 'banana', 'cherry'];
  fruits.add('orange');
  print(fruits);
}

```

**Output:**

```text
[apple, banana, cherry, orange]

```

**Contoh `addAll()`:**

```dart
void main() {
  final fruits = ['apple', 'banana'];
  final tropical = ['mango', 'pineapple', 'papaya'];
  fruits.addAll(tropical);
  print(fruits);
}

```

**Output:**

```text
[apple, banana, mango, pineapple, papaya]

```
Penjelasan: Kedua method menambahkan item di akhir `List`. Perbedaannya terletak pada jumlah item yang ditambahkan: `add()` untuk satu item, sedangkan `addAll()` untuk beberapa item sekaligus.

**3. Menyisipkan Item (Insert)**

Method `insert()` digunakan untuk menambahkan item pada indeks tertentu. Item yang sebelumnya menempati indeks tersebut dan item setelahnya akan bergeser satu posisi ke kanan.

**Contoh:**

```dart
void main() {
  final fruits = ['apple', 'banana', 'cherry'];
  fruits.insert(1, 'orange');
  print(fruits);
}

```

**Output:**

```text
[apple, orange, banana, cherry]

```
Penjelasan: Item `orange` disisipkan pada indeks `1`. Akibatnya, `banana` dan `cherry` bergeser satu posisi ke kanan.

**4. Menghapus Item (Remove)**

Dart menyediakan beberapa method untuk menghapus item berdasarkan nilai, indeks, posisi, maupun kondisi tertentu.

a. `remove()`

Menghapus kemunculan pertama item yang memiliki nilai sesuai dengan nilai yang diberikan.

**Contoh:**

```dart
void main() {
  final fruits = ['apple', 'banana', 'cherry', 'banana'];
  fruits.remove('banana');
  print(fruits);
}

```

**Output:**

```text
[apple, cherry, banana]

```
Penjelasan: Method `remove()` hanya menghapus `banana` yang pertama kali ditemukan. Jika item berhasil dihapus, method mengembalikan `true`. Jika tidak ditemukan, mengembalikan `false`.

b. `removeAt()` dan `removeLast()`

* `removeAt(index)`: Menghapus item berdasarkan indeks tertentu.
* `removeLast()`: Menghapus item yang berada di posisi terakhir.

Kedua method mengembalikan nilai item yang berhasil dihapus.

**Contoh:**

```dart
void main() {
  final fruits = ['apple', 'banana', 'cherry', 'kiwi'];

  final removed = fruits.removeAt(1);
  print('Removed $removed');
  print(fruits);

  final last = fruits.removeLast();
  print('Removed $last');
  print(fruits);
}

```

**Output:**

```text
Removed banana
[apple, cherry, kiwi]
Removed kiwi
[apple, cherry]

```
Penjelasan:
- `removeAt(1)` menghapus `banana` karena berada pada indeks `1`.
- `removeLast()` menghapus `kiwi` karena merupakan item terakhir.

c. `removeWhere()`

Menghapus seluruh item yang memenuhi kondisi tertentu. Kondisi tersebut ditentukan melalui fungsi yang menghasilkan nilai `true` atau `false`.

**Contoh:**

```dart
void main() {
  final scores = [45, 82, 37, 90, 61];
  scores.removeWhere((score) => score < 50);
  print(scores);
}

```

**Output:**

```text
[82, 90, 61]

```
Penjelasan: Method `removeWhere()` memeriksa setiap nilai dalam `scores`. Item yang nilainya kurang dari `50` akan dihapus, sehingga tersisa `82`, `90`, dan `61`.

> **Catatan:** Simbol `=>` merupakan *arrow function*, yaitu cara singkat untuk menuliskan fungsi yang mengembalikan satu nilai.

**5. Mengosongkan List (Clear)**

Method `clear()` digunakan untuk menghapus seluruh item dalam `List`. `List` tetap tersedia, tetapi jumlah item di dalamnya menjadi nol.

**Contoh:**

```dart
void main() {
  final fruits = ['apple', 'banana', 'cherry'];
  fruits.clear();

  print(fruits);
  print(fruits.length);
}

```

**Output:**

```text
[]
0

```
Penjelasan: Seluruh item dalam `fruits` dihapus. Hasil `[]` menunjukkan bahwa `List` sudah kosong, sedangkan `length` menghasilkan `0` karena tidak ada item yang tersisa.

## Attribute
---

## Example

### code snipet 1

**Mengubah item.**

```dart
void main() {
  final buah = ['apel', 'pisang', 'ceri'];
  buah[1] = 'mangga';
  print(buah); // [apel, mangga, ceri]
}
```

### code snipet 2

**Menambah item dengan add() dan addAll().**

```dart
void main() {
  final buah = ['apel'];
  buah.add('pisang');
  buah.addAll(['mangga', 'jeruk']);
  print(buah); // [apel, pisang, mangga, jeruk]
}
```

### code snipet 3

**Menyisipkan item dengan insert().**

```dart
void main() {
  final buah = ['apel', 'ceri'];
  buah.insert(1, 'pisang');
  print(buah); // [apel, pisang, ceri]
}
```

### code snipet 4

**Menghapus item.**

```dart
void main() {
  final buah = ['apel', 'pisang', 'ceri', 'kiwi'];
  buah.remove('pisang'); // hapus berdasarkan nilai
  buah.removeAt(0); // hapus berdasarkan indeks
  buah.removeLast(); // hapus item terakhir
  print(buah); // [ceri]
}
```

### code snipet 5

**removeWhere() dan clear().**

```dart
void main() {
  final nilai = [45, 82, 37, 90];
  nilai.removeWhere((n) => n < 50);
  print(nilai); // [82, 90]
  nilai.clear();
  print(nilai); // []
}
```

## Security and Privacy

---

## Technical Summary

---

## Spesifications

---

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
W3Schools. (n.d.). *Dart access list items*. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/dart/dart_lists_access.php
