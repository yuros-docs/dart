---
date: 2026-12-28 23:13:00 +0700
title: Dart Streams
group: Dart
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan dart Streams
---

## General
Streams memberi banyak nilai secara bertahap, sedangkan Future hanya satu.

## Attribute
- async* dan yield: membuat streams
- await for: membaca isi stream
- listen(): berlangganan streams
  
## Example
### Code Snippet 1
```dart
Stream.fromIterable([1, 2, 3]).listen(print);
```

### Code Snippet 2
```dart
Stream.value('Halo').listen(print);
```

### Code Snippet 3
```dart
Stream.fromIterable([1, 2, 3, 4])
  .where((n) => n.isEven)
  .listen(print);
```
  
### Code Snippet 4
```dart
Stream.fromIterable([1, 2])
  .map((N) => n * 10)
  .listen(print);
```

### Code Snippet 5
```dart
Stream<int> angka() async* {
  yield 1;
  yield 2;
}
```

## Security and Privacy
Jangan cetak data pribadi ke log, dan batalkan listen kalau sudah tidak dipakai.

## Technical Summary
Stream dipakai untuk proses asynchronous dengan banyak data.

## Specifications
Dart SDK atau DartPad.

## Compatibility
| Teknologi | Status |
| --- | --- |
| Flutter | Didukung |
| Dart Web, server, CLI | Didukung |

## Reference
https://www.w3schools.com/dart/dart_streams.php
