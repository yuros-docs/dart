---
date: 2026-12-24T09:00:00+07:00
title: "dart records, dart patterns"
group: "3C"
sorts: "66"
terms: "programing"
owner: "sabrina aulia hafazah"
description: "dokumentasi penjelasan dart records dan patterns"
---

## General
**1.Dart record** fitur dalam bahasa pemrogramana dart yang figunakan untuk mengelompokksn beberapa nilai menjadi satu kesatuan data. Setiap nilai yang terdapat di dalam record disebut sebagai field. Record dibuat dengan tanda kurung () dan setiap nilai dipisahka dengan tanda koma

**2.Dart patterns** fitur yang digunakan untuk mencocokkan struktur atau bentuk suatu nilai (pattern matching) dan memisahkan nilai menjadi beberapa variabel. pattern bisa digunakan untuk memproses berbagai struktur data, seperti records, lists, maps, dan objects

## Attribute
**Records** 

-menggabungkan beberapa nilai menjadi satu kesatuan.

- bisa menyimpan nilai dengan tipe data yang berbeda

- menggunakan tanda () untuk membuat record

-memilki positional fieelds dan named fields 

-nilai positional diakses menggunakan $1, $2, $3 dst

-named field diakses menggunnakan nama fieldnya

-bersifat immutable, sehingga nilai field tidak bisa diubah setelah record dibuat

-bisa digunakan untuk mengembalikan beberapa informasi dari sebuah fungsi melalui satu nilai record 

**patterns** 

-digunakan untuk mengenali struktur suatu nilai

-bisa mengambil data dari record, list, map, dan object

-mendukung proses destructing untuk memisahkan data menjadi variabel

-menggunakan tanda kurung() untuk pattern, [] untuk list pattern dan {} untuk map pattern

-memiliki wildcard_ untuk mengabaikan nilai yang tidak diperlukan 

-dapat digunakan bersama if-case untuk memeriksa kecocokan pola

-dapat digunakan pada perulangan for-in untuk mengambil data dari setiap elemen
## Example

Conain of example of code
berikut contoh-contohnya 

###  code snipet 1 -- membuat dart record 
```
      void main() {
       
        var car = ('Volvo', 2020, true);
 
        print(car);

    }
```

###  code snipet 2 -- menggunakan named fields 
```
      void main() {
        
        var person = (name: 'Liam', age: 30);
 
        print(person.name);
 
        print(person.age);
 
        print(person);

      }
```

###  code snipet 3 -- destructuring record dengan patterns 
```
      void main() {
        
        var car = ('Volvo', 2020);
        
        var (brand, year) = car;
 
        print('$brand, $year');

        var person = (name: 'Liam', age: 30);
  
        var (:name, :age) = person;
 
        print('$name is $age years old');

      }
```

###  code snipet 4 -- memisahkan element list dan map
```
    void main() {
  
        var scores = [90, 75, 60];
  
        var [first, second, third] = scores;
  
        print('$first, $second, $third');

        var fruits = ['Apple', 'Banana', 'Cherry', 'Mango'];
  
        var [favorite, ...others] = fruits;
  
        print(favorite);
  
        print(others);

      }
```

###  code snipet 5 -- menggunakan if-case untuk mencocokan data 
```
      void main() {
        
        var point = [3, 5];
        
        if (point case [var x, var y]) {
         
          print('x is $x and y is $y');

        }

        var numbers = [1, 2, 3];

        if (numbers case [var a, var b]) {
   
          print('Two numbers');
  
        } else {
  
          print('Not two numbers');

        }

      }
```

## Security and Privacy

- Hindari menampilkan informasi pribadi atau data sensitif secara langsung melalui print().

- Pastikan data yang diterima dari sumber luar diperiksa sebelum digunakan.

- Gunakan pemeriksaan tipe data pada patterns untuk membantu mengenali data yang tidak sesuai.

- Hindari menyimpan informasi rahasia seperti kata sandi atau token akses dalam record tanpa mekanisme perlindungan yang sesuai.

- Batasi penggunaan dan penampilan data sesuai kebutuhan program.
## Technical Summary
Dart Records dan Patterns merupakan bagian dari fitur bahasa Dart yang membantu proses pengelompokan dan pengambilan data.

- Records digunakan untuk menggabungkan beberapa nilai dalam satu struktur.

- Positional fields diakses menggunakan $1, $2, dan seterusnya.

- Named fields diakses menggunakan nama yang telah ditentukan.

- Record memiliki sifat immutable.

- Patterns digunakan untuk mencocokkan struktur nilai dan mengambil bagian dari data.

- Destructuring memungkinkan beberapa nilai dipisahkan ke dalam variabel dalam satu pernyataan.

- Wildcard _ digunakan untuk mengabaikan nilai yang tidak diperlukan.

- if-case digunakan untuk menjalankan pemeriksaan berdasarkan pola tertentu.

## Spesifications
-Bahasa pemrograman -	dart

-Versi fitur - dart 3

-Dart Records - mengelompokkan beberapa nilai dalam satu record

-Dart Patterns	- mencocokkan dan mengambil struktur data

-Positional fields	- mengakses nilai berdasarkan urutan

-Named fields -	mengakses nilai berdasarkan nama

-Destructuring	- memisahkan nilai menjadi beberapa variabel

wildcard - menggunakan _ untuk mengabaikan nilai

-If-case - memeriksa kecocokan pola

-Tipe data yang didukung	Record, List, Map, dan Object

## Compability
| Teknologi | Keterangan |
| :--- | :--- |
| Dart 3 | Mendukung Records dan Patterns sebagai fitur bawaan bahasa Dart. |
| Flutter | Dapat menggunakan Records dan Patterns melalui bahasa Dart 3 pada proyek dengan versi software development kit yang sesuai. |

## Reference
-W3Schools. (n.d.). Dart records. https://www.w3schools.com/dart/dart_records.php

-W3Schools. (n.d.). Dart patterns. https://www.w3schools.com/dart/dart_patterns.php
