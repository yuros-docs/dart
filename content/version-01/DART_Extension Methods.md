---
tanggal: 25 Desember 2026
judul: DART Extension Methods
kelompok: ""
jenis: 2
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan DART Extension Methods beserta contoh kode
---

#### General ####
Dart Extension Method adalah fitur untuk menambahkan method, getter, setter, atau operator baru ke tipe data yang sudah ada (seperti String, int, atau List) tanpa mengubah class aslinya maupun membuat subclass. Analogi sederhananya seperti memasang aksesori pada ponsel: fitur bertambah tanpa membongkar perangkat utamanya.

Extension dapat diberi nama (untuk digunakan lintas file melalui import dan membantu mengatasi konflik nama) maupun tanpa nama (unnamed extension, yang cakupannya terbatas pada library/file tempat ia ditulis).

#### Attribute ####
* Topik: Dart Extension Methods
* Bahasa Pemrograman: Dart
* Kata Kunci Utama: extension, on, get
* Target Tipe: Tipe bawaan (String, int, List<T>, dll.) maupun tipe kustom
* Anggota yang Didukung: Method, getter, setter, dan operator
* Penambahan Instance Field Baru: Tidak didukung (tidak menambah variabel instance baru pada objek)

#### Example ####
##### code snipet 1 #####
Contoh Extension pada String — Menambahkan method sapa() pada tipe String menggunakan referensi this.
```
extension Sapaan on String {
  String sapa() => 'Halo, $this!';
}

void main() {
  print('Anna'.sapa());
}
```

##### code snipet 2 #####
Contoh Extension pada int — Menambahkan method kuadrat() pada tipe int untuk menghitung pangkat dua.
```
extension Hitung on int {
  int kuadrat() => this * this;
}

void main() {
  print(7.kuadrat());
}
```
##### code snipet 3 #####
Contoh Method dengan Parameter — Menambahkan method lulus(int batas) pada int untuk memeriksa apakah nilai memenuhi batas minimal.
```
extension Nilai on int {
  bool lulus(int batas) => this >= batas;
}

void main() {
  print(80.lulus(70));
  print(60.lulus(70));
}
```

##### code snipet 4 #####
Contoh Getters dalam Extension — Menambahkan getter awalKapital pada String sehingga dipanggil tanpa tanda kurung.
```
extension Kapital on String {
  String get awalKapital => '${this[0].toUpperCase()}${substring(1)}';
}
void main() {
  print('budi'.awalKapital);
}
```

##### code snipet 5 #####
Contoh Extension pada List — Menambahkan getter totalHarga pada List<int> menggunakan fold untuk menjumlahkan seluruh elemen.
```
extension Belanja on List<int> {
  int get totalHarga => fold(0, (jumlah, harga) => jumlah + harga);
}

void main() {
  var keranjang = [5000, 10000, 2500];
  print(keranjang.totalHarga);
}
```

#### Security and Privacy ####
* Validasi input sangat penting saat membuat extension pada tipe primitif atau koleksi (misalnya memastikan String tidak kosong sebelum mengakses indeks [0] atau substring(1) agar tidak memicu runtime error/range error).
* Hindari memasukkan logika autentikasi, token sensitif, atau operasi privasi kritis ke dalam extension generik yang mudah terpanggil secara implisit di seluruh scope impor.
* Jika dua library mengimpor extension dengan nama method yang bentrok, atur visibilitasnya dengan show atau hide agar pemanggilan fungsi tetap deterministik.

#### Technical Summary ####
* Extension bekerja berdasarkan tipe statis (static type) ekspresi, sehingga tidak dapat dipanggil pada variabel bertipe dynamic saat runtime.
* Di dalam badan extension, this merujuk pada objek dari tipe yang diperluas.
* Getter diakses tanpa tanda kurung (), sedangkan method dapat menerima parameter sesuai kebutuhan.
* Extension tanpa nama hanya berlaku di file/library lokal, sedangkan extension bernama dapat diimpor ke file lain dan dirujuk secara eksplisit jika terjadi konflik nama.

#### Spesifications ####
* Sintaks Umum Extension:
```
extension NamaExtension on TipeData {
  // methods, getters, setters, operators
}
```

* Sintaks Extension Tanpa Nama: extension on TipeData { ... } 
* Sintaks Getter: TipeKembalian get namaGetter => ekspresi;
* Resolusi Konflik: Menggunakan show / hide saat import atau pemanggilan eksplisit melalui nama extension.

#### Compability ####
|Teknologi / Fitur|Tingkat Kompatibilitas|Catatan Penggunaan|
|-----------------|----------------------|------------------|
|Dart SDK (>= 2.7)|Penuh|Extension methods diperkenalkan sejak Dart 2.7 dan terus didukung di versi terbaru|
|Tipe Bawaan (String, int, List, dll.)|Penuh|Dapat memperluas tipe inti maupun tipe kustom|
|Tipe dynamic|Tidak Didukung saat Runtime|Pemanggilan extension pada dynamic akan menimbulkan runtime error|
|Flutter Framework|Penuh|Sering dipakai untuk helper formatting teks, angka, ukuran padding, atau koleksi|

#### Reference ####
W3Schools. (t.t.). Dart extension methods. Diakses 25 Desember 2026, dari https://www.w3schools.com/dart/dart_extension_methods.php
