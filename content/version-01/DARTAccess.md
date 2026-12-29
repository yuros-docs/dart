---
Date: 2026-12-28
Title: "Dart Access Map Items"
Group: "Dart"
Sorts: 41
Terms: "Programing"
Owner: Alif Aswangga Sasikirana Firas
Description: "Dokumentasi cara membaca, mengubah, menambah, dan menghapus elemen di dalam Dart Map."
---

## General
Pengaksesan elemen pada `Map` di Dart dilakukan dengan merujuk pada nama kunci (*key*) menggunakan operator kurung siku `[]` atau metode bawaan. Melalui mekanisme ini, program dapat mengambil nilai tertentu, memperbarui nilai yang sudah ada, menambahkan pasangan *key-value* baru, maupun menghapus entri yang tidak lagi diperlukan.

## Attribute
Beberapa operasi dan metode utama dalam modul Dart Access Map Items meliputi:<br>
• map[key]: Membaca nilai yang terasosiasi dengan `key`; mengembalikan `null` jika kunci tidak ditemukan.<br>
• map[key] = newValue: Mengubah nilai jika `key` sudah ada, atau menambahkan pasangan *key-value* baru jika `key` belum terdaftar.<br>
• remove(key): Menghapus entri dengan kunci tertentu dari `Map` dan mengembalikan nilai yang dihapus.<br>
• containsKey(key) & containsValue(value): Memeriksa apakah suatu kunci atau nilai tersedia di dalam `Map`.<br>
• keys & values: Properti *iterable* untuk mengambil seluruh daftar kunci atau seluruh daftar nilai dari `Map`.<br>

## Example

Contain of example of code

### Contoh 1
```dart
// Mengakses nilai menggunakan operator kurung siku []
void main() {
  var mahasiswa = {'nama': 'Andi', 'prodi': 'Ilmu Perpustakaan', 'semester': 3};
  print(mahasiswa['nama']); // Output: Andi
}
```

### Contoh 2
```dart
// Mengubah nilai dari key yang sudah ada
void main() {
  var mahasiswa = {'nama': 'Andi', 'semester': 3};
  mahasiswa['semester'] = 4;
  print(mahasiswa['semester']); // Output: 4
}
```

### Contoh 3
```dart
// Menambah pasangan key-value baru secara langsung
void main() {
  var mahasiswa = {'nama': 'Andi', 'semester': 3};
  mahasiswa['status'] = 'Aktif';
  print(mahasiswa);
}
```

### Contoh 4
```dart
// Menghapus item berdasarkan key menggunakan remove()
void main() {
  var mahasiswa = {'nama': 'Andi', 'status': 'Aktif'};
  mahasiswa.remove('status');
  print(mahasiswa); // Output: {nama: Andi}
}
```

### Contoh 5
```dart
// Mengecek keberadaan key dan menangani nilai null
void main() {
  var mahasiswa = {'nama': 'Andi', 'prodi': 'Ilmu Perpustakaan'};
  print(mahasiswa.containsKey('prodi')); // Output: true
  print(mahasiswa['alamat'] ?? 'Tidak tersedia'); // Output: Tidak tersedia
}
```

## Technical Summary
• Tipe Kembalian Nullable: Operasi pembacaan `map[key]` selalu menghasilkan tipe *nullable* (misal `String?`) karena Dart mengantisipasi kemungkinan *key* yang dicari tidak ada di dalam `Map`.<br>
• Penanganan Nilai Null: Operator *null-coalescing* (`??`) dapat digabungkan saat mengakses item (seperti `map['kunci'] ?? 'default'`) untuk menyediakan nilai cadangan secara aman.

## Spesifications
• Dart Language Specification (ECMA-408) — Mengatur semantik operator indeks `[]` dan `[]=` serta perilaku *null safety*.<br>
• Dart Core Library (`dart:core` — `Map<K, V>`) — Mendefinisikan perilaku metode `remove()`, `containsKey()`, dan `putIfAbsent()`.

## Compability

| Lingkungan / Fitur | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Dart SDK (Sound Null Safety) | Didukung Penuh | Mengembalikan tipe *nullable* secara aman saat mengakses kunci yang belum pasti ada. |
| Flutter Framework | Didukung Penuh | Digunakan untuk membaca atribut dari struktur data kamus/JSON. |
| Dart Web (`dart2js` / Wasm) | Didukung Penuh | Berjalan identik di seluruh target kompilasi Dart. |

## Reference
• Refsnes Data. (2026). Dart Access Map Items. W3Schools. w3schools.com<br>
