---
title: Functional Functions
tags:
  - programming-fundamentals
  - functional-programming
  - functions
---

## Gambaran Umum

Jika fungsi dapat dipakai sebagai nilai, program dapat memilih operasi saat runtime, mengirimnya sebagai argumen, atau merangkai beberapa operasi menjadi satu fungsi. Ini mendasari contoh `map` → `filter` → `reduce` dan perbedaan urutan antara `compose` dan `pipe`. [1][2]

## Tujuan Belajar

- Membedakan first-class function, higher-order function, lambda, dan closure.
- Menelusuri `map`, `filter`, dan `reduce`.
- Membedakan currying, partial application, dan komposisi.

## Prasyarat

Pahami argumen dan scope dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Inputs and Outputs|Function Inputs & Outputs]] dan [[01. Foundations/Programming Fundamentals/02. Functions/Function Scope and Execution|Function Scope & Execution]].

## 6. First-Class Functions

Fungsi **first-class** dapat dipakai seperti nilai lain: disimpan pada variabel, diteruskan ke fungsi lain, dan dikembalikan. Di Python, `operasi = abs` menyimpan fungsi, sedangkan `operasi(-4)` memanggilnya dan memberi `4`. [1]

## 7. Higher-Order Functions

**Higher-order function** menerima fungsi sebagai argumen atau mengembalikan fungsi sebagai hasil. `map()` menerapkan transformasi pada tiap elemen, `filter()` mempertahankan elemen yang memenuhi predikat, dan `functools.reduce()` menggabungkan urutan secara bertahap memakai fungsi accumulator. Di Python, `map()` dan `filter()` menghasilkan iterator; `reduce()` mengonsumsi urutan untuk menghasilkan nilai akhir. [1][2]

```python
from functools import reduce
from operator import add


angka = [1, 2, 3, 4]
kuadrat = map(lambda nilai: nilai * nilai, angka)
kuadrat_genap = filter(lambda nilai: nilai % 2 == 0, kuadrat)
total = reduce(add, kuadrat_genap, 0)
```

Diagram memperlihatkan nilai yang mengalir, bukan list perantara yang wajib dibuat. Nilai awal `0` pada `reduce()` juga menetapkan hasil ketika tidak ada item yang lolos filter. Karena filter bekerja **setelah** map, predikat membaca nilai hasil transformasi; memindahkan filter sebelum map belum tentu setara. [1][2]

```mermaid
flowchart LR
  A["Masukan: 1, 2, 3, 4"] --> B["Map kuadrat: 1, 4, 9, 16"]
  B --> C["Filter genap: 4 dan 16"]
  C --> D["Reduce penjumlahan dari 0: 20"]
```

## 8. Lambda Expressions

`lambda` di Python membuat fungsi kecil dengan satu ekspresi sebagai body. `lambda nilai: nilai * nilai` setara untuk tujuan perhitungan ini dengan fungsi `def` yang mengembalikan kuadrat. Jika langkah atau dokumentasinya mulai panjang, `def` dengan nama deskriptif lebih mudah dibaca. [1][3]

## 9. Closures

**Closure** adalah fungsi yang masih dapat mengakses binding dari scope pembungkus. Pada contoh berikut, `pajak` tetap memiliki akses ke `faktor` setelah `skala()` selesai. Closure tidak selalu menyalin nilai saat fungsi dibentuk; beberapa fungsi yang menangkap binding loop yang sama bisa membaca nilai akhirnya ketika dipanggil. [3][4]

```python
def skala(faktor):
    def terapkan(nilai):
        return nilai * faktor
    return terapkan


pajak = skala(2)
```

## 10. Currying

**Currying** menyajikan fungsi banyak argumen sebagai rangkaian fungsi satu argumen. Misalnya, operasi dua argumen `kali(faktor, nilai)` dapat disajikan sebagai `skala(faktor)(nilai)`. Pemanggilan `skala(2)(10)` menjadi `20`. Python tidak otomatis mengubah setiap fungsi dua argumen ke bentuk ini. [1][3]

## 11. Partial Application

**Partial application** mengisi sebagian argumen pada fungsi yang sudah ada, menghasilkan callable yang menunggu sisanya. `partial(pow, 2)` mengikat basis `2`, sehingga memanggil hasilnya dengan `3` memberi `8`. Currying mengubah bentuk antarmuka menjadi rangkaian fungsi unary; partial application menetapkan sebagian masukan tertentu dan dapat menyisakan lebih dari satu argumen. [2]

## 12. Function Composition

**Composition** membuat fungsi baru dengan memasukkan hasil satu fungsi ke fungsi berikutnya. Gunakan definisi urutan secara eksplisit: pada konvensi gambar, `compose(a, b, c)(x)` berarti `a(b(c(x)))`, sedangkan `pipe(a, b, c)(x)` berarti `c(b(a(x)))`. Nama API pustaka bisa berbeda; periksa kontraknya. [1]

```python
def tambah_1(x):
    return x + 1


def kali_2(x):
    return x * 2


def kurang_3(x):
    return x - 3


def compose(a, b, c):
    return lambda x: a(b(c(x)))


def pipe(a, b, c):
    return lambda x: c(b(a(x)))
```

Untuk input `5`, `compose(tambah_1, kali_2, kurang_3)` menjalankan `5 → 2 → 4 → 5`, sedangkan `pipe(tambah_1, kali_2, kurang_3)` menjalankan `5 → 6 → 12 → 9`. Urutan penting, dan nilai balik tiap tahap harus cocok dengan masukan tahap berikutnya.

## Inti Materi

- First-class menjelaskan status fungsi sebagai nilai; higher-order menjelaskan operasi yang memakai fungsi sebagai input atau hasil.
- Closure mempertahankan akses ke binding; currying dan partial application membentuk pemanggilan baru dengan cara berbeda.
- `map`, `filter`, `reduce`, `compose`, dan `pipe` perlu dibaca menurut urutan transformasinya.

## Latihan Mandiri

1. Apa perbedaan `operasi = abs` dan `operasi = abs(-4)`?
2. Pada pipeline kuadrat, apa nilai yang masuk ke `reduce()`?
3. Mengapa `partial(pow, 2)(3)` bukan contoh mengubah `pow` menjadi rangkaian fungsi unary?
4. Berapa hasil `pipe(tambah_1, kali_2, kurang_3)(0)`?

<details>
<summary>Kunci jawaban</summary>

1. Yang pertama menyimpan fungsi; yang kedua menyimpan hasil `4`.
2. `4` dan `16`, dengan accumulator awal `0`.
3. `partial` mengikat nilai basis tertentu. Ia tidak mendefinisikan bentuk umum `pow(a)(b)` untuk semua masukan.
4. `0 → 1 → 2 → -1`.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/04. Functional Programming/index|Functional Programming]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/FP Fundamentals|FP Fundamentals]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Pure Functions and Immutability|Pure Functions & Immutability]]

## Referensi

1. Python Software Foundation, [Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html), Python 3.
2. Python Software Foundation, [`functools`](https://docs.python.org/3/library/functools.html), bagian `partial()` dan `reduce()`.
3. Python Software Foundation, [Expressions](https://docs.python.org/3/reference/expressions.html) dan [Execution model](https://docs.python.org/3/reference/executionmodel.html), Python 3.
4. Python Software Foundation, [Programming FAQ: lambdas defined in a loop](https://docs.python.org/3/faq/programming.html#why-do-lambdas-defined-in-a-loop-with-different-values-all-return-the-same-result), Python 3.
