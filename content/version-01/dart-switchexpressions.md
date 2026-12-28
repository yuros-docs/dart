---
date: 2026-12-27 T09:00:00+07:00
title: "Dart Switch Expressions"
group: "Dart"
sorts: 67
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh switch expression pada Dart"
---

## General
### Dart Switch Expressions
- Selain switch biasa, Dart 3 punya switch expression, yaitu switch yang menghasilkan nilai. Hasilnya bisa disimpan ke variabel, di-return, atau dicetak. Tiap cabang ditulis pola => hasil dan dipisahkan koma, tanpa case, titik dua, dan break.
  
## Attribute
### Dart Switch Expressions
- `_`: Menangkap nilai lainnya
- `||`:	Beberapa pola dengan hasil yang sama
`>=, <, ==`: Pola perbandingan
`&&`: Menggabungkan dua pola menjadi rentang
`when`: Syarat tambahan

## Example

### Dart Switch Expressions
#### Code Snipet 1: Switch exprexxion basic
```
void main() {
  var hari = 1;
  var nama = switch (hari) { 1 => 'Senin', 2 => 'Selasa', _ => 'Lainnya' };
  print(nama); // Senin
}
```
#### Code Snipet 2: Pola perbandingan
```
void main() {
  var nilai = 80;
  var huruf = switch (nilai) { >= 90 => 'A', >= 75 => 'B', _ => 'C' };
  print(huruf); // B
}
```
#### Code Snipet 3: Beberapa nilai sekaligus dengan `||`
```
void main() {
  var hari = 'Minggu';
  var jenis = switch (hari) { 'Sabtu' || 'Minggu' => 'Libur', _ => 'Masuk' };
  print(jenis); // Libur
}
```
#### Code Snipet 4: Tambahan dengan `when`
```
void main() {
  var angka = 8;
  var hasil = switch (angka) {
    var n when n % 2 == 0 => '$n genap',
    var n => '$n ganjil',
  };
  print(hasil); // 8 genap
}
```
#### Code Snipet 5: Mengubah nomor berikutnya
```
void main() {
  var punyaAkun = true;
  var sudahLogin = false;
  var pesan = switch ((punyaAkun, sudahLogin)) {
    (true, true) => 'Selamat datang',
    (true, false) => 'Silakan login',
    _ => 'Silakan daftar',
  };
  print(pesan); // Silakan login
}
```
## Security and Privacy
- Class modifiers membatasi cara kode untuk dipakai, tetapi tidak mengenkripsi data atau melindunginya

## Technical Summary
- Switch expression harus semua kemungkinan tertangani (exhaustive)
- Sealed class sifatnya abstrak
- Menambah subclass pada sealed class membuat switch yang belum menanganinya menjadi error.


## Spesifications

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Dart 3+ | Didukung | 
| Dart 2 | Tidak didukung | 
| Flutter | Didukung jika memakai Dart 3+ | 

## Reference
- W3Schools. (n.d.). Dart switch expressions. https://www.w3schools.com/dart/dart_switch_expressions.php







