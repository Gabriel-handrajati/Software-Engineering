---
title: Number Systems
tags:
  - computer-science
  - data-representation
  - number-systems
  - binary
---

## Gambaran Umum

**Number system** atau sistem bilangan adalah seperangkat simbol dan aturan untuk menuliskan nilai. `45₁₀`, `101101₂`, `55₈`, dan `2D₁₆` semuanya menyatakan nilai yang sama. Angka kecil di bawah menunjukkan **basis** yang dipakai untuk membaca tulisannya.

Dalam Software Engineering, biner membantu kita memeriksa pola bit, desimal nyaman untuk menampilkan nilai, dan heksadesimal meringkas deretan bit, misalnya saat membaca isi file biner. Memahami basis membantu membedakan perubahan **cara penulisan** dari perubahan **nilai**. [2][3]

## Tujuan Belajar

- Menjelaskan hubungan digit, basis, dan bobot posisi.
- Mengonversi bilangan bulat antara desimal, biner, oktal, dan heksadesimal.
- Melakukan penjumlahan, pengurangan, perkalian, dan pembagian biner.
- Menentukan MSB dan LSB serta menjelaskan pengaruhnya pada nilai.

## Prasyarat

Bekal yang diperlukan adalah pangkat sederhana dan pembagian dengan sisa. Untuk pengantar bit dan cara pola bit mewakili data, baca [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]].

Contoh di sini memakai **bilangan bulat nonnegatif** dan menghitung hasil penuh. Penyimpanan bilangan negatif dan batas lebar tipe dibahas di [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]].

## 11. What Is a Number System?

**Nilai** adalah jumlah yang diwakili; **notasi** adalah cara menuliskannya. Sistem bilangan menentukan simbol yang sah dan cara menggabungkannya. Misalnya, `10` berarti sepuluh dalam desimal, tetapi dua dalam biner. Kalau basis belum jelas dari konteks, tulis `10₁₀` atau `10₂`. [1][2]

## 12. Positional Number Systems

Dalam **positional number system**, makna digit bergantung pada tempatnya. Untuk basis `b`, posisi bilangan bulat dihitung dari kanan: `0, 1, 2, …`. Bobotnya berturut-turut `b^0, b^1, b^2, …`. Untuk mencari nilai, kalikan setiap digit dengan bobotnya lalu jumlahkan. [1]

Contoh berikut menunjukkan peran nol sebagai pengisi posisi di `302₁₀`: nilainya nol pada kolom puluhan, tetapi digit `3` tetap berada di kolom ratusan.

```text
Posisi      2     1     0
Bobot     100    10     1
Digit       3     0     2
```

`302₁₀ = 3 × 100 + 0 × 10 + 2 × 1`.

## 13. Decimal Number System (Base 10)

Desimal memakai sepuluh digit, `0` sampai `9`. Bobot dari kanan adalah `1, 10, 100, …`. Saat suatu kolom mencapai sepuluh satuan, sepuluh satuan itu menjadi satu di kolom kiri. Itulah mengapa setelah `9₁₀` muncul `10₁₀`. [1]

## 14. Binary Number System (Base 2)

Biner memakai dua digit, `0` dan `1`. Satu digit biner disebut **bit**. Bobot dari kanan adalah `1, 2, 4, 8, …`. Dua satuan pada suatu kolom menjadi satu di kolom kiri, sehingga `1₂ + 1₂ = 10₂`. [2][3]

## 15. Octal Number System (Base 8)

Oktal memakai digit `0` sampai `7` dengan bobot `1, 8, 64, …`. Contohnya, `55₈ = 5 × 8 + 5 × 1 = 45₁₀`. Karena `8 = 2³`, satu digit oktal dapat mewakili satu kelompok tiga bit. [1][3]

## 16. Hexadecimal Number System (Base 16)

Heksadesimal memakai `0` sampai `9` dan `A` sampai `F` untuk nilai `10` sampai `15`. Bobotnya `1, 16, 256, …`, jadi `2D₁₆ = 2 × 16 + 13 × 1 = 45₁₀`. Karena `16 = 2⁴`, satu digit heksadesimal mewakili empat bit; dua digit cukup untuk menuliskan satu byte (delapan bit). [1][3]

Tabel ini merangkum cara memilih notasi. Contoh **nilai 45** di setiap baris identik; yang berubah hanya basis dan tulisannya.

| Basis             | Digit yang sah | Bobot dari kanan | Nilai 45  | Penggunaan                  |
| ----------------- | -------------- | ---------------- | --------- | --------------------------- |
| 10 — desimal      | `0–9`          | `1, 10, 100, …`  | `45₁₀`    | Membaca nilai sehari-hari   |
| 2 — biner         | `0–1`          | `1, 2, 4, …`     | `101101₂` | Memeriksa bit satu per satu |
| 8 — oktal         | `0–7`          | `1, 8, 64, …`    | `55₈`     | Meringkas kelompok tiga bit |
| 16 — heksadesimal | `0–9`, `A–F`   | `1, 16, 256, …`  | `2D₁₆`    | Menulis byte secara ringkas |

## 17. Decimal to Binary Conversion

**Bagi berulang dengan 2**, catat sisanya, dan gunakan hasil bagi bulat pada langkah berikutnya. Berhenti saat hasil bagi `0`, lalu baca sisa dari **baris terakhir ke baris pertama**. Sisa pertama adalah bit paling kanan karena setiap nilai bisa ditulis sebagai `2 × hasil bagi + sisa`. Pembagian berikutnya mengulang proses itu pada hasil bagi untuk menentukan bit berikutnya. [1]

Tabel berikut memperlihatkan konversi `46₁₀`; kolom sisa menghasilkan `101110₂` saat dibaca dari bawah.

| Nilai yang dibagi 2 | Hasil bagi bulat | Sisa |
| ------------------- | ---------------- | ---- |
| 46                  | 23               | 0    |
| 23                  | 11               | 1    |
| 11                  | 5                | 1    |
| 5                   | 2                | 1    |
| 2                   | 1                | 0    |
| 1                   | 0                | 1    |

Untuk masukan `0`, hasilnya langsung `0₂`.

## 18. Binary to Decimal Conversion

Mulai dari kanan dengan bobot `1`, lalu gandakan bobot setiap kali bergerak satu posisi ke kiri. Jumlahkan hanya bobot yang sejajar dengan bit `1`. [1][3]

`101110₂ = 1 × 32 + 0 × 16 + 1 × 8 + 1 × 4 + 1 × 2 + 0 × 1 = 46₁₀`.

Ini juga cara mengecek hasil subbab 17: konversi balik harus mengembalikan nilai awal.

## 19. Binary, Octal & Hexadecimal Conversion

Untuk bilangan bulat, **kelompokkan bit mulai dari kanan**: tiga bit untuk oktal, empat bit untuk heksadesimal. Jika kelompok kiri kurang lengkap, tambahkan nol di **kiri**. Ini menjaga bobot bit yang sudah ada. [3]

| Konversi             | Kelompok bit           | Hasil       |
| -------------------- | ---------------------- | ----------- |
| Biner → oktal        | `101 101`              | `55₈`       |
| Biner → heksadesimal | `0010 1101`            | `2D₁₆`      |
| Oktal → biner        | `5 → 101`, `5 → 101`   | `101101₂`   |
| Heksadesimal → biner | `2 → 0010`, `D → 1101` | `00101101₂` |

Keempat baris mewakili nilai yang sama. Untuk **oktal ↔ heksadesimal**, gunakan biner sebagai perantara: `55₈ → 101 101₂ → 0010 1101₂ → 2D₁₆`. Saat mengubah setiap digit menjadi bit, pertahankan lebar kelompoknya; nol di tengah tidak boleh dibuang.

## 20. Binary Arithmetic

Prinsipnya sama dengan operasi bersusun desimal. Yang berubah adalah ukuran satu kelompok: **dua**, bukan sepuluh. [4]

### Addition

Jumlahkan dari kanan. Jika hasil satu kolom mencapai `2₁₀`, sisakan bit terendah di kolom itu dan teruskan `1` ke kiri sebagai **carry**. Misalnya, `1 + 1 = 10₂` dan `1 + 1 + 1 = 11₂` jika ada carry dari kolom sebelumnya.

```text
  01011
+ 00110
-------
  10001
```

Carry dimulai saat dua bit `1` bertemu di kolom kedua dari kanan, lalu berlanjut sampai menghasilkan bit baru di kiri. Cek desimalnya: `11 + 6 = 17`.

### Subtraction

Jika harus menghitung `0 − 1` pada satu kolom, pinjam satu unit dari kiri (**borrow**). Satu unit dari kolom kiri setara dengan `10₂` di kolom saat ini. Jika kolom di kiri juga nol, pinjaman diteruskan sampai menemukan `1`.

```text
  1000
- 0011
------
  0101
```

Di sini pinjaman merambat dari kolom berbobot `8` ke kanan. Kolom paling kanan menghitung `10₂ − 1₂ = 1₂`, dan hasil akhirnya `5₁₀`, sesuai `8 − 3`.

### Multiplication

Kalikan dengan setiap bit pengali dari kanan. Bit `1` menyalin bilangan yang dikalikan, bit `0` menghasilkan nol. Geser hasil parsial ke kiri sesuai posisi bit pengali, lalu jumlahkan.

```text
   0101   101₂ × 1 pada posisi 0
+  1010   101₂ × 1 pada posisi 1 (geser satu bit)
-------
   1111
```

Jadi `101₂ × 11₂ = 1111₂`. Cek desimalnya: `5 × 3 = 15`.

### Division

Lakukan pembagian bersusun dari kiri. Pada tiap langkah, turunkan satu bit. Jika bagian yang sedang dibagi minimal sebesar pembagi, tulis `1` pada hasil bagi lalu kurangi pembaginya. Jika lebih kecil, tulis `0` dan lanjutkan. Nol awal pada hasil bagi boleh diabaikan, dan pembagi tidak boleh nol.

Untuk `10001₂ ÷ 11₂`, mulai dari tiga bit pertama (`100₂`); dua bit pertama (`10₂`) masih lebih kecil dari pembagi.

| Bagian yang sedang dibagi | Bit hasil bagi | Sisa setelah langkah         |
| ------------------------- | -------------- | ---------------------------- |
| `100`                     | `1`            | `1` (`100 − 11`)             |
| `10` (turunkan `0`)       | `0`            | `10` (lebih kecil dari `11`) |
| `101` (turunkan `1`)      | `1`            | `10` (`101 − 11`)            |

Hasil baginya `101₂` dengan sisa `10₂`. Cek: `11₂ × 101₂ + 10₂ = 10001₂`, dan `10₂ < 11₂`.

## 21. Most Significant Bit & Least Significant Bit (MSB & LSB)

- **MSB (_most significant bit_)** adalah bit pada posisi berbobot terbesar, yaitu paling kiri pada tulisan biner biasa dengan lebar yang ditentukan.
- **LSB (_least significant bit_)** adalah bit pada posisi berbobot terkecil, yaitu paling kanan pada bilangan bulat biner. Bobotnya `2^0 = 1`.

Pada pola delapan bit `10110110`, MSB bernilai `1` dengan bobot unsigned `128`, sedangkan LSB bernilai `0` dengan bobot `1`. Pada pola delapan bit `00101101`, MSB tetap posisi pertama dari kiri meski nilainya `0`. LSB menentukan ganjil atau genap karena semua bobot lain adalah kelipatan dua. [3]

## Contoh Praktis: Membaca Satu Byte

Misalkan sebuah alat inspeksi file biner menampilkan byte `B6` dalam heksadesimal. Setiap digit dipetakan ke empat bit: `B → 1011` dan `6 → 0110`. Nilai unsigned-nya `11 × 16 + 6 = 182`. Di Python, awalan `0x`, `0b`, dan `0o` menandai literal basis 16, 2, dan 8. Fungsi `int` bisa membaca teks dengan basis yang ditentukan. [5]

```python
value = int("B6", 16)      # 182
print(f"{value:08b}")      # 10110110
assert value == 0xB6 == 0b10110110 == 0o266
```

Format `08b` menampilkan nilai sebagai biner dengan lebar minimum delapan karakter, diisi nol di kiri bila perlu. Untuk pola delapan bit, panjang tampilan membantu melihat posisi bit; `int` menyimpan nilainya tanpa bergantung pada format tampilan. [5]

## Kesalahan Umum

- **Mengira `10` nilainya selalu sepuluh.** Cek basis; notasi yang sama bisa berarti nilai berbeda.
- **Membaca sisa pembagian dari atas.** Sisa pertama justru menentukan bit paling kanan.
- **Mengelompokkan bilangan bulat dari kiri atau menambah nol di kanan.** Kelompokkan dari kanan. Menambah nol di kanan menggeser bobot dan, untuk biner, menggandakan nilai.
- **Mengira MSB adalah bit `1` pertama.** MSB adalah posisi teratas dalam lebar yang dipakai, dan bisa bernilai `0`.

## Inti Materi

- Basis menentukan digit yang sah dan bobot setiap posisi.
- Gunakan pembagian bersisa untuk memperoleh digit dari kanan ke kiri, dan jumlah bobot untuk mengubah tulisan menjadi nilai desimal.
- Oktal dan heksadesimal meringkas biner karena satu digitnya tepat mewakili tiga atau empat bit.
- Aritmetika biner memakai prinsip bersusun yang sama seperti desimal, dengan carry dan borrow berdasarkan dua.

## Latihan Mandiri

1. Mengapa `10₂`, `10₈`, dan `10₁₆` berbeda nilai? Tulis ketiganya dalam desimal.
2. Konversi `38₁₀` ke biner dengan pembagian bersisa, lalu cek dengan bobot posisi.
3. Konversi `7A₁₆` ke biner delapan bit dan oktal. Berapa nilai MSB dan LSB dalam lebar tersebut?
4. Hitung `1010₂ + 111₂` dan `10000₂ − 11₂`. Di operasi mana carry atau borrow merambat melewati lebih dari satu kolom?
5. Bagi `10110₂` dengan `101₂`. Tulis hasil bagi dan sisa, lalu cek dengan perkalian.

<details>
<summary>Kunci jawaban</summary>

1. `2`, `8`, dan `16`. Digit `1` berada di posisi `1`, sehingga bobotnya sama dengan basis masing-masing.
2. Sisa dari atas `0, 1, 1, 0, 0, 1`. Baca terbalik: `100110₂ = 32 + 4 + 2 = 38`.
3. `01111010₂`; kelompok tiga bit `001 111 010` menjadi `172₈`. MSB dan LSB sama-sama `0`.
4. Hasil jumlah `10001₂`, hasil pengurangan `1101₂`. Carry pada penjumlahan dan borrow pada pengurangan sama-sama merambat melewati lebih dari satu kolom.
5. Hasil bagi `100₂`, sisa `10₂`. Cek: `101₂ × 100₂ + 10₂ = 10110₂`.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — konteks bagaimana pola bit dipakai untuk mewakili data.
- [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]] — penerapan nilai posisi pada integer berlebar tetap, bilangan bertanda, dan overflow.

## Referensi

1. OpenStax, Rice University, _Contemporary Mathematics_ (2023) — [§4.1: Hindu-Arabic Positional System](https://openstax.org/books/contemporary-mathematics/pages/4-1-hindu-arabic-positional-system) dan [§4.3: Converting with Base Systems](https://openstax.org/books/contemporary-mathematics/pages/4-3-converting-with-base-systems), untuk nilai posisi, simbol digit, dan pembagian bersisa.
2. Harvard University, CS50x (2026) — [Lecture 0: Computer Science and Problem Solving](https://cs50.harvard.edu/x/notes/0/#computer-science-and-problem-solving), untuk bit, basis dua, dan bobot biner.
3. MIT OpenCourseWare, 6.004 _Computation Structures_ (Spring 2017), 1.1 _Annotated Slides_ — [Slide 11: Bobot Posisi Biner](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#11) dan [Slide 12: Hexadecimal Notation](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#12), untuk bobot bit dan pengelompokan bit pada basis pangkat dua.
4. OpenStax, Rice University, _Contemporary Mathematics_ (2023) — [§4.4: Addition and Subtraction in Base Systems](https://openstax.org/books/contemporary-mathematics/pages/4-4-addition-and-subtraction-in-base-systems) dan [§4.5: Multiplication and Division in Base Systems](https://openstax.org/books/contemporary-mathematics/pages/4-5-multiplication-and-division-in-base-systems), untuk prinsip operasi pada berbagai basis.
5. Python Software Foundation, Python 3.13 — [Integer Literals](https://docs.python.org/3.13/reference/lexical_analysis.html#integer-literals), [`int`](https://docs.python.org/3.13/builtins/functions.html#int), dan [Format Specification Mini-Language](https://docs.python.org/3.13/library/string.html#format-specification-mini-language), untuk awalan basis, parsing, dan format tampilan biner.

Daftar rujukan umum: [[References & Research Sources]].
