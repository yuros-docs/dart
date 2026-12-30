---
date: 2026-12-25T19:00:00+07:00
title: "Dart Loop Lists dan Dart List Methods"
group: "Dart"
sorts: 34, 35
terms: "programing"
owner: puja rahma andini
description: "Dokumentasi gabungan perulangan List (for-in, for berindeks, forEach, asMap) serta metode dan
properti utama List di Dart beserta 5 contoh kode dari materi acuan"
---

## General
Ringkasan Dart Loop Lists:
for-in Cara termudah untuk menelusuri setiap item dalam daftar.
for perulangan klasik, jika memerlukan indeks setiap item.
forEach() menjalankan sebuah fungsi untuk setiap item dalam daftar.
asMap() memberikan tampilan daftar sebagai sebuah peta , di mana setiap indeks adalah kunci dan setiap item adalah nilainya.

Ringkasan metode dan properti Dart list Method:
sort() metode mengurutkan daftar di tempatnya.
map() dan where(): Metode map() menjalankan fungsi pada setiap item dan memberikan nilai baru sedangkan metode where() hanya menyimpan item yang lolos uji. Kedua metode tersebut mengembalikan sebuah Iterable, yaitu koleksi yang dapat Anda telusuri.
reduce() dan fold(): Metode reduce() and fold() menggabungkan semua item menjadi satu nilai. reduce() dimulai dengan item pertama, lalu menggabungkannya dengan setiap item berikutnya. fold() dimulai dengan nilai yang Anda berikan. Gunakan fold() saat daftar bisa kosong, atau saat hasilnya memiliki tipe lain selain item.
join() dan reversed: Metode ini join()menggabungkan semua item menjadi satu string, dengan pemisah yang Anda berikan. Properti tersebut reversedmemberikan item-item tersebut dalam urutan terbalik.
any() dan every(): Metode ini any()akan mengembalikan nilai truejika setidaknya satu item lolos uji. Metode ini hanya every()akan mengembalikan nilai truejika semua item lolos uji.

## Attribute
Dokumentasi ini berada pada tingkat dasar hingga menengah dengan fokus pada pengolahan koleksi `List` dan `Iterable` di Dart. Cakupan materinya menggabungkan teknik perulangan dan metode bawaan untuk iterasi, penyaringan, pengurutan, transformasi, serta agregasi data melalui 5 contoh kode.

## Example
### contoh 1 perulangan for-in
void main() {
  final fruits = ['apple', 'banana', 'cherry'];
  for (final fruit in fruits) {
    print(fruit);
  }
}

###  contoh 2 perulangan forEach().
void main() {
  final cars = ['Volvo', 'BMW', 'Ford'];
  cars.forEach((car) => print('I drive a $car'));
}

###  Contoh 3: mengurutkan angka dari rendah ke tinggi dengan metode Sort()
void main() {
  final numbers = [42, 7, 19, 3];
  numbers.sort();
  print(numbers);
}

###  Contoh 4: menggabungkan semua item menjadi satu nilai dengan metode rereduce() dan fold()
void main() {
  final numbers = [3, 8, 2, 5];
  final sum = numbers.reduce((a, b) => a + b);
  print(sum);
}

###  Contoh 5: mengembalikan nilai true dengan metode any() dan every()
void main() {
  final ages = [17, 22, 35, 41];
  print(ages.any((age) => age < 18));
  print(ages.every((age) => age >= 18));
}

## Security and Privacy
tidak ada dampak keamanan dan privasi karena pada contoh ini seluruh elemen berupa nilai statis di memoir lokal. di aplikasi nyata, mutase list saat iterasi dapat memicu gangguan stabilitas state, sementara pemanggilan reduce() pada koleksi kosong atau pencetakan hasil join() atas data sensitif ke log berpotensi memicu crash maupun kebocoran informasi.

## Technical Summary
operasi map() dan where() bersifat lazy dan menghasilkan iterable hingga dikoleksi ulang lewat toList(), sedangkan sort() melakukan mutase in-place berbasis comparator dan for-in mengandalkan iterator yang memantau perubahan Panjang koleksi.

## Spesifications
mengacu pada Pustaka inti dart:core (List, Iterable, Comparable.compareTo) untuk operasi iterasi, transformasi, dan pengurutan standar tanpa dependensi paket pihak ketiga.

## Compability

| Lingkungan / Versi | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Dart SDK 3.x (Null Safety) | Didukung penuh | Sintaks koleksi, *loop*, dan fungsi mengikuti standar modern |
| Flutter (Android / iOS / Web / Desktop) | Didukung penuh | Berjalan tanpa perubahan sintaks inti Dart |
| Dart CLI / Server | Didukung penuh | Dapat dijalankan langsung lewat `dart run` |

## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools. (n.d.). SQL Dart List Looping. W3Schools.
- W3Schools. (n.d.). SQL Dart List Methods. W3Schools.
