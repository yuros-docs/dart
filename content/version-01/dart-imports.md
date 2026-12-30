---
date: 2026-12-27T09:00:00+07:00
title: "dart imports"
group: "dart libraries"
sorts: 2
terms: "programming"
owner: laras kinanthi annanto
description: "cara mengimpor library di dart"
---

## General
**library**, kumpulan kode siap pakai, seperti fungsi, class, dan konstanta. Dart memiliki banyak library. misalnya, matematika; tanggal, file, dan JSON. Untuk menggunakan library, kita bisa meng-***import*** di bagian atas file dengan kata kunci `import`. library core Dart semuanya diawali `dart:`, seperti `dart:math`.

## Attribute
- `import`
- `show`
- `hide`
- `as`

## Example
###  code snipet 1: import
```dart
import 'dart:math';

void main() {
  print(sqrt(64));
}
```
###  code snipet 2
```dart
import 'dart:math' show max;

void main() {
  print(max(55, 98));
}
```
###  code snipet 3
```dart
import 'dart:math' hide Random;

void main() {
  print(sqrt(25));
}
```
###  code snipet 4
```dart
import 'dart:math' as math;

void main() {
  print(math.pow(8, 4));
}
```
###  code snipet 5
```dart
import 'dart:convert';
import 'dart:math';

void main() {
  print(jsonEncode({'nilai': max(50, 100)}));
}
```
## Security and Privacy
Impor hanya library atau package dari sumber terpecaya karna kodenya ikut berjalan di program.

## Technical Summary
`import` ditulis sebelum kode lain
`dart:`, file sendiri ditulis dengan nama filenya
## Spesifications
Bahasa Dart, library bawaan dari Dart SDK

## Compability
| Library | Native | Web |
| --- | --- | --- |
| `dart:math` | bisa | bisa |
| `dart:convert` | bisa | bisa |
| `dart:io` | bisa | tidak bisa |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1 : W3Schools. (n.d.). *Dart imports*. https://www.w3schools.com/dart/dart_libraries.php
- ref 2 : Dart. (n.d.). *Dart's core libraries*. https://dart.dev/libraries
