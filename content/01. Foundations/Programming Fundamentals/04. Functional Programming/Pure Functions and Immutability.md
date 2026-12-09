---
title: Pure Functions & Immutability
tags:
  - programming-fundamentals
  - functional-programming
  - immutability
---

## Gambaran Umum

Fungsi perhitungan lebih mudah diuji jika hasilnya berasal dari masukan yang jelas. Perubahan data juga lebih mudah dilacak jika versi lama tetap bisa dibaca. Materi ini membedakan purity, immutability, dan struktur data persisten, lalu menunjukkan bagaimana dua versi list dapat berbagi bagian yang tidak berubah. [1][2][3]

## Tujuan Belajar

- Mengenali fungsi murni dan dependensi tersembunyi.
- Membedakan immutability dari larangan mengikat ulang nama.
- Menjelaskan structural sharing pada pembaruan struktur persisten.

## Prasyarat

Pahami referential transparency dari [[01. Foundations/Programming Fundamentals/04. Functional Programming/FP Fundamentals|FP Fundamentals]] dan linked list dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Basic Data Structures|Basic Data Structures]].

## 13. Pure Functions

**Pure function** memberi hasil yang sama untuk masukan yang sama dalam domainnya dan tidak menimbulkan efek samping yang dapat diamati. Misalnya, `subtotal(12000, 3)` yang hanya menghitung perkalian selalu memberi `36000`. Mengembalikan angka yang sama tidak cukup jika fungsi juga mencetak pesan atau mengubah objek pemanggil. [1]

```mermaid
flowchart LR
  A["Masukan: 12000 dan 3"] --> B["Subtotal: hasil hanya dari argumen"]
  B --> C["Nilai balik: 36000"]
```

Diagram mengikuti satu perhitungan tanpa I/O. Mengulangnya dengan nilai masukan yang sama tidak menambah pesan atau mengubah state di luar fungsi.

## 14. Side Effects

**Side effect** adalah perubahan yang dapat diamati selain penyampaian nilai balik, misalnya mencetak, menulis file, atau memutasi list yang diberikan pemanggil. Membaca jam atau konfigurasi global yang berubah juga dapat membuat hasil bergantung pada keadaan tersembunyi, walaupun fungsi tidak menulis state. Untuk menguji logika diskon berbasis waktu, misalnya, ambil waktu di luar fungsi hitung lalu berikan sebagai argumen. [1]

## 15. Immutability

**Immutability** berarti nilai atau objek tidak diubah langsung setelah dibuat. Nama masih bisa diikat ulang ke objek berbeda. Pada `status = "draf"` lalu `status = "lunas"`, string awal tidak berubah; nama `status` menunjuk string lain. Sebaliknya, `items.append("buku")` mengubah list yang sama dan dapat terlihat melalui alias. [2]

## 16. Immutable Data Structures

Tuple Python tidak mengizinkan penggantian slot, tetapi slotnya dapat merujuk objek mutable. Tuple yang menyimpan list tidak membekukan isi list itu. Untuk penalaran tentang state yang benar-benar tidak berubah, perhatikan juga objek di dalam struktur, bukan hanya wadah luarnya. Untuk contoh dengan angka, `xs[:2] + (7,) + xs[3:]` menghasilkan tuple baru dari `xs` tanpa mengubah tuple awal. [2]

## 17. Persistent Data Structures

Struktur data **persistent** menjaga versi lama tetap dapat diakses setelah operasi pembaruan menghasilkan versi baru. Di sini _persistent_ membahas versi, bukan penyimpanan ke disk. Implementasi dapat memakai **structural sharing**, yaitu menggunakan kembali bagian immutable yang tidak berubah daripada menyalin seluruh isi. [3][4]

Contoh sesuai gambar: pada immutable singly linked list `xs = [0, 1, 2, 3, 4]`, ubah indeks `2` menjadi `7` untuk memperoleh `ys = [0, 1, 7, 3, 4]`. Buat node baru untuk prefix sampai indeks itu; node `3 → 4` dibagi karena tidak perlu diubah. Kedua prefix harus dibedakan karena masing-masing menunjuk kelanjutan berbeda. Ini model linked list persisten, bukan klaim bahwa slicing tuple Python berbagi node dengan cara yang sama. [3][4]

```mermaid
flowchart LR
  X["xs"] --> A["0 lama"] --> B["1 lama"] --> C["2 lama"]
  Y["ys"] --> D["0 baru"] --> E["1 baru"] --> F["7 baru"]
  C --> G["3 dibagi"] --> H["4 dibagi"]
  F --> G
```

## 18. State Transformation vs Mutation

**Mutation** mengubah objek yang sama. **State transformation** menghitung state berikutnya dari state lama dan operasi yang diminta. Pemanggil bisa menyimpan kedua versi atau memilih versi baru sebagai state aktif. Perhitungan dapat tetap murni walaupun program di luarnya memutuskan untuk menyimpan atau menampilkan hasil. [1][2]

### Contoh Praktis: Simpan Dua Versi Keranjang

```python
def tambah_item(keranjang, item):
    return keranjang + (item,)


lama = ("buku",)
baru = tambah_item(lama, "pena")
```

Contoh menggunakan tuple string. `lama` tetap `("buku",)`, sedangkan `baru` adalah `("buku", "pena")`. Pola ini membantu ketika versi lama dipakai untuk membandingkan perubahan; biaya membuat versi baru tetap bergantung pada struktur dan implementasinya. [2][3]

## Inti Materi

- Pure function bergantung pada masukan dan tidak menimbulkan efek yang dapat diamati.
- Immutability melindungi nilai lama; objek mutable di dalam wadah masih perlu diperhatikan.
- Struktur persisten mempertahankan versi lama dan dapat berbagi bagian yang tidak berubah.

## Latihan Mandiri

1. Fungsi selalu mengembalikan `5`, tetapi juga mencetak log. Apakah ia murni?
2. Jika sebuah tuple merujuk list dan list itu di-`append`, apakah slot tuple berubah? Apakah isi list berubah?
3. Pada diagram list persisten, bagian mana yang dapat dibagi oleh `xs` dan `ys`?
4. Bagaimana membuat fungsi diskon berbasis waktu lebih mudah diuji tanpa mengubah jam sistem?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Menulis log adalah efek samping yang dapat diamati.
2. Slot masih merujuk list yang sama, tetapi isi list berubah.
3. Suffix `3 → 4`. Prefix sampai posisi pembaruan harus dibuat kembali.
4. Ambil waktu di sisi pemanggil dan berikan nilainya sebagai argumen ke fungsi diskon.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/04. Functional Programming/index|Functional Programming]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Functional Functions|Functional Functions]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Classes and Objects|Classes & Objects]] — aliasing pada objek mutable.

## Referensi

1. Python Software Foundation, [Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html), Python 3.
2. Python Software Foundation, [Data model](https://docs.python.org/3/reference/datamodel.html), Python 3, bagian identity, type, value, dan mutability.
3. Chris Okasaki, [_Purely Functional Data Structures_](https://www.cs.cmu.edu/~rwh/students/okasaki.pdf), disertasi Carnegie Mellon University (1996), bab tentang persistence.
4. Clojure, [Data Structures](https://clojure.org/reference/data_structures), untuk contoh koleksi immutable dan persistent dengan structural sharing.
