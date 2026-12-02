---
title: Character & Text Encoding
tags:
  - computer-science
  - data-representation
  - character-encoding
  - unicode
---

## Gambaran Umum

Teks yang terlihat sebagai `café` bisa berubah menjadi `cafÃ©` ketika byte UTF-8 dibaca sebagai Windows-1252. Byte yang disimpan tetap sama; aturan untuk menafsirkannya berbeda. **Character encoding** menetapkan hubungan antara teks dan representasinya dalam byte. Memahami hubungan ini membantu saat membaca file lama, mengirim teks antarprogram, mencari nama, dan menghitung batas panjang input. [1][5][8]

## Tujuan Belajar

- Membedakan character set, code point, code unit, byte, dan grapheme cluster.
- Menjelaskan hubungan ASCII, legacy encodings, Unicode, dan UTF-8/16/32.
- Menghitung panjang teks berdasarkan satuan yang diminta dan mengenali fungsi BOM.
- Memakai normalisasi serta membedakan urutan byte tidak valid dari mojibake.

## Prasyarat

Pahami bit, byte, serta encoding dan decoding dari [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]]. Untuk membaca byte seperti `C3 A9`, lihat bagian heksadesimal di [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]].

## 61. What Is Character Encoding?

**Character encoding** menentukan cara teks diubah ke bentuk yang bisa disimpan atau dikirim. Saat **encode**, program menerapkan aturan dari karakter ke representasi byte. Saat **decode**, program menerapkan aturan dari byte kembali ke teks. Misalnya, `é` (`U+00E9`) menghasilkan byte `C3 A9` ketika di-encode sebagai UTF-8. [1][2][4]

```text
Karakter é → code point U+00E9 → encode UTF-8 → byte C3 A9
Karakter é ← code point U+00E9 ← decode UTF-8 ← byte C3 A9
```

Diagram ini memisahkan nomor identitas karakter dari byte yang digunakan untuk menyimpannya.

## 62. Character Sets

**Character repertoire** adalah koleksi karakter yang ditetapkan. **Coded character set** memberi nomor pada karakter dalam koleksi itu. Sementara itu, **encoding** menetapkan bagaimana nomor tersebut direpresentasikan. Sebagai contoh, `é` memiliki nomor Unicode `U+00E9`; UTF-8 dan UTF-16 mempertahankan nomor yang sama meski menghasilkan pola kode berbeda. [1][2]

Istilah **charset** pada protokol atau konfigurasi kadang digunakan sebagai label encoding, seperti `charset=utf-8`. Jadi cek konteksnya: apakah yang dibicarakan daftar karakter, penomorannya, atau aturan membaca byte? [5]

## 63. ASCII

**ASCII** memakai nilai 7-bit, sehingga menyediakan 128 kode (`0–127`). Kode-kodenya mencakup huruf Latin dasar, angka, spasi, tanda baca, dan karakter kontrol. Contoh: `A` adalah `0x41`, digit `0` adalah `0x30`, dan line feed (LF) adalah `0x0A`. Saat ditaruh dalam satu byte, bit teratas kode ASCII adalah `0`. [3]

ASCII tidak mencakup `é` atau `€`. Jika teks hanya berisi karakter ASCII, byte ASCII-nya identik dengan byte UTF-8-nya. [4]

## 64. Extended ASCII & Legacy Encodings

**Extended ASCII** adalah sebutan informal untuk berbagai encoding 8-bit, bukan satu standar yang menetapkan arti byte `0x80`–`0xFF`. Misalnya, pada **Windows-1252**, `0x80` berarti `€` (`U+20AC`). Pada **ISO-8859-1**, byte yang sama berarti karakter kontrol `U+0080`. Untuk file lama, cari nama encoding yang spesifik. [5]

Konteks pembacaan juga penting. Di Web, WHATWG menetapkan label seperti `iso-8859-1` agar diproses sebagai Windows-1252 demi kompatibilitas. Aturan label Web tersebut berbeda dari codec `iso-8859-1` Python. [5][8]

## 65. Unicode Standard

**Unicode** menetapkan identitas dan nomor karakter dari banyak sistem tulisan, serta properti, bentuk encoding, dan aturan pemrosesan teks. UTF-8, UTF-16, dan UTF-32 adalah bentuk encoding dari standar Unicode yang sama. `é` tetap `U+00E9` di ketiganya. Encoding juga tidak menentukan bentuk visual secara langsung: font dan sistem perenderan menentukan bagaimana teks digambar. [1][2]

## 66. Unicode Code Points

**Code point** adalah posisi bernomor dalam ruang kode Unicode, ditulis sebagai `U+` diikuti angka heksadesimal, misalnya `U+0041` (`A`) dan `U+1F600` (`😀`). Ruang kode berkisar dari `U+0000` sampai `U+10FFFF`. Tidak semua posisi sudah ditetapkan untuk sebuah karakter. [1][2]

**Unicode scalar value** adalah code point di luar rentang surrogate `U+D800`–`U+DFFF`. Kode surrogate dicadangkan untuk mekanisme UTF-16 dan tidak boleh di-encode sebagai nilai mandiri dalam UTF-8, UTF-16, atau UTF-32 yang valid. [2][4]

## 67. UTF-8

UTF-8 menggunakan **1–4 byte per scalar value**. Awalan byte pertama menentukan panjang urutan; byte lanjutan selalu dimulai dengan `10`. Berikut bentuk dasar urutan; `x` menandai bit data. Selain pola awalan, UTF-8 juga memiliki batas untuk menolak urutan yang tidak valid. [2][4]

| Jumlah byte | Pola bit                              | Contoh               |
| ----------- | ------------------------------------- | -------------------- |
| 1           | `0xxxxxxx`                            | `A` → `41`           |
| 2           | `110xxxxx 10xxxxxx`                   | `é` → `C3 A9`        |
| 3           | `1110xxxx 10xxxxxx 10xxxxxx`          | `€` → `E2 82 AC`     |
| 4           | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` | `😀` → `F0 9F 98 80` |

Sebagai contoh, `U+00E9` memakai payload `00011 101001`. Setelah kedua bagian itu dimasukkan ke pola dua byte, hasilnya `11000011 10101001`, yaitu `C3 A9`. ASCII tetap memakai satu byte per code point ASCII. Karena satu code unit UTF-8 berukuran satu byte, urutannya tidak membutuhkan pilihan little-endian atau big-endian. [2][4]

## 68. UTF-16

UTF-16 menggunakan **code unit 16-bit**. Scalar value dalam **Basic Multilingual Plane** (BMP, `U+0000`–`U+FFFF` kecuali surrogate) menggunakan satu unit. Scalar value dari `U+10000` ke atas menggunakan dua unit dalam **surrogate pair**: high surrogate diikuti low surrogate. [2]

Contohnya, `😀` (`U+1F600`) menghasilkan pasangan `D83D DE00`. Saat unit 16-bit tersebut disimpan sebagai byte, **byte order** menentukan urutan byte _di dalam_ setiap unit. Dalam UTF-16BE urutannya `D8 3D DE 00`; dalam UTF-16LE, `3D D8 00 DE`. Urutan dua unitnya tetap high lalu low. [1][2]

## 69. UTF-32

UTF-32 memakai **satu code unit 32-bit per scalar value**. `😀` ditulis sebagai unit `0001F600`. Byte UTF-32BE-nya `00 01 F6 00`, sedangkan UTF-32LE-nya `00 F6 01 00`. Lebar unit tetap memudahkan mencari posisi scalar value berdasarkan offset byte dalam rangkaian valid tanpa BOM, tetapi tidak menyelesaikan pencarian posisi karakter sebagaimana dilihat pengguna. [2][7]

## 70. Fixed-Length vs. Variable-Length Encoding

Perbandingan ini menghitung byte **per scalar value**, tanpa BOM. Lebar tiap code unit tetap; yang dapat berubah adalah berapa banyak unit yang dibutuhkan. [1][2]

| Encoding | Ukuran code unit | Unit per scalar value | Byte per scalar value |
| -------- | ---------------- | --------------------- | --------------------- |
| UTF-8    | 8 bit            | 1–4                   | 1–4                   |
| UTF-16   | 16 bit           | 1–2                   | 2 atau 4              |
| UTF-32   | 32 bit           | 1                     | 4                     |

Untuk `Aé😀`, jumlahnya **7 B** di UTF-8, **8 B** di UTF-16, dan **12 B** di UTF-32. Hasil perbandingan bergantung pada komposisi teks: misalnya, `漢` (`U+6F22`) memakai tiga byte di UTF-8 dan dua byte di UTF-16. Ikuti format yang disepakati sebelum membandingkan biaya penyimpanan. [2]

## 71. Characters, Code Units & Grapheme Clusters

- **Character** adalah unsur teks abstrak; dalam percakapan sehari-hari, kata “karakter” juga sering dipakai untuk apa yang terlihat sebagai satu unit.
- **Code point** adalah nomor Unicode, misalnya `U+0065` untuk `e`.
- **Code unit** adalah unit dasar encoding, misalnya 16 bit pada UTF-16.
- **Grapheme cluster** adalah rangkaian satu atau lebih code point yang diperlakukan sebagai satu unit menurut aturan segmentasi Unicode. _Extended grapheme cluster_ biasanya mendekati apa yang dianggap pengguna sebagai satu karakter. [1][2][7]

| Contoh                             | Code point | Unit UTF-16 | Byte UTF-8 | Extended grapheme cluster |
| ---------------------------------- | ---------- | ----------- | ---------- | ------------------------- |
| `é` (`U+00E9`)                     | 1          | 1           | 2          | 1                         |
| `e` + aksen akut (`U+0065 U+0301`) | 2          | 2           | 3          | 1                         |
| `😀` (`U+1F600`)                   | 1          | 2           | 4          | 1                         |

Pilih satuan sesuai kebutuhan: ukuran file memakai byte; batas input yang ditujukan bagi pengguna bisa memakai grapheme cluster. Memotong teks di sembarang offset byte atau code unit bisa membelah urutan encoding; memotong pada batas code point pun masih bisa memisahkan aksen dari hurufnya. [2][7]

## 72. Byte Order Mark (BOM)

**BOM** adalah `U+FEFF` di awal aliran byte ketika format memperlakukannya sebagai penanda. Pada UTF-16 dan UTF-32, byte penanda dapat menunjukkan endian: **big-endian** menempatkan byte paling signifikan di depan, sedangkan **little-endian** sebaliknya. Pada UTF-8, BOM hanya dapat berfungsi sebagai tanda encoding karena tidak ada pilihan endian. [1][2][4]

| Encoding yang ditandai | Byte BOM      |
| ---------------------- | ------------- |
| UTF-8                  | `EF BB BF`    |
| UTF-16BE               | `FE FF`       |
| UTF-16LE               | `FF FE`       |
| UTF-32BE               | `00 00 FE FF` |
| UTF-32LE               | `FF FE 00 00` |

Gunakan aturan format saat menulis atau membaca BOM. Contohnya, JSON yang dikirim lewat jaringan tidak boleh diawali BOM menurut RFC 8259, walaupun parser boleh mengabaikannya. Jangan menghapus `U+FEFF` di tengah teks hanya karena nilai code point-nya sama dengan penanda di awal. [4][9]

## 73. Unicode Normalization

**Normalization** mengubah rangkaian code point ke bentuk standar untuk jenis kesetaraan tertentu. Misalnya, `U+00E9` dan `U+0065 U+0301` **canonically equivalent**: meski rangkaian code point-nya berbeda, keduanya mewakili teks yang sama menurut kesetaraan kanonis Unicode. [6]

| Bentuk | Yang dilakukan                                           | Contoh hasil                      |
| ------ | -------------------------------------------------------- | --------------------------------- |
| NFC    | Dekomposisi kanonis lalu komposisi kanonis jika tersedia | `e` + aksen akut → `U+00E9`       |
| NFD    | Dekomposisi kanonis                                      | `U+00E9` → `U+0065 U+0301`        |
| NFKC   | Dekomposisi kompatibilitas lalu komposisi kanonis        | `①` → `1`                         |
| NFKD   | Dekomposisi kompatibilitas                               | `①` → `1`; `é` → `e` + aksen akut |

NFC bisa dipakai sebelum membandingkan masukan jika aplikasi ingin menganggap dua bentuk kanonis sebagai sama. NFKC dan NFKD dapat menghapus perbedaan yang penting bagi format atau tampilan, seperti angka berlingkar. Normalisasi bukan pengganti aturan perbandingan huruf besar dan kecil, dan tidak memperbaiki byte yang sudah salah di-decode. [6][8]

## 74. Encoding Errors & Mojibake

| Gejala         | Apa yang terjadi                                                           | Contoh                                                                        |
| -------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Decoding error | Byte tidak memenuhi aturan encoding yang diminta.                          | Byte `E9` saja tidak membentuk urutan UTF-8 yang lengkap.                     |
| Encoding error | Encoding tujuan tidak punya representasi untuk teks yang diberikan.        | `é` tidak dapat di-encode dengan ASCII dalam mode ketat.                      |
| Mojibake       | Byte dibaca dengan encoding yang salah tetapi tetap diterima sebagai teks. | Byte UTF-8 `63 61 66 C3 A9` menjadi `cafÃ©` jika dibaca sebagai Windows-1252. |

Mulai diagnosis dari **byte asli** dan aturan encoding pada file atau protokol. Decode dengan encoding tersebut, lalu bandingkan dengan hasil yang diharapkan. Jika aplikasi memakai penggantian seperti `�` (`U+FFFD`) untuk urutan tidak valid, byte yang hilang tidak bisa dipulihkan hanya dari teks hasil penggantian. [2][5][8]

### Contoh Praktis: Decode Dulu, Baru Normalisasi

Contoh Python berikut memakai byte dari format yang menetapkan UTF-8. `normalize` bekerja pada teks hasil decoding, bukan langsung pada byte. [8]

```python
from unicodedata import normalize

raw = bytes.fromhex("63 61 66 C3 A9")
correct = raw.decode("utf-8")
wrong = raw.decode("cp1252")

assert correct == "café"
assert wrong == "cafÃ©"                    # decode sukses, maknanya salah
assert correct != "cafe\u0301"             # urutan code point berbeda
assert normalize("NFC", "cafe\u0301") == correct
```

## Kesalahan Umum

- **Menyamakan Unicode dan UTF-8.** Unicode menetapkan karakter dan nomornya; UTF-8 adalah salah satu cara menyandikannya.
- **Menganggap `1 karakter = 1 byte`.** Tentukan dulu apakah batas yang dimaksud adalah byte, code unit, code point, atau grapheme cluster.
- **Memakai label `Extended ASCII` untuk membaca file.** Gunakan nama encoding yang spesifik dan periksa apakah aturan label bergantung pada platform.
- **Menormalisasi teks untuk memperbaiki mojibake.** Periksa byte asli dan aturan decoding lebih dulu.

## Inti Materi

- Code point tetap sama saat berpindah antara format UTF; byte dan jumlah code unit bisa berubah.
- UTF-8 kompatibel dengan ASCII; UTF-16 dan UTF-32 perlu aturan urutan byte ketika disimpan sebagai byte.
- Satu grapheme cluster bisa terdiri dari beberapa code point. Sesuaikan satuan panjang dengan kebutuhan.
- Decoding memakai aturan byte; normalisasi memakai aturan kesetaraan Unicode pada teks yang sudah dibaca.

## Latihan Mandiri

1. Byte `41` dibaca sebagai `A` dalam ASCII dan UTF-8. Mengapa hal yang sama tidak berlaku untuk semua byte antara `80` dan `FF`?
2. Berapa panjang `A😀` dalam code point, code unit UTF-16, dan byte UTF-8?
3. File dimulai dengan `FF FE 41 00` dan formatnya menyatakan UTF-16 dengan BOM. Apa endian-nya dan karakter apa yang dibaca setelah BOM?
4. Dua nama terlihat sama, tetapi satu diakhiri `U+00E9` dan satu lagi diakhiri `U+0065 U+0301`. Mengapa perbandingan langsung bisa gagal, dan apa yang dapat dilakukan jika aplikasi menerima kesetaraan kanonis?
5. Byte `C3 A9` muncul sebagai `Ã©`. Apakah ini membuktikan byte rusak? Apa yang perlu diperiksa lebih dulu?

<details>
<summary>Kunci jawaban</summary>

1. UTF-8 mempertahankan ASCII pada `00`–`7F`. Byte `80`–`FF` tidak memiliki arti sebagai karakter ASCII mandiri; dalam UTF-8, sebagian berfungsi sebagai awal atau lanjutan urutan beberapa byte, dan sebagian tidak valid.
2. `2` code point, `3` unit UTF-16 (`1 + 2`), dan `5` byte UTF-8 (`1 + 4`).
3. BOM `FF FE` menunjukkan little-endian dalam format UTF-16. Unit berikutnya bernilai `0x0041`, yaitu `A`.
4. Perbandingan urutan code point mentah melihat dua rangkaian berbeda. Normalisasi kedua nama ke NFC, lalu bandingkan jika aturan aplikasi memang menerima kesetaraan kanonis.
5. Tidak. `C3 A9` adalah UTF-8 yang valid untuk `é`, tetapi Windows-1252 dapat membacanya sebagai `Ã©`. Periksa encoding yang ditetapkan format dan decode ulang dari byte asli.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]] — hubungan pola bit, interpretasi, dan dasar encoding.
- [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]] — cara membaca nilai heksadesimal dan pola bit.

## Referensi

1. Unicode Consortium, _The Unicode Standard_, versi 17.0.0 (2025) — Bab 2, [§2.4: Code Points and Characters](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-2/#G25564), [§2.5: Encoding Forms](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-2/#G13708), dan [§2.6: Encoding Schemes](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-2/#G19273).
2. Unicode Consortium, _The Unicode Standard_, versi 17.0.0 (2025) — Bab 3, [§3.8: Surrogates](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-3/#G2630), [§3.9: Unicode Encoding Forms](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-3/#G7404), dan [§3.10: Unicode Encoding Schemes](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-3/#G28070).
3. Vint Cerf, IETF [RFC 20: ASCII Format for Network Interchange](https://www.rfc-editor.org/rfc/rfc20.html) (Oktober 1969), tabel kode ASCII 7-bit.
4. François Yergeau, IETF RFC 3629 (November 2003) — [§3: UTF-8 Definition](https://www.rfc-editor.org/rfc/rfc3629.html#section-3) dan [§6: Byte Order Mark](https://www.rfc-editor.org/rfc/rfc3629.html#section-6).
5. WHATWG, _Encoding Living Standard_ — [Names and Labels](https://encoding.spec.whatwg.org/#names-and-labels); tabel pemetaan [Windows-1252](https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WINDOWS/CP1252.TXT) dan [ISO-8859-1](https://www.unicode.org/Public/MAPPINGS/ISO8859/8859-1.TXT) dari arsip Unicode.
6. Unicode Consortium, [UAX #15: Unicode Normalization Forms](https://www.unicode.org/reports/tr15/tr15-57.html#Norm_Forms), Unicode 17.0.0, revisi 57 (2025), bagian _Normalization Forms_.
7. Unicode Consortium, [UAX #29: Unicode Text Segmentation](https://www.unicode.org/reports/tr29/tr29-47.html#Grapheme_Cluster_Boundaries), Unicode 17.0.0, revisi 47 (2025), bagian _Grapheme Cluster Boundaries_.
8. Python Software Foundation, Python 3.13 — [Unicode HOWTO](https://docs.python.org/3.13/howto/unicode.html), bagian _The String Type_ dan _Comparing Strings_; [`unicodedata.normalize`](https://docs.python.org/3.13/library/unicodedata.html#unicodedata.normalize).
9. Tim Bray, IETF RFC 8259 (Desember 2017) — [§8.1: Character Encoding](https://www.rfc-editor.org/rfc/rfc8259.html#section-8.1), untuk UTF-8 dan BOM pada JSON.

Daftar rujukan umum: [[References & Research Sources]].
