---
title: Linked List Algorithms
tags:
  - data-structures
  - linked-list
  - algorithms
---

## Gambaran Umum

Algoritma linked list memakai reference untuk berpindah antarnode atau menyusun ulang rantai. Dua pola utamanya adalah menyimpan penerus sebelum mengubah `next` dan memakai dua reference yang bergerak dengan kecepatan atau jarak berbeda. [1][2]

## Tujuan Belajar

- Memilih traversal iteratif atau rekursif dan membalik rantai tanpa kehilangan node.
- Menemukan titik tengah, posisi dari akhir, dan siklus dengan dua reference.
- Menjelaskan cara split dan merge membentuk merge sort untuk linked list.

## Prasyarat

Pahami traversal dan perubahan `next` dari [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Operations|Linked List Operations]]. Kecuali saat membahas siklus, contoh mengasumsikan **singly linked list linear tanpa sentinel**.

## 32. Iterative & Recursive Traversal

Traversal iteratif memakai loop: baca node saat ini, lalu geser ke `next` hingga `null`. Traversal rekursif mengerjakan satu node lalu memanggil fungsi yang sama dengan `node.next`; `null` menjadi kondisi berhenti. Keduanya mengunjungi `n` node, tetapi rekursi biasa membutuhkan hingga `O(n)` frame pemanggilan jika runtime tidak mengoptimalkan pemanggilannya. Untuk list panjang, loop menghindari penumpukan frame. [1]

## 33. Reversing a Linked List

Simpan penerus, arahkan `next` node saat ini ke bagian yang sudah dibalik, lalu lanjut ke penerus yang disimpan. Setelah node terakhir diproses, bagian terbalik adalah seluruh list. Jika class menyimpan `tail`, `head` lama menjadi `tail` baru; `size` tidak berubah. [1]

Diagram memperlihatkan pembagian setelah satu langkah pada `10 → 20 → 30`. Rantai yang masih perlu diproses tetap bisa dijangkau.

```mermaid
flowchart LR
  A["Awal: 10 → 20 → 30 → null"] --> B["Simpan penerus 20, lalu ubah 10.next ke null"]
  B --> C["Sudah dibalik: 10 → null"]
  B --> D["Belum diproses: 20 → 30 → null"]
  C --> E["Lanjutkan hingga hasil: 30 → 20 → 10 → null"]
  D --> E
```

```javascript
function balik(head) {
  let sebelumnya = null
  let saatIni = head

  while (saatIni !== null) {
    const penerus = saatIni.next
    saatIni.next = sebelumnya
    sebelumnya = saatIni
    saatIni = penerus
  }

  return sebelumnya
}
```

`balik(null)` menghasilkan `null`. Pada list tak kosong, gunakan nilai balik sebagai `head` baru. Algoritma ini memakai waktu `O(n)` dan ruang tambahan `O(1)`.

## 34. Fast & Slow Pointers

**Fast dan slow pointers** adalah dua reference yang mengikuti rantai yang sama. Misalnya, `slow` maju satu node dan `fast` maju dua node setiap putaran. Sebelum memajukan `fast` dua langkah, periksa bahwa `fast` dan `fast.next` ada agar kode tidak membaca properti dari `null`. Pola ini bisa menemukan titik tengah atau mendeteksi siklus. [2]

## 35. Finding the Middle Node

Mulai keduanya dari `head` dan maju selama `fast` serta `fast.next` masih ada. Saat loop berhenti, `slow` menunjuk titik tengah. Pada `10 → 20 → 30 → 40`, aturan ini memilih `30`, yaitu node tengah **kedua**. Untuk list kosong, hasilnya `null`.

## 36. Finding the Nth Node from End

Untuk `k` yang dihitung mulai dari `1`, majukan `lead` sebanyak `k` langkah dari `head`, lalu gerakkan `lead` dan `lag` satu langkah bersama hingga `lead` menjadi `null`. `lag` menunjuk node ke-`k` dari akhir. Jika `lead` sudah `null` sebelum berhasil maju `k` langkah, `k` melebihi panjang list. Tolak juga `k` yang kurang dari `1` atau bukan bilangan bulat. Pada `10 → 20 → 30`, `k = 2` memilih `20`.

## 37. Cycle Detection

Siklus terjadi ketika mengikuti `next` membawa traversal kembali ke node yang sudah dikunjungi. Membandingkan payload tidak cukup karena dua node berbeda bisa memuat nilai yang sama. Salah satu cara adalah menyimpan identitas node dalam `Set` dan berhenti ketika reference yang sama muncul lagi; cara ini memakai ruang tambahan hingga `O(n)`. Siklus bisa disengaja pada circular list, tetapi melanggar kontrak list yang seharusnya linear. [2]

## 38. Floyd’s Cycle Detection Algorithm

Mulai dua reference dari `head` lalu majukan keduanya sebelum mengecek apakah mereka bertemu. Jika `fast` mencapai akhir, tidak ada siklus. Jika ada siklus, `fast` akhirnya menyusul `slow`: setelah keduanya berada di dalam siklus, selisih relatifnya berubah satu posisi per putaran. Floyd memakai waktu `O(n)` dan ruang tambahan `O(1)`, dengan `n` adalah jumlah node berbeda yang dapat dijangkau. [2]

```javascript
function adaSiklus(head) {
  let slow = head
  let fast = head

  while (fast !== null && fast.next !== null) {
    slow = slow.next
    fast = fast.next.next
    if (slow === fast) {
      return true
    }
  }

  return false
}
```

Fungsi mengembalikan `false` untuk `10 → 20 → 30 → null` dan `true` jika `30.next` diarahkan kembali ke node `20`. Untuk mencari **titik masuk** setelah pertemuan, pindahkan salah satu reference ke `head`, lalu majukan keduanya satu langkah setiap putaran sampai bertemu lagi. [2]

## 39. Merging Linked Lists

Jika hanya ingin menyambung dua list yang tidak berbagi node, hubungkan `tail` list pertama ke `head` list kedua; jika list pertama kosong, gunakan list kedua. Untuk menggabungkan **dua list yang sudah terurut** menjadi satu urutan, bandingkan node terdepan masing-masing list, pasang nilai terkecil setelah hasil sementara, lalu lanjutkan dari list yang dipilih. Sambungkan sisa rantai saat salah satu input habis. Contoh: `[1, 4]` dan `[2, 3]` menjadi `[1, 2, 3, 4]`. Biaya terburuknya `O(n + m)` untuk input berukuran `n` dan `m`. Jika node dipakai ulang, kedua input harus terpisah dan pemanggil harus memperlakukan rantai asal sebagai sudah diubah. [1][3]

## 40. Splitting Linked Lists

Untuk memisahkan rantai setelah node tertentu, simpan penerusnya sebagai `head` bagian kedua, lalu set `next` node batas ke `null`. Untuk pembagian seimbang saat merge sort, mulai `slow` di `head` dan `fast` di `head.next` pada list tak kosong. Setelah loop fast/slow, potong **setelah** `slow`; pada dua node, pembagian ini menghasilkan satu node per bagian.

## 41. Removing Duplicates

Tentukan apakah kemunculan pertama dipertahankan atau semua nilai yang berulang dihapus. Jika mempertahankan yang pertama pada list **terurut**, bandingkan payload bersebelahan dan lewati node duplikat: `[1, 1, 3, 3] → [1, 3]`. Pada list tak terurut, `Set` untuk nilai yang sudah muncul memungkinkan satu traversal dengan ruang tambahan hingga `O(n)`. Tetapkan aturan kesamaan payload, terutama jika payload berupa objek.

## 42. Sorting Linked Lists

**Merge sort** berhenti pada list kosong atau satu node. Untuk list yang lebih panjang, split menjadi dua bagian, urutkan keduanya secara rekursif, lalu merge. Contoh: `[4, 1, 3, 2]` terbagi menjadi `[4, 1]` dan `[3, 2]`, diurutkan menjadi `[1, 4]` dan `[2, 3]`, lalu digabung menjadi `[1, 2, 3, 4]`. Jika nilai sama, mengambil dari bagian kiri lebih dahulu menjaga urutan relatif elemen setara (**stabil**). Waktunya `O(n log n)`; jika merge dilakukan iteratif dengan memakai ulang node, versi top-down ini memakai `O(log n)` frame rekursi. [3]

## Inti Materi

- Simpan penerus sebelum mengubah `next` agar bagian rantai yang belum diproses tetap terjangkau.
- Perbedaan kecepatan membantu menemukan tengah dan siklus; jarak tetap membantu mencari dari akhir.
- Merge sort memanfaatkan split dan merge tanpa memerlukan akses indeks langsung.

## Latihan Mandiri

1. Saat membalik `10 → 20 → 30`, mengapa penerus harus disimpan sebelum `10.next` diubah?
2. Pada list `10 → 20 → 30 → 40`, node mana yang dipilih aturan tengah di atas dan node mana yang ke-3 dari akhir?
3. Apakah dua node berbeda dengan payload `20` cukup untuk menyimpulkan ada siklus?
4. Mengapa split pada list berisi dua node harus menghasilkan dua bagian berukuran satu?

<details>
<summary>Kunci jawaban</summary>

1. Tanpa menyimpan node `20`, algoritma kehilangan jalur untuk melanjutkan ke bagian yang belum diproses.
2. Node tengah yang dipilih adalah `30`; node ke-3 dari akhir adalah `20`.
3. Tidak. Deteksi siklus membandingkan identitas node, bukan payload.
4. Kedua pemanggilan rekursif harus menerima input lebih kecil. Jika salah satunya masih berisi dua node, rekursi tidak maju ke kondisi berhenti.

</details>

## Topik Terkait

- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/index|Linked Lists]]
- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Complexity and Performance|Complexity & Performance]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Design and Recursion|Function Design & Recursion]]

## Referensi

1. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [SLList: A Singly-Linked List](https://opendatastructures.org/ods-java/3_1_SLList_Singly_Linked_Li.html), untuk representasi node dan perubahan link.
2. CP-Algorithms, [Floyd's Linked List Cycle Finding Algorithm](https://cp-algorithms.com/others/tortoise_and_hare.html), untuk kondisi pertemuan dan pencarian titik masuk siklus.
3. Paul E. Black, NIST _Dictionary of Algorithms and Data Structures_, [Merge Sort](https://xlinux.nist.gov/dads/HTML/mergesort.html).
