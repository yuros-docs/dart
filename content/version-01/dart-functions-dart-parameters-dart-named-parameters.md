---
date: 2026-12-27T10:00:00+07:00
title: "Dart Functions, Dart Parameters, Dart Named Parameters"
group: "Dart"
sorts: 42, 43, 44
terms: "programing"
owner: Refa Medina
description: "Dokumentasi 5 contoh Dart Functions, Dart Parameters, Dart Named Parameters"
---

## General
Dart Functions digunakan untuk membuat blok kode yang dapat dipanggil dan digunakan berulang kali.

Dart Parameters digunakan untuk meneruskan atau memasukkan data ke dalam fungsi melalui parameter yang memiliki nama dan tipe data.

Dart Named Parameters digunakan untuk memasukkan data ke dalam fungsi dengan menyebutkan nama parameternya.


## Attribute
Function Name: Nama yang digunakan untuk memanggil fungsi.

Function Body: Bagian yang berisi kumpulan perintah atau kode program.

Return Type: Menentukan tipe data yang dikembalikan oleh fungsi.

Return: Digunakan untuk mengembalikan nilai dari fungsi.

Void: Menunjukkan bahwa fungsi tidak mengembalikan nilai.

Parameters: Digunakan untuk menerima atau meneruskan data ke dalam fungsi.

Parameter Name: Nama variabel yang digunakan untuk menerima data.

Data Type: Menentukan jenis data parameter.

Positional Parameters: Parameter yang menerima argumen berdasarkan urutan.

Optional Parameters: Parameter yang tidak wajib diisi saat fungsi dipanggil.

Named Parameters: Parameter yang dipanggil dengan menyebutkan nama parameternya.

Required: Menentukan parameter yang wajib diberikan.

Default Value: Nilai bawaan yang digunakan apabila parameter tidak diberikan.


## Example



###  Contoh 1: Membuat dan Memanggil Fungsi Sederhana

```
void sayHello() {
  print('Halo!');
}

void main() {
  sayHello();
  sayHello();
  sayHello();
}
```

###  Contoh 2: Fungsi dengan Parameter Positional

```
void showPerson(String name, int age) {
  print('Nama: $name');
  print('Umur: $age');
}

void main() {
  showPerson('Andi', 20);
}
```

###  Contoh 3: Fungsi dengan Parameter untuk Menampilkan Data

```
void showStudent(String name, int age) {
  print('$name berusia $age tahun');
}

void main() {
  showStudent('Budi', 18);
}
```

###  Contoh 4: Fungsi dengan Named Parameter dan Required

```
void showPerson({
  required String name,
  required int age
}) {
  print('Nama: $name');
  print('Umur: $age');
}

void main() {
  showPerson(name: 'Andi', age: 20);
}
```

###  Contoh 5: Memanggil Fungsi dengan Named Parameter dalam Urutan Berbeda

```
void showPerson({
  required String name,
  required int age
}) {
  print('$name berusia $age tahun');
}

void main() {
  showPerson(age: 20, name: 'Andi');
}
```

## Security and Privacy

Function yang mengolah data pengguna perlu memperhatikan validasi input, data yang dikirimkan melalui parameter perlu diperiksa agar tidak menyebabkan kesalahan program, dan data yang dikirimkan melalui parameter tetap harus dijaga kerahasiaannya.


## Technical Summary
Dart Functions membantu membuat kode lebih terstruktur, mengurangi pengulangan kode, dan memudahkan pemeliharaan program.

Dart Parameters memungkinkan function menerima data dari luar.

Dart Named Parameters membuat pemanggilan function lebih jelas dan mudah dibaca.


## Spesifications

Dart Functions, Dart Parameters, dan Dart Named Parameters termasuk pengembangan aplikasi menggunakan Flutter.


## Compability

| Platform | Keterangan Ringkas |
|---|---|
| Flutter | Mendukung pengembangan aplikasi Dart. |
| WebAssembly (Wasm) | Mendukung aplikasi Dart berbasis web. |


## Reference

W3Schools. (n.d.). Dart functions. https://www.w3schools.com/dart/dart_functions.php

W3Schools. (n.d.). Dart parameters. https://www.w3schools.com/dart/dart_parameters.php

W3Schools. (n.d.). Dart named parameters. https://www.w3schools.com/dart/dart_named_parameters.php
