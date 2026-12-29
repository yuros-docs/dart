
|date: |2026-12-24T09:00:00+07:00|
|---------|---------|
|title: |Dart HOME, Dart INTRO, dan Dart GET STARTED|
|group:|Dart Programming|
|sorts:| 1|
|terms:|programing"|
|owner:|Ideta Aicida Nurhaliza|
|description:|Dokumentasi lengkap mengenai pengenalan bahasa pemrograman Dart (Dart HOME), sejarah dan fungsi Dart serta alasan penggunaannya (Dart INTRO), dan langkah awal memulai pemrograman Dart melalui instalasi Dart SDK, pembuatan file, serta menjalankan program beserta contoh kode.|

## DART HOME
Dart adalah bahasa Flutter, yang membangun aplikasi untuk Android, iOS, web, dan desktop dari satu basis kode.Dart mudah dibaca jika Anda bisa JavaScript, Java, C#, atau Kotlin.
Null safety dan sistem tipe yang kuat menemukan banyak kesalahan sebelum program berjalan.
### 5 Contoh DART HOME:
1. Menampilkan tulisan Hello World

``` 
void main() {
  print('Hello World');
}
``` 

2. Menampilkan nama ke layar

void main() {

  print('Nama saya Aicida');
  
}

3. Menampilkan hasil penjumlahan 10 dan 5

void main() {

  print(10 + 5);
  
}

4. Menyimpan nama dalam variabel dan menampilkannya

void main() {

  var nama = 'Alya';
  
  print(nama);
  
}

5. Menampilkan beberapa informasi secara berurutan

void main() {

  print('Program Studi Ilmu Perpustakaan');
  
  print('Fakultas Adab dan Humaniora');
  
  print('UIN Jakarta');
  
}

## DARK INTRO
Dart adalah bahasa pemrograman yang dibuat oleh Google.Google pertama kali menampilkan Dart pada tahun 2011.Dart 1.0 keluar pada 2013, dan Dart 3 keluar pada 2023.Dart gratis dan open source.

Dart digunakan untuk:
Aplikasi mobile untuk Android dan iOS, dengan Flutter
Aplikasi web
Aplikasi desktop untuk Windows, macOS, dan Linux
Alat dan server baris perintah

Dark dan Flutter
Flutter adalah toolkit dari Google untuk membangun aplikasi.Dengan Flutter, Anda menulis satu aplikasi, dan aplikasi itu berjalan di ponsel, browser, dan desktop.Semua aplikasi Flutter ditulis dengan Dart.Inilah alasan utama mengapa banyak orang belajar Dart.

### Alasan menggunkan Dark
- Dart mudah dibaca, dan sintaksnya mirip JavaScript, Java, dan C#
- Dart memiliki null safety: kompiler mencegah Anda menggunakan nilai yang hilang () secara tidak sengajanull
- Dart memiliki sistem tipe yang kuat, sehingga banyak kesalahan ditemukan sebelum program berjalan
- Dart dapat mengompilasi ke kode native yang cepat, ke JavaScript, dan ke WebAssembly
- Dart memiliki koleksi paket gratis yang besar di pub.dev

### 5 Contoh DARK INTRO
1. Menggunakan tipe data String untuk menyimpan teks

void main() {
   
  String nama = 'Aicida';
  
  print(nama);
  
}


2. Menggunakan tipe data int untuk menyimpan bilangan bulat

void main() {

  int umur = 20;
  
  print(umur);
  
}

3. Menggunakan double untuk menyimpan angka desimal

void main() {

  double tinggi = 160.5;
  
  print(tinggi);
  
}

4. Tanda ? memungkinkan variabel String memiliki nilai null

void main() {

  String? alamat;
  
  print(alamat);
  
}

5. Menggunakan variabel String dan Boolean untuk menyimpan informasi

void main () {

  String aplikasi = 'Perpustakaan Digital';
  
  bool aktif = true;

  print(aplikasi);
  
  print(aktif);
  
}

## DART GET STARTED
Jika ingin menjalankan Dart pada komputer sendiri, pengguna perlu menginstal Dart SDK (Software Development Kit). SDK merupakan kumpulan alat yang diperlukan untuk menjalankan dan membangun program.

Instalasi Dart dapat dilakukan melalui beberapa cara:
- Windows menggunakan Winget.
- macOS menggunakan Homebrew.
- Linux mengikuti petunjuk instalasi sesuai sistem operasi.
Setelah instalasi selesai, pengguna dapat memeriksa versi Dart melalui terminal dengan perintah dart --version.

Program Dart pertama dapat dibuat dalam file bernama main.dart, kemudian dijalankan menggunakan perintah dart run main.dart.

### 5 Contoh DART GET STARTED
1. Program sederhana untuk menguji apakah Dart dapat dijalankan

void main() {

  print('Hello World');
  
}

2. Menampilkan versi Dart SDK yang telah terinstal

dart --version

3. Menjalankan program yang tersimpan dalam file main.dart

dart run main.dart

4. Membuat program sederhana untuk menampilkan identitas mahasiswa

void main() {

  print('Nama: Aicida');
  
  print('Kelas: 3C');
  
  print('Jurusan: Ilmu Perpustakaan');
  
}

5. Menjalankan operasi penjumlahan menggunakan Dart

void main() {

  int angka1 = 15;
  
  int angka2 = 10;


  print(angka1 + angka2);
  
}

