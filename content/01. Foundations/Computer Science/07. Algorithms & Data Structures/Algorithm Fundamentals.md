---
title: Algorithm Fundamentals
tags:
  - computer-science
  - algorithms
  - complexity
---

## Gambaran Umum

Saat diminta mencari nama dalam daftar, kita bisa memeriksa setiap elemen satu per satu. Agar prosedur itu bisa dipercaya, kita perlu menetapkan apa yang dikembalikan ketika nama muncul dua kali atau tidak ditemukan. Setelah itu, kita bisa membuktikan hasilnya benar dan memperkirakan berapa banyak pekerjaan yang diperlukan ketika daftar membesar. [1][2]

## Tujuan Belajar

- Menyatakan masukan, keluaran, dan kondisi akhir sebuah algoritme.
- Menjelaskan kebenaran loop dengan invariant dan alasan terminasi.
- Membedakan kompleksitas waktu, ruang, dan analisis best, average, serta worst case.

## 1. What Is an Algorithm?

**Algorithm** adalah prosedur dengan langkah yang ditentukan untuk menyelesaikan suatu masalah. Misalnya, “temukan indeks pertama yang memuat `target`” mendefinisikan masalah pencarian. **Linear search** adalah salah satu algoritme yang menyelesaikannya dengan memeriksa elemen secara berurutan. Masalah yang sama dapat memiliki beberapa algoritme dengan biaya berbeda. [1][2]

## 2. Algorithm Characteristics

Untuk masalah yang harus selesai, jelaskan **masukan yang sah**, **keluaran yang dijanjikan**, langkah yang dapat dijalankan tanpa penafsiran tambahan, dan alasan prosedur berhenti untuk setiap masukan sah. Langkah yang jelas tidak selalu berarti deterministik: algoritme dapat memiliki pilihan acak jika sumber pilihan dan jaminan hasilnya didefinisikan. [1][2]

## 3. Pseudocode & Flowcharts

**Pseudocode** menuliskan langkah dalam bentuk menyerupai kode tanpa bergantung pada sintaks bahasa tertentu. **Flowchart** menonjolkan aliran kendali dan keputusan. Berikut dua representasi linear search yang sama. Indeks dimulai dari `0` dan `-1` berarti target tidak ditemukan. [2]

```text
first_index(A, target):
    i = 0
    while i < length(A):
        if A[i] == target:
            return i
        i = i + 1
    return -1
```

Diagram menunjukkan bahwa indeks batas dicek sebelum elemen dibaca, sehingga array kosong ikut tertangani.

```mermaid
flowchart TD
  A["Mulai dengan i = 0"] --> B{"i masih dalam array?"}
  B -->|Tidak| C["Kembalikan -1"]
  B -->|Ya| D{"A pada i sama dengan target?"}
  D -->|Ya| E["Kembalikan i"]
  D -->|Tidak| F["Tambah i dengan 1"]
  F --> B
```

## 4. Algorithm Correctness

**Correctness** berarti hasil memenuhi spesifikasi untuk setiap masukan sah. Pada loop pencarian, **loop invariant** adalah fakta yang benar setiap kali syarat loop diperiksa: “semua elemen sebelum `i` sudah diperiksa dan berbeda dari target.” [2][3]

1. **Inisialisasi:** saat `i = 0`, tidak ada elemen sebelumnya.
2. **Pemeliharaan:** jika `A[i]` bukan target, langkah menaikkan `i` mempertahankan fakta itu.
3. **Terminasi:** setiap iterasi yang tidak menemukan target menaikkan `i`; jumlah langkah dibatasi panjang array. Saat menemukan target, invariant menjamin itu kemunculan pertama. Jika `i` mencapai panjang array, tidak ada kecocokan. [2][3]

## 5. Algorithm Analysis

Analisis dimulai dengan menentukan **ukuran input** dan **model biaya**. Untuk daftar berisi `n` elemen, kita bisa menghitung perbandingan dengan target dengan asumsi pengindeksan dan satu perbandingan punya biaya konstan. Waktu aktual dipengaruhi bahasa, perangkat keras, dan tipe elemen; model ini membantu membandingkan pertumbuhan biaya tanpa terikat satu mesin. [2]

## 6. Time Complexity

**Time complexity** menggambarkan pertumbuhan jumlah operasi ketika input bertambah. Linear search yang gagal memeriksa `n` elemen. Sebagai pembanding, pemeriksaan semua pasangan indeks berbeda memerlukan `n(n − 1) ÷ 2` perbandingan jika tiap pasangan diperiksa sekali. Untuk `n = 5`, jumlahnya `10`; pertumbuhannya kuadratik, bukan linear. [2][4]

## 7. Space Complexity

**Space complexity** menggambarkan ruang yang dipakai seiring ukuran input. Nyatakan apakah yang dihitung ruang total atau **auxiliary space** (ruang tambahan di luar input). Linear search di atas hanya membutuhkan sejumlah variabel tetap, sehingga ruang tambahannya `O(1)` pada model biasa. Menyalin array sebelum mencari menambah ruang `O(n)`. [2][4]

## 8. Big O Notation

**Big O** menyatakan batas atas pertumbuhan secara asimtotik. Jika perbandingan pada kasus terburuk tumbuh linear, `O(n)` adalah batas atasnya. **Theta**, `Θ(n)`, menyatakan batas yang ketat dari atas dan bawah. Big O tidak berarti “kasus terburuk”: pilih dulu kasus yang dianalisis, lalu nyatakan pertumbuhan biayanya. [2][4]

## 9. Best, Average & Worst Case

Untuk array tak kosong dengan `n` elemen, linear search memiliki **best case** satu perbandingan (target di awal) dan **worst case** `n` perbandingan (target di akhir atau tidak ada). **Average case** membutuhkan asumsi distribusi. Jika target pasti muncul sekali dan posisinya seragam, rata-ratanya `(1 + 2 + … + n) ÷ n = (n + 1) ÷ 2`. Jika kasus tidak ditemukan juga mungkin, distribusinya harus dinyatakan ulang. [2]

### Contoh Praktis: Cari Kemunculan Pertama

Untuk `A = [8, 4, 4, 9]` dan `target = 4`, prosedur membandingkan `8`, lalu menemukan `4` dan mengembalikan indeks `1`. Untuk `target = 7`, ia melakukan empat perbandingan dan mengembalikan `-1`. Perbedaan jumlah perbandingan ini terjadi pada input berukuran sama karena kondisi berhentinya berbeda.

## Inti Materi

- Spesifikasi menetapkan hasil; algoritme menetapkan langkah untuk mencapainya.
- Invariant membantu memeriksa kebenaran tiap iterasi dan hasil akhir.
- Pilih model biaya dan kasus terlebih dulu, baru nyatakan pertumbuhan waktu dan ruang.

## Latihan Mandiri

1. Apa keluaran `first_index([], 7)` dan mengapa array tidak diakses?
2. Pada `first_index([3, 5, 5], 5)`, berapa indeks yang dikembalikan dan jumlah perbandingannya?
3. Invariant apa yang menjamin algoritme mengembalikan kemunculan pertama?
4. Jika target pasti muncul sekali dan posisi seragam pada array berukuran `9`, berapa rata-rata perbandingannya?
5. Mengapa batas `O(n)` pada waktu tidak memberi tahu ruang tambahan yang dipakai?

<details>
<summary>Kunci jawaban</summary>

1. `-1`; syarat `i < length(A)` sudah salah sejak awal.
2. Indeks `1`, dengan dua perbandingan.
3. Semua elemen pada indeks yang lebih kecil dari `i` telah diperiksa dan bukan target.
4. `(9 + 1) ÷ 2 = 5` perbandingan.
5. Waktu menghitung pekerjaan, sedangkan ruang menghitung penyimpanan. Algoritme dengan waktu sama dapat memiliki kebutuhan ruang berbeda.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/index|Algorithms & Data Structures]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Basic Data Structures|Basic Data Structures]] — biaya operasi berdasarkan struktur yang dipilih.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Algorithmic Techniques|Algorithmic Techniques]] — strategi merancang solusi.

## Referensi

1. NIST, _Dictionary of Algorithms and Data Structures_, [algorithm](https://xlinux.nist.gov/dads/HTML/algorithm.html).
2. MIT OpenCourseWare, 6.006 _Introduction to Algorithms_ (Spring 2020), [Lecture 1: Algorithms and Computation](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-1-algorithms-and-computation/).
3. Cornell University, CS 2112 (Fall 2019), [Loop invariants](https://www.cs.cornell.edu/courses/cs2112/2019fa/lectures/loopinv/).
4. NIST, _Dictionary of Algorithms and Data Structures_, [big-O notation](https://xlinux.nist.gov/dads/HTML/bigOnotation.html).

Daftar rujukan umum: [[References & Research Sources]].
