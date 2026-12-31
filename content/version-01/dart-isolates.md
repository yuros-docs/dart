 ---
date: 2026-12-28T10:07:00+07:00
title: "Dart Isolates"
group: "Dart"
sorts: 76
terms: "programing"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi mengenai konsep, atribut, contoh kode, keamanan dan privasi, ringkasan teknis, spesifikasi, kompatibilitas, serta referensi Dart Isolates untuk pemrosesan paralel dan konkurensi di Dart."
---

## General

**Dart Isolates** adalah mekanisme konkurensi dan paralelisme pada bahasa pemrograman Dart yang memungkinkan eksekusi kode secara terpisah dari *thread* utama (*main isolate*). Berbeda dengan model *multithreading* pada bahasa lain yang saling berbagi memori (*shared memory*), setiap *isolate* di Dart memiliki area memori (*heap*) dan *event loop* sendiri yang sepenuhnya terisolasi.

Karena tidak berbagi memori, *isolate* tidak rentan terhadap masalah *race condition* atau *deadlock* akibat modifikasi data secara bersamaan. Komunikasi antar *isolate* dilakukan secara eksklusif melalui pengiriman pesan asinkron (*message passing*) menggunakan `SendPort` dan `ReceivePort`. Mekanisme ini sangat berguna untuk menjalankan komputasi berat (seperti *parsing* JSON berukuran besar, enkripsi, atau pemrosesan gambar) agar antarmuka pengguna (UI) pada aplikasi seperti Flutter tetap responsif dan bebas *freeze*.

## Attribute

Berikut adalah komponen dan atribut utama yang digunakan dalam pengelolaan **Dart Isolates**:

* **`Isolate.spawn(entryPoint, message)`**: Metode statis untuk membuat dan menjalankan *isolate* baru secara paralel dengan fungsi titik masuk (*entry point*) dan pesan awal.
* **`Isolate.run(computation)`**: Metode ringkas (diperkenalkan di Dart 2.19+) untuk menjalankan komputasi berat di *isolate* terpisah dan secara otomatis mengembalikan hasilnya dalam bentuk `Future` lalu menutup *isolate* tersebut.
* **`ReceivePort`**: Saluran masuk (*port*) yang digunakan oleh suatu *isolate* untuk mendengarkan dan menerima pesan yang dikirim dari *isolate* lain.
* **`SendPort`**: Objek pengirim pesan yang terhubung ke sebuah `ReceivePort` tertentu. Hanya objek ini yang dikirimkan ke *isolate* lain agar dapat membalas pesan.
* **`Isolate.current`**: Mengembalikan referensi ke *isolate* yang sedang aktif/berjalan saat ini.
* **`kill()`**: Metode pada objek `Isolate` untuk menghentikan eksekusi *isolate* secara paksa beserta *event loop*-nya.
* **`pause()` / `resume()`**: Metode untuk menjeda sementara dan melanjutkan kembali eksekusi suatu *isolate*.

## Example

Berikut adalah lima contoh implementasi kode **Dart Isolates** mulai dari penggunaan dasar hingga komunikasi dua arah:

### code snipet 1

Membuat *isolate* sederhana menggunakan `Isolate.spawn()` untuk menjalankan fungsi terpisah dan mengirimkan pesan satu arah.

```dart
import 'dart:isolate';

void sayHello(String message) {
  print('Pesan dari Isolate baru: $message');
}

void main() async {
  print('Memulai main isolate...');
  await Isolate.spawn(sayHello, 'Halo dari Main Isolate!');

  // Memberi jeda singkat agar isolate baru sempat menyelesaikan cetak
  await Future.delayed(Duration(milliseconds: 500));
  print('Main isolate selesai.');
}
```

### code snipet 2

Menggunakan `Isolate.run()` untuk menjalankan perhitungan berat secara paralel dan mengambil nilai kembaliannya dengan praktis.

```dart
import 'dart:isolate';

int hitungBerat(int limit) {
  int total = 0;
  for (int i = 0; i < limit; i++) {
    total += i;
  }
  return total;
}

void main() async {
  print('Menghitung di isolate terpisah...');
  final hasil = await Isolate.run(() => hitungBerat(100000000));
  print('Hasil perhitungan: $hasil');
}
```

### code snipet 3

Mengirimkan hasil kembali dari *worker isolate* ke *main isolate* menggunakan `ReceivePort` dan `SendPort`.

```dart
import 'dart:isolate';

void workerTask(SendPort sendPort) {
  final data = 'Data berhasil diproses di background';
  sendPort.send(data);
}

void main() async {
  final receivePort = ReceivePort();
  await Isolate.spawn(workerTask, receivePort.sendPort);

  final result = await receivePort.first;
  print('Diterima di main isolate: $result');
  receivePort.close();
}
```

### code snipet 4

Komunikasi dua arah antara *main isolate* dan *worker isolate* secara berkelanjutan.

```dart
import 'dart:isolate';

void echoWorker(SendPort mainSendPort) async {
  final workerReceivePort = ReceivePort();
  mainSendPort.send(workerReceivePort.sendPort);

  await for (final message in workerReceivePort) {
    if (message == 'SELESAI') {
      workerReceivePort.close();
      break;
    }
    mainSendPort.send('Balasan dari Worker: $message');
  }
}

void main() async {
  final mainReceivePort = ReceivePort();
  await Isolate.spawn(echoWorker, mainReceivePort.sendPort);

  SendPort? workerSendPort;
  mainReceivePort.listen((message) {
    if (message is SendPort) {
      workerSendPort = message;
      workerSendPort?.send('Halo Worker!');
      workerSendPort?.send('SELESAI');
    } else {
      print(message);
      mainReceivePort.close();
    }
  });
}
```

### code snipet 5

Menghentikan *isolate* yang sedang berjalan menggunakan metode `kill()`.

```dart
import 'dart:isolate';

void infiniteTask(String label) {
  while (true) {
    // Simulasi proses yang berjalan terus-menerus
  }
}

void main() async {
  final isolate = await Isolate.spawn(infiniteTask, 'Background Job');
  print('Isolate berjalan...');

  await Future.delayed(Duration(seconds: 2));
  isolate.kill(priority: Isolate.immediate);
  print('Isolate berhasil dihentikan.');
}
```

## Security and Privacy

* **Isolasi Memori (*Heap Isolation*)**: Setiap *isolate* memiliki *heap* terpisah sehingga data sensitif pada satu *isolate* tidak dapat dibaca langsung melalui *pointer* memori oleh *isolate* lain.
* **Validasi Payload Pesan**: Data yang dikirim melalui `SendPort.send()` harus diserialisasi atau dipindahkan sesuai aturan *message passing*; hindari mengirim objek rahasia, *token* autentikasi, atau *closure* yang menangkap variabel sensitif tanpa penyaringan.
* **Pencegahan *Denial of Service* (DoS) Lokal**: Pembuatan *isolate* tanpa batas atau *infinite loop* di *worker isolate* dapat menguras CPU dan memori perangkat. Terapkan *pool* terbatas, *timeout*, dan pemanggilan `kill()` atau penutupan `ReceivePort`.
* **Keamanan Kriptografi & Penyimpanan**: Isolasi *isolate* bukan pengganti enkripsi penyimpanan atau komunikasi jaringan (TLS). Proses kunci kriptografi tetap harus mengikuti praktik manajemen kunci yang aman.

## Technical Summary

* **Model Eksekusi**: Berbasis *actor-like concurrency* dengan *event loop* dan *microtask queue* per *isolate*.
* **Transfer Data**: Menggunakan *message passing* asinkron; pada Dart modern, tipe tertentu (seperti `TransferableTypedData`) dapat dipindahkan secara *zero-copy* untuk menekan *overhead* penyalinan.
* **Biaya Inisialisasi**: Membuat *isolate* baru memiliki biaya awal lebih tinggi dibanding `Future` biasa, sehingga `Isolate.run()` cocok untuk tugas jangka pendek/sekali pakai dan `Isolate.spawn()` (atau *isolate pool*) lebih efisien untuk aliran tugas berulang.
* **Penanganan *Error***: Kegagalan yang tidak tertangani di dalam *isolate* dapat diobservasi melalui mekanisme *error port* (`addErrorListener` / `errorsAreFatal`) agar tidak merusak alur pemantauan aplikasi.

## Spesifications

* **Library Standar**: `dart:isolate`
* **Versi Bahasa Pendukung**: Dart 2.x (dengan peningkatan ergonomis `Isolate.run()` sejak Dart 2.19 dan dukungan penuh pada Dart 3.x)
* **Mekanisme Sinkronisasi**: `SendPort`, `ReceivePort`, `Capability`, dan `Future`-based API
* **Prioritas Penghentian (`kill`)**: `Isolate.beforeNextEvent` (default) dan `Isolate.immediate`
* **Target Kompilasi**: *Native* / Dart VM (JIT & AOT); tidak tersedia pada kompilasi JavaScript standar (`dart:js` / *web runtime* tanpa *worker* native)

## Compability

Berikut adalah tabel kompatibilitas **Dart Isolates** pada berbagai platform dan lingkungan eksekusi:

| Platform / Lingkungan | Dukungan `dart:isolate` | Keterangan |
| :--- | :--- | :--- |
| **Dart VM (CLI / Server)** | Didukung Penuh | Mendukung pembuatan banyak *isolate* paralel di berbagai *core* CPU. |
| **Flutter Mobile (Android & iOS)** | Didukung Penuh | Direkomendasikan untuk tugas berat agar *frame rate* UI tetap stabil (60/120 fps). |
| **Flutter Desktop (Windows, macOS, Linux)** | Didukung Penuh | Berjalan secara *native* menggunakan *thread* sistem operasi yang terpisah. |
| **Dart Web / Flutter Web** | Tidak Didukung | Kompilasi ke JavaScript tidak mendukung `dart:isolate`. Sebagai gantinya gunakan *Web Workers* atau `async`/`await`. |
| **Dart 2.19+ / Dart 3.x** | Didukung Penuh | Mendukung sintaks modern `Isolate.run()` dan *zero-copy* transfer untuk tipe data tertentu. |

## Reference

- Dart Team. (n.d.). *Concurrency in Dart*. Dart Documentation. https://dart.dev/language/concurrency
- W3Schools. (n.d.). *Dart tutorial*. Retrieved December 28, 2026, from https://www.w3schools.com/
