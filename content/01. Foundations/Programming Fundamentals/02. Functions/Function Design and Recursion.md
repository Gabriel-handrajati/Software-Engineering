---
title: Function Design & Recursion
tags:
  - programming-fundamentals
  - functions
  - recursion
---

## Gambaran Umum

Desain fungsi dimulai dengan menentukan tanggung jawab dan kontraknya. Salah satu cara mewujudkan kontrak adalah **recursion**, yaitu menyelesaikan masalah dengan memanggil fungsi pada kasus yang lebih sederhana. [1][2]

## Tujuan Belajar

- Memecah masalah dan menyatakan kontrak tiap fungsi.
- Menentukan base case dan langkah rekursif yang menuju terminasi.
- Menelusuri nilai balik melalui call stack.

## Prasyarat

Pahami nilai balik dan scope dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Inputs and Outputs|Function Inputs & Outputs]] dan [[01. Foundations/Programming Fundamentals/02. Functions/Function Scope and Execution|Function Scope & Execution]].

## 22. Decomposition & Abstraction

**Decomposition** membagi pekerjaan menjadi bagian yang memiliki tanggung jawab jelas. Saat menghitung tagihan, misalnya, pisahkan perhitungan subtotal dari pencetakan. **Abstraction** memberi pemanggil antarmuka yang menyatakan perilaku tanpa mengharuskannya mengetahui rincian algoritme. Jika cara menghitung berubah tetapi kontrak tetap, pemanggil tidak perlu ikut berubah. [1]

## 23. Function Specifications & Contracts

Kontrak menyatakan apa yang boleh diandalkan kedua pihak. **Precondition** adalah syarat yang harus dipenuhi pemanggil; **postcondition** menjelaskan hasil atau keadaan setelah operasi sesuai kontrak. Nyatakan juga efek samping dan perilaku kegagalan yang relevan. Bedakan prasyarat dari validasi: jika input tidak sah dijanjikan menghasilkan error, perilaku error itu perlu diimplementasikan. [1]

## 24. Recursion

Fungsi **recursive** memanggil dirinya sendiri secara langsung atau melalui fungsi lain. Contoh `jumlah_hingga(n)` menjumlahkan bilangan bulat `1` sampai `n`, dengan prasyarat `n` adalah bilangan bulat nonnegatif. Ia memakai hasil untuk `n - 1` sebagai bagian dari perhitungan. [2]

```python
def jumlah_hingga(n):
    if n == 0:
        return 0
    return n + jumlah_hingga(n - 1)
```

## 25. Base Case & Recursive Case

**Base case** dijawab tanpa pemanggilan rekursif: `jumlah_hingga(0)` menghasilkan `0`. **Recursive case** mengurangi `n` satu untuk setiap `n > 0`, sehingga pasti mencapai nol pada domain contoh, dengan asumsi tersedia ruang eksekusi yang cukup. Input negatif melanggar prasyarat dan bergerak menjauhi nol; fungsi ini tidak memvalidasinya. [1][2][3]

## 26. Call Stack & Stack Frames

**Call stack** melacak pemanggilan aktif. Setiap pemanggilan memiliki konteksnya sendiri, atau **frame**, yang antara lain menyimpan parameter dan informasi untuk melanjutkan pemanggil. Pada contoh, frame `n = 2` menunggu hasil `n = 1`. Setelah base case, hasil bergerak kembali ke pemanggil. [2][3]

```mermaid
sequenceDiagram
  participant A as Frame n = 2
  participant B as Frame n = 1
  participant C as Frame n = 0
  A->>B: Minta hasil untuk 1
  B->>C: Minta hasil untuk 0
  C-->>B: Kembalikan 0
  B-->>A: Kembalikan 1
  Note over A: Kembalikan 2 + 1 = 3
```

Untuk `n`, contoh membutuhkan `n + 1` pemanggilan aktif pada kedalaman maksimum. Python memiliki batas rekursi; loop dapat membantu jika masalah yang sama harus diproses tanpa menambah frame pada setiap langkah. [3]

## Inti Materi

- Pecah tanggung jawab dan nyatakan perilaku yang dapat diandalkan pemanggil.
- Base case menghentikan rekursi, dan langkah rekursif harus mendekati base case.
- Setiap pemanggilan aktif memakai konteks sendiri sampai hasil dikembalikan.

## Latihan Mandiri

1. Apa precondition dan postcondition untuk `jumlah_hingga()`?
2. Berapa hasil `jumlah_hingga(3)` dan berapa frame fungsi itu aktif pada titik terdalam?
3. Mengapa menulis base case `n == 0` tidak cukup bagi input `-1`?

<details>
<summary>Kunci jawaban</summary>

1. `n` bilangan bulat nonnegatif; hasilnya jumlah semua bilangan dari `1` hingga `n`, atau `0` jika `n = 0`.
2. Hasilnya `6`; empat frame aktif untuk `3`, `2`, `1`, dan `0`.
3. Langkah `n - 1` pada input negatif bergerak menjauhi nol.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/02. Functions/index|Functions]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Quality|Function Quality]]
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithmic Techniques|Algorithmic Techniques]]

## Referensi

1. MIT 6.005 Software Construction (Fall 2016), [Specifications](https://web.mit.edu/6.005/www/fa16/classes/06-specifications/).
2. NIST, _Dictionary of Algorithms and Data Structures_, [recursion](https://xlinux.nist.gov/dads/HTML/recursion.html); Python Software Foundation, [Execution model](https://docs.python.org/3/reference/executionmodel.html).
3. Python Software Foundation, [`sys.getrecursionlimit()`](https://docs.python.org/3/library/sys.html#sys.getrecursionlimit), Python 3.
