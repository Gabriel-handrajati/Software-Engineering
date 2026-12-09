---
title: Mutability & Constants
tags:
  - programming-fundamentals
  - variables
  - immutability
---

## Gambaran Umum

Ketika dua nama menunjuk list yang sama, mengganti salah satu binding tidak berpengaruh pada list lama, tetapi mengubah isi list dapat terlihat lewat kedua nama. Bedakan pula binding yang tidak bisa diganti dari objek yang tidak bisa diubah. [1][2]

## Tujuan Belajar

- Memprediksi hasil mutasi dan reassignment.
- Membedakan read-only binding dari immutable object.
- Menjelaskan batas shallow dan deep immutability.

## 26. Mutability

Objek **mutable** dapat berubah setelah dibuat tanpa berganti identitas. `list.append()` mengubah list Python yang sama; pemegang reference lain dapat melihat elemen baru. [1]

## 27. Immutability

Objek **immutable** tidak dapat diubah menurut aturan tipenya. String Python tidak dapat ditulis pada indeks. Membuat string hasil operasi lalu mengikat nama padanya tidak mengubah string lama. [1]

## 28. Reassignment vs Mutation

**Reassignment** mengarahkan nama ke nilai lain. **Mutation** mengubah objek yang sama. Untuk menunjukkan analogi nilai `10 → 20` pada gambar, contoh memakai isi list: integer Python sendiri immutable, jadi integer `10` tidak dimutasi menjadi `20`. [1][2]

```python
a = [10]
b = a
a[0] = 20
assert b == [20] and a is b

a = [30]
assert a == [30] and b == [20] and a is not b
```

Diagram menunjukkan keadaan setelah kedua tindakan. List yang masih dirujuk `b` mempertahankan hasil mutasi; hanya `a` yang menunjuk list baru. Operator `is` menguji identitas, berbeda dari `==` yang pada list membandingkan isi. [1][2]

```mermaid
flowchart LR
  A["a setelah reassignment"] --> N["List baru: 30"]
  B["b tetap menunjuk list awal"] --> O["List awal setelah mutasi: 20"]
```

## 29. Constants & Read-only Bindings

JavaScript `const` mencegah binding diberi nilai baru. Pada `const daftar = [];`, `daftar = []` ditolak, tetapi `daftar.push("buku")` tetap bisa mengubah array. Dengan kata lain, aturan binding dan aturan isi objek perlu dilihat terpisah. [3]

## 30. Mutable vs Immutable Types

List dan dictionary Python mutable. Integer, string, dan tuple immutable. Tuple tidak mengizinkan penggantian slotnya, tetapi slot dapat menunjuk list yang mutable. Pilih tipe berdasarkan kebutuhan: mutasi langsung dapat berguna untuk membangun data, sedangkan nilai immutable memudahkan berbagi tanpa perubahan langsung. [1]

## 31. Shallow vs Deep Immutability

**Shallow immutability** membatasi perubahan pada lapisan luar; **deep immutability** juga membatasi perubahan pada objek bersarang yang relevan. `Object.freeze()` JavaScript bersifat shallow: membekukan `{ pengaturan: { tema: "gelap" } }` mencegah penggantian properti `pengaturan`, tetapi objek `pengaturan` masih bisa diubah jika tidak ikut dibekukan. Membuat shallow copy juga tidak membekukan objek yang dibagi. [1][3]

## Inti Materi

- Reassignment mengganti binding, sedangkan mutasi mengubah objek.
- Binding read-only tidak menjamin objeknya immutable.
- Periksa objek bersarang sebelum menganggap data aman dibagi sebagai snapshot.

## Latihan Mandiri

1. Pada contoh, apakah `a[0] = 20` mengganti identitas list?
2. Mengapa `push()` bisa bekerja pada array yang dideklarasikan dengan `const`?
3. Apakah tuple yang berisi list membuat isi list tidak bisa berubah?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Isi list berubah, tetapi `a` dan `b` masih menunjuk objek yang sama saat itu.
2. `push()` mengubah objek array tanpa mengganti binding.
3. Tidak. Slot tuple tetap menunjuk list tersebut, dan list masih mutable.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/01. Variables/index|Variables]]
- [[01. Foundations/Programming Fundamentals/01. Variables/References and Memory|References & Memory]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Pure Functions and Immutability|Pure Functions & Immutability]]

## Referensi

1. Python Software Foundation, [Data model](https://docs.python.org/3/reference/datamodel.html), bagian objects, values, dan mutability.
2. Python Software Foundation, [Simple statements](https://docs.python.org/3/reference/simple_stmts.html), bagian assignment.
3. MDN Web Docs, [`const`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const) dan [`Object.freeze()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze).
