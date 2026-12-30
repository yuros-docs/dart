---
date: 25-12-2026T09:00:00+07:00.
title: "Dart Scope"
group: "Dart Programming"
sorts: 2
terms: "programing"
owner: Nabila Zahra
description: "Dokumentasi mengenai konsep jangkauan variabel (Scope) dalam bahasa pemrograman Dart beserta contoh kode."
---

## General

**Scope** adalah bagian kode tempat sebuah variabel dapat digunakan. Dalam Dart, batas wilayah ini ditentukan oleh tanda kurung kurawal `{}`. Kode yang berada di antara kurung kurawal tersebut disebut blok. Suatu variabel berlaku sejak dideklarasikan sampai akhir bloknya.

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **Local Variables** | Variabel yang dideklarasikan di dalam fungsi dan hanya bisa digunakan dalam fungsi tersebut. |
| **Block Scope** | Setiap blok `{}` (termasuk `if` dan `for`) memiliki scope sendiri. Variabel di dalam blok tidak dapat digunakan di luar blok itu. |
| **Top-Level Variables** | Variabel yang dideklarasikan di luar fungsi dan dapat digunakan oleh semua fungsi dalam file yang sama. |
| **Lexical Scope** | Aturan jangkauan variabel yang ditentukan oleh tempat variabel itu ditulis dalam kode. |
| **Shadowing** | Kondisi ketika variabel di blok dalam memiliki nama yang sama dengan variabel di blok luar. |

## Example

Berikut adalah contoh implementasi kode untuk setiap konsep dalam **Dart Scope**.

### code snipet 1

**Local Variables** — Variabel hanya bisa digunakan dalam fungsi tersebut. Jika dipanggil dari luar maka akan terjadi error.

```dart
void sapa() {
  var name = 'Raisha';
  print('Hallo, $name');
}

void main() {
  sapa();
}
```

### code snipet 2

**Block Scope** — Variabel yang masih diperlukan setelah blok harus dideklarasikan sebelumnya.

```dart
void main() {
  var nilai = 80;
  var status = 'Remedial';

  if (nilai >= 75) {
    var bonus = 5;
    status = 'Lulus, total ${nilai + bonus}';
  }

  print(status);
}
```

### code snipet 3

**Top-Level Variables** — Dapat diakses oleh semua fungsi dalam file yang sama.

```dart
var jumlahPengunjung = 0;

void masuk() {
  jumlahPengunjung++;
}

void main() {
  masuk();
  masuk();
  print('Pengunjung: $jumlahPengunjung');
}
```

### code snipet 4

**Lexical Scope** — Jangkauan variabel ditentukan oleh lokasi penulisannya di dalam kode.

```dart
var toko = 'Toko Maju';

void main() {
  var barang = 'Buku';

  void cetakStruk() {
    var harga = 15000;
    print('$toko - $barang - Rp$harga');
  }

  cetakStruk();
}
```

### code snipet 5

**Shadowing** — Penggunaan *shadowing* dapat membuat kode sulit dibaca, jadi lebih baik menggunakan nama yang berbeda di setiap variabel.

```dart
var kota = 'Bandung';

void cetakKota() {
  var kota = 'Surabaya';
  print('Di dalam fungsi: $kota');
}

void main() {
  cetakKota();
  print('Di main: $kota');
}
```

## Security and Privacy

* **Isolasi Data:** Penggunaan *Local Variables* dan *Block Scope* membantu membatasi akses variabel agar tidak dapat diubah secara tidak sengaja oleh bagian program lain.
* **Meminimalkan Risiko Bug:** Menghindari *shadowing* dan membatasi penggunaan *Top-Level Variables* (global) mencegah modifikasi *state* yang tidak disengaja.

## Technical Summary

* **Aturan Blok:** Dart menggunakan tanda kurung kurawal `{}` untuk membatasi *scope*.
* **Deklarasi Variabel:** Variabel yang dibutuhkan setelah blok `if` atau `for` selesai harus dideklarasikan sebelum blok tersebut.
* **Lexical Scoping:** Akses variabel pada fungsi bersarang (*nested function*) mengikuti struktur penulisan kode secara hierarkis.

## Spesifications

* **Bahasa Pemrograman:** Dart
* **Mekanisme Scoping:** *Lexical Scoping* berbasis blok `{}`
* **Sistem Tipe:** *Static Type Checking* dengan dukungan inferensi tipe (`var`) dan *Sound Null Safety*

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **DartPad** | Kompatibel Penuh | Dapat langsung dijalankan di browser tanpa instalasi. |
| **Flutter (Android, iOS, Desktop, Web)** | Kompatibel Penuh | Bahasa inti Flutter; seluruh konsep scope berlaku penuh. |
| **Dart SDK (CLI / Server)** | Kompatibel Penuh | Dapat dijalankan melalui terminal (`dart run`). |
| **VS Code / Android Studio** | Kompatibel Penuh | Mendukung *syntax highlighting*, *debugging*, dan *linting*. |

## Reference

- W3Schools. (2026). *Dart Scope Tutorial*. https://www.w3schools.com/dart/
