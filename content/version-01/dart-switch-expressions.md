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
#### Code Snipet 1: Mengubah angka menjadi nama hari
```
void main() {
  var day = 3;

  var name = switch (day) {
    1 => 'Monday',
    2 => 'Tuesday',
    3 => 'Wednesday',
    4 => 'Thursday',
    5 => 'Friday',
    6 => 'Saturday',
    7 => 'Sunday',
    _ => 'Invalid day',
  };

  print(name);
}
```
#### Code Snipet 2: Beberapa nilai menghasilkan nilai yang sama
```
String jenisFile(String ekstensi) {
  return switch (ekstensi) {
    'jpg' || 'png' || 'gif' => 'Gambar',
    'mp4' || 'mkv' => 'Video',
    'pdf' || 'docx' => 'Dokumen',
    _ => 'Tidak dikenal',
  };
}

void main() {
  print(jenisFile('png'));
  print(jenisFile('pdf'));
  print(jenisFile('zip'));
}
```
#### Code Snipet 3: Menentukan kategori berdasarkan rentang angka
```
String kategoriSuhu(int suhu) {
  return switch (suhu) {
    < 18 => 'Dingin',
    >= 18 && <= 27 => 'Nyaman',
    >= 28 && <= 34 => 'Panas',
    _ => 'Sangat panas',
  };
}

void main() {
  print(kategoriSuhu(15));
  print(kategoriSuhu(25));
  print(kategoriSuhu(36));
}
```
#### Code Snipet 4: Menambahkan syarat pada record pattern (guide when)
```
String cekStok((String, int) produk) {
  return switch (produk) {
    (var nama, var stok) when stok == 0 => '$nama habis',
    (var nama, var stok) when stok < 5 => '$nama tersisa $stok',
    (var nama, _) => '$nama tersedia',
  };
}

void main() {
  print(cekStok(('Buku', 0)));
  print(cekStok(('Pensil', 3)));
  print(cekStok(('Penghapus', 20)));
}
}
```
#### Code Snipet 5: Memastikan semua subtype ditangani
```
sealed class Pembayaran {}

class Tunai extends Pembayaran {
  final int jumlah;
  Tunai(this.jumlah);
}

class Transfer extends Pembayaran {
  final String bank;
  Transfer(this.bank);
}

class Qris extends Pembayaran {}

String keterangan(Pembayaran p) => switch (p) {
      Tunai(jumlah: var j) => 'Tunai sebesar Rp$j',
      Transfer(bank: var b) => 'Transfer via $b',
      Qris() => 'Pembayaran QRIS',
    };

void main() {
  print(keterangan(Tunai(50000)));
  print(keterangan(Transfer('Bank ABC')));
  print(keterangan(Qris()));
}
```

## Security and Privacy
- Data sensitif. Jangan memasukkan password, token, atau data pribadi ke pesan hasil atau log.

## Technical Summary
- Switch expression harus semua kemungkinan tertangani (exhaustive)


## Spesifications
- Bahasa: Dart

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Dart 3+ | Didukung | 
| Dart 2 | Tidak didukung | 
| Flutter | Didukung jika memakai Dart 3+ | 

## Reference
- Dart. (n.d.). Branches. Retrieved December 29, 2026, from https://dart.dev/language/branches
- W3Schools. (n.d.). Dart switch expressions. https://www.w3schools.com/dart/dart_switch_expressions.php








