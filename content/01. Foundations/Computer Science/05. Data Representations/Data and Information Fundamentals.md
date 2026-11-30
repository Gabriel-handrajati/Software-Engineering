---
title: Data & Information Fundamentals
tags:
  - computer-science
  - data-representation
  - binary
---

## Gambaran Umum

Pola `01000001` bisa dibaca sebagai bilangan `65` atau sebagai huruf `A`. Bitnya sama; **aturan pembacaan** menentukan artinya. Aturan ini penting saat program membaca file, menerima data dari perangkat lain, atau mengirim teks lewat jaringan. [2][6]

## Tujuan Belajar

- Menjelaskan perbedaan data, informasi, dan representasi dengan satu contoh.
- Membedakan data analog dan digital serta menjelaskan bagaimana sinyal analog didigitalkan.
- Menghitung hubungan bit, nibble, byte, serta satuan desimal dan biner.
- Menjelaskan encoding dan decoding serta mendiagnosis kesalahan interpretasi sederhana.

## Prasyarat

Tidak perlu bisa mengonversi bilangan biner. Cukup pahami perkalian serta arti pangkat, misalnya `2^3 = 2 × 2 × 2`.

## 1. What Is Data?

**Data** adalah representasi fakta, pengamatan, atau instruksi dalam bentuk yang dapat dicatat, dikomunikasikan, atau diolah. Contohnya angka `245` dari sensor, teks alamat, dan rekaman suara. Data tidak harus berupa angka, dan tidak harus berbentuk digital. [1]

## 2. Data vs. Information

Untuk bab ini, gunakan pembedaan praktis: **data** adalah apa yang dicatat; **informasi** adalah makna yang diperoleh setelah data dibaca dalam konteks. Istilah ini bisa tumpang tindih dalam sumber yang berbeda. [1]

| Yang tersedia                                                                    | Apa yang bisa dipahami                                                         |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Sensor mengirim `245`                                                            | Ada nilai tercatat, tetapi besaran dan satuannya belum diketahui.              |
| Format sensor menyatakan setiap unit bernilai `0,1 °C`                           | `245 × 0,1 °C = 24,5 °C`.                                                      |
| Catatan menyebut sensor berada di ruang server dan pembacaan diambil pukul 09.00 | Informasinya: suhu yang tercatat di ruang server pukul 09.00 adalah `24,5 °C`. |

Konteks tidak harus mengubah data awal. Dalam contoh ini, nilai `245` tetap sama di setiap langkah.

## 3. What Is Data Representation?

**Data representation** adalah cara suatu nilai atau objek dinyatakan dalam bentuk tertentu. Skema representasi menetapkan **apa yang diwakili** dan **bagaimana bentuknya dibaca**. Misalnya, teks bisa direpresentasikan sebagai byte UTF-8, sementara suhu bisa direpresentasikan sebagai bilangan bulat dengan skala `0,1 °C` per unit. [2][6]

Dua program dapat bertukar byte dengan benar tetapi tetap menghasilkan informasi keliru jika tidak menyepakati formatnya. Misalnya, program yang membaca `245` langsung sebagai `245 °C` mengabaikan skala yang ditetapkan pengirim.

## 4. Analog vs. Digital Data

| Aspek                | Analog                                            | Digital                                                                            |
| -------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Nilai yang digunakan | Dapat berubah secara kontinu dalam suatu rentang. | Diwakili dengan sekumpulan nilai atau simbol diskret, yaitu pilihan yang terpisah. |
| Contoh               | Tegangan mikrofon yang mengikuti gelombang suara. | Deretan angka hasil pengukuran tegangan mikrofon.                                  |

Untuk mendigitalkan sinyal analog, alat mengambil nilai pada waktu tertentu (**sampling**), memetakannya ke tingkat nilai yang tersedia (**quantization**), lalu menyandikan tiap tingkat sebagai pola bit. Sampling menentukan **kapan** sinyal diukur; quantization menentukan **nilai mana** yang dapat disimpan. [3]

Misalnya, pengukuran `0,74 V` dapat dicatat sebagai `0,7 V` jika tingkat yang tersedia berjarak `0,1 V` dan alat membulatkan ke tingkat terdekat. Nilai antara dua waktu sampling tidak dicatat sebagai sampel tersendiri, dan kuantisasi dapat mengubah nilai tiap sampel. Data yang sejak awal dibuat sebagai simbol digital, seperti teks yang diketik, tidak perlu melalui proses ini.

## 5. Binary Representation

**Binary representation** memakai dua simbol, `0` dan `1`. Dalam rangkaian digital, keduanya dapat diwakili oleh dua rentang tegangan yang berbeda. Tegangan adalah media fisiknya; `0` dan `1` adalah nilai logika yang digunakan untuk memproses data. [2]

Dua posisi biner memberi empat pola: `00`, `01`, `10`, dan `11`. Setiap posisi tambahan menggandakan jumlah pola, sehingga `n` bit memberi `2^n` pola. Dengan dua bit, sebuah perangkat dapat membedakan empat keadaan apabila setiap keadaan diberi pola berbeda. Skema perangkat tetap harus menetapkan arti masing-masing pola. [2]

## 6. Bits, Nibbles & Bytes

| Istilah         | Ukuran                | Contoh     |
| --------------- | --------------------- | ---------- |
| Bit             | Satu digit biner      | `1`        |
| Nibble          | 4 bit                 | `1010`     |
| Byte atau octet | 8 bit pada materi ini | `10101100` |

Satu byte berisi dua nibble. Setiap nibble mempunyai `2^4 = 16` pola, sehingga bisa ditulis dengan satu digit **heksadesimal** (basis 16). Contohnya, `1010 1100` dapat ditulis sebagai `AC` dalam heksadesimal: `1010` menjadi `A`, dan `1100` menjadi `C`. Penulisan ringkas ini tidak mengubah jumlah bit data asal. [2][4][5]

## 7. Data Size Units (KB, MB, GB, TB)

Ukuran data dalam byte sering dinyatakan dengan prefiks desimal. Setiap langkah dari `B` ke `kB`, `MB`, `GB`, lalu `TB` mengalikan jumlah byte dengan **1.000**. Contohnya, `2 MB = 2.000.000 B`. [5]

Perhatikan kapitalisasi: `B` berarti **byte**, sedangkan `bit` menyatakan satu digit biner. Misalnya, `1 MB = 8.000.000 bit`. Simbol SI untuk kilo adalah `k` kecil, jadi simbol untuk kilobyte desimal adalah **`kB`**. Jika antarmuka menampilkan `KB`, periksa dokumentasinya untuk memastikan jumlah byte yang dimaksud.

## 8. Decimal vs. Binary Units (kB vs. KiB, MB vs. MiB)

Prefiks desimal tumbuh dengan faktor `1.000`, sedangkan prefiks biner tumbuh dengan faktor `1.024` (`2^10`). Tabel berikut membandingkan keduanya dalam byte. Nama prefiks binernya adalah **kibi**, **mebi**, **gibi**, dan **tebi**. [5]

| Skala | Desimal (SI)                 | Biner (prefiks IEC)           |
| ----- | ---------------------------- | ----------------------------- |
| 1     | `1 kB = 1.000 B`             | `1 KiB = 1.024 B`             |
| 2     | `1 MB = 1.000.000 B`         | `1 MiB = 1.048.576 B`         |
| 3     | `1 GB = 1.000.000.000 B`     | `1 GiB = 1.073.741.824 B`     |
| 4     | `1 TB = 1.000.000.000.000 B` | `1 TiB = 1.099.511.627.776 B` |

Contoh: `500.000.000.000 B` sama dengan `500 GB` atau sekitar `465,66 GiB`. Jumlah byte tetap sama; angka yang tampil berbeda karena pembaginya berbeda.

## 9. Bit Patterns & Interpretation

Pola `01000001` tidak memuat label yang mengatakan “ini bilangan” atau “ini teks”. Maknanya bergantung pada aturan pembacaan yang digunakan. [2][6]

| Aturan pembacaan                                              | Hasil untuk `01000001`                                                     |
| ------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Bilangan biner 8-bit tanpa tanda                              | `65`, karena bit yang bernilai `1` berbobot `64` dan `1`.                  |
| Satu byte dalam teks UTF-8                                    | `A`; UTF-8 memakai nilai byte yang sama dengan ASCII untuk karakter ASCII. |
| Format perangkat yang menetapkan nilai suhu `0,1 °C` per unit | `6,5 °C`, setelah nilai `65` diskalakan.                                   |

Saat membaca pola bit, cari tahu **tipe datanya, berapa bit yang harus dibaca, dan aturan tambahan seperti satuan atau encoding teks**. Informasi ini bisa berasal dari spesifikasi file, protokol, atau metadata (data yang menjelaskan data lain).

## 10. Encoding & Decoding Fundamentals

**Encoding** menerapkan aturan untuk mengubah nilai atau simbol menjadi representasi yang bisa disimpan atau dikirim. **Decoding** menggunakan aturan yang sesuai untuk mendapatkan kembali nilai atau simbol dari representasi itu. Untuk teks UTF-8, nilai karakter yang ditetapkan Unicode disebut **code point**; aturan UTF-8 memetakannya menjadi urutan satu hingga empat byte. [2][6]

Alur ini menunjukkan perpindahan dari teks ke byte dan kembali ke teks. `41`, `C3`, dan `A9` adalah penulisan heksadesimal untuk tiga byte.

```text
Teks "Aé"  --encode UTF-8-->  byte 41 C3 A9
Teks "Aé"  <--decode UTF-8--  byte 41 C3 A9
```

`A` (`U+0041`) memakai satu byte (`41`), sedangkan `é` yang ditulis sebagai `U+00E9` memakai dua byte (`C3 A9`). Jika byte dipotong sehingga `C3` kehilangan pasangannya, decoder UTF-8 dalam mode ketat akan menolak urutan itu. Jika aturan pembacaannya berbeda, byte yang sama bisa diterima tetapi menghasilkan teks lain. [6][7]

### Contoh Praktis: Ukuran Teks dalam Byte

Ketika spesifikasi meminta panjang teks dalam **byte**, lakukan encoding terlebih dahulu. Di Python, `len` pada `str` menghitung code point, sedangkan `len` pada `bytes` menghitung byte. [7]

```python
text = "A\u00e9"
payload = text.encode("utf-8")

assert len(text) == 2
assert len(payload) == 3
assert payload.hex(" ") == "41 c3 a9"
assert payload.decode("utf-8") == text
```

## Kesalahan Umum

- **Mengira satu pola bit selalu memiliki satu arti.** Cek skema representasi sebelum menafsirkannya.
- **Menganggap sampling dan quantization sama.** Sampling memilih waktu ukur, sedangkan quantization memilih tingkat nilai yang dicatat.
- **Menyamakan MB dengan MiB.** Konversi keduanya ke byte sebelum membandingkan ukuran.
- **Menganggap panjang teks selalu sama dengan panjang byte.** Hasilnya bergantung pada isi teks dan encoding yang dipakai.

## Inti Materi

- Data membawa informasi ketika aturan pembacaan dan konteksnya diketahui.
- `n` bit memberi `2^n` pola. Empat bit membentuk satu nibble, dan delapan bit membentuk satu byte dalam konteks ini.
- `kB` dan `KiB` sama-sama mengukur jumlah byte, tetapi menggunakan faktor yang berbeda.
- Encoding dan decoding harus memakai aturan yang cocok agar data dapat dibaca kembali seperti yang dimaksud.

## Latihan Mandiri

1. Dua sensor sama-sama melaporkan `245`. Sensor pertama memakai `0,1 °C` per unit dan sensor kedua memakai `0,01 V` per unit. Informasi apa yang diberikan masing-masing?
2. Alat merekam tegangan setiap 1 milidetik dan membulatkan hasilnya ke kelipatan `0,1 V`. Manakah aturan sampling dan manakah aturan quantization?
3. Hitung jumlah bit dan nibble dalam `3 B`. Lalu, berapa selisih dalam byte antara `3 KiB` dan `3 kB`?
4. Jelaskan kenapa `01000001` bisa berarti `65` atau `A` tanpa perubahan bit. Informasi apa yang diperlukan program untuk memilih pembacaan yang benar?
5. Dalam UTF-8, `A` memakai satu byte dan `é` (`U+00E9`) memakai dua byte. Mengapa field berkapasitas `3 B` tidak cukup untuk `AéA`?

<details>
<summary>Kunci jawaban</summary>

1. Sensor pertama melaporkan `24,5 °C`, sedangkan sensor kedua melaporkan `2,45 V`. Nilai tercatat sama, tetapi skala, satuan, dan besaran yang diukur berbeda.
2. Interval `1 ms` adalah aturan sampling. Pembulatan ke kelipatan `0,1 V` adalah aturan quantization.
3. `3 B = 24 bit = 6 nibble`. Selisihnya `3 × 1.024 − 3 × 1.000 = 72 B`.
4. Sebagai bilangan biner tanpa tanda, bobot bitnya menghasilkan `65`. Sebagai satu byte UTF-8, pola itu berisi `A`. Program perlu mengetahui apakah field menyimpan bilangan atau teks dan aturan representasinya.
5. `AéA` memerlukan `1 + 2 + 1 = 4 B`, satu byte lebih banyak dari kapasitas. Panjang tiga code point tidak berarti tiga byte.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]] — lanjut ke bobot posisi, konversi antar-basis, dan aritmetika biner.
- [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]] — lanjut ke tipe bilangan bulat dan interpretasi signed atau unsigned.

## Referensi

1. NIST Computer Security Resource Center, _Glossary_ — [Data](https://csrc.nist.gov/glossary/term/data) dan [Information](https://csrc.nist.gov/glossary/term/information), untuk representasi data dan makna dalam konteks.
2. MIT OpenCourseWare, 6.004 _Computation Structures_ (Spring 2017) — [Encodings](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#8), [Fixed-length Encodings](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#10), [Hexadecimal Notation](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c1/c1s1/#12), dan [Using Voltages Digitally](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c2/c2s1/#9).
3. MIT OpenCourseWare, 6.003 _Signals and Systems_ (Fall 2011) — [Lecture 22: Sampling and Quantization](https://ocw.mit.edu/courses/6-003-signals-and-systems-fall-2011/resources/mit6_003f11_lec22/).
4. Simon Josefsson, IETF RFC 4648 (Oktober 2006) — [§8: Base 16 Encoding](https://www.rfc-editor.org/rfc/rfc4648.html#section-8), untuk pemetaan satu kelompok empat bit ke satu digit heksadesimal.
5. BIPM — [SI Prefixes](https://www.bipm.org/en/measurement-units/si-prefixes); NIST — [Prefixes for Binary Multiples](https://physics.nist.gov/cuu/Units/binary.html), untuk simbol prefiks, pangkat sepuluh versus pangkat dua, dan hubungan bit dengan byte.
6. François Yergeau, IETF RFC 3629 (November 2003) — [§1: Introduction](https://www.rfc-editor.org/rfc/rfc3629.html#section-1) dan [§3: UTF-8 Definition](https://www.rfc-editor.org/rfc/rfc3629.html#section-3), untuk kompatibilitas ASCII dan aturan urutan byte UTF-8.
7. Python Software Foundation, Python 3.13 — [Text Sequence Type: `str`](https://docs.python.org/3.13/builtins/stdtypes.html#text-sequence-type-str), [`str.encode`](https://docs.python.org/3.13/builtins/stdtypes.html#str.encode), [`bytes.decode`](https://docs.python.org/3.13/builtins/stdtypes.html#bytes.decode), dan [`bytes.hex`](https://docs.python.org/3.13/builtins/stdtypes.html#bytes.hex).

Daftar rujukan umum: [[References & Research Sources]].
