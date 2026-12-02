---
title: Information Theory & Data Compression
tags:
  - computer-science
  - data-representation
  - information-theory
  - compression
---

## Gambaran Umum

Kompresi dan perlindungan dari kesalahan sama-sama memanfaatkan **redundansi**, tetapi dengan tujuan berbeda. Kompresi memanfaatkan bagian yang bisa diprediksi untuk menulis data lebih ringkas. Kode pendeteksi atau pengoreksi kesalahan menambahkan informasi terukur agar perubahan bit dapat diketahui atau, dalam batas tertentu, diperbaiki. [1][2]

Contohnya, gzip mengompres data dengan DEFLATE dan menyimpan CRC-32 dari data asli untuk membantu memeriksa hasil dekompresi. [5][8]

## Tujuan Belajar

- Menghitung entropi sederhana dan menjelaskan hubungannya dengan kompresi.
- Membedakan lossless dan lossy serta menghitung rasio dan penghematan ukuran.
- Menelusuri cara kerja RLE, Huffman, dan kompresi berbasis kamus.
- Menjelaskan perbedaan parity, checksum, CRC, dan kode Hamming.

## Prasyarat

Pahami bit, byte, dan satuan ukuran dari [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]] serta XOR dari [[01. Foundations/Computer Science/05. Data Representations/Boolean Logic and Bitwise Operations|Boolean Logic & Bitwise Operations]]. Contoh entropi menggunakan peluang sederhana dan logaritma basis dua, misalnya `log₂(1/8) = −3`.

## 118. Introduction to Information Theory

**Information theory** mempelajari cara mengukur informasi serta batas pengodean dan komunikasi. Dalam model Shannon, **sumber** menghasilkan data, encoder menyusun representasi, **kanal** membawa data dan bisa menimbulkan kesalahan, dan decoder menafsirkan apa yang diterima. [1][2]

Ukuran informasi berkaitan dengan ketidakpastian. Hasil yang sangat mudah diprediksi membawa sedikit informasi baru. Ini berbeda dari arti atau pentingnya sebuah pesan bagi manusia. [1][2]

## 119. Information Entropy (Shannon Entropy)

Jika simbol `x` muncul dengan peluang `p(x)`, ukuran informasi untuk mengamati simbol itu adalah `−log₂ p(x)`. **Shannon entropy** adalah rata-rata tertimbangnya: `H(X) = −Σ p(x) log₂ p(x)` dalam bit per simbol. Simbol dengan peluang nol tidak menambah nilai pada jumlah. [1][2]

Misalnya, empat simbol `A`, `B`, `C`, `D` memiliki peluang `1/2`, `1/4`, `1/8`, `1/8`. Entropinya `1/2 × 1 + 1/4 × 2 + 1/8 × 3 + 1/8 × 3 = 1,75 bit/simbol`. Jika keempat simbol sama mungkin, hasilnya `2 bit/simbol`. [1][2]

Untuk sumber yang menghasilkan simbol secara independen dengan distribusi yang sama, entropi memberi batas teoretis pada jumlah bit rata-rata per simbol untuk pengodean lossless. Rasio kompresi satu file nyata tetap bergantung pada model, algoritme, dan informasi tambahan yang harus disimpan. [1][2]

## 120. Information Redundancy

**Redundansi** muncul ketika representasi menyediakan lebih banyak bit daripada yang diperlukan oleh model sumber. Penyebabnya bisa berupa peluang simbol yang tidak merata atau pola yang dapat diprediksi dari simbol sebelumnya. Misalnya, pengulangan `AAAAAA` dapat dinyatakan dengan simbol `A` dan jumlah pengulangannya. [1][2][4]

Redundansi juga bisa sengaja ditambahkan. Misalnya, satu parity bit membuat perubahan satu bit dapat dideteksi. Redundansi ini menambah ukuran, tetapi berguna untuk pemeriksaan data. [2]

## 121. What Is Data Compression?

**Data compression** mengodekan data menggunakan representasi yang biasanya lebih ringkas daripada bentuk asalnya. Decoder perlu mengetahui aturan kompresi yang digunakan. Format juga bisa membutuhkan header, tabel kode, atau penanda akhir, sehingga data kecil maupun data yang sudah terkompresi bisa membesar jika dikompresi lagi. [4][5][8]

## 122. Lossless vs. Lossy Compression

| Aspek            | Lossless                                                     | Lossy                                                                         |
| ---------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Setelah didekode | Data asli kembali persis.                                    | Hasil adalah pendekatan terhadap data asli.                                   |
| Cocok saat       | Setiap byte penting, seperti data program, teks, atau arsip. | Perubahan pada gambar atau suara dapat diterima demi ukuran yang lebih kecil. |
| Contoh           | gzip untuk byte umum; PNG untuk gambar.                      | JPEG yang umum dipakai untuk foto; MP3 untuk audio.                           |

Memilih lossy berarti menentukan jenis perbedaan yang masih bisa diterima. Pada lossless, kualitas rekonstruksi tidak menjadi pilihan: data yang didekode harus sama dengan data yang dikompresi. [5][8][10]

## 123. Compression Ratio

Catatan ini memakai konvensi **rasio kompresi = ukuran asli ÷ ukuran terkompresi**. Nyatakan konvensinya karena alat lain bisa menampilkan kebalikannya atau menyebut persentase penghematan. Gunakan satuan yang sama pada pembilang dan penyebut.

Jika `1.200 B` menjadi `300 B`, rasionya `4:1`. Ukuran hasil adalah `300 ÷ 1.200 = 25%` dari ukuran asli, sedangkan penghematannya `1 − 0,25 = 75%`. Bandingkan ukuran file lengkap jika yang penting adalah ruang penyimpanan atau jumlah byte yang dikirim.

## 124. Run-Length Encoding (RLE)

**RLE** mengganti simbol berurutan yang sama dengan panjang pengulangan dan simbolnya. Setiap kelompok berurutan disebut **run**. Misalnya, `AAAABBBCCD` menjadi `(4,A) (3,B) (2,C) (1,D)`. Simbol `A` yang muncul lagi setelah simbol lain akan membentuk run baru. [4]

Jika simbol dan hitungan masing-masing berukuran satu byte, ukuran contoh itu turun dari `10 B` menjadi `8 B`, tanpa menghitung header. Pada model yang sama, `ABCD` justru naik dari `4 B` menjadi `8 B` karena semua run panjangnya satu. Beberapa format RLE menyediakan cara untuk menyalin deretan tanpa pengulangan sebagai data literal. [4]

## 125. Huffman Coding

**Huffman coding** cenderung memberi kode lebih pendek pada simbol yang lebih sering muncul. Mulai dari bobot tiap simbol, gabungkan dua bobot terkecil menjadi satu simpul, lalu ulangi sampai terbentuk pohon. Beri label `0` dan `1` pada cabang; jalur dari akar ke simbol menjadi kodenya. Kode ini **prefix-free**, artinya tidak ada kode simbol yang menjadi awalan kode simbol lain. [2][3]

Untuk distribusi pada subbab 119, gabungkan `C` dan `D` (masing-masing `1/8`). Bobot gabungannya `1/4`, lalu digabung dengan `B` (`1/4`). Hasilnya digabung dengan `A` (`1/2`). Salah satu pelabelan cabang menghasilkan kode berikut:

| Simbol | Peluang | Kode  |
| ------ | ------- | ----- |
| `A`    | `1/2`   | `0`   |
| `B`    | `1/4`   | `10`  |
| `C`    | `1/8`   | `110` |
| `D`    | `1/8`   | `111` |

`ACBA` menjadi `0 110 10 0`, ditulis sebagai `0110100` tanpa spasi. Decoder tetap bisa menemukan batasnya dengan mengikuti pohon. Pada distribusi contoh ini panjang rata-ratanya `1,75 bit/simbol`, tanpa menghitung biaya tabel kode. [2]

## 126. Lempel–Ziv Compression

**Lempel–Ziv** adalah keluarga metode kompresi lossless. Pada **LZ77**, encoder mencari kecocokan dengan data yang baru diproses dalam **sliding window**, yaitu bagian riwayat yang tersedia dalam jangkauan tertentu. Encoder dapat menulis **literal** (simbol asli) atau referensi yang menyatakan jarak mundur dan panjang salinan. [5]

Untuk ilustrasi, `ABCABCABC` bisa ditulis sebagai literal `A`, `B`, `C`, diikuti referensi `(jarak = 3, panjang = 6)`. Decoder menyalin tiga simbol sebelumnya satu per satu. Setelah tiga simbol pertama ditambahkan ke keluaran, simbol baru itu ikut menjadi bagian dari riwayat yang dapat disalin untuk menyelesaikan enam simbol. [5]

## 127. Dictionary-Based Compression

**Kompresi berbasis kamus** mengganti bagian data dengan referensi. LZ77 menggunakan riwayat keluaran sebagai kamus implisit. Metode lain, seperti **LZW**, membangun tabel rangkaian simbol dan mengeluarkan kode yang merujuk ke entri tabel. Encoder dan decoder mengikuti aturan yang sama agar isi kamus tetap cocok. [5][6]

Sebagai contoh penggunaan, GIF memakai LZW untuk data gambar, sedangkan DEFLATE memadukan referensi LZ77 dengan pengodean Huffman. Keduanya menunjukkan bahwa menemukan pengulangan dan memilih kode bit dapat menjadi tahap yang berbeda. [5][6]

## 128. Error Detection & Error Correction

**Error detection** menjawab apakah data yang diterima menunjukkan adanya kesalahan. **Error correction** berusaha menemukan data yang benar tanpa mengirim ulang, selama perubahan masih dalam kemampuan kode. Jika sistem hanya mendeteksi kesalahan, responsnya bisa berupa penolakan data atau permintaan kirim ulang. [2][9]

**Codeword** adalah pola bit lengkap yang dihasilkan dengan aturan suatu kode. **Hamming distance** adalah jumlah posisi bit yang berbeda antara dua pola dengan panjang sama. Jika jarak minimum antar codeword valid adalah `d`, kode dapat mendeteksi sampai `d − 1` perubahan bit saat dipakai hanya untuk deteksi, atau mengoreksi sampai `⌊(d − 1)/2⌋` perubahan bit. Notasi `⌊…⌋` berarti dibulatkan ke bawah. Kedua batas itu tidak selalu bisa dicapai sekaligus. [2][9]

## 129. Parity Bits

**Parity bit** menambahkan satu bit agar jumlah bit `1` sesuai aturan. Untuk **even parity**, totalnya harus genap; untuk **odd parity**, totalnya harus ganjil. Data `1011` punya tiga bit `1`, jadi even parity menambahkan `1` agar hasil `10111` memiliki empat bit `1`. [2]

Satu perubahan bit membalik parity, tetapi dua perubahan bisa saling meniadakan dari sudut pandang pemeriksaan parity. Satu parity bit tidak dapat menentukan posisi bit yang salah. [2]

## 130. Checksums

**Checksum** adalah nilai yang dihitung dari bagian data tertentu. Pembaca menghitungnya lagi dan membandingkannya dengan nilai yang disimpan atau dikirim. Ketidakcocokan menandakan perubahan; kecocokan tidak membuktikan bahwa data identik. [7]

Sebagai ilustrasi, checksum penjumlahan modulo `256` untuk byte `0x34` dan `0x12` adalah `0x46`. Jika kedua byte tertukar, hasilnya tetap `0x46`. Ini bukan algoritme Internet Checksum; RFC 1071 menjelaskan penjumlahan komplemen satu atas word 16-bit dengan komplemen hasilnya. [7]

## 131. Cyclic Redundancy Check (CRC)

**CRC** menafsirkan bit sebagai koefisien polinomial. Encoder membagi pola yang sudah diberi ruang untuk sisa dengan **generator polynomial** yang disepakati. Penjumlahan dan pengurangan dalam pembagian ini memakai XOR, tanpa carry atau borrow. Sisa menjadi nilai pemeriksaan. [8]

Pada model CRC sederhana, gunakan data `1011` dan generator `1101` (derajat tiga). Tambahkan tiga nol menjadi `1011000`. Pada setiap langkah, sejajarkan bit `1` paling kiri generator dengan bit `1` paling kiri hasil sementara, lalu lakukan XOR: [8]

```text
  1011000
⊕ 1101000   generator digeser 3 posisi
= 0110000
⊕ 0110100   generator digeser 2 posisi
= 0000100
```

Sisanya `100`, jadi kirim `1011100`. Jika dibagi generator yang sama, urutan lengkapnya bersisa `000`. Perubahan yang menghasilkan sisa bukan nol terdeteksi.

Format nyata menetapkan parameter CRC, seperti generator, nilai awal, dan cara memproses bit. Misalnya, gzip memakai CRC-32 pada data yang belum dikompresi. CRC dipakai untuk mendeteksi perubahan yang tidak disengaja; CRC bukan bukti autentisitas dan tidak dengan sendirinya menunjukkan cara memperbaiki data. [8]

## 132. Hamming Codes

**Hamming code** memakai beberapa parity bit yang masing-masing mengawasi kelompok posisi berbeda. Pada contoh Hamming `(7,4)`, empat bit data diletakkan di posisi `3`, `5`, `6`, dan `7`; parity berada di posisi `1`, `2`, dan `4`. Posisi dihitung dari kiri, dimulai dari `1`. [9]

Untuk data `1011`, even parity menghasilkan codeword `0110011`:

| Pemeriksaan | Posisi yang diperiksa | Bit parity saat encoding |
| ----------- | --------------------- | ------------------------ |
| `p1`        | `1, 3, 5, 7`          | `0`                      |
| `p2`        | `2, 3, 6, 7`          | `1`                      |
| `p4`        | `4, 5, 6, 7`          | `0`                      |

Jika bit ke-6 berubah, penerima mendapat `0110001`. Pemeriksaan `p2` dan `p4` gagal, sedangkan `p1` lulus. Gabungan hasil pemeriksaan ini disebut **syndrome**: `110₂ = 6` saat dibaca dari `p4`, `p2`, lalu `p1`. Dengan asumsi hanya satu bit yang salah, balik posisi ke-6 untuk memperbaikinya. [9]

Hamming `(7,4)` biasa dapat mengoreksi satu bit, tetapi decoder yang langsung memakai syndrome untuk koreksi bisa salah mengoreksi dua bit yang rusak. Menambah satu parity bit keseluruhan menghasilkan varian **SECDED** (_single-error correction, double-error detection_) untuk membedakan kasus satu dan dua perubahan bit. [2][9]

### Contoh Praktis: Ukur dan Verifikasi Kompresi gzip

Contoh Node.js berikut menghitung rasio dengan ukuran buffer yang sebenarnya dan memeriksa bahwa hasil dekompresi sama persis dengan sumber. gzip juga menyimpan CRC-32 untuk pemeriksaan data pada formatnya. [8][11]

```javascript
const assert = require("node:assert/strict")
const { gzipSync, gunzipSync } = require("node:zlib")

const source = Buffer.from("catatan data\n".repeat(100), "utf8")
const compressed = gzipSync(source)
assert.deepEqual(gunzipSync(compressed), source)

console.log("Asli:", source.length, "byte")
console.log("gzip:", compressed.length, "byte")
console.log("Rasio:", (source.length / compressed.length).toFixed(2) + ":1")
```

## Kesalahan Umum

- **Menganggap entropi mengukur makna pesan.** Entropi Shannon di sini mengukur ketidakpastian sumber menurut distribusinya.
- **Menganggap semua data mengecil setelah dikompresi.** Pola sumber dan overhead format memengaruhi hasil.
- **Menyamakan rasio kompresi dengan persen hemat.** Rasio `4:1` berarti ukuran hasil `25%` dari asal dan hemat `75%`.
- **Menganggap parity, checksum, atau CRC mengoreksi kesalahan.** Koreksi membutuhkan kode dan decoder yang dirancang untuk memperbaiki kesalahan dalam batas tertentu.

## Inti Materi

- Entropi menggambarkan batas pengodean lossless menurut model sumber; pola yang dapat diprediksi memberi peluang kompresi.
- RLE merangkum pengulangan berurutan, Huffman memberi kode berdasarkan frekuensi, dan metode Lempel–Ziv mengganti rangkaian dengan referensi.
- Parity, checksum, dan CRC membantu mendeteksi perubahan dengan jaminan yang berbeda.
- Kode Hamming dapat melokalisasi perubahan bit jika jumlah kesalahannya masih dalam kemampuan kode.

## Latihan Mandiri

1. Hitung entropi sumber yang punya dua simbol dengan peluang masing-masing `1/2`. Berapa entropinya jika satu simbol selalu muncul?
2. Encode `AAAAABBC` dengan model RLE pada subbab 124. Jika satu pasangan memakai dua byte, berapa penghematan ukurannya?
3. Dengan tabel Huffman di subbab 125, decode `011110`. Mengapa tidak perlu pemisah di antara simbol?
4. Dua bit berbeda pada codeword dengan even parity terbalik sekaligus. Apakah pemeriksaan parity pasti gagal? Jelaskan.
5. Pada Hamming `(7,4)`, hasil pemeriksaan `p4`, `p2`, `p1` adalah `1, 0, 1`. Jika ada tepat satu kesalahan, posisi mana yang harus dibalik?

<details>
<summary>Kunci jawaban</summary>

1. Dua simbol sama mungkin memberi `1 bit/simbol`. Jika satu simbol selalu muncul, entropinya `0 bit/simbol` karena tidak ada ketidakpastian.
2. `(5,A) (2,B) (1,C)` memakai `6 B` dari `8 B`. Penghematan `2 B` atau `25%`.
3. `0 111 10` berarti `ADB`. Kode prefix-free membuat setiap kode dapat dibaca sampai mencapai satu simbol tanpa tertukar dengan awalan kode lain.
4. Tidak. Dua pembalikan mempertahankan parity total, sehingga pemeriksaan parity saja tidak mendeteksinya.
5. Syndrome `101₂` bernilai `5`. Balik bit pada posisi ke-5.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Boolean Logic and Bitwise Operations|Boolean Logic & Bitwise Operations]] — XOR dan operasi bit yang dipakai pada CRC.
- [[01. Foundations/Computer Science/05. Data Representations/Multimedia Data Representation|Multimedia Data Representation]] — contoh pemilihan codec lossless dan lossy.
- [[01. Foundations/Computer Science/05. Data Representations/Data Formats and Serialization|Data Formats & Serialization]] — posisi kompresi di antara transformasi data.

## Referensi

1. Claude E. Shannon, [A Mathematical Theory of Communication](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf), _Bell System Technical Journal_, vol. 27 (1948), Part I, §6–9: entropi, sumber diskret, dan pengodean.
2. MIT OpenCourseWare, 6.004 _Computation Structures_ (Spring 2017), 1.1 _Annotated Slides_ — [Entropy](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#6), [Huffman’s Algorithm](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#18), dan [Error Detection](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#20) hingga _Error Correction_.
3. David A. Huffman, [A Method for the Construction of Minimum-Redundancy Codes](https://doi.org/10.1109/JRPROC.1952.273898), _Proceedings of the IRE_, vol. 40 (1952), hlm. 1098–1101.
4. Microsoft Learn, Win32 — [Bitmap Compression](https://learn.microsoft.com/en-us/windows/win32/gdi/bitmap-compression), bagian `BI_RLE8`, untuk run-length encoding dan mode literal.
5. P. Deutsch, IETF [RFC 1951: DEFLATE Compressed Data Format Specification Version 1.3](https://www.rfc-editor.org/rfc/rfc1951.html) (1996), §3.2: Huffman dan referensi panjang–jarak.
6. CompuServe, [Graphics Interchange Format, Version 89a](https://www.w3.org/Graphics/GIF/spec-gif89a.txt) (1990), Appendix F: _Variable-Length-Code LZW Compression_.
7. R. Braden, D. Borman, dan C. Partridge, IETF [RFC 1071: Computing the Internet Checksum](https://www.rfc-editor.org/rfc/rfc1071.html) (1988), §1–2.
8. IETF [RFC 3385: Internet Protocol Small Computer System Interface (iSCSI) Cyclic Redundancy Check (CRC)/Checksum Considerations](https://www.rfc-editor.org/rfc/rfc3385.html) (2002), §3: CRC; P. Deutsch, IETF [RFC 1952: GZIP File Format Specification Version 4.3](https://www.rfc-editor.org/rfc/rfc1952.html) (1996), §2.3.1: CRC-32 dalam gzip.
9. MIT OpenCourseWare, 6.02 _Introduction to EECS II: Digital Communication Systems_ (Fall 2012) — [Linear Block Codes: Encoding and Syndrome Decoding](https://ocw.mit.edu/courses/6-02-introduction-to-eecs-ii-digital-communication-systems-fall-2012/resources/mit6_02f12_chap06/), bab 6.
10. W3C, [Portable Network Graphics (PNG) Specification, Third Edition](https://www.w3.org/TR/png-3/) (Recommendation, 2025); ITU-T [Recommendation T.81: Digital Compression and Coding of Continuous-Tone Still Images](https://www.itu.int/rec/T-REC-T.81/en) (1992); Library of Congress, [MP3 (MPEG Layer III Audio Encoding)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000012.shtml).
11. Node.js, dokumentasi v24 — [`zlib.gzipSync`](https://nodejs.org/docs/latest-v24.x/api/zlib.html#zlibgzipsyncbuffer-options) dan [`zlib.gunzipSync`](https://nodejs.org/docs/latest-v24.x/api/zlib.html#zlibgunzipsyncbuffer-options).

Daftar rujukan umum: [[References & Research Sources]].
