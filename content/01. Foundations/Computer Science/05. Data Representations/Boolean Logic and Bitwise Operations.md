---
title: Boolean Logic & Bitwise Operations
tags:
  - computer-science
  - data-representation
  - boolean-logic
  - binary
---

## Gambaran Umum

**Boolean logic** membantu program menjawab pertanyaan yang hasilnya `true` atau `false`. **Bitwise operations** menerapkan aturan seperti AND, OR, dan XOR pada setiap posisi dalam pola bit. Aturan dasarnya sama, tetapi tujuannya berbeda: memutuskan apakah suatu kondisi terpenuhi, atau membaca dan mengubah bagian tertentu dari sebuah pola bit. [1][3]

Misalnya, satu integer dapat menyimpan pengaturan **suara**, **getar**, dan **tema gelap** sebagai tiga bit terpisah. Operasi bitwise memungkinkan program menyalakan tema gelap tanpa mengubah dua pengaturan lain.

## Tujuan Belajar

- Membaca tabel kebenaran dan menyederhanakan kondisi dengan Boolean algebra.
- Membedakan operator logika yang bekerja pada kondisi dan operator bitwise yang bekerja per posisi bit.
- Memprediksi hasil left shift, logical right shift, dan arithmetic right shift dengan lebar bit yang diketahui.
- Menggunakan bit mask untuk membaca dan mengubah satu atau beberapa bit flag.

## Prasyarat

Pahami nilai posisi serta MSB dan LSB dari [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]], dan bilangan bertanda dengan lebar tetap dari [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]]. Contoh kode memakai Java; contoh hitung yang ditandai 8-bit menggunakan model lebar tetap untuk memudahkan pembacaan.

## 49. Boolean Values (True & False)

Nilai **Boolean** hanya memiliki dua kemungkinan: `true` (benar) dan `false` (salah). Misalnya, kondisi `jumlah > 0` menghasilkan `true` jika jumlahnya positif. Dalam tabel kebenaran, `1` dipakai untuk mewakili `true` dan `0` untuk `false`. Itu adalah notasi: di Java, `boolean` dan `int` adalah tipe yang berbeda. [1][2]

## 50. Boolean Algebra

**Boolean algebra** adalah aturan untuk menyusun dan menyederhanakan ekspresi yang nilainya benar atau salah. Dua ekspresi ekuivalen jika hasilnya sama untuk setiap kombinasi input. Notasi `∧`, `∨`, dan `¬` berarti AND, OR, dan NOT. [1]

| Aturan    | Contoh                     | Makna                                                     |
| --------- | -------------------------- | --------------------------------------------------------- |
| Identitas | `A ∧ 1 = A`, `A ∨ 0 = A`   | Operand identitas tidak mengubah hasil.                   |
| Komplemen | `A ∧ ¬A = 0`, `A ∨ ¬A = 1` | Satu kondisi dan kebalikannya tidak bisa sama-sama benar. |
| De Morgan | `¬(A ∧ B) = ¬A ∨ ¬B`       | “Tidak keduanya” berarti setidaknya satu syarat gagal.    |
| De Morgan | `¬(A ∨ B) = ¬A ∧ ¬B`       | “Tidak satu pun” berarti kedua syarat gagal.              |

Contoh: `!(suaraAktif || getarAktif)` setara dengan `!suaraAktif && !getarAktif`. Mode senyap dalam contoh ini aktif jika keduanya mati.

## 51. Logical Operators (AND, OR, NOT)

- **AND** (`&&` di Java): benar hanya jika kedua kondisi benar.
- **OR** (`||` di Java): benar jika minimal satu kondisi benar. Dua kondisi yang sama-sama benar juga menghasilkan `true`.
- **NOT** (`!` di Java): membalik satu kondisi, dari benar ke salah atau sebaliknya. [3]

Java mengevaluasi `&&` dan `||` secara **short-circuit**: operand kanan dilewati jika hasil sudah ditentukan oleh operand kiri. Contoh `pembagi != 0 && total / pembagi > 2`: jika pembagi nol, bagian pembagian tidak dijalankan. [3]

## 52. XOR, NAND & NOR

- **XOR** (_exclusive OR_) benar jika tepat satu dari dua input benar. Contoh: untuk memilih tepat satu dari dua mode, dua pilihan yang sama-sama aktif juga dianggap tidak valid.
- **NAND** adalah kebalikan AND: `¬(A ∧ B)`. Hasilnya salah hanya saat kedua input benar.
- **NOR** adalah kebalikan OR: `¬(A ∨ B)`. Hasilnya benar hanya saat kedua input salah.

Dalam rangkaian digital, NAND dan NOR disebut **gerbang universal**: rangkaian untuk NOT, AND, dan OR dapat dibuat hanya dengan NAND, atau hanya dengan NOR. [1]

## 53. Truth Tables

**Truth table** atau tabel kebenaran menampilkan keluaran untuk semua kombinasi input. Untuk dua input Boolean ada `2² = 4` baris. Pada baris terakhir, saat kedua input `1`, OR menghasilkan `1` sedangkan XOR menghasilkan `0`. [1]

| A   | B   | AND | OR  | XOR | NAND | NOR |
| --- | --- | --- | --- | --- | ---- | --- |
| 0   | 0   | 0   | 0   | 0   | 1    | 1   |
| 0   | 1   | 0   | 1   | 1   | 1    | 0   |
| 1   | 0   | 0   | 1   | 1   | 1    | 0   |
| 1   | 1   | 1   | 1   | 0   | 0    | 0   |

NOT hanya punya satu input: `NOT 0 = 1` dan `NOT 1 = 0`. Untuk memeriksa hukum De Morgan, buat kolom antara seperti `A AND B`, lalu bandingkan hasil akhir kedua ekspresi di setiap baris.

## 54. Bitwise vs. Logical Operations

Operasi **logical** menggabungkan kondisi menjadi satu hasil Boolean. Operasi **bitwise** pada integer menggabungkan pola bit yang sejajar; hasilnya adalah pola baru. Dalam contoh 4-bit, `1010 AND 1100 = 1000`: hanya posisi paling kiri bernilai `1` pada kedua operand. [3]

Di Java, `&&` dan `||` hanya menerima operand Boolean. `&`, `|`, dan `^` bekerja per bit pada integer, tetapi juga bisa dipakai pada dua operand Boolean. Dalam bentuk Boolean, ketiganya mengevaluasi kedua operand. Jadi `a & b` pada Boolean bisa memberi hasil yang sama dengan `a && b`, namun perilaku evaluasinya berbeda. [3]

## 55. Bitwise AND, OR, XOR & NOT

Contoh berikut memakai `A = 1010` dan `B = 1100`. Terapkan satu aturan dari tabel kebenaran pada setiap kolom, tanpa carry ke kolom lain. Code block memakai lebar 4-bit supaya efek `NOT` terlihat. [3]

```text
A AND B    1010 AND 1100  = 1000   pertahankan bit yang sama-sama 1
A OR  B    1010 OR  1100  = 1110   gabungkan posisi yang bernilai 1
A XOR B    1010 XOR 1100  = 0110   tandai posisi yang berbeda
NOT A      NOT 1010      = 0101   balik semua bit pada lebar 4-bit
```

Di Java, padanannya `&`, `|`, `^`, dan `~`. `~0b1010` menghasilkan `-11` sebagai `int`, karena yang dibalik adalah seluruh 32 bit. Untuk mengambil empat bit terbawah saja, gunakan `(~0b1010) & 0b1111`, yang menghasilkan `0101` pada lebar 4-bit. [2][3]

## 56. Bit Shifting (Left Shift & Right Shift)

**Shift** memindahkan bit sejumlah posisi. Pada lebar tetap, bit yang keluar tidak disimpan. **Left shift** mengisi sisi kanan dengan `0`; **right shift** mengisi sisi kiri sesuai jenis shift. [3]

Contoh left shift satu posisi pada lebar 8-bit: `10110010 → 01100100`. Bit `1` paling kiri hilang, dan sisi kanan mendapat `0`. Jika tidak ada bit `1` yang terbuang, left shift sebanyak `k` posisi memberi pola unsigned untuk hasil perkalian dengan `2^k`. Jika bit `1` terbuang, hasil penuh tidak muat dalam lebar tersebut.

Di Java, `int` memakai lebar 32 bit. Hanya lima bit terbawah dari jumlah shift yang dipakai, sehingga `1 << 32` sama dengan `1 << 0`. Untuk mask `int`, gunakan posisi `0–31`; jangan menganggap posisi di luar rentang menghasilkan mask nol. [2][3]

## 57. Arithmetic vs. Logical Shift

Pada **logical right shift**, bit baru di kiri selalu `0`. Pada **arithmetic right shift**, bit baru di kiri menyalin bit tanda, sehingga hasil untuk pola signed negatif tetap bertanda negatif. Bandingkan hasil untuk `10110010` pada model 8-bit berikut. [3]

| Operasi                | Bit yang masuk di kiri | Hasil setelah bergeser 1 posisi |
| ---------------------- | ---------------------- | ------------------------------- |
| Logical right shift    | `0`                    | `01011001`                      |
| Arithmetic right shift | Salinan MSB (`1`)      | `11011001`                      |

Di Java, `>>>` melakukan logical right shift dan `>>` melakukan arithmetic right shift. Contoh `-10 >> 1` menghasilkan `-5`, sedangkan `-10 >>> 1` menghasilkan `2147483643` karena pola `int` 32-bit digeser dengan isi `0` di kiri. Arithmetic right shift membulatkan pembagian dengan pangkat dua ke bawah: `-3 >> 1` menghasilkan `-2`, sedangkan `-3 / 2` di Java menghasilkan `-1` karena pembagian integer membulatkan ke nol. [3]

## 58. Bit Masking

**Bit mask** adalah pola yang menandai posisi yang ingin diperiksa atau diubah. Pada operasi AND, `1` di mask mempertahankan bit asal, dan `0` menghapusnya. Untuk mengambil beberapa bit yang tidak berada di posisi terbawah, ambil dengan mask lalu geser ke kanan. [3]

Misalnya, `0b1101_0110` menyimpan dua field 4-bit. Untuk mengambil field atas, AND dengan `0b1111_0000` agar field bawah menjadi nol, lalu geser empat posisi ke kanan: [3]

```text
    1101 0110  nilai asli
  & 1111 0000  mask untuk field atas
  = 1101 0000
>>>         4  geser 4 posisi ke kanan, isi kiri dengan nol
  = 0000 1101  nilai field: 13
```

Ekspresi Java-nya `(nilai & 0b1111_0000) >>> 4`. Untuk satu bit di posisi `k`, hitung dari kanan mulai `0` dan buat mask dengan `1 << k`.

## 59. Bit Flags

**Bit flag** adalah satu bit yang menandai satu keadaan, misalnya aktif atau tidak aktif. Setiap flag independen memakai satu posisi berbeda, sehingga mask satu flag adalah pangkat dua. Flag dapat digabung dengan OR dan diperiksa dengan AND. Dengan pola `0`, tidak ada flag yang aktif. [3][4]

| Flag       | Mask  | Nilai |
| ---------- | ----- | ----- |
| Suara      | `001` | `1`   |
| Getar      | `010` | `2`   |
| Tema gelap | `100` | `4`   |

`001 OR 100 = 101` berarti suara dan tema gelap aktif, sedangkan getar mati. Berbeda dengan field pada subbab 58, yang bit-bitnya bersama-sama membentuk satu nilai, setiap bit flag punya arti sendiri.

## 60. Setting, Clearing, Toggling & Testing Bits

Dengan `flags` sebagai pola awal dan `mask` yang menandai bit sasaran, gunakan salah satu ekspresi Java berikut. Bit di luar mask tetap sama pada operasi set, clear, dan toggle. [3]

| Tujuan                                         | Ekspresi Java                  | Efek pada bit sasaran                   |
| ---------------------------------------------- | ------------------------------ | --------------------------------------- |
| Set                                            | <code>flags &#124; mask</code> | Jadikan `1`.                            |
| Clear                                          | `flags & ~mask`                | Jadikan `0`.                            |
| Toggle                                         | `flags ^ mask`                 | Balik `0 ↔ 1`.                          |
| Test satu bit atau minimal satu bit dalam mask | `(flags & mask) != 0`          | `true` jika ada bit sasaran yang aktif. |
| Test semua bit dalam mask                      | `(flags & mask) == mask`       | `true` jika semua bit sasaran aktif.    |

### Contoh Praktis: Ubah Pengaturan Tanpa Mengubah Flag Lain

```java
int suara = 1 << 0;
int getar = 1 << 1;
int temaGelap = 1 << 2;

int flags = suara | getar;  // 011
flags |= temaGelap;         // 111: nyalakan tema gelap
flags &= ~getar;            // 101: matikan getar
flags ^= suara;             // 100: balik status suara

int mask = suara | temaGelap;
boolean adaYangAktif = (flags & mask) != 0;      // true: tema gelap aktif
boolean keduanyaAktif = (flags & mask) == mask;  // false: suara mati
```

Gunakan mask yang sama saat menulis dan membaca pengaturan. Jika flag disimpan di file atau dikirim ke sistem lain, arti setiap posisi perlu disepakati.

## Kesalahan Umum

- **Memakai `&` saat mengandalkan short-circuit.** Di Java, `&` pada Boolean tetap mengevaluasi sisi kanan.
- **Mengabaikan lebar saat memakai `~` atau shift.** Tentukan dulu apakah contohnya 4-bit, 8-bit, atau `int` 32-bit.
- **Menganggap test `!= 0` berarti semua flag aktif.** Itu hanya mengecek apakah ada minimal satu bit yang cocok. Untuk semua, bandingkan hasil AND dengan mask.
- **Memakai XOR untuk menyalakan flag.** XOR membalik keadaan, jadi flag yang sudah aktif justru mati. Gunakan OR untuk set.

## Inti Materi

- Tabel kebenaran membantu membandingkan ekspresi logika; operasi bitwise memakai tabel yang sama pada setiap posisi bit.
- Lebar dan aturan pengisian bit menentukan hasil shift; logical dan arithmetic right shift bisa menghasilkan pola berbeda.
- Mask membantu memilih bit tanpa mengubah posisi lain yang perlu dipertahankan.
- Untuk flags, gunakan OR untuk set, AND dengan mask terbalik untuk clear, XOR untuk toggle, dan AND untuk test.

## Latihan Mandiri

1. Untuk `A = 1` dan `B = 1`, hitung OR, XOR, NAND, dan NOR. Mengapa XOR berbeda dari OR?
2. Dalam model 8-bit, geser `10010110` satu posisi ke kanan dengan logical shift dan arithmetic shift. Apa yang berbeda?
3. Nilai `10110100` menyimpan field 3-bit pada posisi `6`, `5`, dan `4`. Pilih mask, lalu ambil nilai field itu.
4. Dengan `flags = 0101` dan `mask = 0011`, hitung set, clear, dan toggle secara terpisah dari nilai awal. Apakah ada bit sasaran yang aktif? Apakah semuanya aktif?
5. Di Java, pada kondisi `pembagi != 0 && total / pembagi > 2`, apa yang berubah jika `&&` diganti dengan `&` dan `pembagi` adalah integer bernilai `0`?

<details>
<summary>Kunci jawaban</summary>

1. OR `1`, XOR `0`, NAND `0`, NOR `0`. OR menerima minimal satu input benar; XOR menerima tepat satu.
2. Logical `01001011`, arithmetic `11001011`. Logical mengisi kiri dengan `0`; arithmetic menyalin MSB `1`.
3. Mask `01110000`. AND menghasilkan `00110000`, lalu geser empat posisi ke kanan untuk mendapat `011₂`, yaitu `3`.
4. Set `0111`, clear `0100`, toggle `0110`. Hasil AND `0001`, jadi ada bit sasaran yang aktif, tetapi tidak semuanya.
5. `&` tetap mengevaluasi pembagian. Pembagian integer dengan nol melempar `ArithmeticException`; `&&` akan melewati bagian kanan dan menghasilkan `false`.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]] — dasar nilai posisi, biner, dan MSB/LSB.
- [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]] — lebar bit, two’s complement, dan batas integer.

## Referensi

1. MIT OpenCourseWare, 6.004 _Computation Structures_ (Spring 2017), 4.1 _Annotated Slides_ — [Functional Specifications](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c4/c4s1/#1), [More Building Blocks](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c4/c4s1/#6), [Universal Building Blocks](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c4/c4s1/#7), dan [Logic Simplification](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c4/c4s1/#11).
2. Oracle, _Java Language Specification_, Java SE 21 — [§4.2.1: Integral Types and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.1) dan [§4.2.5: The `boolean` Type and `boolean` Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.5).
3. Oracle, _Java Language Specification_, Java SE 21 — [§15.15.4–5: Unary Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.15.4), [§15.17.2: Division Operator](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.17.2), [§15.19: Shift Operators](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.19), dan [§15.22–24: Bitwise and Logical Operators, Conditional AND and OR](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.22).
4. Microsoft Learn, .NET 9 — [`FlagsAttribute` Class: Guidelines for FlagsAttribute and Enum](https://learn.microsoft.com/en-us/dotnet/api/system.flagsattribute?view=net-9.0), untuk mask pangkat dua, penggabungan flags, dan pengujian bit.

Daftar rujukan umum: [[References & Research Sources]].
