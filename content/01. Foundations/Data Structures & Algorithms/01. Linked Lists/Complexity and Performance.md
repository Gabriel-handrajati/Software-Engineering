---
title: Complexity & Performance
tags:
  - data-structures
  - linked-list
  - performance
---

## Gambaran Umum

Array dan linked list sama-sama dapat ditelusuri dalam waktu linear, tetapi tidak selalu membutuhkan waktu nyata yang sama. Big-O menjelaskan pertumbuhan biaya ketika input membesar. Tata letak data, alokasi, dan cache CPU membantu menjelaskan perbedaan yang masih bisa terlihat pada ukuran input yang sama. [1][2][3]

## Tujuan Belajar

- Membaca Big-O dengan menyebut ukuran input dan kondisi operasi.
- Membedakan biaya waktu, ruang tambahan, dan overhead struktur.
- Memilih struktur data berdasarkan pola akses serta memahami dampak cache locality.

## Prasyarat

Pahami operasi dari [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Operations|Linked List Operations]] serta pembalikan dan deteksi siklus dari [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Algorithms|Linked List Algorithms]].

## 43. Big-O Notation

**Big-O** menyatakan batas atas pertumbuhan biaya ketika ukuran input membesar. Jika `n` adalah jumlah node, traversal lengkap melakukan pekerjaan yang sebanding dengan `n`, sehingga waktunya `O(n)`. Big-O tidak menyatakan jumlah milidetik dan bukan sinonim untuk _kasus terburuk_: batas tersebut dapat diterapkan pada kasus terbaik, terburuk, atau biaya amortized, asalkan konteksnya disebutkan. **Amortized** berarti biaya dirata-ratakan atas rangkaian operasi, bukan atas input acak. [1][2]

## 44. Time Complexity

Biaya di bawah mengasumsikan list linear, `head` dan `tail` dipelihara, serta operasi link dan perbandingan payload masing-masing berbiaya tetap. Untuk indeks sembarang dan pencarian, tabel memakai kasus terburuk. [2][4]

| Operasi                                             | Singly linked list | Doubly linked list |
| --------------------------------------------------- | ------------------ | ------------------ |
| Akses indeks sembarang                              | `O(n)`             | `O(n)`             |
| Cari nilai pada data tak terurut                    | `O(n)`             | `O(n)`             |
| Sisip di awal atau akhir                            | `O(1)`             | `O(1)`             |
| Hapus node terakhir                                 | `O(n)`             | `O(1)`             |
| Hapus node tengah jika pendahulunya sudah diketahui | `O(1)`             | `O(1)`             |

**Contoh:** pada singly linked list berisi `1.000` node, sisipan setelah indeks `499` perlu mengikuti `499` link jika pencarian dimulai dari `head`. Setelah node itu ditemukan, sisipan cukup mengisi `next` node baru dan mengubah `next` pendahulunya. Jika pemanggil sudah menyimpan reference ke node tersebut, biaya pencarian hilang. [4]

## 45. Space Complexity

**Ruang total** mencakup penyimpanan node dan payload; jika masing-masing berukuran tetap, list memakai `O(n)` ruang. **Ruang tambahan** adalah ruang kerja algoritma di luar input. Pembalikan iteratif memakai beberapa reference (`O(1)`), traversal rekursif biasa memakai hingga `O(n)` frame, dan deteksi siklus dengan `Set` dapat menyimpan `O(n)` reference. Floyd mengganti `Set` dengan jumlah reference tetap. [1][4][5]

## 46. Memory Overhead

Di luar payload, singly linked list memiliki satu link per node; doubly linked list memiliki dua. Runtime dapat menambah object header atau padding, dan allocator dapat memiliki metadata sendiri. Di tingkat list, `head`, `tail`, penghitung ukuran, dan sentinel bila digunakan menambah ruang yang tetap terhadap `n`. Array dinamis juga bisa memiliki slot cadangan. Jumlah byte aktual bergantung pada representasi, runtime, dan platform. [2][4]

## 47. Cache Locality

**Spatial locality** berarti akses cenderung menyentuh alamat yang berdekatan. Cache CPU memuat satu blok alamat (_cache line_), sehingga scan array berurutan sering dapat memanfaatkan slot tetangga yang sudah ikut termuat. Pada list, `next` dapat menunjuk node jauh dari node saat ini; alamat penerus diketahui setelah membaca link. Hal ini dapat menambah penantian memori. Node bisa saja dialokasikan berdekatan, jadi tidak setiap langkah linked list menghasilkan cache miss. [3][4]

Diagram menyederhanakan satu kemungkinan tata letak. Panah list menunjukkan urutan kunjungan, bukan kedekatan alamat fisik.

```mermaid
flowchart LR
  subgraph ARRAY["Array: slot berdekatan"]
    A["10, 20, 30 dalam satu blok"]
  end
  subgraph LIST["Linked list: node bisa tersebar"]
    B["10 di blok A"] -->|next| C["20 di blok C"]
    C -->|next| D["30 di blok B"]
  end
```

## 48. Data Structure Trade-offs

- **Array dinamis:** cocok jika sering membaca dengan indeks atau melakukan scan berurutan. Sisipan di tengah dapat menggeser elemen, dan penambahan di akhir bisa memicu realokasi, meskipun biayanya `O(1)` amortized pada implementasi yang menambah kapasitas secara geometris. [2][3]
- **Singly linked list:** cocok jika operasi utama terjadi di awal, atau jika aplikasi sudah memegang node pendahulu saat menyisipkan atau menghapus. Tanpa reference itu, hitung biaya pencarian. [4]
- **Doubly linked list:** berguna ketika perlu bergerak mundur atau sering melepas node yang referensinya sudah diketahui. Link `prev` mempercepat operasi tersebut dengan biaya ruang dan pembaruan link tambahan. [4]

Sebagai contoh, antrean FIFO bisa memakai singly linked list dengan `tail` dan `head`, atau array melingkar yang menggeser indeks awal tanpa menggeser semua elemen. Keputusan bergantung pada pola akses, kapasitas, dan apakah alokasi node per elemen sesuai dengan beban kerja. [2][4]

## Inti Materi

- Nyatakan `n`, kondisi operasi, dan apakah lokasi node sudah diketahui.
- Dua struktur dengan kelas Big-O sama masih dapat memiliki overhead dan locality berbeda.
- Pilih berdasarkan operasi dominan dan ukur pada beban yang mewakili penggunaan.

## Latihan Mandiri

1. Dua traversal sama-sama `O(n)`. Mengapa scan array bisa selesai lebih cepat?
2. Mengapa menghapus `tail` adalah `O(n)` pada singly linked list walau ada reference `tail`?
3. Jika list berisi `n` node dan Floyd memakai `O(1)` ruang tambahan, apakah seluruh program menyimpan list dalam `O(1)` ruang?
4. Jika program sering membaca indeks acak dan jarang menyisipkan di tengah, struktur mana yang lebih cocok?

<details>
<summary>Kunci jawaban</summary>

1. Slot array yang berdekatan dapat berbagi cache line. Node linked list bisa tersebar dan perlu diakses dengan mengikuti reference.
2. Pendahulu `tail` harus ditemukan sebelum ia bisa dijadikan `tail` baru; node `tail` tidak memiliki `prev`.
3. Tidak. Input list tetap memakai `O(n)` ruang untuk node berukuran tetap. `O(1)` hanya menghitung ruang kerja algoritma.
4. Array dinamis biasanya lebih cocok karena akses indeks `O(1)` dan biaya pergeseran saat penyisipan terjadi lebih jarang.

</details>

## Topik Terkait

- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/index|Linked Lists]]
- [[01. Foundations/Computer Science/03. Memory/Hardware Memory and Cache|Hardware Memory & Cache]]
- [[01. Foundations/Data Structures & Algorithms/02. Queue/index|Queue]]

## Referensi

1. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [Mathematical Background](https://opendatastructures.org/ods-java/1_3_Mathematical_Background.html) dan [Model of Computation](https://opendatastructures.org/ods-java/1_4_Model_Computation.html).
2. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [Array-Based Lists](https://opendatastructures.org/ods-java/2_Array_Based_Lists.html) dan [ArrayStack](https://opendatastructures.org/ods-java/2_1_ArrayStack_Fast_Stack_O.html).
3. Carnegie Mellon University, materi kuliah _15-213: Introduction to Computer Systems_, [Cache Memories](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/12-cache-memories.pdf), 2015.
4. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [SLList](https://opendatastructures.org/ods-java/3_1_SLList_Singly_Linked_Li.html) dan [DLList](https://opendatastructures.org/ods-java/3_2_DLList_Doubly_Linked_Li.html).
5. CP-Algorithms, [Floyd's Linked List Cycle Finding Algorithm](https://cp-algorithms.com/others/tortoise_and_hare.html).
