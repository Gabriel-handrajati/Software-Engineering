---
title: Integer Representation
tags:
  - computer-science
  - data-representation
  - binary
---

## Gambaran Umum

**Integer representation** adalah aturan untuk menyimpan dan membaca bilangan bulat sebagai pola bit. Misalnya, `11111011` berarti `251` sebagai unsigned 8-bit (tanpa nilai negatif), tetapi `−5` sebagai signed 8-bit (dapat memuat nilai negatif) dengan two’s complement, salah satu skema bilangan bertanda.

Saat membaca field dalam file biner, aturan yang salah bisa mengubah nilai yang diterima program. Saat menghitung dengan tipe berlebar tetap, jumlah bit juga menentukan apakah hasilnya muat. Mulai dari dua pertanyaan: **berapa lebarnya, dan apa aturan membacanya?**

## Tujuan Belajar

- Membaca pola bit sebagai unsigned atau signed dan membandingkan tiga skema bilangan bertanda.
- Menentukan batas nilai dari lebar bit dan memprediksi hasil operasi yang keluar dari rentang.
- Menjelaskan kapan perubahan lebar bit mempertahankan nilai dan kapan informasi bisa hilang.

## Prasyarat

Bekal yang dipakai adalah pangkat dua, penjumlahan dasar, dan nilai posisi biner. Kalau belum terbiasa membaca pola bit, mulai dari [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]]. Subbab 22 merangkum cara membaca bilangan biner.

## 22. What Is an Integer?

**Integer** adalah bilangan bulat: `…, −2, −1, 0, 1, 2, …`. Bilangan seperti `2,5` bukan integer. Nilai `13` dapat ditulis sebagai `1101` dalam biner karena bobot bit dari kanan adalah `1, 2, 4, 8, …`:

`1101₂ = 1 × 8 + 1 × 4 + 0 × 2 + 1 × 1 = 13`

Jika lebar penyimpanannya 8 bit, `13` dapat ditulis sebagai `00001101`. Nilainya sama; jumlah bit yang digunakan berbeda. [1]

## 23. Signed vs. Unsigned Integers

- **Unsigned** merepresentasikan nol dan nilai positif. Semua bit memiliki bobot positif; `11111111` berarti `255` pada lebar 8 bit.
- **Signed** juga bisa merepresentasikan nilai negatif. Cara membaca bit bergantung pada skema yang dipilih: sign-magnitude, one’s complement, atau two’s complement. Sebagai two’s complement 8-bit, `11111111` berarti `−1`. [2]

## 24. Sign-Magnitude Representation

Bit paling kiri (_most significant bit_, **MSB**) menyimpan tanda: `0` untuk tanda plus, `1` untuk tanda minus. Bit sisanya menyimpan nilai absolut.

Pada 8 bit, `+5 = 00000101` dan `−5 = 10000101`. Skema ini punya dua pola nol: `00000000` (`+0`) dan `10000000` (`−0`), sehingga rentangnya `−127` sampai `127`. [2]

## 25. One’s Complement

Untuk mendapatkan bilangan negatif, balik setiap bit representasi positifnya (`0 ↔ 1`) pada lebar yang sama. Pada 8 bit, `+5 = 00000101` menjadi `−5 = 11111010`.

Ini juga menghasilkan dua pola nol: `00000000` (`+0`) dan `11111111` (`−0`). Rentang 8-bit tetap `−127` sampai `127`. [6]

## 26. Two’s Complement

Two’s complement umum dipakai pada sistem modern. Untuk menyandi `−5` pada 8 bit, tulis `+5`, balik semua bit, lalu tambah `1`: [2]

```text
00000101   +5
11111010   balik semua bit
11111011   tambah 1 → −5
```

**Membaca nilainya.** Dalam two’s complement `n` bit, MSB berbobot `−2^(n−1)`. Bit lain tetap berbobot positif. Jumlahkan bobot yang sejajar dengan bit `1`:

```text
Bobot  −128   64   32   16    8    4    2    1
Bit       1    1    1    1    1    0    1    1
```

Hasilnya `−128 + 64 + 32 + 16 + 8 + 2 + 1 = −5`. Cara cepat yang setara untuk MSB `1`: baca sebagai unsigned (`251`), lalu kurangi `2^8` (`256`). Dengan MSB `0`, kedua pembacaan memberi nilai yang sama.

**Mengapa balik bit lalu tambah satu?** Untuk nilai positif `x` yang muat, pola semua `1` bernilai `2^n − 1` jika dibaca sebagai unsigned. Membalik bit `x` menghasilkan `(2^n − 1) − x`; menambah `1` menghasilkan `2^n − x`. Saat dijumlahkan dengan `x`, hasilnya `2^n`: hanya ada satu bit `1` di luar lebar `n`, dan `n` bit terbawah semuanya `0`. Ini contoh aritmetika modulo yang dibahas di subbab 30. [2]

Tabel ini membandingkan letak perbedaan ketiga skema: pola bilangan negatif dan cara menyimpan nol.

| Nilai | Sign-magnitude (8 bit) | One’s complement (8 bit) | Two’s complement (8 bit)     |
| ----- | ---------------------- | ------------------------ | ---------------------------- |
| `+5`  | `00000101`             | `00000101`               | `00000101`                   |
| `−5`  | `10000101`             | `11111010`               | `11111011`                   |
| `+0`  | `00000000`             | `00000000`               | `00000000`                   |
| `−0`  | `10000000`             | `11111111`               | Tidak ada pola `−0` terpisah |

Sign-magnitude memisahkan tanda dari nilai absolut, sehingga mudah dibaca, tetapi penjumlahannya perlu mempertimbangkan tanda kedua bilangan. One’s complement memudahkan negasi dengan membalik bit, tetapi tetap punya dua pola nol. Pada two’s complement, rangkaian penjumlah biner yang sama bisa menghasilkan `n` bit terbawah untuk interpretasi signed maupun unsigned. Cara memeriksa apakah hasilnya muat tetap berbeda. [2][3][6]

Dengan satu pola nol, two’s complement 8-bit bisa merepresentasikan `−128`, tetapi tidak `+128`. Itu sebabnya menegasikan nilai minimum butuh tipe yang lebih lebar jika hasilnya harus tetap akurat.

## 27. Integer Bit Width

**Bit width** adalah jumlah bit yang dipakai oleh suatu representasi. Lebar 8, 16, 32, dan 64 bit setara dengan 1, 2, 4, dan 8 byte. Karena setiap bit punya dua kemungkinan, `n` bit memberi `2^n` pola. Menambah satu bit menggandakan jumlah pola yang tersedia.

Lebar bergantung pada tipe. Contohnya, Java mendefinisikan `byte`, `short`, `int`, dan `long` sebagai signed 8, 16, 32, dan 64 bit. Python `int` dapat bertambah besar sesuai kebutuhan dan memori yang tersedia. [4][5]

## 28. Integer Range & Limits

- **Unsigned:** `0` sampai `2^n − 1`. Nilai maksimum terjadi saat semua bit `1`.
- **Signed two’s complement:** `−2^(n−1)` sampai `2^(n−1) − 1`. Nilai minimum terjadi saat hanya MSB bernilai `1`. Nilai maksimum terjadi saat MSB `0` dan semua bit lain `1`. [2][3]

| Lebar  | Rentang unsigned                    | Rentang signed two’s complement                             |
| ------ | ----------------------------------- | ----------------------------------------------------------- |
| 8 bit  | 0 sampai 255                        | −128 sampai 127                                             |
| 16 bit | 0 sampai 65.535                     | −32.768 sampai 32.767                                       |
| 32 bit | 0 sampai 4.294.967.295              | −2.147.483.648 sampai 2.147.483.647                         |
| 64 bit | 0 sampai 18.446.744.073.709.551.615 | −9.223.372.036.854.775.808 sampai 9.223.372.036.854.775.807 |

## 29. Integer Overflow & Underflow

**Overflow** terjadi ketika hasil hitung tidak muat dalam tipe. Istilah **integer underflow** kadang dipakai khusus untuk hasil yang jatuh di bawah batas minimum, misalnya `0 − 1` pada unsigned. Keduanya adalah kasus hasil di luar rentang.

**Wraparound** adalah perilaku ketika hasil berputar melewati batas rentang karena hanya bit terbawah yang disimpan. Tabel ini membandingkan hasil matematis dengan hasil pada model wraparound 8-bit.

| Operasi pada 8 bit | Hasil matematis | Hasil jika memakai wraparound 8-bit |
| ------------------ | --------------- | ----------------------------------- |
| Unsigned `255 + 1` | `256`           | `00000000` → `0`                    |
| Unsigned `0 − 1`   | `−1`            | `11111111` → `255`                  |
| Signed `127 + 1`   | `128`           | `10000000` → `−128`                 |
| Signed `−128 − 1`  | `−129`          | `01111111` → `127`                  |

**Carry keluar** adalah bit tambahan yang diteruskan penjumlahan ke posisi di kiri MSB. Carry keluar dan signed overflow adalah dua hal berbeda. `01111111 + 00000001 = 10000000` tidak menghasilkan carry keluar, tetapi `127 + 1` keluar dari rentang signed 8-bit. Sebaliknya, `11111111 + 00000001` menghasilkan carry keluar, tetapi hasil signed (`−1 + 1 = 0`) masih muat. [3]

Perilaku program bergantung pada bahasa, tipe, dan operasinya. Penjumlahan `int` di Java menyimpan 32 bit terbawah dari hasil, sedangkan `Math.addExact(int, int)` melempar `ArithmeticException` jika hasilnya di luar rentang. [4][9]

## 30. Modular Arithmetic

Bayangkan jam 24 jam: satu jam setelah pukul 23 adalah pukul 00. Pada lebar `n` bit, pola hasil penjumlahan, pengurangan, atau perkalian yang hanya menyimpan `n` bit terbawah berulang setiap `2^n`. Ini adalah aritmetika **modulo `2^n`**. [3]

Contoh: pada 8 bit, `(250 + 10) mod 256 = 4` karena `260 = 1 × 256 + 4`. Untuk membaca hasil sebagai signed, tafsirkan kembali bit yang tersisa sebagai two’s complement. Misalnya, `(127 + 1) mod 256 = 128` menghasilkan bit `10000000`, yang terbaca sebagai `−128` dalam signed 8-bit.

## 31. Sign Extension & Zero Extension

Saat memperlebar representasi, bit baru ditambahkan di **sebelah kiri** untuk mempertahankan nilai:

| Teknik             | Aturan                                                   | Contoh 8 → 16 bit                                |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------ |
| **Sign extension** | Salin bit tanda saat memperlebar signed two’s complement | `11111011` → `11111111 11111011` (`−5` → `−5`)   |
| **Zero extension** | Tambahkan `0` saat memperlebar unsigned                  | `11111011` → `00000000 11111011` (`251` → `251`) |

Untuk signed nonnegatif, sign extension juga menambahkan `0` karena bit tandanya `0`. [3][7]

## 32. Integer Truncation

Saat mempersempit pola dari `n` menjadi `k` bit (`k < n`), **truncation** membuang bit di kiri dan mempertahankan `k` bit terbawah. Pola hasil sama dengan nilai awal modulo `2^k`, lalu dibaca menurut tipe tujuan. [3][8]

Contoh: `300` pada 16 bit adalah `00000001 00101100`. Sisakan 8 bit terbawah: `00101100` berarti `44`, karena `300 mod 256 = 44`. Nilai asli hanya tetap sama jika masih bisa direpresentasikan dalam tipe tujuan.

## 33. Integer Type Conversion

Konversi tipe bisa mengubah lebar, _signedness_ (apakah nilai ditafsirkan sebagai signed atau unsigned), atau keduanya. **Cek dulu apakah nilai asal muat dalam tipe tujuan**, lalu cek aturan bahasa untuk kasus di luar rentang.

- **Widening:** mengubah ke tipe yang lebih lebar. Contoh di Java: `long widened = -5;` memperlebar `int` ke `long` dan tetap menghasilkan `−5`. [7]
- **Narrowing:** mengubah ke tipe yang lebih sempit. Di Java, `(byte) 300` menghasilkan `44` karena hanya 8 bit terbawah yang disimpan. [8]

### Contoh Praktis: Membaca Field Biner

Misalkan spesifikasi file menyatakan bahwa satu byte berisi koreksi suhu dalam derajat Celsius, disimpan sebagai signed two’s complement 8-bit. Saat bertemu `0xFB` (heksadesimal untuk `11111011`), Python bisa membaca byte mentah itu dengan dua cara: [5]

```python
raw_byte = b"\xfb"
int.from_bytes(raw_byte, "big", signed=True)   # -5: koreksi turun 5 °C
int.from_bytes(raw_byte, "big", signed=False)  # 251: salah untuk field ini
```

Lebar dan pola byte tetap sama; argumen `signed` menentukan aturan pembacaan. Gunakan aturan dari spesifikasi field untuk memilihnya.

## Kesalahan Umum

- **Menganggap bit kiri `1` selalu berarti negatif.** Dalam unsigned, bit tersebut berbobot positif. Cek interpretasi tipe sebelum membaca pola bit.
- **Menyamakan carry keluar dengan signed overflow.** Untuk signed, cek apakah hasil matematis muat dalam rentang tipe, meskipun tidak ada carry keluar.
- **Mengandalkan cast untuk memvalidasi nilai.** Cast narrowing Java membuang bit. Jika nilai di luar rentang harus ditolak, periksa rentangnya sebelum cast. [8]

## Inti Materi

- Nilai suatu pola bit ditentukan oleh lebar dan skema pembacaannya.
- Two’s complement memakai satu pola nol dan penjumlahan biner pada lebar tetap, dengan rentang negatif yang lebih luas satu nilai daripada rentang positif.
- Jika operasi hanya menyimpan `n` bit terbawah, polanya mengikuti modulo `2^n`; perilaku ketika hasil tak muat tetap bergantung pada bahasa dan operasi.
- Saat memperlebar, pilih extension sesuai representasi asal. Saat mempersempit, periksa apakah nilai muat di tipe tujuan.

## Latihan Mandiri

1. Tulis `−13` dalam sign-magnitude, one’s complement, dan two’s complement 8-bit.
2. Pada model 8-bit, `01111111 + 00000001` menghasilkan `10000000` tanpa carry keluar. Mengapa operasi ini tetap mengalami overflow sebagai signed two’s complement, tetapi tidak sebagai unsigned?
3. Hitung `250 + 10` dan `3 − 5` dalam model unsigned 8-bit dengan wraparound. Tulis juga pola bit hasilnya.
4. Perlebar `10000001` dari 8 ke 16 bit dengan sign extension dan zero extension. Apa nilai yang dipertahankan masing-masing?
5. Jika `00000001 11111111` dipotong menjadi 8 bit, apa hasilnya sebagai unsigned dan signed two’s complement?

<details>
<summary>Kunci jawaban</summary>

1. `+13 = 00001101`. Sign-magnitude: `10001101`. One’s complement: `11110010`. Two’s complement: `11110011`.
2. Hasil matematis `128` melampaui batas signed `127`, sehingga pola `10000000` terbaca sebagai `−128`. Dalam unsigned, `128` masih muat dalam rentang `0–255`. Carry keluar tidak diperlukan untuk terjadinya signed overflow.
3. `260 mod 256 = 4` → `00000100`. `−2 mod 256 = 254` → `11111110`.
4. Sign extension: `11111111 10000001` (`−127`). Zero extension: `00000000 10000001` (`129`).
5. Tersisa `11111111`: `255` sebagai unsigned dan `−1` sebagai signed.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — bab induk tentang cara pola bit ditafsirkan sebagai berbagai jenis data.

## Referensi

1. Harvard University, CS50x — [Lecture 0: Computer Science and Problem Solving](https://cs50.harvard.edu/x/notes/0/#computer-science-and-problem-solving), untuk bit dan bobot posisi dalam biner.
2. MIT OpenCourseWare, 6.004 _Computation Structures_ (Spring 2017), 1.1 _Annotated Slides_ — [Encoding Signed Integers](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#13) dan [More Two’s Complement](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#15).
3. Randal E. Bryant dan David R. O’Hallaron, Carnegie Mellon University, 15-213 _Introduction to Computer Systems_ (September 2015) — [Bits, Bytes, and Integers](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/02-03-bits-ints.pdf), hlm. PDF 18 (rentang), 31–33 (extension dan truncation), serta 35–46 (aritmetika dan overflow).
4. Oracle, _Java Language Specification_, Java SE 21 — [§4.2.1: Integral Types and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.1) dan [§4.2.2: Integer Operations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.2).
5. Python Software Foundation, Python 3.13 — [Built-in Types: Numeric Types](https://docs.python.org/3.13/builtins/stdtypes.html#numeric-types-int-float-complex) dan [`int.from_bytes`](https://docs.python.org/3.13/builtins/stdtypes.html#int.from_bytes).
6. ISO/IEC JTC1/SC22/WG14, [N1570: C11 Committee Draft (2011)](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf), §6.2.6.2 paragraf 2–3, untuk bentuk one’s complement dan pola nol negatif.
7. Oracle, _Java Language Specification_, Java SE 21 — [§5.1.2: Widening Primitive Conversion](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.2).
8. Oracle, _Java Language Specification_, Java SE 21 — [§5.1.3: Narrowing Primitive Conversion](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.3).
9. Oracle, _Java SE 21 API Specification_ — [`Math.addExact(int, int)`](<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Math.html#addExact(int,int)>).

Daftar rujukan umum: [[References & Research Sources]].
