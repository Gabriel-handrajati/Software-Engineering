---
title: Algorithmic Techniques
tags:
  - computer-science
  - algorithms
  - dynamic-programming
  - graph-traversal
---

## Gambaran Umum

Beberapa masalah bisa dibagi menjadi submasalah, sebagian bisa diselesaikan lewat pilihan lokal yang terbukti aman, dan sebagian memerlukan penelusuran beberapa kemungkinan. Teknik yang tepat bergantung pada struktur masalah. Catatan ini membandingkan cara-cara tersebut, lalu menunjukkan bagaimana BFS dan DFS menelusuri graph yang sama dalam urutan berbeda. [1][2][3][4][5]

## Tujuan Belajar

- Menentukan base case dan langkah yang mendekati terminasi pada recursion.
- Membedakan divide and conquer, greedy, backtracking, dan dynamic programming.
- Menelusuri BFS dan DFS serta memilihnya sesuai tujuan pencarian.

## Prasyarat

Pahami kebenaran dan kompleksitas dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithm Fundamentals|Algorithm Fundamentals]], stack dan queue dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Basic Data Structures|Basic Data Structures]], serta adjacency list dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Advanced Data Structures|Advanced Data Structures]].

## 31. Recursion

**Recursion** menyelesaikan sebagian masalah dengan memanggil prosedur yang sama pada keadaan lain. Fungsi rekursif yang harus selesai membutuhkan **base case** (kasus yang langsung dijawab) dan perubahan keadaan yang membuat pemanggilan berikutnya menuju base case. Misalnya, `sum(n)` untuk bilangan bulat `n ≥ 0` mengembalikan `0` jika `n = 0`; jika tidak, hasilnya `n + sum(n − 1)`. Untuk `n = 3`, hasilnya `6`. [1][2]

Bila setiap pemanggilan tetap berada pada call stack sampai anaknya kembali, contoh itu memiliki ruang tambahan `O(n)` meskipun tidak membuat array. Rekursi adalah cara menyatakan langkah; tidak semua algoritme rekursif menggunakan strategi pembagian yang sama. [2]

## 32. Divide and Conquer

**Divide and conquer** memecah masalah menjadi submasalah yang lebih kecil, menyelesaikannya, lalu menggabungkan hasil. Pada merge sort, list dibagi menjadi dua, kedua bagian diurutkan secara rekursif, dan hasil di-merge. Pada pembagian seimbang, terdapat `O(log n)` tingkat pembagian dan `O(n)` pekerjaan penggabungan per tingkat, sehingga waktu total `O(n log n)`. [2][3]

## 33. Greedy Algorithms

**Greedy algorithm** membuat pilihan lokal sesuai aturan, tanpa meninjau ulang pilihan sebelumnya. Pilihan itu hanya menjamin hasil optimal jika sifat masalah mendukungnya. Contoh kegagalan: jika denominasi koin `{1, 3, 4}` dan target `6`, strategi “ambil koin terbesar yang masih muat” mengambil `4 + 1 + 1`, sementara `3 + 3` memakai lebih sedikit koin. [2][4]

## 34. Backtracking

**Backtracking** membangun solusi sementara, mencoba pilihan berikutnya, lalu membatalkan pilihan ketika cabang selesai atau tidak dapat menghasilkan solusi. Contoh: untuk memilih dua anggota dari `{A, B, C}`, telusuri pilihan menurut urutan nama dan hanya pertimbangkan nama sesudah pilihan terakhir. Hasilnya `{A, B}`, `{A, C}`, dan `{B, C}` tanpa menghitung `{B, A}` sebagai pilihan berbeda. [6]

**Pruning** menghentikan cabang yang terbukti tidak bisa menghasilkan solusi, misalnya ketika satu anggota sudah dipilih dan tidak ada kandidat tersisa untuk melengkapinya. Pruning harus mengikuti aturan masalah; menghapus cabang berdasarkan dugaan dapat membuat solusi yang sah ikut hilang. [6]

## 35. Dynamic Programming

**Dynamic programming (DP)** menyimpan solusi submasalah dan memakainya kembali. Nyatakan **state** (parameter submasalah), kasus dasar, dan **recurrence** (aturan yang menghubungkan state dengan hasil submasalah). **Memoization** menghitung state saat dibutuhkan lalu menyimpan hasilnya; **tabulation** mengisi tabel dengan urutan yang memastikan dependensi siap. Trade-off-nya: penyimpanan hasil memerlukan ruang tambahan tetapi menghindari perhitungan berulang. [2]

### Contoh Praktis: Jumlah Minimum Koin

Untuk stok tidak terbatas dengan denominasi positif `{1, 3, 4}`, definisikan `dp[s]` sebagai jumlah minimum koin untuk tepat membuat nilai `s`. Set `dp[0] = 0`. Untuk tiap `s` dari kecil ke besar, pertimbangkan setiap koin `c ≤ s`, lalu ambil minimum dari `1 + dp[s − c]`. Secara umum, state yang tidak dapat dicapai ditandai tak hingga agar tidak dipilih sebagai solusi. [2]

Untuk nilai `0`–`6`, hasilnya `[0, 1, 2, 1, 1, 2, 2]`. Pada `s = 6`, memilih satu koin `3` menyisakan submasalah yang juga butuh satu koin `3`, sehingga hasil optimalnya `2`. Mengisi tabel hingga `S` dengan `k` denominasi memakai waktu `O(Sk)` dan ruang `O(S)` pada model ini.

## 36. Breadth-First Search (BFS)

**BFS** memeriksa vertex menurut jumlah edge dari titik awal. Gunakan queue: tandai vertex saat pertama ditemukan, masukkan ke queue, lalu proses tetangganya ketika dikeluarkan. Menandai saat dimasukkan mencegah satu vertex terantre berkali-kali. Jika setiap vertex mencatat siapa yang pertama menemukannya, jalur dapat dilacak kembali ke titik awal. Pada graph tak berbobot, jalur ini memiliki jumlah edge minimum. [2][5]

Diagram ini adalah graph tak berarah. Mulai dari A dan pilih tetangga berdasarkan abjad. BFS mengunjungi `A, B, C, D, E`, dengan lapisan `{A}`, `{B, C}`, `{D}`, lalu `{E}`. [5]

```mermaid
flowchart TD
  A["A"] --- B["B"]
  A --- C["C"]
  B --- D["D"]
  C --- D
  D --- E["E"]
```

## 37. Depth-First Search (DFS)

**DFS** menelusuri satu cabang sedalam mungkin sebelum kembali mencari cabang lain. DFS dapat menggunakan recursion atau stack eksplisit. Pada graph, tandai vertex yang sudah dikunjungi untuk menghindari penelusuran berulang pada siklus. Pada diagram di atas, DFS rekursif dari A dengan urutan tetangga abjad mengunjungi `A, B, D, C, E`. [2][5]

BFS dan DFS dapat berjalan dalam `O(V + E)` dengan adjacency list bila seluruh graph dicakup dan setiap vertex serta edge ditangani sejumlah kali yang konstan. Traversal dari satu titik awal hanya mencapai komponen yang terhubung dengannya pada graph tak berarah. DFS berguna untuk menelusuri cabang atau menguji keterjangkauan, tetapi jalur temuannya belum tentu paling pendek. [2][5]

## Inti Materi

- Recursion perlu base case dan langkah yang mendekatinya.
- Greedy memilih lokal; backtracking mencoba dan membatalkan pilihan; DP menyimpan hasil submasalah untuk dipakai kembali.
- BFS memakai queue dan menemukan jarak minimum pada graph tanpa bobot; DFS mengikuti cabang sampai tidak dapat maju.

## Latihan Mandiri

1. Pada `sum(n)`, apa base case dan mengapa `sum(n − 1)` menuju ke sana?
2. Mengapa memilih koin terbesar terlebih dahulu tidak optimal untuk target `6` pada denominasi `{1, 3, 4}`?
3. Pada DP koin, berapa jumlah minimum untuk target `5` dan kombinasi apa yang mencapainya?
4. Pada graph contoh, berapa jarak BFS dari A ke E dalam jumlah edge?
5. Mengapa DFS pada graph bersiklus perlu mencatat vertex yang sudah dikunjungi?

<details>
<summary>Kunci jawaban</summary>

1. `n = 0`. Dari `n ≥ 0`, setiap pemanggilan non-base mengurangi `n` satu sampai mencapai nol.
2. Greedy menghasilkan `4 + 1 + 1` (tiga koin), tetapi `3 + 3` hanya memakai dua koin.
3. Dua koin, yaitu `4 + 1`.
4. Tiga edge, misalnya melalui `A → B → D → E`.
5. Tanpa pencatatan, DFS bisa kembali ke vertex lama melalui siklus dan mengulang penelusuran.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/index|Algorithms & Data Structures]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithm Fundamentals|Algorithm Fundamentals]] — spesifikasi, kebenaran, dan kompleksitas.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Advanced Data Structures|Advanced Data Structures]] — graph serta adjacency list dan matrix.
- [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]] — stack frame dan konteks pemanggilan fungsi.

## Referensi

1. NIST, _Dictionary of Algorithms and Data Structures_, [recursion](https://xlinux.nist.gov/dads/HTML/recursion.html).
2. MIT OpenCourseWare, 6.006 _Introduction to Algorithms_ (Fall 2011), [Lecture Notes](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/pages/lecture-notes/), untuk merge sort, BFS, DFS, dan dynamic programming.
3. Robert Sedgewick dan Kevin Wayne, _Algorithms_, edisi ke-4, [Mergesort](https://algs4.cs.princeton.edu/22mergesort/).
4. NIST, _Dictionary of Algorithms and Data Structures_, [greedy algorithm](https://xlinux.nist.gov/dads/HTML/greedyalgo.html).
5. Sedgewick dan Wayne, _Algorithms_, edisi ke-4, [Undirected Graphs](https://algs4.cs.princeton.edu/41graph/), untuk traversal dan shortest path tanpa bobot.
6. Stanford University, CS106B (Autumn 2023), [Recursive Backtracking and Enumeration](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1242/lectures/11-backtracking1/).

Daftar rujukan umum: [[References & Research Sources]].
