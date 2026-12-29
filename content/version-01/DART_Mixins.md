---
tanggal: 25 Desember 2026
judul: DART Mixins
kelompok: ""
jenis: 2
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan Dart Mixins beserta contoh kode
---

#### General ####
Dart Mixin adalah cara untuk menyusun kumpulan variabel (field) dan fungsi (method) yang dapat digunakan ulang (reusable) di berbagai class tanpa harus mewarisi satu class induk yang sama. Mixin dideklarasikan menggunakan kata kunci `mixin` dan ditempelkan ke class menggunakan kata kunci `with`.

Mixin tidak dapat diinstansiasi langsung menjadi objek (kecuali menggunakan `mixin class`), karena perannya adalah menambahkan kemampuan ke class lain. Sebagai perbandingan, gunakan `with` (mixin) untuk menambahkan perilaku/kemampuan yang bisa dipakai lintas class (seperti berjalan, mencatat log, atau menghitung), dan gunakan `extends` ketika suatu class memang merupakan jenis spesifik dari class induknya (misalnya `Dog` sebagai turunan `Animal`).

#### Attribute ####
- **Topik**: Dart Mixins (`mixin`, `with`, `on`, `mixin class`)
- **Bahasa Pemrograman**: Dart
- **Kata Kunci Utama**: `mixin`, `with`, `on`, `mixin class`
- **Dapat Diinstansiasi Langsung**: Tidak untuk `mixin` murni; Ya untuk `mixin class`
- **Dukungan *State* / *Field***: Didukung (dapat memiliki variabel/properti dan *method*)
- **Pembatasan Tipe Induk**: Menggunakan klausa `on <SuperClass>` agar mixin hanya dapat dipakai pada turunan *class* tertentu

#### Example ####

##### code snipet 1 #####
Contoh Mixin Dasar — `Mahasiswa` mendapatkan *method* `sapa()` dari `mixin Menyapa`.

```dart
mixin Menyapa {
  void sapa() {
    print('Halo, selamat pagi!');
  }
}

class Mahasiswa with Menyapa {}

void main() {
  Mahasiswa().sapa();
}
```
##### code snipet 2 #####
Contoh Beberapa Mixin Sekaligus — Pelajar memakai lebih dari satu mixin yang dipisahkan koma (with Membaca, Menulis).
```
mixin Membaca {
  void baca() => print('Sedang membaca');
}

mixin Menulis {
  void tulis() => print('Sedang menulis');
}

class Pelajar with Membaca, Menulis {}

void main() {
  var pelajar = Pelajar();
  pelajar.baca();
  pelajar.tulis();
}
```
##### code snipet 3 #####
Contoh Mixin dengan Variabel — Tabungan menyimpan variabel saldo yang nilainya bertambah setiap kali method menabung() dipanggil.
```
mixin Tabungan {
  int saldo = 0;

  void menabung(int jumlah) {
    saldo += jumlah;
    print('Saldo: $saldo');
  }
}

class Siswa with Tabungan {}

void main() {
  var siswa = Siswa();
  siswa.menabung(5000);
  siswa.menabung(2000);
}
```

##### code snipet 4 #####
Contoh Mixin dengan Syarat on — Lembur hanya dapat digunakan oleh class yang merupakan turunan Karyawan (Programmer extends Karyawan with Lembur) dan dapat mengakses properti nama dari Karyawan.
```
class Karyawan {
  String nama;
  Karyawan(this.nama);
}

mixin Lembur on Karyawan {
  void lembur() => print('$nama sedang lembur');
}

class Programmer extends Karyawan with Lembur {
  Programmer(super.nama);
}

void main() {
  Programmer('Budi').lembur();
}
```

##### code snipet 5 #####
Contoh Mixin Class — mixin class Printer dapat diinstansiasi langsung sebagai objek sekaligus digunakan sebagai mixin pada Laptop.
```
mixin class Printer {
  void cetak(String teks) => print('Mencetak: $teks');
}

class Laptop with Printer {}

void main() {
  Printer().cetak('Makalah');
  Laptop().cetak('Laporan');
}
```

#### Security and Privacy ####
* Mixin tidak secara otomatis menyembunyikan data sensitif; pastikan variabel (field) sensitif tidak diekspos secara publik tanpa enkapsulasi atau validasi yang sesuai.
* Jika mixin digunakan pada library atau paket bersama, perhatikan visibilitas identifier di Dart (identifier diawali garis bawah _ bersifat privat per library) serta aturan class modifiers agar subclass eksternal tidak menyalahgunakan kontrak internal.
* Hindari menyimpan state mutable yang tidak terkelola dengan baik pada mixin bersama jika dipakai di banyak instance atau isolate yang berbeda.

#### Technical Summary ####
* Mixin memungkinkan komposisi perilaku (behavior reuse) di berbagai hierarki class tanpa multiple inheritance penuh.
* Jika class menggunakan extends sekaligus with, urutan penulisannya wajib extends terlebih dahulu lalu with (contoh: class Dog extends Animal with Counter).
* Klausa on membatasi pemakaian mixin hanya pada class yang memenuhi tipe tertentu dan memungkinkan mixin mengakses anggota dari tipe tersebut.
* Deklarasi mixin class menggabungkan peran class (bisa dibuat objek langsung) dan mixin (bisa dipakai lewat with).

#### Spesifications ####
* Sintaks Dasar Mixin: mixin NamaMixin { ... }
* Sintaks Penggunaan pada Class: class NamaClass with MixinA, MixinB { ... } atau class Turunan extends Induk with MixinA { ... }
* Sintaks Syarat on: mixin NamaMixin on TipeInduk { ... }
* Sintaks mixin class: mixin class NamaGabungan { ... } (memerlukan Dart versi 3.0 atau lebih baru)
* Batasan: Mixin murni tidak memiliki konstruktor generatif dan tidak memakai extends.

#### Compability ####
|Teknologi / Fitur|Tingkat Kompatibilitas|Catatan Penggunaan|
|-----------------|----------------------|------------------|
|Dart SDK (>= 3.0)|Penuh|Mendukung mixin, with, klausa on, serta mixin class dan class modifiers|
|Dart SDK (< 3.0)|Parsial|Mendukung mixin, with, dan on, namun mixin class diperkenalkan pada Dart 3.0|
|Flutter Framework|Penuh|Umum dipakai untuk berbagi perilaku antar widget / state / controller|
|Pewarisan Tunggal (extends)|Kompatibel|Ditulis sebelum with (extends ... with ...)|

#### Reference ####
W3Schools. (t.t.). Dart mixins. Diakses 25 Desember 2026, dari https://www.w3schools.com/dart/dart_mixins.php
