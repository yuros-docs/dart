# 2. Materi Dart


## 2.1. DART HOME

**Sumber:** [https://www.w3schools.com/dart/index.php](https://www.w3schools.com/dart/index.php)

Dart adalah bahasa pemrograman gratis dan open-source dari Google. Dart dipakai untuk Flutter, aplikasi web, desktop, server, dan command-line tools.


### Contoh 1 — Program Hello World

```dart
void main() {
  print('Hello World');
}
```

> Penjelasan: main() adalah titik mulai program Dart.


### Contoh 2 — Variabel nama

```dart
void main() {
  var nama = 'Alya';
  print(nama);
}
```

> Penjelasan: var memungkinkan Dart menyimpulkan tipe data.


### Contoh 3 — Operasi angka

```dart
void main() {
  var a = 8;
  var b = 2;
  print(a + b);
}
```

> Penjelasan: Operator + menjumlahkan dua angka.


### Contoh 4 — List sederhana

```dart
void main() {
  var warna = ['merah', 'biru'];
  print(warna[0]);
}
```

> Penjelasan: List menyimpan beberapa nilai berurutan.


### Contoh 5 — Fungsi

```dart
String sapa(String nama) => 'Halo $nama';
void main() {
  print(sapa('Dart'));
}
```

> Penjelasan: Fungsi menerima parameter dan mengembalikan string.


## 2.2. DART INTRO

**Sumber:** [https://www.w3schools.com/dart/dart_intro.php](https://www.w3schools.com/dart/dart_intro.php)

Dart dibuat Google, bersifat open-source, dan menjadi bahasa utama Flutter. Dart memiliki strong type system, null safety, sintaks yang mudah dibaca, serta mendukung aplikasi mobile, web, desktop, server, dan CLI.


### Contoh 1 — Tipe data eksplisit

```dart
void main() {
  String nama = 'Dart';
  int tahun = 2011;
  print('$nama: $tahun');
}
```

> Penjelasan: String dan int menyatakan tipe data secara jelas.


### Contoh 2 — Null safety

```dart
void main() {
  String? catatan;
  print(catatan);
}
```

> Penjelasan: Tanda ? mengizinkan variabel berisi null.


### Contoh 3 — Kondisi if

```dart
void main() {
  int nilai = 85;
  if (nilai >= 75) print('Lulus');
}
```

> Penjelasan: if menjalankan blok ketika kondisi benar.


### Contoh 4 — Async sederhana

```dart
Future<void> main() async {
  await Future.delayed(Duration(seconds: 1));
  print('Selesai');
}
```

> Penjelasan: async dan await digunakan untuk operasi asynchronous.


### Contoh 5 — Class

```dart
class Buku {
  String judul;
  Buku(this.judul);
}
void main() => print(Buku('Dart').judul);
```

> Penjelasan: Class membentuk objek dengan property judul.


## 2.3. DART GET STARTED

**Sumber:** [https://www.w3schools.com/dart/dart_getstarted.php](https://www.w3schools.com/dart/dart_getstarted.php)

Dart dapat dicoba melalui editor browser tanpa instalasi. Untuk komputer lokal, pasang Dart SDK, cek versinya, buat file main.dart, lalu jalankan dengan dart run.


### Contoh 1 — Instalasi Windows

```dart
winget install --id=Google.DartSDK -e
```

> Penjelasan: Memasang Dart SDK dengan winget.


### Contoh 2 — Cek versi

```dart
dart --version
```

> Penjelasan: Memastikan SDK Dart sudah tersedia di PATH.


### Contoh 3 — Menjalankan file

```dart
dart run main.dart
```

> Penjelasan: Menjalankan program Dart dari terminal.


### Contoh 4 — Kompilasi executable

```dart
dart compile exe main.dart -o hello.exe
```

> Penjelasan: Menghasilkan program executable.


### Contoh 5 — Membuat project

```dart
dart create my_app
cd my_app
dart run
```

> Penjelasan: Membuat struktur project Dart lalu menjalankannya.




