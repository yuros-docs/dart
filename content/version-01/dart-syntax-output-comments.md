- - -
**Date:** 2026-12-26 
**Title:** Dart Syntax, Output dan Comments
**Group:** 3C 
**Sorts:** 2 
**Terms:** Programming 
**Owner:** Aulia Hersyafira Harahap (1251170020) 
**Description:** Penjelasan singkat mengenai Dart Syntax, Dart Output, Dart Comments.
- - -

### **General**
Dart adalah bahasa pemrograman open-source berorientasi objek yang dikembangkan oleh Google dan pertama kali diperkenalkan pada 2011. Dart umumnya dipakai bersama Flutter untuk membuat aplikasi mobile. Syntax adalah aturan penulisan kode. Setiap program Dart dimulai dari fungsi main(), dan kode di dalam kurung kurawal {} dijalankan dari atas ke bawah. Output adalah hasil yang ditampilkan program, biasanya dengan fungsi print(). Comments adalah teks di dalam kode yang diabaikan Dart, berguna untuk menjelaskan kode.
 
### **Attribute**
| Istilah | Keterangan |
| --- | ---  |
| main( ) | fungsi tempat program mulai dijalankan |
| void | fungsi tidak mengembalikan nilai |
| ; | penutup setiap pernyataan (*statement*) |
| { } | pembatas isi fungsi |
| print( ) | menampilkan nilai lalu pindah baris | 
| stdout.write( ) | menampilkan teks tanpa pindah baris, memerlukan dart:io |
| \n | membuat baris baru di dalam teks |
| $nama | menyisipkan nilai variabel ke dalam teks |
| // | komentar satu baris |
| /* */ | komentar banyak baris |
| /// | komentar dokumentasi |

### **Example:**
1. Struktur dasar program: 

void main() {
  print('Halo Dunia');
  }

2. Mencetak angka dan hasil hitungan: 

void main() {
  print(2026);
  print(4 * 5); // hasil: 20
}

3. Menyisipkan variabel ke dalam teks:

void main() {
  var nama = 'Rina';
  print('Nama saya $nama');
}

4. Mencetak dalam satu baris:

import 'dart:io';

void main() {
  stdout.write('Belajar ');
  stdout.write('Dart');
}

5. Tiga jenis komentar:

/// Program untuk menyapa pengguna.
void main() {
  // komentar satu baris
  /* komentar
     banyak baris */
  print('Selamat datang');
}

### **Security and Privacy**
Fungsi `print()` pada Dart digunakan untuk menampilkan output, sehingga programmer dapat menentukan data apa saja yang ditampilkan. Jika hanya data yang diperlukan yang dimasukkan ke dalam `print()`, maka data lainnya tidak akan ikut tampil di output. Hal ini membantu menjaga privasi data yang dimiliki. Comments pada Dart hanya diabaikan saat program dijalankan dan tidak berfungsi sebagai pengaman data, karena isinya tetap bisa dibaca oleh siapa pun yang membuka kode. Oleh sebab itu, informasi rahasia seperti kata sandi sebaiknya tidak ditulis di dalam komentar.

### **Technical Summary**
Setiap pernyataan Dart wajib diakhiri titik koma, jika tidak program gagal dijalankan. Spasi dan baris kosong tambahan tidak berpengaruh. Fungsi print() hanya menerima satu nilai, sehingga beberapa teks perlu digabung dengan + atau interpolasi. Komentar tidak mengubah jalannya program. 

### **Specifications**
Sumber yang digunakan tidak mencantumkan spesifikasi versi atau perangkat tertentu. Secara teknis, program Dart memerlukan fungsi main() sebagai titik awal, dan library dart:io perlu diimpor jika menggunakan stdout.write(). 

#### **Compability**
| Platform atau teknologi | Keterangan |
| --- | --- |
| Android dan iOS | didukung bersama Flutter dengan satu kode sumber |
| Web | didukung, dapat diterjemahkan ke JavaScript | 
| Desktop | dapat dibuat dengan Flutter |
| Server | untuk API dan layanan lain | 
| Command line | untuk membuat *command-line tools* |

### **Reference**
[RevoU. (n.d.). *Dart.*](https://www.revou.co/id/kosakata/dart)

[W3Schools. (n.d.). *Dart comments.*](https://www.w3schools.com/dart/dart_comments.php)

[W3Schools. (n.d.). *Dart output.*](https://www.w3schools.com/dart/dart_output.php)

[W3Schools. (n.d.). *Dart syntax.*](https://www.w3schools.com/dart/dart_syntax.php)
