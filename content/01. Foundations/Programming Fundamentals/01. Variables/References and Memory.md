---
title: References & Memory
tags:
  - programming-fundamentals
  - variables
  - memory
---

## Gambaran Umum

Operasi `b = a` terlihat sama pada beberapa bahasa, tetapi efek perubahan setelahnya bergantung pada tipe dan aturan bahasa. Perhatikan apakah hasilnya berperilaku seperti nilai mandiri atau dua reference ke objek bersama. [1][2][3]

## Tujuan Belajar

- Membedakan reference, penyalinan nilai, dan aliasing.
- Menjelaskan hasil gambar yang memperlihatkan dua salinan array.
- Memakai model stack dan heap tanpa menganggap lokasi fisik ditentukan sintaks.

## Prasyarat

Pahami binding dari [[01. Foundations/Programming Fundamentals/01. Variables/Values and Data Types|Values & Data Types]].

## 32. References & Object References

**Reference** adalah nilai yang merujuk entitas lain. Reference Java memungkinkan program mengakses objek atau array dan tidak memberi operasi aritmetika alamat seperti pointer C. Assignment dapat menyalin nilai reference tanpa menyalin objeknya. [1]

## 33. Value vs Reference Semantics

Pada **value semantics**, hasil penyalinan berperilaku sebagai nilai mandiri. Contoh pada gambar `a` dan `b` berisi `[81, 82, 83]` dapat dimodelkan dengan array `Int` Swift: setelah `b = a`, perubahan `b[0]` tidak mengubah `a[0]`. Implementasi dapat menunda penyalinan fisik, misalnya dengan copy-on-write, selama perilakunya tetap sama. [2]

Pada **reference semantics**, dua nama dapat mengakses objek yang sama, seperti jika list Python disalin dengan assignment saja. Ini tidak sama dengan **pass by reference**: sebuah bahasa dapat meneruskan nilai reference tanpa memberi pemanggil dan callee satu binding variabel yang sama. [1][3]

```mermaid
flowchart LR
  A["Value semantics: a"] --> V1["Nilai 81, 82, 83"]
  B["Value semantics: b"] --> V2["Nilai mandiri 81, 82, 83"]
  C["Assignment reference: x"] --> O["Satu objek list"]
  D["Assignment reference: y"] --> O
```

Diagram menunjukkan perilaku yang diamati, bukan janji bahwa blok fisik selalu terpisah sejak assignment.

## 34. Aliasing

**Aliasing** terjadi saat beberapa nama atau jalur akses merujuk objek yang sama. Pada Python, shallow copy membuat wadah baru tetapi tidak otomatis menyalin objek bersarang. Deep copy menelusuri komponen untuk menyalin lebih dalam sesuai aturan tipe; ia tidak menjanjikan semua entitas identik bisa atau harus disalin. [3][4]

### Contoh Praktis: Assignment dan Salinan Dangkal

```python
a = [[81, 82, 83]]
b = a
c = a.copy()

b[0][0] = 90
assert a == [[90, 82, 83]]
assert c == [[90, 82, 83]]  # List bagian dalam dibagi.

c.append([7])
assert len(a) == 1 and len(c) == 2
```

`a` dan `b` menunjuk wadah luar yang sama. `c` punya wadah luar berbeda, tetapi list bagian dalam masih dibagi. [4]

## 35. Stack & Heap Memory Model

Dalam model JVM, setiap thread memiliki stack yang menyimpan **frame** pemanggilan. Frame punya slot lokal yang dapat memuat nilai primitif atau reference. Heap adalah area runtime tempat instance dan array dialokasikan dalam model tersebut. Reference lokal pada frame berbeda dari objek yang ditunjuk; JVM tidak mewajibkan tata letak fisik tertentu. Hindari aturan mutlak “semua nilai di stack, semua reference di heap”. [1][5]

## Inti Materi

- Copy pada level nilai dapat berbeda dari copy pada level penyimpanan fisik.
- Dua reference ke satu objek dapat memperlihatkan mutasi yang sama.
- Salinan dangkal memisahkan wadah luar, bukan seluruh isi bersarang.

## Latihan Mandiri

1. Dalam contoh Swift, apakah mengubah `b[0]` mengubah `a[0]`?
2. Mengapa `c` melihat angka `90` meski `c is not a`?
3. Apakah reference di slot lokal JVM otomatis berarti objeknya ada di frame yang sama?

<details>
<summary>Kunci jawaban</summary>

1. Tidak, karena array `Int` memiliki value semantics.
2. Salinan dangkal hanya menyalin wadah luar. List bagian dalam masih merupakan objek bersama.
3. Tidak. Slot menyimpan nilai reference; instance merupakan entitas terpisah dalam model runtime.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/01. Variables/index|Variables]]
- [[01. Foundations/Programming Fundamentals/01. Variables/Mutability and Constants|Mutability & Constants]]
- [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]]

## Referensi

1. Oracle, _Java Language Specification_, Java SE 21, [Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html).
2. The Swift Project, _The Swift Programming Language_, [Structures and Classes](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/classesandstructures/), bagian value dan reference types.
3. Python Software Foundation, [Data model](https://docs.python.org/3/reference/datamodel.html) dan [Simple statements](https://docs.python.org/3/reference/simple_stmts.html).
4. Python Software Foundation, [`copy` — Shallow and deep copy operations](https://docs.python.org/3/library/copy.html).
5. Oracle, _Java Virtual Machine Specification_, Java SE 21, [Run-Time Data Areas and Frames](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html).
