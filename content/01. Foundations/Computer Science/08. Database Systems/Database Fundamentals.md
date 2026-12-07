---
title: Database Fundamentals
tags:
  - computer-science
  - databases
  - dbms
  - relational-model
---

## Gambaran Umum

Aplikasi toko perlu menyimpan pelanggan dan pesanan, menemukan kembali pesanan tertentu, serta menangani akses dari banyak pengguna. **Database** menyimpan data; **Database Management System (DBMS)** menyediakan aturan dan mekanisme untuk mengaksesnya. Pembedaan ini membantu memahami tanggung jawab aplikasi dan tanggung jawab pengelola penyimpanan. [1][2]

## Tujuan Belajar

- Membedakan database, DBMS, dan aplikasi.
- Menelusuri alur permintaan pada DBMS client–server.
- Menjelaskan schema, row, column, dan hubungan dalam model relasional.

## 1. What Is a Database?

**Database** adalah kumpulan data yang ditata untuk tujuan tertentu. Database toko, misalnya, menyimpan fakta tentang pelanggan dan pesanan serta struktur yang memberi arti pada fakta tersebut. Satu aplikasi bisa memakai beberapa database, dan satu database bisa dipakai oleh beberapa aplikasi. [1][2]

## 2. What Is a DBMS?

**DBMS** adalah perangkat lunak yang mengelola database. Ia menyediakan antarmuka untuk membuat struktur data, membaca dan mengubah data, serta menerapkan aturan seperti izin, constraint, dan transaksi sesuai fiturnya. PostgreSQL adalah contoh DBMS; ia menerima perintah SQL dan mengatur cara mengakses data yang diminta. [1][2]

## 3. Database vs DBMS

**Database** adalah data dan strukturnya. **DBMS** adalah mesin yang mengelola keduanya. Sebagai contoh, `toko` dapat menjadi nama sebuah database yang dilayani PostgreSQL. Aplikasi mengirim permintaan ke PostgreSQL, sementara tabel pelanggan dan isinya merupakan bagian dari database `toko`. Istilah “database” dalam percakapan kadang dipakai untuk seluruh sistem, jadi periksa konteksnya. [1]

## 4. Database Architecture

Pada model **client–server**, aplikasi atau alat terminal bertindak sebagai client, dan server DBMS menangani permintaan. Diagram ini mengikuti satu permintaan baca. Storage berada di bawah pengelolaan DBMS; detail seperti cache dan execution plan disederhanakan. [1][2]

```mermaid
flowchart LR
  C["Aplikasi client"] -->|kirim query| S["Server DBMS"]
  S -->|akses data sesuai plan| D["Database dan storage"]
  D --> S
  S -->|hasil atau error| C
```

Pemisahan ini tidak berlaku dengan bentuk yang sama pada semua DBMS. DBMS **embedded** seperti SQLite dapat dijalankan sebagai pustaka dalam proses aplikasi tanpa server terpisah. [3]

## 5. Database Models

**Data model** menjelaskan bagaimana data dan hubungannya direpresentasikan serta diakses. Model **relasional** memakai relasi, model **document** memakai dokumen dengan struktur bersarang, model **key–value** memetakan key ke value, dan model **graph** menekankan node dan hubungan. Pilihan model bergantung pada jenis akses serta aturan hubungan yang dibutuhkan. Lihat [[01. Foundations/Computer Science/08. Database Systems/Database Types and Technologies|Database Types & Technologies]]. [2][4]

## 6. Relational Database Concepts

Pada model relasional, **relation** punya kumpulan atribut dan tuple. Dalam SQL, konsep itu lazim direpresentasikan dengan tabel, kolom, dan baris. **Schema** mendefinisikan struktur, misalnya `pelanggan(id, nama)`, sedangkan isi tabel pada suatu waktu adalah data aktual yang mengikuti struktur itu. **Key** membantu membedakan baris; hubungan antartabel dapat dinyatakan dengan foreign key. [1][2]

SQL tidak otomatis mengembalikan baris dalam urutan tertentu jika query tidak meminta urutan. Tabel SQL juga dapat memiliki baris duplikat jika tidak ada constraint yang mencegahnya; ini berbeda dari relasi matematis yang dipandang sebagai himpunan tuple. [1][2]

### Contoh Praktis: Temukan Pemilik Pesanan

Jika `pelanggan` berisi `(7, "Rina")` dan `pesanan` berisi `(101, 7, "lunas")`, nilai `7` pada kolom pelanggan di pesanan menghubungkan ID `101` dengan Rina. Aplikasi dapat menampilkan nama tanpa menyimpan ulang nama Rina di setiap pesanan. Jika hubungan itu wajib, database dapat menegakkannya dengan foreign key dan kolom `NOT NULL`. [1]

## Inti Materi

- Database menyimpan data; DBMS mengatur cara membacanya dan mengubahnya.
- Schema menyatakan struktur, sementara baris menyimpan keadaan aktual.
- Model data membantu memilih cara merepresentasikan hubungan dan menyediakan operasi yang dibutuhkan.

## Latihan Mandiri

1. Dalam “database `toko` berjalan pada PostgreSQL”, apa yang menjadi database dan apa yang menjadi DBMS?
2. Apa yang dilakukan server DBMS pada arsitektur client–server?
3. Kolom `nama` ditambahkan ke tabel. Apakah itu perubahan schema atau sekadar penambahan isi?
4. Mengapa nilai `pelanggan_id` cukup untuk menemukan nama pemilik pesanan?
5. Apakah hasil query tanpa `ORDER BY` aman dianggap selalu terurut menurut ID?

<details>
<summary>Kunci jawaban</summary>

1. `toko` adalah database; PostgreSQL adalah DBMS.
2. Menerima permintaan, mengakses data menurut aturan sistem, lalu mengembalikan hasil atau error.
3. Perubahan schema karena struktur tabel berubah.
4. ID menunjuk baris pelanggan yang menyimpan nama.
5. Tidak. Nyatakan aturan urutan dengan `ORDER BY` bila hasil perlu terurut.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/08. Database Systems/index|Database Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/08. Database Systems/Data Modeling and Design|Data Modeling & Design]] — entitas, relasi, dan constraint.
- [[01. Foundations/Computer Science/08. Database Systems/SQL Fundamentals|SQL Fundamentals]] — antarmuka query dan perubahan data.

## Referensi

1. PostgreSQL 18 Documentation, [Architectural Fundamentals](https://www.postgresql.org/docs/18/tutorial-arch.html), [Concepts](https://www.postgresql.org/docs/18/tutorial-concepts.html), [Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html), dan [Sorting Rows](https://www.postgresql.org/docs/18/queries-order.html).
2. Carnegie Mellon University, [15-445/645 Intro to Database Systems, Fall 2025](https://15445.courses.cs.cmu.edu/fall2025/schedule.html), materi _Relational Model_ dan SQL.
3. SQLite, [SQLite Is Serverless](https://www.sqlite.org/serverless.html), untuk DBMS embedded tanpa server terpisah.
4. IBM, [What is a NoSQL database?](https://www.ibm.com/think/topics/nosql-databases), untuk kategori model data nonrelasional.

Daftar rujukan umum: [[References & Research Sources]].
