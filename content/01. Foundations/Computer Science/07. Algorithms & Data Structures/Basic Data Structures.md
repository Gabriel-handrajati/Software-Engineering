---
title: Basic Data Structures
tags:
  - computer-science
  - data-structures
  - fundamentals
---

## Gambaran Umum

Pemilihan struktur data bergantung pada operasi yang sering dilakukan. Mengambil elemen ke-100, membatalkan tindakan terakhir, melayani antrean, dan mencari data berdasarkan ID memerlukan cara akses berbeda. Catatan ini menghubungkan perilaku tiap struktur dengan biaya operasi yang penting. [1][2][3]

## Tujuan Belajar

- Memilih array atau linked list berdasarkan pola akses dan perubahan data.
- Membedakan urutan LIFO pada stack dan FIFO pada queue.
- Menjelaskan batas pencarian hash map serta makna panjang sebuah string.

## Prasyarat

Pahami Big O dan model biaya dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithm Fundamentals|Algorithm Fundamentals]].

## 10. What Is a Data Structure?

**Data structure** mengatur data agar operasi tertentu dapat dilakukan dengan efisien. Bedakan **abstract data type (ADT)**, kontrak tentang perilaku operasi, dari **implementasi** yang mewujudkan kontrak itu. Queue, misalnya, menjanjikan urutan FIFO; implementasinya bisa memakai array melingkar atau linked list. [1][2][3]

## 11. Arrays

Array dengan elemen berukuran tetap pada model umum menyimpan slot berurutan, sehingga indeks dapat diterjemahkan langsung ke posisi elemen. Mengakses `A[i]` berbiaya `O(1)` pada model ini. Menyisipkan elemen di tengah sambil mempertahankan urutan dapat menggeser banyak elemen, sehingga biaya terburuknya `O(n)`. [2]

**Dynamic array** memiliki kapasitas yang dapat diperbesar. Ketika penuh, penambahan satu item kadang menyalin seluruh isi. Jika kapasitas tumbuh secara geometris, `append` memerlukan `O(1)` **amortized**: total biaya serangkaian append dibagi jumlah operasinya. Ini berbeda dari menjamin setiap append berbiaya konstan. [2]

## 12. Strings

**String** adalah urutan unit yang merepresentasikan teks. Arti “panjang” bergantung pada unit yang dihitung. Byte, code point Unicode, dan **grapheme cluster** (pendekatan untuk satu karakter yang dirasakan pengguna) bisa memiliki jumlah berbeda. Misalnya, `e` diikuti combining acute accent merupakan dua code point, tetapi biasanya satu grapheme cluster. Operasi seperti pemotongan teks perlu menetapkan unit yang dipakai. [4]

## 13. Linked Lists

**Linked list** menyimpan elemen pada node yang dihubungkan melalui referensi. Singly linked list menyimpan referensi ke node berikutnya; doubly linked list juga menyimpan referensi ke node sebelumnya. Menyisipkan setelah node yang sudah diketahui dapat berbiaya `O(1)`, tetapi menemukan elemen ke-`i` dari kepala list biasanya perlu menelusuri node satu per satu. [3]

## 14. Stacks

**Stack** memakai **LIFO** (_Last In, First Out_). Operasi `push` menaruh item di atas, `pop` mengambil item teratas, dan `peek` melihat item teratas tanpa mengeluarkannya. Jika A dimasukkan sebelum B, `pop` mengambil B lebih dahulu. Misalnya, undo mengambil tindakan terakhir yang belum dibatalkan. [2][3]

## 15. Queues

**Queue** memakai **FIFO** (_First In, First Out_). `enqueue` menambah item di belakang dan `dequeue` mengambil item dari depan. Diagram memperlihatkan posisi ketiga item setelah A, B, lalu C dimasukkan. [2][3]

```mermaid
flowchart LR
  E["Enqueue item baru"] --> C["C"]
  C --- B["B"]
  B --- A["A: paling lama menunggu"]
  A --> D["Dequeue mengambil A"]
```

Implementasi memakai **array melingkar** dapat memajukan indeks depan daripada menggeser seluruh isi setiap kali dequeue. Pada queue berbasis linked list, referensi kepala dan ekor memungkinkan implementasi mengambil item dari depan dan menambahkan item di belakang tanpa menelusuri seluruh list. [2][3]

## 16. Hash Tables & Hash Maps

**Hash map** menyimpan pasangan key–value, sedangkan **hash table** adalah implementasi yang memakai fungsi hash untuk memilih lokasi penyimpanan. Dua key dapat menuju lokasi yang sama (**collision**), sehingga tabel perlu cara membedakannya, misalnya menaruh beberapa pasangan dalam satu bucket. Lookup sering memiliki biaya ekspektasi `O(1)` bila distribusi hash baik, load factor (rasio entri terhadap jumlah slot) terjaga, dan biaya hash pada key dianggap konstan. Pada implementasi sederhana, banyak collision dapat membuat satu lookup berbiaya `O(n)`. [5]

### Contoh Praktis: Hitung Kemunculan Item

Untuk `["apel", "mangga", "apel"]`, simpan jumlah masing-masing item di hash map. Untuk setiap item, ambil hitungan lama (default `0` jika belum ada), tambah `1`, lalu simpan kembali. Hasilnya `apel → 2` dan `mangga → 1`. Untuk `n` item dan `k` key berbeda, model di atas memberi waktu ekspektasi `O(n)` dan ruang tambahan `O(k)`. [5]

## Inti Materi

- Array membantu akses menurut indeks; linked list membantu perubahan lokal jika node yang diperlukan sudah diketahui.
- Stack dan queue membedakan aturan item keluar.
- Hash map membantu pencarian menurut key dengan asumsi tertentu tentang hashing.
- Pada string, pahami unit yang dihitung sebelum menyatakan panjang atau indeks.

## Latihan Mandiri

1. Struktur mana yang lebih langsung untuk mengambil elemen ke-100 berulang kali: array atau singly linked list?
2. Mengapa satu `append` pada dynamic array bisa lebih mahal daripada `O(1)`?
3. Masukkan A, B, C dalam urutan itu. Apa keluaran pertama stack dan queue?
4. Dua key punya hash yang sama. Apakah kedua key otomatis menjadi satu entri?
5. Mengapa panjang teks dalam byte belum tentu sama dengan jumlah karakter yang terlihat?

<details>
<summary>Kunci jawaban</summary>

1. Array. Indeks dapat dipakai langsung, sedangkan linked list perlu menelusuri node.
2. Jika kapasitas habis, implementasi mungkin perlu menyalin elemen ke array yang lebih besar. Jaminan amortized berlaku bagi rangkaian operasi.
3. Stack mengeluarkan C; queue mengeluarkan A.
4. Tidak. Implementasi menangani collision dan membandingkan key yang sebenarnya.
5. Satu karakter yang terlihat dapat mencakup beberapa code point, dan encoding dapat memakai beberapa byte per code point.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/index|Algorithms & Data Structures]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Advanced Data Structures|Advanced Data Structures]] — tree, heap, trie, dan graph.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithmic Techniques|Algorithmic Techniques]] — penggunaan queue pada BFS dan stack pada DFS.
- [[01. Foundations/Computer Science/03. Memory/Memory Fundamentals|Memory Fundamentals]] — alamat dan spatial locality.

## Referensi

1. Pat Morin, [_Open Data Structures (in Java)_](https://opendatastructures.org/ods-java/), untuk antarmuka, struktur data, dan implementasinya.
2. Morin, _Open Data Structures (in Java)_, [Array-Based Lists](https://opendatastructures.org/ods-java/2_Array_Based_Lists.html), untuk dynamic array, amortisasi, dan queue berbasis array.
3. Morin, _Open Data Structures (in Java)_, [Linked Lists](https://opendatastructures.org/ods-java/3_Linked_Lists.html), untuk singly/doubly linked list, stack, dan queue.
4. Unicode Consortium, [Unicode Standard Annex #29: Unicode Text Segmentation](https://www.unicode.org/reports/tr29/), bagian _Grapheme Cluster Boundaries_.
5. Morin, _Open Data Structures (in Java)_, [Hash Tables](https://opendatastructures.org/ods-java/5_Hash_Tables.html), untuk collision, load factor, dan biaya lookup.

Daftar rujukan umum: [[References & Research Sources]].
