---
title: Recursion & Evaluation
tags:
  - programming-fundamentals
  - functional-programming
  - recursion
---

## Gambaran Umum

Rekursi mengikuti struktur masalah, sementara strategi evaluasi menentukan kapan langkahnya dihitung. Perbedaan ini menjelaskan mengapa mengambil lima nilai dari sekuens tak hingga bisa selesai, tetapi mencoba menyimpan seluruh sekuens tidak bisa. [1][2]

## Tujuan Belajar

- Membedakan rekursi biasa dan tail recursion.
- Menjelaskan eager evaluation, lazy evaluation, dan batas generator Python.
- Mengonsumsi bagian terbatas dari sekuens tak hingga.

## Prasyarat

Pahami base case dan call stack dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Design and Recursion|Function Design & Recursion]].

## 27. Recursion in Functional Programming

Rekursi menyatakan hasil menggunakan submasalah. Pada list, fungsi dapat mengolah elemen pertama lalu memproses sisanya; pada tree, ia dapat memproses subtree. Cara ini cocok untuk mendefinisikan transformasi tanpa memperbarui input. Rekursi bukan syarat FP dan tidak selalu lebih efisien daripada loop atau fold. [1][3]

## 28. Base Case & Recursive Case

**Base case** memberi jawaban langsung dan **recursive case** memanggil fungsi pada data yang lebih sederhana. Untuk `jumlah(n)` pada integer nonnegatif, `n == 0` memberi `0`; jika lebih besar, hasilnya `n + jumlah(n - 1)`. Pada data berhingga, jelaskan ukuran yang mengecil agar terminasi dapat ditelusuri. [3]

## 29. Tail Recursion

Pemanggilan berada pada **tail position** jika pemanggil langsung mengembalikan hasilnya tanpa pekerjaan lanjutan. Pada `return n + jumlah(n - 1)`, penjumlahan masih menunggu. Versi accumulator `return jumlah_tail(n - 1, acc + n)` menyiapkan penjumlahan sebelum memanggil fungsi. [3]

```python
def jumlah_tail(n, acc=0):
    if n == 0:
        return acc
    return jumlah_tail(n - 1, acc + n)
```

`jumlah_tail(3)` menelusuri `(3, 0) → (2, 3) → (1, 5) → (0, 6)`. Contoh mengasumsikan `n` nonnegatif dan kecil. Tail recursion tidak otomatis menghemat stack: CPython tidak melakukan eliminasi tail call untuk fungsi Python ini dan membatasi kedalaman rekursi. [4]

## 30. Evaluation Strategies

Pada **eager evaluation**, argumen biasa sudah dievaluasi saat fungsi dipanggil, seperti pada pemanggilan normal Python. Bahasa eager tetap dapat punya operasi short-circuit seperti `and`. Pada **non-strict evaluation**, hasil bisa tersedia walau sebuah argumen tidak diperlukan. Haskell memakai semantik non-strict; pelaksanaan lazy umumnya menunda evaluasi sampai dibutuhkan dan dapat memakai ulang hasil komputasi tertunda yang sama. [1][5]

## 31. Lazy Evaluation

**Lazy evaluation** menunda komputasi sampai hasil diperlukan. Pada Python, generator menunda langkah menghasilkan elemen hingga iterator diminta maju; ini mekanisme tertentu, bukan perubahan strategi evaluasi semua ekspresi. Elemen generator juga tidak otomatis disimpan untuk iterasi ulang. [1][5]

## 32. Lazy Sequences & Infinite Data Structures

Sekuens tak hingga dapat direpresentasikan dengan aturan pembentuk nilai berikutnya tanpa menyimpan semua nilai. Diagram menunjukkan bahwa `islice()` membatasi konsumsi; `list()` di sini hanya menerima lima elemen. Mengambil prefix dapat selesai selama produsen menghasilkan setiap elemen yang diminta. [1][2]

```mermaid
flowchart LR
  A["count: 0, 1, 2, dan seterusnya"] --> B["Generator kuadrat"]
  B --> C["islice meminta lima elemen"]
  C --> D["List: 0, 1, 4, 9, 16"]
```

```python
from itertools import count, islice

kuadrat = (n * n for n in count())
lima_pertama = list(islice(kuadrat, 5))
```

Jangan memanggil `list(kuadrat)` tanpa batas: sumbernya tidak habis. Bahkan konsumsi yang meminta satu hasil dapat tertahan jika filter pada sumber tak hingga tidak pernah menemukan nilai yang lolos. [1][2]

## Inti Materi

- Tail position adalah sifat pemanggilan; penghematan stack bergantung pada runtime dan strategi evaluasi.
- Generator menunda produksi elemen, sementara fungsi biasa Python mengevaluasi argumennya lebih dulu.
- Batasi konsumsi sumber tak hingga dan periksa apakah elemen yang diminta benar-benar dapat dihasilkan.

## Latihan Mandiri

1. Mengapa `return 1 + f(n - 1)` bukan tail call?
2. Apakah `jumlah_tail(3)` memenuhi syarat tail recursion? Apakah ini menjamin stack konstan di CPython?
3. Apa nilai berikutnya dari `kuadrat` setelah lima elemen pertama diambil?

<details>
<summary>Kunci jawaban</summary>

1. Masih ada penjumlahan setelah `f()` kembali.
2. Ya, pemanggilan rekursif ada di tail position. Tidak, CPython tetap memakai frame untuk pemanggilan itu.
3. `25`, karena iterator yang sama sudah melewati kuadrat `0` sampai `4`.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/04. Functional Programming/index|Functional Programming]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Functional Data Processing|Functional Data Processing]]

## Referensi

1. Python Software Foundation, [Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html) dan [Expressions](https://docs.python.org/3/reference/expressions.html), Python 3.
2. Python Software Foundation, [`itertools`](https://docs.python.org/3/library/itertools.html), bagian `count()` dan `islice()`.
3. Cornell CS 3110, [Tail Recursion](https://cs3110.github.io/textbook/chapters/data/lists.html#tail-recursion).
4. Python Software Foundation, [`sys.getrecursionlimit()`](https://docs.python.org/3/library/sys.html#sys.getrecursionlimit); [Python 3.14: What’s New](https://docs.python.org/3/whatsnew/3.14.html), pembedaan interpreter berbasis tail call internal dan optimasi tail call fungsi Python.
5. Simon Marlow (ed.), [_Haskell 2010 Language Report_](https://www.haskell.org/onlinereport/haskell2010/haskellch3.html), Bab 3.
