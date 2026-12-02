---
title: Data Representation in Memory
tags:
  - computer-science
  - data-representation
  - memory
  - endianness
---

## Gambaran Umum

Nilai `0x12345678` bisa terlihat sebagai empat byte `78 56 34 12` atau `12 34 56 78` jika dibaca dari alamat terendah ke tertinggi. Nilainya sama selama byte dibaca dengan aturan yang sesuai. Di memori, tipe dan aturan platform juga menentukan di mana suatu nilai dimulai dan apakah ada ruang kosong di antara dua nilai. [1][2][3]

Memahami tata letak ini berguna saat membaca tampilan byte dari debugger, bertukar data biner antarplatform, atau memperkirakan ukuran struktur dan array.

## Tujuan Belajar

- Membedakan nilai suatu tipe, jumlah byte penyimpanannya, dan urutan byte di memori.
- Menentukan offset elemen array dan membaca layout struktur sederhana dengan alignment dan padding.
- Menjelaskan perbedaan string, pointer, dan data yang ditunjuknya.
- Membaca field dasar pada satu contoh instruksi mesin dan mengaitkannya dengan aturan arsitektur.

## Prasyarat

Pahami bit dan byte dari [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]], heksadesimal dari [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]], dan bilangan berlebar tetap dari [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]]. Contoh layout menggunakan C dengan byte 8-bit; asumsi platform disebutkan ketika memengaruhi hasil.

## 91. Primitive Data Types

**Primitive data types** atau tipe dasar membentuk nilai yang dipakai oleh tipe gabungan. Dalam C, contohnya `_Bool` untuk nilai logika, `char` untuk unit karakter, `int` untuk bilangan bulat, serta `float` dan `double` untuk nilai floating-point. Tipe menentukan cara pola bit ditafsirkan dan dioperasikan. Pola `0x3F800000`, misalnya, berarti `1.065.353.216` sebagai integer unsigned 32-bit, tetapi berarti `1,0` sebagai IEEE 754 binary32. [1][6]

## 92. Data Type Size & Representation

**Object representation** adalah pola byte yang menempati penyimpanan suatu objek. `sizeof` di C melaporkan ukuran objek dalam byte C. `sizeof(char)` selalu `1`, tetapi banyaknya bit per byte C ditentukan oleh `CHAR_BIT`. Untuk memilih tipe berlebar persis, C menyediakan nama seperti `uint32_t` jika implementasinya mendukung tipe tersebut. [1]

Ukuran tipe tidak dapat disimpulkan dari nama atau label “64-bit” saja. Misalnya, pada ABI Microsoft x64, `int` dan `long` masing-masing menempati 4 byte walaupun pointer menempati 8 byte. **ABI** (_application binary interface_) adalah aturan tingkat biner yang disepakati antara komponen pada platform, termasuk ukuran dan alignment tipe. [2]

## 93. Byte Ordering (Endianness)

**Endianness** menentukan urutan byte untuk nilai yang terdiri dari beberapa byte. Tabel berikut memperlihatkan penyimpanan `0x12345678` mulai alamat `0x1000`. Setiap sel berisi satu byte dalam heksadesimal. [3]

| Urutan        | `0x1000` | `0x1001` | `0x1002` | `0x1003` |
| ------------- | -------- | -------- | -------- | -------- |
| Little-endian | `78`     | `56`     | `34`     | `12`     |
| Big-endian    | `12`     | `34`     | `56`     | `78`     |

Endianness mengubah letak byte, bukan urutan bit di dalam tiap byte. Untuk nilai satu byte, tidak ada pertukaran posisi byte.

## 94. Little Endian

**Little-endian** menaruh byte paling tidak signifikan pada alamat terendah. Untuk `0x12345678`, byte itu `78`. Jika empat byte `78 56 34 12` dibaca sebagai integer little-endian, `78` menyumbang bobot `256^0`, sedangkan `12` menyumbang bobot `256^3`. [3]

## 95. Big Endian

**Big-endian** menaruh byte paling signifikan pada alamat terendah. Untuk `0x12345678`, byte pertama adalah `12`. Jika urutan `78 56 34 12` tadi dibaca sebagai big-endian, hasilnya berubah menjadi `0x78563412`. [3]

Format data perlu menetapkan urutan secara eksplisit. Sebagai contoh, IPv4 menetapkan bahwa untuk nilai numerik yang lebih dari satu oktet, oktet paling signifikan dikirim lebih dulu. Ikuti spesifikasi format; jangan menebak dari mesin yang menjalankan program. [4]

### Contoh Praktis: Membaca Empat Byte

`DataView` di JavaScript membaca integer dengan urutan byte yang diminta. Kedua pembacaan di bawah memakai buffer yang sama. [3]

```javascript
const bytes = Uint8Array.of(0x78, 0x56, 0x34, 0x12)
const view = new DataView(bytes.buffer)

console.log(view.getUint32(0, true).toString(16)) // 12345678 (little-endian)
console.log(view.getUint32(0, false).toString(16)) // 78563412 (big-endian)
```

## 96. Memory Alignment

**Alignment** adalah batas alamat tempat suatu tipe boleh dimulai menurut aturan implementasi. Jika tipe memerlukan alignment 4 byte, alamat mulainya merupakan kelipatan 4, misalnya `0x1000` atau `0x1004`, bukan `0x1001`. **Ukuran** menjawab berapa byte yang dipakai; **alignment** menjawab alamat mana yang dapat menjadi awalnya. C11 menyediakan `_Alignof` untuk mengetahui kebutuhan alignment suatu tipe. [1][2]

## 97. Memory Padding

**Padding** adalah byte tambahan pada tata letak objek, misalnya agar field berikutnya atau elemen struktur berikutnya tetap memenuhi alignment. **Internal padding** berada di antara field; **tail padding** berada setelah field terakhir. Padding termasuk dalam `sizeof`, walaupun bukan field yang dideklarasikan. [1][2]

Pada contoh ABI Microsoft x64 dengan alignment default, `uint8_t`, `uint16_t`, dan `uint32_t` masing-masing berukuran dan ber-alignment 1, 2, dan 4 byte. Layout berikut menunjukkan offset dari awal objek. [2]

```text
struct Entry { uint8_t status; uint32_t id; uint16_t count; };

Offset:  0       1   2   3    4   5   6   7    8   9    10  11
Isi:     status  [padding]    [     id     ]   [count]   [tail]
Ukuran:  12 byte. Alignment struktur: 4 byte.
```

Setelah `status` di offset `0`, `id` mulai di offset `4`, sehingga offset `1–3` menjadi padding. `count` menempati offset `8–9`. Dua byte terakhir membuat ukuran total kelipatan empat, sehingga `id` pada elemen berikutnya dalam array struktur tetap sejajar.

## 98. Array Representation in Memory

Dalam C, **array** menyimpan elemen bertipe sama secara berurutan. Untuk `T a[N]`, elemen `a[i]` mulai pada offset byte `i × sizeof(T)` dari awal array. Jika `uint32_t a[3]` mulai pada `0x1000`, ketiga elemen mulai pada `0x1000`, `0x1004`, dan `0x1008`. Jika elemennya berupa struktur, `sizeof(T)` sudah mencakup padding struktur itu. [1]

Array multidimensi C seperti `int m[2][3]` adalah array dari dua array, masing-masing berisi tiga integer. Urutannya **row-major**: tiga elemen baris pertama berada sebelum tiga elemen baris kedua. Pada banyak ekspresi, nama array dikonversi menjadi pointer ke elemen pertama; array itu sendiri tetap objek dengan ukuran seluruh elemennya. [1]

## 99. String Representation in Memory

String C adalah deretan `char` yang diakhiri **null terminator**, yaitu byte bernilai nol (`'\0'`). Misalnya, jika teks `Aé` disimpan sebagai UTF-8 pada platform dengan byte 8-bit, urutan memorinya adalah `41 C3 A9 00`: tiga byte teks dan satu byte terminator. `strlen` menghasilkan `3`, karena menghitung byte sebelum terminator, bukan jumlah karakter yang terlihat. [1][7]

Format lain bisa menyimpan panjang terpisah. Pada **length-prefixed string**, pembaca mengambil panjang lalu membaca sejumlah unit yang telah ditetapkan format. Periksa apakah panjangnya dalam byte, code unit, atau satuan lain. Detail UTF dan satuan panjang dibahas di [[01. Foundations/Computer Science/05. Data Representations/Character and Text Encoding|Character & Text Encoding]].

## 100. Structure & Record Representation

**Structure** atau **record** mengelompokkan field bernama yang dapat memiliki tipe berbeda. Pada `struct` C biasa dengan field non-bit-field, field disimpan menurut urutan deklarasi dengan padding jika diperlukan. Gunakan `offsetof` dari `<stddef.h>` untuk mengetahui offset field dan `sizeof` untuk ukuran total. [1]

Bandingkan dua urutan untuk kumpulan field yang sama pada ABI Microsoft x64 dengan alignment default. [2]

| Urutan field            | Offset masing-masing | Ukuran total |
| ----------------------- | -------------------- | ------------ |
| `status`, `id`, `count` | `0`, `4`, `8`        | `12 B`       |
| `id`, `count`, `status` | `0`, `4`, `6`        | `8 B`        |

Mengubah urutan bisa mengurangi padding, tetapi juga mengubah layout biner. Saat membuat format file atau paket, tentukan ukuran field, urutan byte, dan apakah formatnya memerlukan padding. Jangan menganggap salinan byte mentah `struct` otomatis akan cocok dengan layout di platform lain. [1][2]

## 101. Pointer Representation

**Pointer** menyimpan referensi ke sebuah objek atau fungsi menurut aturan implementasi. Pada contoh `int value = 42; int *p = &value;`, `p` menyimpan pointer ke `value`, sedangkan `*p` membaca nilai integer `42`. Variabel pointer dan objek yang ditunjuk merupakan dua hal berbeda. [1]

Pointer biasanya tampak seperti alamat pada platform umum, tetapi ukuran dan representasinya bergantung pada ABI dan tipe pointer. **Null pointer** tidak menunjuk ke objek atau fungsi yang valid. C tidak menjamin representasi null pointer selalu berupa byte nol semua; gunakan `NULL` atau inisialisasi pointer dengan `0` sesuai aturan bahasa. Jangan menyimpan pointer mentah ke file dengan harapan dapat menunjuk ke objek yang sama saat file dibuka lagi. [1][2]

## 102. Machine Instruction Representation

**Machine instruction** adalah pola bit yang dikenali prosesor sebagai operasi. Aturannya ditentukan oleh **ISA** (_instruction set architecture_), yaitu spesifikasi instruksi yang terlihat oleh perangkat lunak. Field bisa memuat **opcode** (kelompok operasi), nomor register, atau **immediate** (nilai yang ditulis langsung dalam instruksi). [5]

Sebagai contoh, instruksi dasar RISC-V RV32I `addi x5, x0, 7` menjumlahkan immediate `7` dengan register `x0` yang selalu nol, lalu menyimpan hasilnya pada register `x5`. Tata letaknya memakai format I-type: [5]

```text
Bit   31..20        19..15  14..12  11..7  6..0
Field immediate     rs1     funct3  rd     opcode
Nilai 000000000111  00000   000     00101  0010011
```

Pola 32-bit tersebut adalah `0x00700293`, yang disimpan sebagai byte instruksi `93 02 70 00` pada RISC-V. Urutan byte instruksi punya aturan ISA tersendiri. Menulis assembly yang sama untuk ISA lain tidak berarti memakai encoding atau panjang instruksi yang sama. [5]

## Kesalahan Umum

- **Mengira little-endian membalik semua bit.** Yang berubah adalah posisi byte dalam nilai multibyte.
- **Menghitung `sizeof(struct)` dengan menjumlahkan ukuran field.** Padding dapat menambah ukuran.
- **Menganggap `strlen` menghitung karakter yang terlihat.** String C berbasis `char` dihitung sampai terminator.
- **Menganggap pointer sama dengan isi objeknya.** Pointer menunjuk ke objek; isi objek dibaca secara terpisah.

## Inti Materi

- Tipe menentukan bagaimana bit dibaca; aturan bahasa dan ABI menentukan aspek layout seperti ukuran dan alignment.
- Endianness menentukan urutan byte. Tentukan aturannya saat membaca atau menulis data biner.
- Array C berurutan, tetapi struktur dapat memiliki padding yang ikut dihitung sebagai bagian dari tiap elemen.
- Representasi string, pointer, dan instruksi mengikuti aturan masing-masing. Pola byte saja belum cukup untuk menentukan makna.

## Latihan Mandiri

1. Empat byte pada alamat berurutan adalah `DE AD BE EF`. Berapa nilainya jika dibaca sebagai integer unsigned 32-bit big-endian dan little-endian?
2. Jika array `struct Entry` dari subbab 97 mulai di `0x2000`, di alamat berapa field `id` pada elemen kedua?
3. Pada contoh string C `41 C3 A9 00`, berapa `strlen`-nya, berapa byte termasuk terminator, dan berapa karakter teks yang tampak?
4. Pada ABI Microsoft x64 dengan alignment default, berapa padding pada susunan `id`, `count`, `status` di subbab 100? Padding itu berada di mana?
5. Pada contoh `addi x5, x0, 7`, field mana yang perlu diubah untuk menyimpan hasil ke `x6` tanpa mengubah operasi atau nilainya?

<details>
<summary>Kunci jawaban</summary>

1. Big-endian: `0xDEADBEEF`. Little-endian: `0xEFBEADDE`.
2. Elemen kedua mulai pada `0x2000 + 12 = 0x200C`. Field `id` ada pada offset `4`, jadi alamatnya `0x2010`.
3. `strlen` adalah `3`; ada `4` byte termasuk terminator; teks `Aé` tampak sebagai dua karakter.
4. Field menempati total `4 + 2 + 1 = 7 B`. Ada satu byte tail padding di offset `7` agar ukuran total `8 B`, kelipatan alignment `4`.
5. Ubah `rd` (bit `11..7`) dari `00101` (`x5`) menjadi `00110` (`x6`). Field yang lain tetap sama.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]] dan [[01. Foundations/Computer Science/05. Data Representations/Floating-Point Representation|Floating-Point Representation]] — pemaknaan bit untuk integer dan pecahan.
- [[01. Foundations/Computer Science/05. Data Representations/Character and Text Encoding|Character & Text Encoding]] — perbedaan byte, code unit, dan karakter.

## Referensi

1. ISO/IEC JTC1/SC22/WG14, [N1570: C11 Committee Draft](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) (2011), §6.2.5–6.2.8 (tipe, representasi, alignment), §6.3.2.1 dan §6.3.2.3 (konversi array dan pointer), §6.5.2.1 dan §6.5.3.4 (array, `sizeof`, `_Alignof`), §6.7.2.1 (structure), §7.1.1 dan §7.24.6.3 (string dan `strlen`), §7.19 (`offsetof`), serta §7.20.1.1 (integer berlebar persis).
2. Microsoft Learn, [x64 ABI Conventions: Type and Storage Layout](https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions?view=msvc-170#x64-type-and-storage-layout), bagian _Scalar types_ dan _x64 structure alignment examples_.
3. Ecma International, _ECMA-262_, edisi ke-16 (2025) — [`DataView.prototype.getUint32`](https://262.ecma-international.org/16.0/index.html#sec-dataview.prototype.getuint32) dan [`GetViewValue`](https://262.ecma-international.org/16.0/index.html#sec-getviewvalue), untuk pembacaan pada buffer dengan urutan byte eksplisit.
4. Jon Postel, IETF [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.html) (1981), Appendix B: _Data Transmission Order_.
5. RISC-V International, _The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture_, versi 20260120 — [RV32I: Base Instruction Formats dan Integer Computational Instructions](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html) serta [Introduction](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html), untuk urutan byte instruksi.
6. Oracle, [Numerical Computation Guide: IEEE Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_math.html), bagian _Single Format_, untuk interpretasi IEEE 754 binary32.
7. François Yergeau, IETF [RFC 3629: UTF-8](https://www.rfc-editor.org/rfc/rfc3629.html#section-3) (2003), §3: _UTF-8 Definition_.

Daftar rujukan umum: [[References & Research Sources]].
