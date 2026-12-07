---
title: Database Internals
tags:
  - computer-science
  - databases
  - indexing
  - query-optimization
---

## Gambaran Umum

SQL menyatakan hasil yang diinginkan. Di baliknya, DBMS menentukan halaman mana yang perlu dibaca, apakah indeks membantu, dan bagaimana baris digabung atau diurutkan. **Execution plan** memperlihatkan pilihan itu dan memberi petunjuk mengapa dua query yang kelihatan mirip bisa memiliki biaya berbeda. [1][2][3]

## Tujuan Belajar

- Menjelaskan peran halaman, buffer, dan indeks pada akses data.
- Membedakan organisasi B-tree dan B+ tree.
- Membaca execution plan dan menjelaskan keputusan dasar optimizer.

## Prasyarat

Pahami query dari [[01. Foundations/Computer Science/08. Database Systems/SQL Fundamentals|SQL Fundamentals]] dan konsep tree dari [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Advanced Data Structures|Advanced Data Structures]].

## 25. Database Storage

DBMS sering menata tabel dan indeks sebagai **page**, unit penyimpanan untuk sejumlah record atau entri. Dalam PostgreSQL, halaman mempunyai header dan informasi yang menunjukkan lokasi item pada halaman. DBMS dapat menahan halaman aktif dalam **buffer pool** di RAM untuk mengurangi pembacaan storage. Perubahan data yang belum ditulis ke file biasa tetap memerlukan mekanisme seperti log agar dapat dipulihkan. [1][2][4]

## 26. Database Indexing

**Index** adalah struktur tambahan yang membantu menemukan baris berdasarkan kolom tertentu tanpa harus memeriksa semua baris. Contohnya, indeks `pesanan(pelanggan_id)` bisa membantu pencarian pesanan suatu pelanggan. Indeks memakai penyimpanan tambahan dan perlu dipelihara saat operasi tulis. Jika query mengambil sebagian besar tabel, sequential scan dapat lebih murah daripada banyak akses lewat indeks. [2][3]

## 27. B-Tree & B+ Tree

Keduanya adalah search tree seimbang dengan banyak cabang per node. Banyaknya cabang menekan tinggi tree sehingga pencarian dapat melewati lebih sedikit halaman. Pada **B-tree** klasik, entri dapat disimpan di node internal maupun leaf. Pada **B+ tree**, node internal terutama mengarahkan pencarian, sedangkan entri data berada pada leaf. Leaf yang terhubung berurutan memudahkan **range scan**: temukan batas awal, lalu ikuti leaf sampai melewati batas akhir. Nama produk tidak selalu mengikuti pembedaan buku teks; PostgreSQL menyebut indeksnya B-tree dan mendokumentasikan susunan halaman internal dan leaf. [1][2]

## 28. Query Processing

DBMS mengurai SQL, mengenali tabel dan kolom, memilih plan, lalu menjalankan operasi fisik. Contoh operator adalah **scan** untuk membaca baris, **join** untuk menggabungkan data, serta **sort** untuk mengurutkan hasil. Diagram menyederhanakan perjalanan query dari teks ke hasil. [1][3]

```mermaid
flowchart LR
  Q["Query SQL"] --> P["Parse dan kenali objek"]
  P --> O["Optimizer menilai pilihan"]
  O --> L["Execution plan"]
  L --> E["Executor membaca dan mengolah data"]
  E --> R["Hasil"]
```

## 29. Query Execution Plans

**Execution plan** adalah pohon operator yang dipilih untuk menjalankan query, bukan urutan clause SQL yang ditulis pengguna. PostgreSQL menyediakan `EXPLAIN` untuk melihat operator, perkiraan biaya, dan perkiraan jumlah baris. **Estimated cost** bukan waktu milidetik. `EXPLAIN ANALYZE` benar-benar menjalankan statement dan menambahkan data aktual, seperti waktu dan jumlah baris yang diproses. [3]

## 30. Query Optimization

**Query optimizer** membandingkan alternatif berdasarkan perkiraan biaya, misalnya sequential scan vs index scan, urutan join, atau cara menggabungkan tabel. Perkiraan proporsi baris yang lolos filter (**selectivity**) membantu menghitung jumlah baris yang perlu diproses. Statistik yang kurang mewakili data dapat menyebabkan estimasi berbeda jauh dari hasil aktual. Keberadaan indeks tidak memaksa DBMS memakainya. [1][3]

### Contoh Praktis: Bandingkan Plan Pencarian

Dengan tabel latihan pada [[01. Foundations/Computer Science/08. Database Systems/SQL Fundamentals|SQL Fundamentals]], jalankan `EXPLAIN` berikut di PostgreSQL. Bandingkan plan sebelum dan sesudah membuat indeks pada kolom filter. [2][3]

```sql
EXPLAIN SELECT id, total FROM pesanan WHERE pelanggan_id = 7;

CREATE INDEX idx_pesanan_pelanggan ON pesanan (pelanggan_id);

EXPLAIN SELECT id, total FROM pesanan WHERE pelanggan_id = 7;
```

Dengan hanya empat pesanan, sequential scan masih merupakan pilihan yang masuk akal. Untuk tabel besar yang hanya mengembalikan sebagian kecil baris, indeks bisa lebih membantu. Baca plan yang benar-benar dipilih sebelum menyimpulkan dampaknya. [3]

## Inti Materi

- Page dan buffer menentukan bagaimana DBMS mengakses storage.
- Indeks mengurangi pencarian tertentu dengan biaya ruang dan pemeliharaan.
- Optimizer memilih operator berdasarkan estimasi; `EXPLAIN ANALYZE` membandingkannya dengan eksekusi nyata.

## Latihan Mandiri

1. Apa perbedaan page penyimpanan dan baris tabel?
2. Mengapa adanya indeks tidak menjamin lookup selalu lebih cepat daripada sequential scan?
3. Apa manfaat leaf berurutan pada B+ tree untuk rentang nilai?
4. Mana yang diperlukan untuk melihat jumlah baris aktual: `EXPLAIN` atau `EXPLAIN ANALYZE`?
5. Jika estimasi baris sangat berbeda dari yang aktual, bagian mana dari keputusan optimizer yang dapat terpengaruh?

<details>
<summary>Kunci jawaban</summary>

1. Page adalah unit penyimpanan yang dapat berisi beberapa baris atau entri. Baris adalah unit data logis pada tabel.
2. Membaca banyak baris lewat indeks dapat memerlukan lebih banyak akses daripada scan tabel berurutan.
3. Setelah batas awal ditemukan, pencarian dapat bergerak melalui leaf sampai batas akhir.
4. `EXPLAIN ANALYZE`, karena menjalankan statement untuk mengukur hasilnya.
5. Perkiraan biaya scan, urutan join, atau pilihan operator yang bergantung pada banyaknya baris.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/08. Database Systems/index|Database Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/08. Database Systems/SQL Fundamentals|SQL Fundamentals]] — filter dan join yang diterjemahkan menjadi operator.
- [[01. Foundations/Computer Science/08. Database Systems/Transactions and Concurrency|Transactions & Concurrency]] — log, isolasi, dan akses data bersamaan.

## Referensi

1. Carnegie Mellon University, [15-445/645 Intro to Database Systems, Fall 2025](https://15445.courses.cs.cmu.edu/fall2025/schedule.html), materi storage, B+ trees, query execution, dan optimization.
2. PostgreSQL 18 Documentation, [Database Page Layout](https://www.postgresql.org/docs/18/storage-page-layout.html), [Index Types](https://www.postgresql.org/docs/18/indexes-types.html), dan [B-Tree Indexes](https://www.postgresql.org/docs/18/btree.html).
3. PostgreSQL 18 Documentation, [Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html) dan [Planner/Optimizer](https://www.postgresql.org/docs/18/planner-optimizer.html).
4. PostgreSQL 18 Documentation, [Write-Ahead Logging](https://www.postgresql.org/docs/18/wal-intro.html).

Daftar rujukan umum: [[References & Research Sources]].
