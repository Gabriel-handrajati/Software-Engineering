---
title: Memory Fundamentals
tags:
  - computer-science
  - memory
  - locality
---

## Gambaran Umum

Ketika program berjalan, CPU membaca instruksi dan data, lalu menyimpan hasil kerja. Tempat penyimpanan yang dekat dengan CPU umumnya lebih cepat tetapi lebih kecil. Karena program sering memakai ulang data yang sama atau data yang berdekatan, sistem dapat memanfaatkan **memory hierarchy** agar sebagian besar akses tidak selalu menuju lapisan yang lebih lambat. [1][2]

## Tujuan Belajar

- Membedakan peran memory dan storage serta menjelaskan arti alamat.
- Membedakan address space dari kapasitas RAM fisik.
- Menjelaskan memori bertingkat serta temporal dan spatial locality.
- Membandingkan dua urutan akses yang membaca data sama tetapi memiliki pola locality berbeda.

## Prasyarat

Kenali bit, byte, dan penulisan heksadesimal dari [[01. Foundations/Computer Science/05. Data Representations/Data Representation in Memory|Data Representation in Memory]].

## 1. What Is Memory?

**Memory** menyimpan informasi yang dapat diambil kembali, misalnya instruksi program, nilai variabel, atau hasil sementara. Dalam pembahasan sistem komputer, **main memory** adalah penyimpanan kerja utama yang lazim berupa RAM. CPU juga memakai register dan cache untuk menyimpan sebagian data atau keadaan dengan akses lebih dekat. [1][2]

## 2. Memory vs Storage

| Aspek              | Main memory                                                           | Storage                                                                            |
| ------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Peran umum         | Menampung instruksi dan data yang sedang digunakan.                   | Menyimpan file, executable, dan data yang perlu tersedia setelah program berakhir. |
| Saat daya mati     | RAM utama biasa bersifat volatile: isinya hilang tanpa daya.          | SSD dan HDD lazimnya mempertahankan data tanpa daya.                               |
| Cara akses tipikal | CPU mengakses lokasi memori melalui instruksi seperti load dan store. | Sistem meminta operasi I/O ke perangkat, biasanya melalui OS dan driver.           |

Perbandingan ini menjelaskan peran lazim, bukan definisi mutlak berdasarkan daya. Flash, misalnya, adalah teknologi memori nonvolatile yang dipakai sebagai media pada SSD. [1][3]

## 3. Memory Address

**Memory address** adalah nilai yang menunjukkan lokasi yang hendak diakses. Pada sistem **byte-addressable**, setiap alamat menunjuk satu byte. Jika sebuah nilai berukuran empat byte dimulai pada alamat `0x1000` dan diletakkan berurutan, byte-nya memakai alamat `0x1000` sampai `0x1003`. Alamat menentukan lokasinya; tipe data dan representasinya membantu program menafsirkan isinya. [1][2]

## 4. Address Space

**Address space** adalah himpunan alamat dalam suatu konteks. **Virtual address space** adalah ruang alamat yang dilihat proses; **physical address space** dipakai perangkat keras untuk akses fisik, yang cakupannya tidak harus sama dengan jumlah RAM terpasang. Sebagian alamat virtual dapat tidak dipetakan sama sekali. [4]

Dalam model byte-addressable sederhana dengan semua kombinasi alamat `16 bit`, ada `2¹⁶ = 65.536` alamat byte, atau `64 KiB` ruang alamat. Hitungan ini menyatakan jangkauan, bukan jaminan bahwa semuanya dipetakan atau berisi RAM. Lihat [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]] untuk contoh pemetaan satu proses. [1][4]

## 5. Memory Hierarchy

**Memory hierarchy** menggabungkan penyimpanan dengan karakteristik berbeda. Biasanya, lapisan terdekat dengan CPU berkapasitas lebih kecil dan berlatensi lebih rendah, sedangkan lapisan di bawahnya menyediakan kapasitas lebih besar. Diagram menunjukkan urutan konseptual; tidak setiap akses melewati semua lapisan. [1][2]

```mermaid
flowchart TD
  R["Register CPU"] --> C["Cache CPU"]
  C --> M["Main memory, biasanya DRAM"]
  M --> S["Storage, misalnya SSD atau HDD"]
```

Register dipakai langsung oleh instruksi CPU. Cache menyimpan salinan sebagian isi memori. Akses data dari storage biasanya melibatkan operasi I/O, misalnya saat OS membaca file ke memori. Tingkat-tingkat ini bekerja dengan mekanisme berbeda, bukan sebagai satu rantai lookup untuk setiap instruksi. [1][2][3]

## 6. Locality of Reference

**Locality of reference** adalah kecenderungan akses terkonsentrasi pada data atau instruksi tertentu dalam suatu interval. Program dapat melakukan jutaan akses, tetapi banyak yang menuju data yang sedang aktif atau ke alamat yang berdekatan. Locality menjelaskan mengapa penyimpanan kecil dan cepat bisa berguna meskipun tidak memuat seluruh isi RAM. [1][2]

Pola kerja yang berbeda dapat menghasilkan locality berbeda meski membaca jumlah byte yang sama. Dua bentuk yang sering dibedakan adalah **temporal** (berulang dalam waktu dekat) dan **spatial** (berdekatan dalam alamat). [1][2]

## 7. Temporal Locality

**Temporal locality** berarti lokasi yang baru dipakai cenderung dipakai lagi dalam waktu dekat. Misalnya, loop kecil sering mengulang instruksi yang sama. Pada aliran akses `A, B, A, B`, A dan B dipakai ulang segera. Jika data atau instruksi itu masih ada di cache, pengulangan dapat dilayani tanpa mengambilnya dari lapisan yang lebih lambat. [1][2]

## 8. Spatial Locality

**Spatial locality** berarti setelah satu alamat diakses, alamat yang berdekatan cenderung segera diakses. Membaca array berurutan adalah contoh umum. Cache biasanya mengambil satu blok berisi beberapa byte bersebelahan, sehingga akses berikutnya dapat menggunakan bagian lain dari blok yang sudah diambil. [1][2]

### Contoh Praktis: Baca Matriks per Baris atau per Kolom

Anggap matriks `4 × 8` menyimpan elemen berukuran `4 byte` dalam urutan **row-major** (sebaris disimpan bersebelahan). Anggap pula awal matriks tepat pada batas blok cache `32 byte`. Delapan akses pertama dapat mengikuti pola berikut: [1][2]

| Urutan traversal | Offset byte relatif untuk delapan akses pertama | Blok berbeda yang disentuh |
| ---------------- | ----------------------------------------------- | -------------------------- |
| Baris dahulu     | `0, 4, 8, 12, 16, 20, 24, 28`                   | `1`                        |
| Kolom dahulu     | `0, 32, 64, 96, 4, 36, 68, 100`                 | `4`                        |

Traversal per baris memakai lebih banyak elemen berdekatan pada awal pembacaan. Jumlah blok yang disentuh bukan langsung jumlah cache miss: hasilnya juga dipengaruhi isi cache awal, kapasitas, dan kebijakan cache. Kedua traversal pada akhirnya membaca matriks yang sama. [1][2]

## Inti Materi

- Memory menyediakan data kerja, sedangkan storage lazimnya menyediakan penyimpanan persisten.
- Alamat menunjukkan lokasi dalam suatu ruang alamat; jangkauan ruang alamat berbeda dari RAM yang tersedia.
- Hierarki menggabungkan lapisan cepat berkapasitas kecil dengan lapisan yang lebih besar.
- Temporal locality memakai ulang lokasi yang sama; spatial locality memanfaatkan lokasi yang berdekatan.

## Latihan Mandiri

1. Jika ruang alamat byte-addressable menggunakan `12 bit`, berapa alamat byte yang tersedia secara teori?
2. Mengapa angka alamat virtual yang sama pada dua proses tidak membuktikan keduanya mengakses lokasi RAM yang sama?
3. Aplikasi menghitung nilai yang sama berulang kali dari satu alamat. Jenis locality apa yang paling langsung terlihat?
4. Mengapa membaca satu array secara berurutan dapat memanfaatkan spatial locality?
5. Pada contoh matriks, mengapa traversal per kolom menyentuh empat blok dalam delapan akses pertama, tetapi belum tentu mengalami empat miss?

<details>
<summary>Kunci jawaban</summary>

1. `2¹² = 4.096` alamat byte, atau `4 KiB` ruang alamat.
2. Setiap ruang alamat proses dapat memiliki pemetaan virtual ke fisik yang berbeda.
3. Temporal locality karena lokasi yang sama dipakai ulang dalam waktu dekat.
4. Elemen berurutan ditempatkan berdekatan; satu blok cache dapat memuat beberapa elemen yang akan dipakai berikutnya.
5. Elemen di kolom yang sama berjarak `32 byte`, sehingga empat baris pertama berada pada empat blok. Sebagian blok mungkin sudah berada di cache.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/03. Memory/index|Memory]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/03. Memory/Hardware Memory and Cache|Hardware Memory & Cache]] — implementasi cache, hit, miss, latensi, dan bandwidth.
- [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]] — pemetaan kode dan data dalam ruang alamat virtual.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — page table, translasi, dan proteksi alamat.

## Referensi

1. Carnegie Mellon University, 15-213, [_The Memory Hierarchy_](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/11-memory-hierarchy.pdf) (2015), untuk teknologi penyimpanan, locality, dan hierarki.
2. MIT OpenCourseWare, 6.004 _Computation Structures_, [Caches and the Memory Hierarchy](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) (2017), untuk hierarki, locality, dan blok cache.
3. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf) dan [Flash-based SSDs](https://pages.cs.wisc.edu/~remzi/OSTEP/file-ssd.pdf).
4. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: Address Spaces](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf); The Linux Kernel Documentation, [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html).

Daftar rujukan umum: [[References & Research Sources]].
