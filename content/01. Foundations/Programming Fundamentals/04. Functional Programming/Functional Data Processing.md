---
title: Functional Data Processing
tags:
  - programming-fundamentals
  - functional-programming
---

## Gambaran Umum

Pemrosesan data fungsional memecah pekerjaan menjadi tahap yang bisa dibaca dan diuji, seperti memilih pesanan lunas, mengambil nominalnya, lalu menghitung total. Untuk data bersarang, pattern matching dan rekursi membantu memilih operasi berdasarkan bentuk data. [1][2]

## Tujuan Belajar

- Memilih map, filter, fold, atau comprehension.
- Menjelaskan kapan pipeline Python menghasilkan nilai.
- Menelusuri pemrosesan data bersarang melalui pola yang berbeda.

## Prasyarat

Pahami higher-order function dari [[01. Foundations/Programming Fundamentals/04. Functional Programming/Functional Functions|Functional Functions]].

## 19. Map

**Map** menerapkan satu transformasi pada setiap elemen. `map(str.upper, ["apel", "mangga"])` menghasilkan iterator yang memberikan `"APEL"` lalu `"MANGGA"` ketika dikonsumsi. Pada contoh satu iterable, tahap ini mempertahankan satu hasil per elemen. [1]

## 20. Filter

**Filter** mempertahankan elemen yang lolos **predikat**, yaitu fungsi yang menguji kondisi. `filter(lambda n: n > 0, [-2, 3, 0])` memberikan `3`; elemen terpilih tetap sama dan urutannya dipertahankan. [1]

## 21. Reduce / Fold

**Fold** menggabungkan elemen dengan accumulator. Python `reduce(f, [a, b], awal)` menghitung `f(f(awal, a), b)`, yaitu fold dari kiri. Urutan penting: untuk pengurangan dan input `[1, 2, 3]`, fold kiri dengan awal `0` memberi `-6`, sedangkan fold kanan `1 - (2 - (3 - 0))` memberi `2`. Untuk penjumlahan biasa, `sum()` menyatakan maksud lebih langsung. [1][3]

## 22. Function Pipelines & Chaining

Pipeline menghubungkan keluaran satu tahap ke tahap berikutnya. **Chaining** adalah cara menulis rangkaian operasi, misalnya melalui pemanggilan method berturut-turut jika API mendukungnya. Urutan tetap mengikuti kebutuhan: pada contoh ini, filter membaca pasangan status–nominal, sedangkan tahap setelah map hanya menerima angka. [1]

```mermaid
flowchart LR
  A["Pesanan"] --> B["Filter status lunas"]
  B --> C["Map ke nominal"]
  C --> D["Fold penjumlahan"]
```

## 23. Iterators & Generators

**Iterator** memberikan nilai berikutnya saat diminta dan bisa habis. Fungsi **generator** Python memakai `yield` untuk memberikan nilai sambil menangguhkan eksekusi; pemanggilan fungsi saja menghasilkan objek generator. Ini berguna untuk pemrosesan bertahap, tetapi iterator yang sudah habis tidak bisa dipakai ulang untuk membaca semua data. [1]

## 24. List Comprehensions

**List comprehension** menyatakan transformasi dan opsi filter dalam satu ekspresi. `[nominal for status, nominal in pesanan if status == "lunas"]` membentuk list langsung. Bentuk generator expression dengan tanda kurung menghasilkan nilai sesuai permintaan. Pilih list jika hasil perlu dipakai ulang atau diindeks, dan iterator jika hanya perlu dilalui sekali. [1][2]

### Contoh Praktis: Total Pesanan Lunas

```python
from functools import reduce
from operator import add

pesanan = [("lunas", 120), ("batal", 30), ("lunas", 40)]
lunas = filter(lambda item: item[0] == "lunas", pesanan)
nominal = map(lambda item: item[1], lunas)
total = reduce(add, nominal, 0)
```

Hasilnya `160`. `nominal` habis setelah `reduce()` selesai; `list(nominal)` sesudahnya memberi `[]`.

## 25. Pattern Matching

**Pattern matching** memilih cabang sesuai bentuk nilai sekaligus dapat mengikat bagian di dalamnya. Pada Python 3.10+, `match` dapat membedakan integer dari list dan menangkap nilai dengan nama. Sebuah nama polos pada pola umumnya merupakan capture, bukan pembandingan terhadap konstanta dengan nama yang sama. [2]

## 26. Recursive Data Processing

Pada data rekursif, proses bagian yang sederhana langsung, lalu panggil fungsi untuk setiap anak pada bagian majemuk. Contoh berikut menjumlahkan integer pada list bersarang yang berhingga dan tanpa siklus. List kosong memberi `0`; `[1, [2, [], 3], 4]` memberi `10`. [1][2]

```python
def total_bersarang(data):
    match data:
        case int() as nilai:
            return nilai
        case list() as anak:
            return sum(total_bersarang(item) for item in anak)
        case _:
            raise TypeError("Butuh integer atau list")
```

## Inti Materi

- Map mengubah elemen; filter memilihnya; fold menggabungkannya.
- Iterator menghitung sesuai permintaan dan biasanya hanya dapat dilalui sekali.
- Pattern matching memilih cabang; rekursi mengikuti bentuk data bersarang.

## Latihan Mandiri

1. Mengapa memindahkan filter setelah map pada contoh memerlukan predikat berbeda?
2. Apa hasil fold penjumlahan dengan nilai awal `0` ketika semua pesanan batal?
3. Apa beda comprehension list dan generator expression bila hasil perlu dibaca dua kali?

<details>
<summary>Kunci jawaban</summary>

1. Sebelum map, elemen masih memiliki status; setelah map, elemen hanya nominal.
2. `0` karena tidak ada nominal yang digabungkan.
3. List menyimpan hasil dan dapat diiterasi ulang. Generator yang habis perlu dibuat kembali.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/04. Functional Programming/index|Functional Programming]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Recursion and Evaluation|Recursion & Evaluation]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Types and Functional Reasoning|Types & Functional Reasoning]]

## Referensi

1. Python Software Foundation, [Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html), Python 3.
2. Python Software Foundation, [More Control Flow Tools](https://docs.python.org/3/tutorial/controlflow.html#match-statements) dan [Expressions](https://docs.python.org/3/reference/expressions.html), Python 3.
3. GHC `base`, [Data.Foldable](https://hackage.haskell.org/package/base/docs/Data-Foldable.html), untuk arah fold dan pengaruh operasi penggabung.
