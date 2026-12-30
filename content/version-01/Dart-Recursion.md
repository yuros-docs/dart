---
date: 25-12-2026T09:00:00+07:00.
title: "Dart Recursion"
group: Dart
sorts: 2
terms: "programing"
owner: Nabila Zahra
description: "Dokumentasi mengenai konsep fungsi rekursif (Recursion) dalam bahasa pemrograman Dart beserta contoh kode."
---

## General

**Recursion** (rekursi) artinya suatu fungsi memanggil dirinya sendiri. Cara ini digunakan untuk menyelesaikan masalah besar dengan memecahnya menjadi masalah-masalah yang lebih kecil dan sejenis. Setiap fungsi rekursi wajib memiliki **Base Case**, yaitu kondisi ketika fungsi berhenti memanggil dirinya sendiri. Tanpa *base case*, fungsi akan terus memanggil dirinya sendiri tanpa henti. Setiap panggilan lain merupakan **Recursive Case**, yaitu kondisi ketika fungsi tersebut memanggil dirinya sendiri dengan nilai yang lebih dekat ke *base case*.

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **Base Case** | Kondisi ketika fungsi berhenti memanggil dirinya sendiri agar tidak terjadi perulangan tanpa batas. |
| **Recursive Case** | Bagian fungsi yang memanggil dirinya sendiri dengan nilai input yang lebih dekat ke *base case*. |
| **Countdown** | Salah satu contoh penerapan rekursi untuk menghitung mundur. |
| **Sum of Number** | Salah satu contoh penerapan rekursi untuk menjumlahkan deretan angka. |
| **Factorial** | Salah satu contoh penerapan rekursi untuk menghitung nilai faktorial. |
| **Recursion with a List** | Penerapan rekursi untuk memproses elemen-elemen di dalam sebuah *list*. |
| **Recursion or Loop** | Pertimbangan pemilihan antara menggunakan rekursi atau perulangan biasa (*loop*). |

## Example

Berikut adalah contoh implementasi kode untuk **Dart Recursion**.

### code snipet 1

**Perpangkatan** — Menghitung hasil pangkat dengan mengalikan angka secara rekursif hingga `n == 0`.

```dart
int pangkat(int angka, int n) {
  if (n == 0) return 1; // base case
  return angka * pangkat(angka, n - 1);
}

void main() {
  print(pangkat(2, 5)); // Output: 32
}
```

### code snipet 2

**Jumlah Digit** — Memisahkan digit terakhir dengan modulo (`%`) dan sisa digit dengan pembagian bulat (`~/`).

```dart
int jumlahDigit(int n) {
  if (n < 10) return n;
  return (n % 10) + jumlahDigit(n ~/ 10);
}

void main() {
  print(jumlahDigit(4827)); // Output: 21
}
```

### code snipet 3

**Membalik Teks** — Membalik urutan karakter dengan memanggil ulang sisa string lalu menambahkan karakter pertama di belakang.

```dart
String balik(String teks) {
  if (teks.length <= 1) return teks;
  return balik(teks.substring(1)) + teks[0];
}

void main() {
  print(balik('DART')); // Output: TRAD
}
```

### code snipet 4

**Deret Fibonacci** — Menghasilkan deret Fibonacci dengan menjumlahkan dua pemanggilan rekursif sebelumnya.

```dart
int fibonacci(int n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

void main() {
  for (var i = 0; i <= 6; i++) {
    print(fibonacci(i));
  }
}
```

### code snipet 5

**Menghitung File dalam Folder Bertingkat** — Contoh penerapan rekursi pada struktur bersarang (*tree structure*).

```dart
int hitungFile(Map<String, dynamic> folder) {
  var total = 0;

  for (var isi in folder.values) {
    if (isi is Map<String, dynamic>) {
      total += hitungFile(isi);
    } else {
      total += 1;
    }
  }

  return total;
}

void main() {
  Map<String, dynamic> dokumen = {
    'cv': 'cv.pdf',
    'foto': <String, dynamic>{
      'a': 'a.jpg',
      'b': 'b.jpg',
    },
  };

  print(hitungFile(dokumen)); // Output: 3
}
```

## Security and Privacy

* **Risiko Stack Overflow:** Fungsi rekursi tanpa *base case* yang valid atau dengan input yang terlalu dalam dapat memenuhi *call stack* dan menyebabkan *Stack Overflow* (aplikasi *crash* secara tiba-tiba).
* **Validasi Input:** Selalu validasi batas input (seperti memastikan nilai pangkat `n >= 0` atau input tidak negatif) sebelum diproses oleh fungsi rekursif.

## Technical Summary

* **Prinsip Dasar:** Memecah masalah besar menjadi sub-masalah kecil yang sejenis hingga mencapai *base case*.
* **Kompleksitas Memori:** Setiap pemanggilan rekursif akan disimpan di dalam *call stack* hingga kondisi berhenti terpenuhi.
* **Penerapan Umum:** Countdown, Sum of Number, Factorial, Recursion with a List, serta struktur data bersarang (*tree*).

## Spesifications

* **Bahasa Pemrograman:** Dart
* **Mekanisme Rekursi:** Pemanggilan fungsi ke dirinya sendiri melalui *call stack* Dart VM / JavaScript runtime
* **Sistem Tipe:** *Static Type Checking* dengan dukungan `int`, `String`, `Map<String, dynamic>`, dan *Sound Null Safety*

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **DartPad** | Kompatibel Penuh | Dapat langsung dijalankan di browser tanpa instalasi. |
| **Flutter (Android, iOS, Desktop, Web)** | Kompatibel Penuh | Bahasa inti Flutter; seluruh fungsi rekursif berjalan penuh. |
| **Dart SDK (CLI / Server)** | Kompatibel Penuh | Dapat dijalankan melalui terminal (`dart run`). |
| **VS Code / Android Studio** | Kompatibel Penuh | Mendukung *syntax highlighting*, *debugging*, dan *linting*. |

## Reference

- W3Schools. (2026). *Dart Recursion Tutorial*. https://www.w3schools.com/dart/
