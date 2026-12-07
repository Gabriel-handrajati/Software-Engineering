---
title: Advanced Data Structures
tags:
  - computer-science
  - data-structures
  - trees
  - graphs
---

## Gambaran Umum

List dan hash map cocok untuk banyak kebutuhan, tetapi tidak semua relasi berbentuk urutan atau pasangan key–value sederhana. Tree dapat menata hierarki, heap memudahkan pengambilan item berprioritas, trie mengelompokkan prefix, dan graph merepresentasikan hubungan yang lebih umum. [1][2][3][4][5]

## Tujuan Belajar

- Membedakan tree, binary tree, dan binary search tree.
- Menjelaskan operasi priority queue pada binary heap dan pencarian prefix pada trie.
- Memilih adjacency list atau adjacency matrix berdasarkan kebutuhan graph.

## Prasyarat

Pahami array dan linked list dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Basic Data Structures|Basic Data Structures]], serta kompleksitas dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithm Fundamentals|Algorithm Fundamentals]].

## 17. Trees

**Tree** adalah graph terhubung tanpa siklus pada definisi tak berarah. Jika satu node dipilih sebagai **root**, tiap node lain memiliki satu parent, dan node tanpa child disebut **leaf**. Pada rooted tree, **depth** menyatakan jarak dari root, sedangkan **height** menyatakan jarak turun terpanjang ke leaf. Struktur folder yang hanya mempertimbangkan hubungan parent–child adalah contoh model rooted tree. [1]

## 18. Binary Trees

**Binary tree** memiliki paling banyak dua child per node, biasanya dinyatakan sebagai child kiri dan kanan. Batas dua child tidak mewajibkan nilai terurut dan tidak membuat bentuknya seimbang. Jika setiap node hanya punya satu child, tree bisa menyerupai daftar. [1]

## 19. Binary Search Trees

**Binary search tree (BST)** dengan key berbeda mempertahankan aturan: semua key subtree kiri lebih kecil dan semua key subtree kanan lebih besar daripada key pada node. Pencarian membandingkan key sekali per node yang dikunjungi, lalu memilih salah satu cabang. Biayanya `O(h + 1)` untuk height `h` yang dihitung dalam edge. Tree seimbang memberi waktu `O(log n)`, tetapi BST biasa dapat merosot menjadi `O(n)` jika bentuknya memanjang. [1][2]

Diagram menunjukkan satu BST. Untuk mencari `10`, bandingkan dengan `8`, bergerak ke kanan menuju `12`, lalu ke kiri menuju `10`. Traversal **inorder** (kiri → node → kanan) menghasilkan key dalam urutan naik pada BST ini. [2]

```mermaid
flowchart TD
  A["8"] -->|kiri| B["4"]
  A -->|kanan| C["12"]
  B --> D["2"]
  B --> E["6"]
  C --> F["10"]
  C --> G["14"]
```

## 20. Heaps & Priority Queues

**Priority queue** mengeluarkan item sesuai prioritas, bukan urutan masuk. **Binary min-heap** adalah salah satu implementasinya. Bentuknya complete binary tree (tingkat terisi dari atas, dengan tingkat terakhir diisi dari kiri), dan key parent tidak lebih besar daripada child. Jadi minimum selalu di root, tetapi urutan seluruh isi tidak harus terurut. `peek` minimum berbiaya `O(1)`; insert dan extract minimum pada binary heap berbiaya `O(log n)` dalam kasus terburuk untuk operasi heap, dengan asumsi biaya resize array dihitung terpisah. [3]

### Contoh Praktis: Ambil Prioritas Terkecil

Untuk min-heap dalam array `[2, 5, 4, 9, 7]`, extract minimum mengambil `2`. Pindahkan elemen akhir `7` ke root, lalu tukar dengan child terkecil `4`. Hasil akhirnya `[4, 5, 7, 9]`; root kembali menjadi nilai terkecil dan setiap parent memenuhi aturan heap terhadap child-nya. [3]

## 21. Tries

**Trie** mengorganisasi key berdasarkan urutan simbol, misalnya karakter. Key `api` dan `apel` berbagi jalur prefix `ap`, kemudian bercabang. Penanda akhir key diperlukan karena suatu jalur bisa menjadi prefix dari key lain sekaligus key yang valid, misalnya `ap` dan `api`. Lookup mengikuti satu edge per simbol; biayanya `O(k)` untuk key sepanjang `k` apabila pemilihan child berbiaya konstan. Mencari semua hasil autocomplete juga menanggung biaya menelusuri dan menghasilkan hasil yang cocok. [4]

## 22. Graphs

**Graph** memuat **vertex** (simpul) dan **edge** (hubungan). Edge dapat berarah atau tak berarah, serta dapat memiliki bobot. Berbeda dari tree, graph umum dapat memiliki siklus atau beberapa komponen yang tidak terhubung. [1][5]

| Representasi     | Ruang      | Trade-off                                                                              |
| ---------------- | ---------- | -------------------------------------------------------------------------------------- |
| Adjacency list   | `O(V + E)` | Efisien untuk menelusuri tetangga dan untuk graph dengan sedikit edge.                 |
| Adjacency matrix | `O(V²)`    | Memeriksa apakah pasangan vertex memiliki edge dapat dilakukan langsung pada satu sel. |

Di sini `V` adalah jumlah vertex dan `E` jumlah edge. Graph tak berarah umumnya mencatat setiap edge di daftar kedua endpoint; ini tidak mengubah pertumbuhan `O(V + E)`. [5]

## Inti Materi

- Binary tree membatasi jumlah child, sedangkan BST menambahkan aturan urutan key.
- Binary heap mempercepat pengambilan item prioritas dan tidak mengurutkan semua elemen.
- Trie membantu pencarian prefix; graph memodelkan relasi berarah maupun tak berarah.
- Representasi graph memengaruhi penggunaan ruang dan biaya operasi.

## Latihan Mandiri

1. Apakah binary tree dengan child kiri `9`, root `5`, dan child kanan `3` merupakan BST dengan aturan di atas?
2. Apa dampak menyisipkan key berurutan pada BST biasa yang tidak menyeimbangkan diri?
3. Mengapa minimum bisa dilihat langsung pada min-heap walaupun seluruh array belum terurut?
4. Mengapa trie perlu menandai akhir key jika menyimpan `ap` dan `api`?
5. Graph memiliki banyak vertex tetapi sedikit edge per vertex. Representasi mana yang biasanya menyimpan lebih sedikit data?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Key di kiri harus lebih kecil daripada root, dan key di kanan harus lebih besar.
2. Tree dapat berubah menjadi rantai panjang, sehingga pencarian terburuk membutuhkan waktu `O(n)`.
3. Setiap parent tidak lebih besar daripada child. Dengan mengikuti rantai parent dari node mana pun, root tidak lebih besar dari node tersebut.
4. Node `ap` bukan sekadar prefix menuju `api`; node itu juga harus dikenali sebagai key lengkap.
5. Adjacency list biasanya lebih hemat karena ruangnya mengikuti jumlah vertex dan edge.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/index|Algorithms & Data Structures]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Basic Data Structures|Basic Data Structures]] — array, stack, queue, dan hash map.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithmic Techniques|Algorithmic Techniques]] — traversal graph dengan BFS dan DFS.

## Referensi

1. Pat Morin, _Open Data Structures (in Java)_, [Binary Trees](https://opendatastructures.org/ods-java/6_Binary_Trees.html).
2. Robert Sedgewick dan Kevin Wayne, _Algorithms_, edisi ke-4, [Binary Search Trees](https://algs4.cs.princeton.edu/32bst/).
3. Morin, _Open Data Structures (in Java)_, [Heaps](https://opendatastructures.org/ods-java/10_Heaps.html); Sedgewick dan Wayne, _Algorithms_, edisi ke-4, [Priority Queues](https://algs4.cs.princeton.edu/24pq/).
4. Sedgewick dan Wayne, _Algorithms_, edisi ke-4, [Tries](https://algs4.cs.princeton.edu/52trie/).
5. Morin, _Open Data Structures (in Java)_, [Graphs](https://opendatastructures.org/ods-java/12_Graphs.html), untuk adjacency list dan adjacency matrix.

Daftar rujukan umum: [[References & Research Sources]].
