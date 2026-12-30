---
date: 2026-12-24T09:00:00+07:00
title: DART JSON
group: DART
sorts: 81
terms: "programing"
owner: Fakhrul Rozi Armadani
description: Rangkuman lengkap Dart JSON dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup pengenalan dart:convert, daftar fungsi dan metode encode/decode, serta 5 contoh kode dari bahasa pemograman Dart terutama pada Dart JSON.
---

## General
JSON (JavaScript Object Notation) adalah format pertukaran data berbasis teks yang ringan, mudah dibaca manusia, dan mudah diproses oleh mesin. Dalam bahasa pemrograman Dart, dukungan untuk mengolah JSON tersedia secara bawaan melalui pustaka inti dart:convert tanpa perlu memasang paket tambahan.Operasi utama Dart JSON mencakup dua proses:
- Encoding (Serialisasi): Mengubah objek Dart (seperti Map, List, atau objek class dengan metode toJson()) menjadi string JSON menggunakan fungsi jsonEncode().
- Decoding (Deserialisasi): Mengubah string JSON menjadi objek Dart (Map<String, dynamic> atau List<dynamic>) menggunakan fungsi jsonDecode().
  
## Attribute
Dalam Dart JSON terdapat beberapa functions, diantaranya:
---
| Attribute / Function | Description |
| -------------------- | ----------- | 
| `dart:convert` | Pustaka bawaan Dart yang menyediakan fungsi `jsonEncode()` dan `jsonDecode()` untuk konversi antara objek Dart dan JSON. |
| `jsonEncode()` | Mengubah objek Dart (`String`, angka, boolean, `null`, `List`, `Map` dengan *key* `String`, atau objek *class* yang memiliki metode `toJson()`) menjadi string JSON dengan tanda kutip ganda. |
| `jsonDecode()` | Mengubah string JSON menjadi objek Dart. Objek JSON menjadi `Map`, sedangkan array JSON menjadi `List`. Melempar `FormatException` jika string JSON tidak valid. |
| `JsonEncoder.withIndent()` | Membuat objek `JsonEncoder` dengan indentasi agar hasil string JSON lebih mudah dibaca manusia (*pretty print*). |
| `encoder.convert()` | Mengonversi objek Dart menjadi string JSON berformat rapi menggunakan pengaturan indentasi dari `JsonEncoder`. |
| `FormatException` | Pengecualian (*exception*) yang dilempar oleh `jsonDecode()` apabila string masukan bukan merupakan JSON yang valid (misalnya menggunakan tanda kutip tunggal). | 
| `factory fromJson()` | Konstruktor *factory* konvensional pada *class* kustom untuk membuat objek *class* dari `Map` hasil `jsonDecode()` (biasanya menggunakan *casting* `as String`, `as int`, dsb.). |
| `toJson()` | Metode konvensional pada *class* kustom yang mengembalikan `Map` berisi properti objek. Jika metode ini tersedia, `jsonEncode()` akan memanggilnya secara otomatis. |

## Example

Berikut ini adalah beberapa penerapan contoh dari cakupan fungsi string dalam Dart JSON

###  code snipet 1 
Mengubah `Map` menjadi string JSON dengan `jsonEncode()`, sekaligus menampilkan versi berindentasi rapi (*pretty print*) menggunakan `JsonEncoder.withIndent()`:

```
import 'dart:convert';

void main() {
  Map<String, dynamic> person = {
    'name': 'Anna',
    'age': 31,
    'student': false,
    'languages': ['Dart', 'Python'],
  };

  String json = jsonEncode(person);
  print(json);
  print(json.runtimeType);

  // Versi berindentasi rapi (pretty print)
  JsonEncoder encoder = JsonEncoder.withIndent('  ');
  print(encoder.convert(person));
}
```


###  code snipet 2 
Mengubah objek JSON menjadi `Map` menggunakan `jsonDecode()` lalu mengakses nilainya berdasarkan *key*:

```
import 'dart:convert';

void main() {
  String json = '{"name": "Liam", "age": 25, "city": "Oslo"}';
  Map<String, dynamic> user = jsonDecode(json);

  print(user['name']);
  print(user['age'] + 1);
  print(user['city']);
}
```

###  code snipet 3 
Mengubah array JSON menjadi `List` dan menampilkannya dengan perulangan `for`:

```
import 'dart:convert';

void main() {
  String json = '[{"fruit": "Apple", "price": 3}, {"fruit": "Banana", "price": 2}]';
  List<dynamic> items = jsonDecode(json);

  for (var item in items) {
    print('${item['fruit']} costs ${item['price']} dollars');
  }
}
```

###  code snipet 4 
Menangani string JSON yang tidak valid (memakai tanda kutip tunggal) menggunakan `try` dan `on FormatException`:

```
import 'dart:convert';

void main() {
  String json = "{'name': 'Liam'}";

  try {
    var data = jsonDecode(json);
    print(data);
  } on FormatException {
    print('This is not valid JSON');
  }
}
```

###  code snipet 5 
Mengonversi JSON ke objek *class* kustom (`fromJson`) dan sebaliknya (`toJson`):

```
import 'dart:convert';

class Book {
  final String title;
  final int pages;

  Book(this.title, this.pages);

  factory Book.fromJson(Map<String, dynamic> json) {
    return Book(json['title'] as String, json['pages'] as int);
  }

  Map<String, dynamic> toJson() {
    return {'title': title, 'pages': pages};
  }
}

void main() {
  Book book = Book.fromJson(jsonDecode('{"title": "Dune", "pages": 412}'));
  print('${book.title} has ${book.pages} pages');

  Book newBook = Book('Emma', 474);
  print(jsonEncode(newBook.toJson()));
}
```

## Security and Privacy
1. Validasi JSON dari Sumber Eksternal: Data JSON dari API, berkas, atau input pengguna harus selalu dibungkus dengan `try` dan `on FormatException` saat memanggil `jsonDecode()` agar aplikasi tidak *crash* ketika menerima format tidak valid.
2. Pengecekan Tipe Data (*Type Safety*): Karena `jsonDecode()` mengembalikan tipe `dynamic`, lakukan pemeriksaan tipe (`is String`, `is int`) atau *casting* yang aman di dalam `fromJson()` agar tidak memicu *runtime error*.
3. Minimisasi Data Sensitif: Hindari menyertakan data rahasia (seperti kata sandi atau token internal) ke dalam `toJson()` apabila objek akan dikirim melalui jaringan atau disimpan di log.

## Technical Summary
1. Tanda Kutip Ganda Wajib: JSON selalu menggunakan tanda kutip ganda (`"`) untuk string dan *key*; tanda kutip tunggal (`'`) menyebabkan `FormatException`.
2. Pemetaan Tipe Otomatis: Objek JSON dipetakan menjadi `Map<String, dynamic>`, array JSON menjadi `List<dynamic>`, angka menjadi `int`/`double`, boolean menjadi `bool`, dan `null` tetap menjadi `null`.
3. Panggilan Otomatis `toJson()`: Jika sebuah objek memiliki metode `toJson()`, `jsonEncode(newBook)` akan memanggilnya secara otomatis dan memberi hasil yang sama dengan `jsonEncode(newBook.toJson())`.

## Spesifications
- Pustaka: `dart:convert` (pustaka inti bawaan Dart SDK)
- Standar Format: JSON (RFC 8259 / ECMA-404)
- Tipe Data yang Didukung `jsonEncode()`: `String`, `num` (`int`/`double`), `bool`, `null`, `List`, `Map` dengan *key* bertipe `String`, serta objek *class* dengan metode `toJson()`.

## Compability
Tabel perbandingan padanan fungsi encode dan decode JSON pada berbagai bahasa pemrograman:

| Bahasa / Platform | Pustaka / Modul | Encode (Objek ke JSON) | Decode (JSON ke Objek) | Pretty Print | 
| ----- | ----- | ----- | ----- | ----- | 
| **Dart** | `dart:convert` | `jsonEncode()` | `jsonDecode()` | `JsonEncoder.withIndent('  ')` | 
| **JavaScript / Node.js** | Bawaan (`JSON`) | `JSON.stringify()` | `JSON.parse()` | `JSON.stringify(obj, null, 2)` | 
| **Python** | `json` | `json.dumps()` | `json.loads()` | `json.dumps(obj, indent=2)` | 
| **PHP** | Bawaan (ekstensi JSON) | `json_encode()` | `json_decode()` | `json_encode($obj, JSON_PRETTY_PRINT)` | 
| **Go** | `encoding/json` | `json.Marshal()` | `json.Unmarshal()` | `json.MarshalIndent()` | 

## Reference
- Dart. (n.d.). dart:convert library. Dart API documentation. https://api.dart.dev/dart-convert/dart-convert-library.html
- W3Schools. (n.d.). Dart JSON. https://www.w3schools.com/dart/dart_json.php




