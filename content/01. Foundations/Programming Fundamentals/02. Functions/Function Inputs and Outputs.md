---
title: Function Inputs & Outputs
tags:
  - programming-fundamentals
  - functions
---

## Gambaran Umum

Cara memberi masukan menentukan apakah sebuah pemanggilan mudah dibaca. Cara mengembalikan hasil menentukan apakah pemanggil dapat memakai nilai tersebut untuk pekerjaan berikutnya. Contoh menggunakan Python 3; istilah `void` diperkenalkan lewat C. [1][2][3]

## Tujuan Belajar

- Mengikat argumen positional, keyword, default, dan variadik ke parameter.
- Membedakan nilai balik, `None`, `void`, dan fungsi yang tidak kembali.
- Menjelaskan perbedaan `return`, `print`, dan efek samping lain.

## Prasyarat

Pahami definisi dan pemanggilan dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Fundamentals|Function Fundamentals]].

## 8. Parameters vs Arguments

**Parameter** adalah nama masukan pada definisi; **argument** adalah nilai yang diberikan pada pemanggilan. Pada `def biaya(harga, jumlah):`, `jumlah` adalah parameter; pada `biaya(1000, 2)`, `2` adalah argumen. [1]

## 9. Positional Arguments

Argumen **positional** dipasangkan menurut urutan. `biaya(1000, 2)` memasangkan `1000` ke `harga` dan `2` ke `jumlah`. Urutan penting meskipun nilai yang salah tempat masih memiliki tipe yang dapat diterima. [1]

## 10. Keyword / Named Arguments

Argumen **keyword** memberikan nama parameter. `biaya(jumlah=2, harga=1000)` dapat mengikat nilai yang sama. Di Python, parameter sebelum `/` hanya menerima argumen positional; parameter biasa setelah `*` atau `*args` hanya menerima keyword. Memberi dua nilai untuk satu parameter menimbulkan error. [1]

## 11. Default & Optional Parameters

Parameter dengan **default** boleh tidak diisi saat pemanggilan. Python mengevaluasi ekspresi default saat definisi dijalankan, sehingga memakai `[]` sebagai default bisa membagi list yang sama antar-pemanggilan. Jika perlu membuat list baru untuk tiap pemanggilan, gunakan sentinel seperti `None` lalu buat list di body. Parameter yang boleh bernilai `None` belum tentu boleh dihilangkan; untuk itu diperlukan default atau mekanisme lain. [1]

## 12. Variable-Length Arguments

Di Python, `*args` menampung argumen positional tambahan dalam tuple, sedangkan `**kwargs` menampung keyword tambahan dalam dictionary. Gunakan bila jumlah atau daftar nama masukan memang bervariasi. Parameter eksplisit lebih jelas bila masukan yang didukung sudah diketahui. [1]

## 13. Return Statement

`return` mengakhiri pemanggilan fungsi biasa dan mengembalikan nilai ke pemanggil. `return` tanpa ekspresi dan mencapai akhir fungsi tanpa `return` sama-sama menghasilkan `None` dalam Python. [2]

## 14. Return Values

Pemanggil dapat menyimpan nilai balik, meneruskannya, atau mengabaikannya. `return total, jumlah` menghasilkan satu tuple Python; pemanggil bisa membukanya dengan `total, jumlah = ringkas(...)`. [1][2]

## 15. Void Functions / Non-Returning Functions

Fungsi C dengan tipe balik `void` tidak memberikan nilai, tetapi masih dapat kembali ke pemanggil. Fungsi **non-returning** dalam arti ketat tidak mengembalikan kendali lewat return normal, misalnya fungsi yang mengakhiri proses. Dalam Python, fungsi biasa yang selesai tanpa hasil eksplisit mengembalikan `None`; itu berbeda dari fungsi yang selalu melempar exception. [2][3, §6.7.4 dan §6.8.6.4]

## 16. Return vs Print & Side Effects

`return` menyediakan nilai bagi pemanggil. `print()` menulis keluaran dan mengembalikan `None`; yang tercetak bukan nilai baliknya. Menulis output, mengubah list milik pemanggil, atau memperbarui file adalah **side effects**: perubahan di luar penyampaian nilai balik. [2][4]

### Contoh Praktis: Hitung Dahulu, Tampilkan Kemudian

```python
def biaya(harga, jumlah=1, *, ongkir=0):
    return harga * jumlah + ongkir


total = biaya(1000, 2, ongkir=500)
print(total)
```

Diagram memisahkan nilai yang dikembalikan fungsi hitung dari efek menulis ke keluaran standar. `biaya(1000)` memberi hasil `1000` karena kedua default dipakai. [1][2][4]

```mermaid
flowchart LR
  A["Argumen 1000, 2, dan ongkir 500"] --> B["Fungsi biaya"]
  B -->|return 2500| C["Pemanggil menyimpan total"]
  C --> D["print menampilkan 2500"]
```

## Inti Materi

- Urutan dan nama menentukan cara argumen diikat; default berlaku saat argumen tidak diberikan.
- `return` menyampaikan nilai, sedangkan efek samping mengubah keadaan lain.
- Fungsi tanpa nilai berguna masih dapat mengembalikan kendali ke pemanggil.

## Latihan Mandiri

1. Apa hasil `biaya(1000, ongkir=500)`?
2. Mengapa `biaya(1000, 2, 500)` gagal pada definisi contoh?
3. Jika body hanya `print(7)`, apa yang tersimpan saat pemanggil menulis `hasil = fungsi()`?
4. Mengapa default `[]` dapat menimbulkan perubahan yang terlihat pada pemanggilan selanjutnya?

<details>
<summary>Kunci jawaban</summary>

1. `1500` karena `jumlah` memakai default `1`.
2. `ongkir` bersifat keyword-only; tulis `ongkir=500`.
3. `None`. Angka `7` tampil sebagai output.
4. List default dibuat saat definisi dan dapat dipakai kembali, sehingga mutasi sebelumnya tetap terlihat.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/02. Functions/index|Functions]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Scope and Execution|Function Scope & Execution]]

## Referensi

1. Python Software Foundation, [More on Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions), Python 3.
2. Python Software Foundation, [The `return` statement](https://docs.python.org/3/reference/simple_stmts.html#the-return-statement), Python 3.
3. ISO/IEC JTC 1/SC 22/WG14, [_Programming Languages — C_](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf), draft N1570 (2011).
4. Python Software Foundation, [Built-in Functions](https://docs.python.org/3/builtins/functions.html), terutama `print()`.
