---
title: Function Fundamentals
tags:
  - programming-fundamentals
  - functions
---

## Gambaran Umum

Fungsi memberi nama pada satu perilaku program. Pemanggil dapat memakai perilaku itu tanpa menulis ulang langkahnya. Catatan ini membedakan definisi, deklarasi, dan pemanggilan lewat contoh Python 3 dan C. [1][2]

## Tujuan Belajar

- Mengenali bagian-bagian fungsi dan menjelaskan gunanya.
- Membedakan definisi, prototipe, dan pemanggilan.
- Memilih fungsi bawaan atau fungsi buatan sendiri sesuai kebutuhan.

## 1. What Is a Function?

**Function** adalah unit kode yang dapat dipanggil untuk menjalankan suatu tugas. Fungsi dapat menerima masukan, menghasilkan nilai, atau melakukan tindakan seperti menulis keluaran. Fungsi Python yang tidak memberi nilai balik eksplisit tetap mengembalikan `None`. [1]

## 2. Purpose of Functions

Fungsi membantu memecah masalah, memberi nama pada operasi, dan memakai ulang logika. Misalnya, jika beberapa halaman perlu menghitung subtotal, satu fungsi dapat menjadi tempat yang sama untuk menyatakan aturan perhitungannya. Pemanggil cukup memahami masukan dan hasil yang dijanjikan. [1][3]

## 3. Function Components

Pada `def subtotal(harga, jumlah):`, `subtotal` adalah nama, `harga` dan `jumlah` adalah parameter, dan blok berindentasi di bawahnya adalah **body**. `return` dapat menyampaikan hasil kepada pemanggil. Tidak semua fungsi memiliki parameter atau membutuhkan `return` eksplisit. [1]

## 4. Function Definition

**Definition** memberi implementasi fungsi. Di Python, menjalankan `def` membuat objek fungsi dan mengikat namanya; body belum dijalankan sampai fungsi dipanggil. [1]

```python
def subtotal(harga, jumlah):
    return harga * jumlah


tagihan = subtotal(12000, 3)
```

## 5. Function Declaration & Prototype

Dalam C, **declaration** memperkenalkan fungsi; **prototype** adalah deklarasi yang menyertakan tipe parameter. `int subtotal(int harga, int jumlah);` adalah prototipe tanpa body. Definisi seperti `int subtotal(int harga, int jumlah) { return harga * jumlah; }` juga mendeklarasikan fungsi sekaligus menyediakan body. Python biasa memakai `def` tanpa deklarasi prototipe terpisah. [1][2, §6.7.6.3 dan §6.9.1]

## 6. Function Call & Invocation

**Call** atau **invocation** meminta fungsi dijalankan. Pada contoh tadi, nilai `12000` dan `3` menjadi masukan, body menghitung `36000`, dan pemanggil menyimpan hasilnya pada `tagihan`. Menyebut `subtotal` tanpa tanda pemanggilan hanya merujuk pada objek fungsi dalam Python. [1]

```mermaid
flowchart LR
  A["Pemanggil: subtotal dengan 12000 dan 3"] --> B["Ikat parameter"]
  B --> C["Jalankan body"]
  C --> D["Kembalikan 36000 ke pemanggil"]
```

## 7. Built-in vs User-Defined Functions

**Built-in function** seperti `len()` tersedia tanpa import pada Python. **User-defined function** seperti `subtotal()` ditulis untuk kebutuhan program. Fungsi pustaka yang perlu diimpor, seperti `math.sqrt()`, bisa disediakan oleh bahasa tanpa menjadi built-in. [1][4]

## Inti Materi

- Definisi menyediakan body; prototipe C memberi informasi tipe yang dibutuhkan pemanggil.
- Pemanggilan menjalankan fungsi. Menyimpan atau meneruskan referensi fungsi belum menjalankannya.
- Pakai fungsi yang sudah tersedia jika kontraknya sesuai; tulis fungsi baru untuk aturan yang belum terwakili.

## Latihan Mandiri

1. Pada `subtotal(12000, 3)`, kapan operasi perkalian dilakukan?
2. Mengapa sebuah prototipe C dapat ditempatkan sebelum pemanggilan meski body ada di tempat lain?
3. Apakah fungsi perlu diberi parameter untuk dapat dipanggil? Berikan contoh.

<details>
<summary>Kunci jawaban</summary>

1. Saat body berjalan akibat pemanggilan.
2. Prototipe sudah memberi compiler informasi tipe hasil dan parameter untuk memeriksa pemanggilan.
3. Tidak. Misalnya, `def versi(): return "1.0"` dapat dipanggil sebagai `versi()`.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/02. Functions/index|Functions]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Inputs and Outputs|Function Inputs & Outputs]]

## Referensi

1. Python Software Foundation, [More Control Flow Tools — Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions) dan [Function Definitions](https://docs.python.org/3/reference/compound_stmts.html#function-definitions), Python 3.
2. ISO/IEC JTC 1/SC 22/WG14, [_Programming Languages — C_](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf), draft N1570 (2011).
3. MIT 6.005 Software Construction (Fall 2016), [Specifications](https://web.mit.edu/6.005/www/fa16/classes/06-specifications/).
4. Python Software Foundation, [Built-in Functions](https://docs.python.org/3/builtins/functions.html), Python 3.
