---
title: Types & Functional Reasoning
tags:
  - programming-fundamentals
  - functional-programming
  - type-systems
---

## Gambaran Umum

Tipe membantu menyatakan bentuk nilai dan operasi yang sah. Untuk fungsi murni, definisi juga dapat dipakai seperti persamaan: ganti pemanggilan dengan hasil yang dijanjikan definisinya. Jika data dibentuk secara rekursif, **structural induction** membantu memperluas penalaran dari contoh ke semua bentuk berhingga. [1][2]

## Tujuan Belajar

- Membedakan pemeriksaan tipe, inferensi, dan parametric polymorphism.
- Mengenali tipe sum dan product.
- Membuktikan sifat sederhana pada list dengan penalaran persamaan dan induksi.

## Prasyarat

Pahami pure functions dari [[01. Foundations/Programming Fundamentals/04. Functional Programming/Pure Functions and Immutability|Pure Functions & Immutability]] dan pemrosesan rekursif dari [[01. Foundations/Programming Fundamentals/04. Functional Programming/Functional Data Processing|Functional Data Processing]].

## 33. Type Systems & Type Inference

**Type system** menetapkan aturan tipe ekspresi dan operasi. **Type inference** menentukan tipe dari penggunaan tanpa memerlukan anotasi di setiap tempat. Pada Haskell, `identitas x = x` dapat diinferensi sebagai `a -> a`: fungsi menerima nilai bertipe `a` dan menghasilkan tipe yang sama. Inferensi tetap mengikuti aturan tipe, dan anotasi dapat membantu menyatakan maksud. [1]

## 34. Parametric Polymorphism

**Parametric polymorphism** memungkinkan definisi bekerja untuk beberapa tipe dengan parameter tipe, seperti `a` pada `identitas`. Fungsi `panjang :: [a] -> Integer` cukup memeriksa bentuk list untuk menghitung elemen; ia tidak perlu membandingkan atau menjumlahkan nilai elemen. Ini berbeda dari memilih perilaku khusus berdasarkan tipe melalui overloading. [1]

## 35. Algebraic Data Types

**Algebraic data type (ADT)** dapat menggabungkan alternatif (**sum**, satu di antara beberapa bentuk) dan kumpulan komponen (**product**, beberapa komponen yang hadir bersama). Contoh Haskell:

```haskell
data Hasil a = Gagal String | Berhasil a
data Titik = Titik Int Int
```

`Hasil` memilih `Gagal` dengan pesan atau `Berhasil` dengan nilai. `Titik` membawa dua `Int` bersama. Pattern matching dapat menangani konstruktor berbeda secara eksplisit. Di sini ADT berarti _algebraic data type_, bukan _abstract data type_. [1]

## 36. Equational Reasoning

**Equational reasoning** menggunakan definisi dan persamaan untuk mengganti ekspresi dengan ekspresi yang setara. Pada fungsi murni `duaKali x = x + x`, `duaKali 3 + 1` dapat disederhanakan menjadi `(3 + 3) + 1`, lalu `7`. Penggantian seperti ini perlu menjaga perilaku yang relevan; jika komputasi bergantung pada I/O atau penggantian memaksa evaluasi yang sebelumnya tidak diperlukan, kesetaraan tidak boleh langsung diasumsikan. [1][2]

## 37. Structural Induction

**Structural induction** membuktikan sifat dengan mengikuti konstruktor data. Untuk list berhingga, buktikan sifat pada `[]`, lalu asumsikan sifat berlaku pada ekor `xs` dan buktikan untuk `x : xs`. Simbol `:` membentuk list dengan head `x` dan tail `xs`. [1][2]

### Contoh Praktis: Map Mempertahankan Panjang

```haskell
panjang :: [a] -> Integer
panjang [] = 0
panjang (_ : xs) = 1 + panjang xs

peta :: (a -> b) -> [a] -> [b]
peta _ [] = []
peta f (x : xs) = f x : peta f xs
```

Untuk list berhingga dengan struktur yang terdefinisi, ingin dibuktikan `panjang (peta f xs) = panjang xs`.

1. **Base case:** `peta f [] = []`. Kedua panjangnya `0`.
2. **Hipotesis induksi:** anggap `panjang (peta f xs) = panjang xs`.
3. **Langkah induksi:** `panjang (peta f (x : xs)) = 1 + panjang (peta f xs) = 1 + panjang xs = panjang (x : xs)`.

Diagram menunjukkan dua bentuk list yang harus dicakup pembuktian. Fungsi transformasi boleh mengubah tipe elemen, tetapi `peta` menambahkan tepat satu konstruktor list untuk setiap konstruktor input yang tidak kosong.

```mermaid
flowchart LR
  L["Bentuk list"] --> A["Kosong: jawab langsung"]
  L --> B["Head dan tail: asumsi untuk tail"]
  B --> C["Buktikan untuk list dengan satu head tambahan"]
```

## Inti Materi

- Inferensi menemukan tipe yang sesuai aturan; polymorphism memungkinkan satu definisi bekerja pada banyak tipe.
- Sum menyatakan alternatif, sedangkan product membawa beberapa komponen sekaligus.
- Induksi struktural membuktikan kasus dasar dan langkah untuk setiap bentuk rekursif yang relevan.

## Latihan Mandiri

1. Apakah `Hasil a` selalu menyimpan pesan dan nilai sukses sekaligus?
2. Mengapa `peta` bisa mengubah tipe elemen tanpa mengubah panjang list?
3. Apa perbedaan hipotesis induksi dan hal yang dibuktikan pada langkah induksi contoh?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Satu nilai berbentuk `Gagal` atau `Berhasil`.
2. Setiap head menghasilkan satu head baru, dan struktur tail diproses dengan aturan yang sama.
3. Hipotesis berlaku untuk tail `xs`; langkah induksi memperluasnya ke `x : xs`.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/04. Functional Programming/index|Functional Programming]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Effects and FP Integration|Effects & FP Integration]]

## Referensi

1. Simon Marlow (ed.), _Haskell 2010 Language Report_ (2010), [Expressions](https://www.haskell.org/onlinereport/haskell2010/haskellch3.html) dan [Declarations and Bindings](https://www.haskell.org/onlinereport/haskell2010/haskellch4.html).
2. Cornell CS 3110, [Structural Induction](https://cs3110.github.io/textbook/chapters/correctness/structural_induction.html).
