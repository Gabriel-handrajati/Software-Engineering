---
title: Database Types & Technologies
tags:
  - computer-science
  - databases
  - nosql
  - replication
  - recovery
---

## Gambaran Umum

Tabel relasional cocok untuk banyak aplikasi, tetapi pola seperti lookup key cepat, penelusuran graph, atau akses berdasarkan row key juga dapat cocok dengan model lain. Selain model data, sistem perlu menjawab dua pertanyaan operasional: bagaimana layanan tetap tersedia saat satu node gagal, dan bagaimana data dipulihkan ketika berubah atau hilang. [1][2][6][7]

## Tujuan Belajar

- Membedakan database relasional, document, key–value, graph, dan column-family.
- Memilih model berdasarkan pola akses dan jaminan yang diperlukan.
- Menjelaskan perbedaan replication, backup, dan recovery.

## Prasyarat

Pahami model dan schema dari [[01. Foundations/Computer Science/08. Database Systems/Database Fundamentals|Database Fundamentals]], serta commit dan durabilitas dari [[01. Foundations/Computer Science/08. Database Systems/Transactions and Concurrency|Transactions & Concurrency]].

## 37. SQL vs NoSQL

**SQL** adalah bahasa yang lazim dipakai sistem relasional. **NoSQL** adalah label luas untuk beberapa model nonrelasional; ia tidak mendefinisikan satu aturan konsistensi, schema, atau bahasa query. Sebagian produk NoSQL mendukung validasi schema atau transaksi. Pilih berdasarkan pola akses, relasi, aturan data, serta kebutuhan operasional, bukan labelnya saja. [1][2]

## 38. Document Databases

**Document database** menyimpan record sebagai dokumen yang dapat berisi field, array, dan objek bersarang. Sebagai contoh, produk dapat menyimpan atribut dan variasi yang biasa dibaca bersama dalam satu dokumen. **Embedding** membuat pembacaan gabungan lebih langsung; referensi terpisah dapat lebih sesuai bila data besar, dipakai bersama, atau berubah secara independen. MongoDB mendokumentasikan kedua pola itu. [2]

## 39. Key–Value Databases

**Key–value database** mengambil value berdasarkan key, misalnya `session:42` untuk data sesi. Model ini cocok jika pemanggil sudah tahu key dan tidak sering memerlukan join arbitrer. Beberapa implementasi mendukung tipe value terstruktur atau fitur tambahan; Redis, misalnya, menyediakan tipe seperti string, hash, dan set di balik akses berbasis key. [1][3]

## 40. Graph Databases

**Graph database** merepresentasikan entitas sebagai node dan hubungan sebagai edge atau relationship. Pada model property graph, node dan hubungan dapat membawa properti. Contohnya, pertanyaan tentang pemasok yang terhubung lewat beberapa tingkat hubungan dapat dinyatakan sebagai penelusuran jalur. Neo4j adalah contoh database property graph. [4]

## 41. Column-Family Databases

**Column-family** atau **wide-column database** mengorganisasi data menurut row key dan kelompok kolom. Bigtable, misalnya, mengelompokkan kolom dalam **column family** dan mendukung baris sparse: tidak semua baris harus memiliki nilai untuk setiap kolom. Desain row key penting untuk membentuk akses dan rentang baca, misalnya untuk riwayat kejadian per perangkat. Ini berbeda dari **columnar storage** untuk analitik, yang terutama menjelaskan tata simpan fisik per kolom. [1][5]

## 42. Database Replication

**Replication** menyalin perubahan ke node lain. Pada contoh primary–standby, primary menerima perubahan dan standby menerapkan perubahan yang dikirim. Dalam **asynchronous replication**, primary dapat mengonfirmasi commit sebelum standby menyelesaikan penerapannya, sehingga standby bisa tertinggal. Pada mode **synchronous**, commit menunggu konfirmasi dari standby yang ditentukan sesuai konfigurasi; tahap yang ditunggu tidak selalu berarti perubahan sudah dapat dibaca di sana. Menunggu konfirmasi menambah ketergantungan pada jalur replikasi. [6]

## 43. Database Backup & Recovery

**Backup** menyimpan data atau riwayat yang dapat dipakai untuk pemulihan. **Recovery** memulihkan sistem dari salinan dan log yang dibutuhkan. Replikasi membantu ketersediaan, tetapi penghapusan yang sah secara teknis dapat ikut disalin ke replica. Backup dengan retensi yang sesuai memungkinkan kembali ke keadaan sebelum kesalahan. [6][7]

Diagram membedakan dua jalur. Standby mengejar perubahan terbaru; salinan dan log terarsip menyediakan masukan untuk memulihkan keadaan sebelumnya. [6][7]

```mermaid
flowchart LR
  P["Database primary"] -->|kiriman perubahan| S["Standby"]
  P -->|base backup dan arsip log| B["Cadangan dengan retensi"]
  B -->|restore ke waktu target| R["Database pemulihan"]
```

### Contoh Praktis: Salah Hapus Pukul 10.00

Tim memiliki base backup pukul `08.00` dan arsip log yang berkesinambungan hingga kesalahan terjadi. Pada PostgreSQL, **point-in-time recovery (PITR)** dapat memulihkan base backup lalu menjalankan ulang WAL sampai target sebelum penghapusan, misalnya `09.59` jika waktu itu memang mendahului commit penghapusan. Pulihkan ke lingkungan terpisah untuk memeriksa hasilnya. Perubahan yang terjadi setelah target tidak termasuk dalam snapshot hasil restore. [7]

## Inti Materi

- Pilih model berdasarkan pola akses, hubungan, dan aturan data.
- Replikasi membantu menghadapi kegagalan node, tetapi tidak menyediakan riwayat independen dengan sendirinya.
- Backup berguna bila dapat dipulihkan; PITR membutuhkan base backup dan rangkaian log yang sesuai.

## Latihan Mandiri

1. Model mana yang cocok jika aplikasi selalu mengambil sesi berdasarkan satu ID?
2. Mengapa menyimpan variasi produk di dalam dokumen dapat membantu pembacaan katalog?
3. Apa keuntungan utama graph database saat hubungan perlu diikuti beberapa tingkat?
4. Mengapa standby asynchronous bisa belum melihat commit yang sudah diterima client?
5. Mengapa replica yang sehat belum tentu membantu setelah kesalahan penghapusan ikut direplikasi?

<details>
<summary>Kunci jawaban</summary>

1. Key–value, karena operasi utamanya mencari value dari key yang diketahui.
2. Data yang biasa diminta bersama dapat dibaca dari satu dokumen.
3. Node dan relationship menyediakan model langsung untuk menyatakan serta menelusuri jalur.
4. Konfirmasi ke client tidak menunggu standby menerapkan semua perubahan.
5. Replica menyediakan keadaan yang sudah ikut berubah. Pemulihan memerlukan salinan atau riwayat dari sebelum penghapusan.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/08. Database Systems/index|Database Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/08. Database Systems/Data Modeling and Design|Data Modeling & Design]] — desain schema dan pilihan akses pada model relasional.
- [[01. Foundations/Computer Science/08. Database Systems/Transactions and Concurrency|Transactions & Concurrency]] — visibilitas dan durabilitas commit.
- [[01. Foundations/Computer Science/07. Algorithms & Data Structures/Advanced Data Structures|Advanced Data Structures]] — node, edge, dan model graph.

## Referensi

1. IBM, [What is a NoSQL database?](https://www.ibm.com/think/topics/nosql-databases), untuk klasifikasi model nonrelasional.
2. MongoDB Manual, [Data Modeling in MongoDB](https://www.mongodb.com/docs/manual/data-modeling/), untuk embedding dan referensi.
3. Redis Documentation, [Redis data types](https://redis.io/docs/latest/develop/data-types/).
4. Neo4j Documentation, [Graph database concepts](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/).
5. Google Cloud Documentation, [Bigtable overview](https://docs.cloud.google.com/bigtable/docs/overview), untuk row key, column family, dan baris sparse.
6. PostgreSQL 18 Documentation, [High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/18/high-availability.html) dan [Log-Shipping Standby Servers](https://www.postgresql.org/docs/18/warm-standby.html).
7. PostgreSQL 18 Documentation, [Backup and Restore](https://www.postgresql.org/docs/18/backup.html) dan [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/18/continuous-archiving.html).

Daftar rujukan umum: [[References & Research Sources]].
