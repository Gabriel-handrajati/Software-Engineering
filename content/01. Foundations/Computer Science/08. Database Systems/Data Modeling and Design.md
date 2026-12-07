---
title: Data Modeling & Design
tags:
  - computer-science
  - databases
  - data-modeling
  - normalization
---

## Gambaran Umum

Sebelum menulis query, tentukan fakta apa yang perlu disimpan dan aturan apa yang harus tetap benar. **Data modeling** menerjemahkan kebutuhan itu menjadi entitas, atribut, dan hubungan. Desain relasional kemudian mengubahnya menjadi tabel, key, serta constraint yang dapat diperiksa DBMS. [1][2][3]

## Tujuan Belajar

- Membaca hubungan dan kardinalitas pada ERD.
- Memilih primary key, foreign key, dan constraint sesuai aturan bisnis.
- Menelusuri contoh 1NF, 2NF, dan 3NF serta memahami biaya denormalisasi.

## Prasyarat

Pahami tabel, baris, kolom, dan schema dari [[01. Foundations/Computer Science/08. Database Systems/Database Fundamentals|Database Fundamentals]].

## 7. What Is Data Modeling?

**Data modeling** adalah proses menentukan apa yang direpresentasikan, bagaimana fakta terhubung, dan aturan apa yang berlaku. Model konseptual menyatakan kebutuhan seperti “setiap pesanan punya pelanggan.” Model logis merumuskan tabel dan key; rancangan fisik mempertimbangkan implementasi seperti pilihan indeks. [1][2]

## 8. Entities & Attributes

**Entity** adalah hal yang informasinya perlu dikelola, misalnya pelanggan atau pesanan. **Attribute** adalah sifat yang dicatat, misalnya `nama` pelanggan atau `status` pesanan. Satu pelanggan konkret adalah instans entitas. Atribut status perlu memiliki arti dan himpunan nilai yang disepakati oleh aplikasi. [1][2]

## 9. Relationships

**Relationship** menghubungkan instans entitas. **Cardinality** menyatakan jumlah yang dapat terlibat. Satu pelanggan dapat memiliki banyak pesanan (one-to-many). Pesanan dapat mencakup banyak produk dan produk dapat muncul di banyak pesanan (many-to-many). Dalam model relasional, hubungan terakhir dapat direpresentasikan lewat tabel perantara `item_pesanan`. [1][3]

## 10. Entity Relationship Diagram (ERD)

**ERD** memvisualisasikan entitas dan hubungan. Diagram ini menyatakan bahwa setiap pesanan punya tepat satu pelanggan, tetapi pelanggan dapat belum punya pesanan. Setiap item merujuk satu pesanan dan satu produk. Pesanan draf pada model contoh boleh belum memiliki item. [1]

```mermaid
erDiagram
  PELANGGAN ||--o{ PESANAN : membuat
  PESANAN ||--o{ ITEM_PESANAN : memuat
  PRODUK ||--o{ ITEM_PESANAN : dirujuk
```

Ketentuan “pesanan lunas harus memiliki item” tidak tersirat oleh foreign key saja. Itu aturan tambahan yang perlu diperiksa pada saat perubahan status.

## 11. Primary Keys

**Primary key** mengidentifikasi setiap baris secara unik dan tidak boleh `NULL`. Key bisa terdiri dari satu kolom (`pesanan_id`) atau beberapa kolom. Pasangan `(pesanan_id, produk_id)` dapat menjadi key `item_pesanan` jika satu produk hanya dicatat sekali per pesanan dengan kolom jumlah. Jika produk boleh muncul pada beberapa baris yang berbeda, key perlu membedakan baris tersebut. [3]

## 12. Foreign Keys

**Foreign key** merujuk kolom key pada tabel yang dituju. Misalnya, `pesanan.pelanggan_id` merujuk `pelanggan.id`. Foreign key memastikan nilai non-null yang dirujuk ada, dengan detail bergantung pada aturan constraint. Gunakan `NOT NULL` bila hubungan wajib; pilih kebijakan yang sesuai untuk penghapusan baris induk, misalnya menolak penghapusan saat masih dirujuk. [3]

## 13. Constraints

**Constraint** menyatakan aturan yang diperiksa DBMS. `NOT NULL` mewajibkan nilai, `UNIQUE` membatasi duplikasi menurut aturan DBMS, dan `CHECK` dapat membatasi `jumlah > 0`. Dalam SQL, `CHECK (jumlah > 0)` sendiri tidak menggantikan `NOT NULL`: ekspresi dengan `NULL` dapat bernilai unknown. Jika jumlah wajib, gunakan keduanya. [3]

## 14. Database Normalization (1NF, 2NF, 3NF)

**Normalization** menyusun tabel agar fakta yang sama tidak berulang tanpa kebutuhan. **Functional dependency** `X → Y` berarti nilai `X` menentukan nilai `Y`. Pertimbangkan tabel `KRS(mahasiswa_id, kuliah_id, nama_mahasiswa, dosen_id, nama_dosen, nilai)` dengan key `(mahasiswa_id, kuliah_id)`. Asumsikan satu mata kuliah dalam data contoh punya satu dosen dan nilai ditentukan oleh pasangan mahasiswa serta mata kuliah. [2][4]

1. **1NF:** setiap kolom menyimpan satu nilai sesuai domain yang dipilih. Jika satu baris sebelumnya menampung daftar mata kuliah, ubah menjadi satu baris per pasangan.
2. **2NF:** atribut non-key tidak bergantung hanya pada sebagian candidate key. Pada contoh, pindahkan `nama_mahasiswa` ke `Mahasiswa` dan identitas dosen ke `Kuliah`. Simpan `nilai` pada `KRS`.
3. **3NF:** pada contoh, `kuliah_id → dosen_id → nama_dosen` membuat nama dosen ditentukan tidak langsung oleh key `Kuliah`. Simpan `nama_dosen` di `Dosen` dan pertahankan `dosen_id` sebagai rujukan di `Kuliah`. [2][4]

## 15. Denormalization

**Denormalization** sengaja menyimpan hasil turunan atau duplikasi untuk kebutuhan tertentu. Misalnya, laporan sering memakai total pesanan: menyimpan nilai hasil perhitungan dapat mengurangi pekerjaan baca, tetapi perubahan item perlu menjaga total tetap sesuai. Itu berbeda dari menyimpan harga saat transaksi sebagai fakta historis, yang memang dapat berbeda dari harga produk saat ini. [4]

### Contoh Praktis: Uji Dampak Perubahan Nama

Dalam tabel KRS awal, mengubah nama seorang dosen perlu memperbarui semua baris yang memuat namanya. Setelah pemisahan, nama dosen berasal dari satu baris `Dosen`, dan `Kuliah` merujuk kepadanya. Perubahan dilakukan di satu tempat; laporan perlu menggabungkan data lewat ID. [2][4]

## Inti Materi

- Kebutuhan bisnis menentukan kardinalitas, key, dan constraint.
- Normalisasi memakai dependensi untuk menentukan fakta mana yang perlu disimpan terpisah.
- Denormalisasi dapat mengurangi biaya baca, dengan tambahan kewajiban menjaga salinan atau hasil turunan.

## Latihan Mandiri

1. Bagaimana merepresentasikan hubungan many-to-many antara pesanan dan produk?
2. Bagaimana memastikan `jumlah` wajib dan lebih dari nol?
3. Mengapa `nama_mahasiswa` tidak cocok disimpan pada setiap baris `KRS`?
4. Jika nama dosen berubah, tabel mana yang diubah setelah normalisasi?
5. Apa risiko menyimpan total pesanan sekaligus baris item?

<details>
<summary>Kunci jawaban</summary>

1. Gunakan `item_pesanan` dengan foreign key ke kedua tabel.
2. Gunakan `NOT NULL` dan `CHECK (jumlah > 0)`.
3. Nama tergantung pada `mahasiswa_id` saja dan akan berulang di banyak mata kuliah.
4. `Dosen`, sehingga baris `Kuliah` cukup mempertahankan `dosen_id`.
5. Total bisa berbeda dari hasil penjumlahan item jika perubahan tidak terkoordinasi.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/08. Database Systems/index|Database Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/08. Database Systems/SQL Fundamentals|SQL Fundamentals]] — membuat constraint dan menggabungkan tabel.
- [[01. Foundations/Computer Science/08. Database Systems/Transactions and Concurrency|Transactions & Concurrency]] — menjaga perubahan data terkait tetap konsisten.

## Referensi

1. IBM, [What is an entity relationship diagram?](https://www.ibm.com/think/topics/entity-relationship-diagram), untuk entitas, atribut, dan kardinalitas.
2. Carnegie Mellon University, [15-445/645 Intro to Database Systems, Fall 2025](https://15445.courses.cs.cmu.edu/fall2025/schedule.html), materi model relasional.
3. PostgreSQL 18 Documentation, [Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html).
4. IBM, [What is database normalization?](https://www.ibm.com/think/topics/database-normalization), untuk dependensi, normal forms, dan denormalisasi.

Daftar rujukan umum: [[References & Research Sources]].
