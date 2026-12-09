---
title: FP Fundamentals
tags:
  - programming-fundamentals
  - functional-programming
---

## Gambaran Umum

Dalam **functional programming (FP)**, program sering disusun sebagai rangkaian transformasi nilai. Misalnya, pilih pesanan lunas, ambil total tiap pesanan, lalu jumlahkan. Enam gagasan pada gambar saling mendukung: fungsi murni mudah ditelusuri, immutability melindungi nilai lama, higher-order functions dan komposisi menyusun transformasi, gaya deklaratif menonjolkan maksud, dan efek samping ditempatkan di bagian yang membutuhkannya. [1]

## Tujuan Belajar

- Membedakan gaya functional, imperative, dan declarative.
- Membedakan expression dan statement pada Python.
- Menguji apakah penggantian ekspresi dengan nilainya mempertahankan perilaku.

## Prasyarat

Pahami parameter, nilai balik, dan efek samping dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Inputs and Outputs|Function Inputs & Outputs]].

## 1. What Is Functional Programming?

**FP** menekankan evaluasi fungsi dan transformasi nilai. Sebuah fungsi perhitungan dapat menerima data dan mengembalikan hasil tanpa mengubah masukan. Program tetap boleh membaca file atau menampilkan keluaran; pemisahan antara perhitungan dan efek memudahkan pengujian perhitungan tanpa menjalankan I/O. Python mendukung gaya fungsional di samping gaya lain. [1]

## 2. Functional vs Imperative Programming

Gaya **imperative** merinci langkah seperti membuat accumulator, melakukan iterasi, dan memperbarui accumulator. Gaya **functional** dapat mengungkapkan pekerjaan yang sama lewat ekspresi yang menggabungkan filter dan agregasi. Penggunaan loop sendiri tidak menentukan purity: perubahan variabel lokal yang tidak terlihat dari luar masih dapat menjadi bagian dari fungsi murni. [1]

## 3. Declarative vs Imperative Programming

Gaya **declarative** menonjolkan **hasil yang diminta**, sementara gaya imperative menonjolkan **langkah menghasilkannya**. Perbedaannya bergantung pada tingkat abstraksi: `sum(...)` menyatakan operasi agregasi, sedangkan implementasi `sum` tetap harus menelusuri data. Deklaratif juga lebih luas daripada FP; misalnya, query SQL dapat bersifat deklaratif. [1][4]

## 4. Expressions vs Statements

**Expression** dievaluasi menjadi nilai, misalnya `harga * jumlah`. **Statement** adalah unit tindakan dalam sintaks Python, misalnya assignment `total = harga * jumlah`. Ekspresi tidak selalu murni: `print(total)` adalah ekspresi pemanggilan fungsi yang menghasilkan `None` dan menulis keluaran. Karena itu, bentuk sintaks tidak cukup untuk menentukan efeknya. [2]

## 5. Referential Transparency

Sebuah ekspresi **referentially transparent** bila dapat diganti dengan nilainya tanpa mengubah perilaku yang dapat diamati pada konteksnya. Misalnya, jika `dua_kali(5)` selalu memberi `10` tanpa efek, mengganti `dua_kali(5) + 2` dengan `10 + 2` aman. Mengganti `print(5)` dengan `None` menghilangkan output, sehingga penggantian ini tidak setara. Membaca konfigurasi global yang bisa berubah juga membuat nilai argumen saja tidak cukup untuk menjelaskan hasil. [1][2]

### Contoh Praktis: Total Pesanan Lunas

```python
def total_imperatif(pesanan):
    total = 0
    for status, nominal in pesanan:
        if status == "lunas":
            total += nominal
    return total


def total_deklaratif(pesanan):
    return sum(nominal for status, nominal in pesanan if status == "lunas")


data = [("lunas", 12000), ("batal", 5000), ("lunas", 8000)]
```

Keduanya menghasilkan `20000` pada data contoh. Diagram menunjukkan alur konseptual pada versi deklaratif; ekspresi generator tidak perlu membuat list nominal perantara. [1][3]

```mermaid
flowchart LR
  A["Pesanan"] --> B["Pilih status lunas"]
  B --> C["Ambil nominal"]
  C --> D["Jumlahkan: 20000"]
```

## Inti Materi

- FP menonjolkan transformasi nilai dan memudahkan pemisahan perhitungan dari efek.
- Loop dan expression bukan penentu purity; perhatikan perilaku yang dapat diamati.
- Referential transparency membantu menalar ekspresi dengan penggantian nilai.

## Latihan Mandiri

1. Apakah versi yang memakai loop pada contoh memiliki efek samping bagi pemanggil? Mengapa?
2. Apa bagian yang menjelaskan maksud pada `sum(nominal for status, nominal in pesanan if status == "lunas")`?
3. Mengapa mengganti `print(5)` dengan nilai baliknya mengubah perilaku?

<details>
<summary>Kunci jawaban</summary>

1. Tidak pada data contoh. Accumulator lokal berubah, tetapi fungsi tidak mengubah data masukan atau menulis keluaran.
2. Filter memilih status lunas dan `sum()` menyatakan bahwa nominal pilihan dijumlahkan.
3. Nilai baliknya `None`; mengganti panggilan itu menghapus tindakan mencetak.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/04. Functional Programming/index|Functional Programming]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Functional Functions|Functional Functions]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Pure Functions and Immutability|Pure Functions & Immutability]]

## Referensi

1. Python Software Foundation, [Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html), Python 3.
2. Python Software Foundation, [Expressions](https://docs.python.org/3/reference/expressions.html) dan [Simple statements](https://docs.python.org/3/reference/simple_stmts.html), Python 3.
3. Python Software Foundation, [Generator expressions](https://docs.python.org/3/reference/expressions.html#generator-expressions), Python 3.
4. PostgreSQL 18 Documentation, [Querying a Table](https://www.postgresql.org/docs/18/tutorial-select.html), contoh menyatakan hasil query.
