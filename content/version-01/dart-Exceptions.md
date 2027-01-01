---
date: 2026-12-29
title: "Dart Exceptions"
group: "Dart"
sorts: 71
terms: "programing"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari Dart Exceptions."
---

## General

**Exception** (eksepsi) dalam bahasa pemrograman Dart adalah masalah atau kondisi tak terduga yang muncul saat program sedang dijalankan (*runtime*). Contoh umumnya adalah ketika pengguna memasukkan teks `"abc"` pada bagian yang seharusnya menerima angka. Apabila eksepsi terjadi dan tidak ada mekanisme yang menanganinya, eksekusi program akan langsung berhenti dan mencetak pesan kesalahan beserta jenis eksepsi serta penyebabnya.

Untuk mencegah program berhenti secara mendadak, Dart menyediakan mekanisme penanganan eksepsi agar alur program tetap terkendali. Selain itu, Dart membedakan antara **Exception** (masalah yang dapat diantisipasi dan harus ditangani, seperti input pengguna yang salah atau berkas tidak ditemukan) dengan **Error** (kesalahan logika atau *bug* pada kode, seperti mengakses indeks daftar yang tidak ada, yang seharusnya diperbaiki di kode sumber daripada sekadar ditangkap).

## Attribute

Beberapa kata kunci dan komponen utama dalam penanganan eksepsi di Dart meliputi:

* **`try`:** Blok kode yang membungkus instruksi yang berpotensi menimbulkan eksepsi. Jika terjadi kesalahan di dalamnya, sisa baris pada blok `try` akan dilewati.
* **`catch (e)`:** Blok yang menangkap semua jenis eksepsi yang dilempar dari blok `try`. Variabel `e` menyimpan objek eksepsi sehingga pesan kesalahannya dapat dibaca atau dicetak.
* **`on`:** Digunakan untuk menangkap jenis eksepsi tertentu secara spesifik (misalnya `on FormatException`). Dapat digabungkan dengan `catch (e)` jika objek eksepsinya juga diperlukan. Dart memeriksa blok `on` dari atas ke bawah.
* **`finally`:** Blok kode yang **selalu dijalankan** di akhir, terlepas dari apakah eksepsi terjadi atau tidak. Umumnya dipakai untuk proses pembersihan (*cleanup*), seperti menutup berkas atau koneksi.
* **`throw`:** Kata kunci untuk melempar eksepsi secara manual ketika suatu fungsi menerima nilai yang tidak valid.
* **`rethrow`:** Digunakan di dalam blok `catch` untuk melempar kembali eksepsi yang sama ke kode pemanggil setelah melakukan tindakan tertentu (seperti mencatat *log*).
* **`StackTrace`:** Parameter kedua pada `catch (e, stackTrace)` yang menyimpan daftar urutan pemanggilan fungsi hingga titik terjadinya eksepsi, sangat berguna untuk proses *debugging*.

## Example

Berikut adalah lima contoh implementasi penanganan eksepsi di Dart yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Menangani Kesalahan Konversi dengan `try` dan `catch`**

```dart
void main() {
  print('Memulai program...');
  try {
    int jumlah = int.parse('lima');
    print('Jumlah: $jumlah');
  } catch (e) {
    print('Input harus berupa angka!');
    print('Detail: $e');
  }
  print('Program selesai.');
}
```

### code snipet 2

**Menangkap Eksepsi Spesifik dengan `on`**

```dart
void main() {
  try {
    double berat = double.parse('ringan');
    print('Berat: $berat kg');
  } on FormatException catch (e) {
    print('Format angka tidak valid pada input: ${e.source}');
  }
}
```

### code snipet 3

**Menggunakan Blok `finally` untuk Pembersihan**

```dart
void cekStok(String teksStok) {
  try {
    int stok = int.parse(teksStok);
    print('Stok tersedia: $stok');
  } on FormatException {
    print('Data stok tidak valid: $teksStok');
  } finally {
    print('Proses pengecekan selesai.');
  }
}

void main() {
  cekStok('15');
  cekStok('habis');
}
```

### code snipet 4

**Melempar Eksepsi Manual dengan `throw` dan `rethrow`**

```dart
void tarikSaldo(int nominal) {
  try {
    if (nominal <= 0) {
      throw Exception('Nominal penarikan harus lebih dari 0');
    }
    print('Berhasil menarik Rp$nominal');
  } catch (e) {
    print('Log sistem: Transaksi gagal.');
    rethrow;
  }
}

void main() {
  try {
    tarikSaldo(-50000);
  } catch (e) {
    print('Pesan untuk pengguna: $e');
  }
}
```

### code snipet 5

**Membaca `StackTrace` untuk Melacak Lokasi Kesalahan**

```dart
int hitungDiskon(String persen) {
  return int.parse(persen);
}

void main() {
  try {
    hitungDiskon('gratis');
  } catch (e, stackTrace) {
    print('Terjadi kesalahan: $e');
    print('Jejak tumpukan (Stack Trace):');
    print(stackTrace);
  }
}
```

## Security and Privacy

Penanganan eksepsi yang baik berperan penting dalam menjaga keamanan dan privasi aplikasi Dart/Flutter:

* **Mencegah Kebocoran Informasi (*Information Disclosure*):** Jangan pernah menampilkan objek eksepsi mentah atau `StackTrace` secara langsung kepada pengguna akhir di antarmuka aplikasi, karena hal tersebut dapat membocorkan struktur kode, jalur berkas, atau detail internal sistem kepada pihak yang tidak berwenang.
* **Pencatatan Log yang Aman:** Simpan detail `StackTrace` hanya di sistem pencatatan (*logging*) internal pengembang dan pastikan data sensitif pengguna (seperti kata sandi atau token) tidak ikut tercetak di dalam pesan eksepsi.
* **Stabilitas Aplikasi:** Menangani eksepsi dengan tepat mencegah serangan *Denial of Service* (DoS) di sisi klien yang disebabkan oleh input tidak valid yang membuat aplikasi *crash*.

## Technical Summary

Secara teknis, seluruh eksepsi di Dart bersifat **unchecked exceptions**. Artinya, metode atau fungsi tidak diwajibkan mendeklarasikan eksepsi apa saja yang mungkin dilempar, dan pemanggil fungsi tidak dipaksa secara sintaksis untuk menangkapnya.

Saat eksepsi terjadi, mesin eksekusi Dart menghentikan alur normal dan menelusuri tumpukan pemanggilan (*call stack*) ke atas hingga menemukan blok `on` atau `catch` yang sesuai. Jika blok `finally` ada, blok tersebut dijamin dieksekusi sebelum kontrol berpindah keluar dari blok `try`. Fitur *Null Safety* dan pemeriksaan tipe statis pada Dart juga membantu mencegah banyak potensi `Error` sebelum program dijalankan.

## Spesifications

* **Kategori Teknologi:** Mekanisme Penanganan Kesalahan (*Error & Exception Handling*) pada Bahasa Pemrograman Dart.
* **Tipe Eksepsi:** *Unchecked Exceptions* (dapat melempar objek apa pun yang tidak *null*, namun disarankan menggunakan turunan kelas `Exception` atau `Error`).
* **Pustaka Inti:** `dart:core` (menyediakan kelas dasar `Exception`, `Error`, `FormatException`, `RangeError`, `ArgumentError`, dan `StackTrace`).
* **Dukungan Asinkron:** Terintegrasi penuh dengan `async`/`await` sehingga blok `try-catch-finally` dapat digunakan secara langsung untuk menangkap kesalahan pada `Future`.

## Compability

Tabel berikut merangkum kompatibilitas fitur penanganan eksepsi Dart pada berbagai platform dan lingkungan eksekusi:

| Platform / Lingkungan | Dukungan `try-catch-on-finally` | Dukungan `StackTrace` | Keterangan |
| :--- | :--- | :--- | :--- |
| **Dart VM (CLI / Server)** | Penuh | Penuh | Menampilkan *stack trace* lengkap dengan nomor baris berkas `.dart`. |
| **Flutter (Android & iOS)** | Penuh | Penuh | Mendukung penanganan eksepsi sinkron maupun asinkron pada aplikasi mobile. |
| **Flutter Web (JS / Wasm)** | Penuh | Penuh | Eksepsi dikompilasi ke JavaScript/WebAssembly dengan pemetaan *stack trace* (*source maps*). |
| **Flutter Desktop (Windows, macOS, Linux)** | Penuh | Penuh | Berjalan secara native dengan dukungan penuh dari pustaka `dart:core`. |

## Reference

- W3Schools. (2026). *Dart Exceptions*. W3Schools Online Web Tutorials. https://www.w3schools.com/dart/dart_exceptions.php
