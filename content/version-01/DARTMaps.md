---
date: 2026-12-28
title: "Dart Maps"
group: "Dart"
sorts: 40
terms: "Programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi struktur data Map di Dart untuk menyimpan pasangan kunci (key) dan nilai (value)."
---

## General
`Map` dalam bahasa pemrograman Dart adalah struktur data yang menyimpan koleksi informasi dalam bentuk pasangan kunci (*key*) dan nilai (*value*). Setiap *key* bersifat unik dan digunakan sebagai pengenal untuk menemukan nilai terkait, sedangkan nilai (*value*) boleh sama atau berulang.

## Attribute
Beberapa cara deklarasi dan komponen utama dalam modul Dart Maps meliputi:<br>
• `{key: value}`: Sintaksis literal untuk membuat `Map` menggunakan kurung kurawal dan titik dua sebagai pemisah antara kunci dan nilai.<br>
• Map<K, V>(): Konstruktor untuk menginisialisasi `Map` kosong dengan tipe data *key* dan *value* yang ditentukan secara eksplisit.<br>
• const Map: Mendeklarasikan `Map` konstan pada waktu kompilasi yang isinya bersifat tetap (*immutable*).<br>
• Spread Operator (`...` dan `...?`): Menggabungkan seluruh pasangan *key-value* dari satu `Map` ke dalam `Map` lainnya.<br>

## Example

Contain of example of code

### code snipet 1
```dart
// Membuat Map dasar (pasangan key-value)
void main() {
  var mobil = {
    'brand': 'Toyota',
    'model': 'Avanza',
    'tahun': 2024,
  };
  print(mobil);
}
```

### code snipet 2
```dart
// Keunikan key (nilai terakhir menimpa nilai sebelumnya jika key sama)
void main() {
  var umur = {
    'Budi': 20,
    'Siti': 21,
    'Budi': 22,
  };
  print(umur); // Output: {Budi: 22, Siti: 21}
}
```

### code snipet 3
```dart
// Membuat Map kosong menggunakan Map() constructor
void main() {
  var nilaiMahasiswa = Map<String, int>();
  nilaiMahasiswa['Algoritma'] = 90;
  nilaiMahasiswa['Basis Data'] = 85;
  print(nilaiMahasiswa);
}
```

### code snipet 4
```dart
// Menggunakan const untuk membuat Map konstan (immutable)
void main() {
  const kodeNegara = {
    'ID': 'Indonesia',
    'MY': 'Malaysia',
    'SG': 'Singapura',
  };
  print(kodeNegara);
}
```

### code snipet 5
```dart
// Menggabungkan dua Map menggunakan spread operator (...)
void main() {
  var map1 = {'a': 1, 'b': 2};
  var map2 = {'c': 3, 'd': 4};
  var gabunganMap = {...map1, ...map2};
  print(gabunganMap); // Output: {a: 1, b: 2, c: 3, d: 4}
}
```

## Security and Privacy

- **Validasi key dan value dari luar**: Saat membentuk `Map` dari JSON atau input pengguna, selalu validasi nama *key* dan tipe *value* untuk mencegah *type error* atau penyisipan atribut yang tidak diinginkan (*mass assignment*).
- **Proteksi data sensitif**: Hindari menyimpan kata sandi (*password*) atau token akses dalam bentuk *plain text* di dalam `Map` terlalu lama, dan pastikan tidak langsung mengekspor seluruh `Map` ke log maupun respons API.
- **Kontrol mutasi**: Gunakan `Map.unmodifiable(...)` ketika membagikan data konfigurasi atau *lookup table* ke bagian aplikasi lain agar tidak dapat dimodifikasi secara sembarangan.

## Technical Summary
• Keunikan Kunci (Unique Keys): Setiap *key* hanya dapat muncul satu kali dalam satu `Map`; jika *key* yang sama dituliskan dua kali, nilai yang paling akhir akan menimpa nilai sebelumnya.<br>
• Pertahanan Urutan Penyisipan: Implementasi bawaan `Map` di Dart adalah `LinkedHashMap`, yang mempertahankan urutan elemen sesuai urutan saat pertama kali ditambahkan.

## Spesifications
• Dart Language Specification (ECMA-408) — Mengatur aturan *map literals*, evaluasi tipe generik `<K, V>`, dan operator *spread*.<br>
• Dart Core Library (`dart:core` — `Map<K, V>` class) — Menyediakan metode dan properti pengelolaan pasangan kunci-nilai.

## Compability

| Lingkungan / Fitur | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Dart SDK (2.0 – 3.x) | Didukung Penuh | Mendukung inferensi tipe otomatis, `Map()`, dan *spread operator*. |
| Flutter Framework | Didukung Penuh | Umum digunakan untuk memproses data JSON dari API. |
| Dart Web (`dart2js` / Wasm) | Didukung Penuh | Kompatibel penuh di seluruh platform web dan mobile. |

## Reference
• Refsnes Data. (2026). Dart Maps. W3Schools. w3schools.com<br>
