---
title: SQL Fundamentals
tags:
  - computer-science
  - databases
  - sql
---

## Gambaran Umum

**SQL** menyatakan data apa yang ingin dibaca atau bagaimana data dan strukturnya harus berubah. Misalnya, untuk laporan toko, SQL dapat menyaring pesanan lunas, mengelompokkan nilainya per pelanggan, dan menyisakan pelanggan yang memenuhi syarat total tertentu. [1][2][3]

## Tujuan Belajar

- Membedakan perintah definisi, manipulasi, query, dan kontrol akses.
- Menulis filter, pengurutan, agregasi, dan join.
- Menjelaskan kegunaan subquery dan view.

## Prasyarat

Pahami tabel dan key dari [[01. Foundations/Computer Science/08. Database Systems/Database Fundamentals|Database Fundamentals]] serta hubungan antartabel dari [[01. Foundations/Computer Science/08. Database Systems/Data Modeling and Design|Data Modeling & Design]]. Contoh menggunakan sintaks yang didukung PostgreSQL.

## 16. What Is SQL?

**Structured Query Language (SQL)** adalah bahasa untuk mengakses dan mengelola data pada sistem relasional. Query SQL umumnya **declarative**: pengguna menyatakan hasil yang dibutuhkan, sementara DBMS memilih strategi eksekusi. Dialek antar-DBMS dapat berbeda pada fungsi, tipe data, dan fitur tambahan. [1][2]

## 17. DDL, DML, DQL & DCL

- **DDL** (_Data Definition Language_) mendefinisikan struktur, misalnya `CREATE TABLE` dan `ALTER TABLE`.
- **DML** (_Data Manipulation Language_) mengubah isi, misalnya `INSERT`, `UPDATE`, dan `DELETE`.
- **DQL** (_Data Query Language_) adalah istilah pengajaran untuk pembacaan, terutama `SELECT`. Sebagian referensi memasukkannya ke DML secara luas.
- **DCL** (_Data Control Language_) mengelola hak, misalnya `GRANT` dan `REVOKE`.

Perintah seperti `COMMIT` dan `ROLLBACK` mengatur transaksi dan sering dikelompokkan sebagai **TCL** (_Transaction Control Language_). Kategori ini membantu membaca tujuan perintah; istilah pengelompokannya dapat berbeda antarreferensi. [1][2][4]

## 18. SELECT, INSERT, UPDATE, DELETE

`SELECT` membaca data, `INSERT` menambahkan baris, `UPDATE` mengubah baris yang memenuhi syarat, dan `DELETE` menghapus baris yang memenuhi syarat. Pada `UPDATE` dan `DELETE` biasa, tidak menyertakan `WHERE` berarti semua baris merupakan target. [1][2]

Contoh berikut menggunakan schema dan data latihan yang dibuat di bagian akhir catatan. Baris `999` dipakai untuk mencoba perubahan, lalu dihapus.

```sql
INSERT INTO pesanan (id, pelanggan_id, status, total)
VALUES (999, 7, 'draf', 25000);

UPDATE pesanan SET total = 30000 WHERE id = 999;
SELECT total FROM pesanan WHERE id = 999;
DELETE FROM pesanan WHERE id = 999;
```

## 19. WHERE & ORDER BY

`WHERE` memilih baris yang memenuhi predikat. `ORDER BY` mengatur urutan hasil; tanpa klausa itu, urutannya tidak dijamin. Jika `total` bisa seri, `ORDER BY total DESC, id ASC` memakai `id` sebagai pemecah seri. Untuk menguji nilai `NULL`, gunakan `IS NULL` atau `IS NOT NULL`. [1][2]

## 20. Aggregate Functions

**Aggregate function** merangkum sekumpulan baris, misalnya `SUM`, `AVG`, `MIN`, `MAX`, dan `COUNT`. `COUNT(*)` menghitung baris, sementara `COUNT(kolom)` menghitung baris yang nilai kolomnya bukan `NULL`. Ini penting saat memakai left join karena sisi yang tidak cocok diisi `NULL`. [3]

## 21. GROUP BY & HAVING

`GROUP BY` mengelompokkan baris menurut nilai yang sama. `WHERE` menyaring baris sebelum agregasi; `HAVING` menyaring hasil kelompok. Diagram menunjukkan urutan logis yang membantu membaca query, bukan urutan fisik yang diwajibkan kepada optimizer. [2][3]

```mermaid
flowchart LR
  F["FROM: ambil sumber data"] --> W["WHERE: saring baris"]
  W --> G["GROUP BY: bentuk kelompok"]
  G --> H["HAVING: saring kelompok"]
  H --> S["SELECT: pilih kolom hasil"]
  S --> O["ORDER BY: urutkan hasil"]
```

## 22. JOINs

`INNER JOIN` menghasilkan pasangan baris yang cocok menurut kondisi join. `LEFT JOIN` mempertahankan setiap baris dari sisi kiri; sisi kanan diisi `NULL` ketika tidak ada pasangan. Untuk menghitung pesanan lunas dan tetap menampilkan pelanggan tanpa pesanan lunas, letakkan syarat `status` di `ON`. Jika syarat itu ditempatkan di `WHERE`, baris kiri tanpa kecocokan akan terbuang. [2][3]

```sql
SELECT p.id, COUNT(o.id) AS jumlah_lunas
FROM pelanggan AS p
LEFT JOIN pesanan AS o
    ON o.pelanggan_id = p.id AND o.status = 'lunas'
GROUP BY p.id
ORDER BY p.id;
```

## 23. Subqueries

**Subquery** adalah query di dalam pernyataan SQL lain. `EXISTS` memeriksa apakah subquery menghasilkan setidaknya satu baris. Contoh ini berkorelasi dengan baris luar karena memakai `p.id`, dan menyatakan kebutuhan “pelanggan yang punya pesanan lunas” tanpa menggandakan baris pelanggan untuk setiap pesanan. [2]

```sql
SELECT p.nama
FROM pelanggan AS p
WHERE EXISTS (
    SELECT 1 FROM pesanan AS o
    WHERE o.pelanggan_id = p.id AND o.status = 'lunas'
)
ORDER BY p.id;
```

## 24. Views

**View** biasa menamai suatu query agar dapat dipakai lagi seperti tabel. `CREATE VIEW pesanan_lunas AS SELECT id, pelanggan_id, total FROM pesanan WHERE status = 'lunas';` memberi antarmuka baca yang terfokus. View biasa mendefinisikan hasil dari data yang mendasarinya; ia berbeda dari materialized view yang menyimpan hasil. [5]

### Contoh Praktis: Ringkas Belanja Pelanggan

Buat contoh berikut di database latihan yang kosong. `total` memakai satuan rupiah dalam bilangan bulat. [1][3]

```sql
CREATE TABLE pelanggan (
    id INTEGER PRIMARY KEY,
    nama VARCHAR(80) NOT NULL
);

CREATE TABLE pesanan (
    id INTEGER PRIMARY KEY,
    pelanggan_id INTEGER NOT NULL REFERENCES pelanggan(id),
    status VARCHAR(12) NOT NULL,
    total INTEGER NOT NULL CHECK (total >= 0)
);

INSERT INTO pelanggan VALUES (7, 'Rina'), (8, 'Bima'), (9, 'Sari');
INSERT INTO pesanan VALUES
    (101, 7, 'lunas', 120000),
    (102, 7, 'batal', 30000),
    (103, 8, 'lunas', 60000),
    (104, 7, 'lunas', 40000);
```

```sql
SELECT pelanggan_id, SUM(total) AS total_lunas
FROM pesanan
WHERE status = 'lunas'
GROUP BY pelanggan_id
HAVING SUM(total) > 100000
ORDER BY total_lunas DESC, pelanggan_id;
```

Hasilnya satu baris: `pelanggan_id = 7`, `total_lunas = 160000`. Pesanan batal tidak ikut dihitung. Query `LEFT JOIN` di atas memberi jumlah `2`, `1`, dan `0` untuk pelanggan `7`, `8`, dan `9`; query `EXISTS` menghasilkan Rina dan Bima.

## Inti Materi

- `WHERE` menyaring baris dan `HAVING` menyaring kelompok.
- Kondisi di `ON` dan `WHERE` dapat menghasilkan perilaku berbeda pada outer join.
- Subquery dapat menyatakan keberadaan; view menamai query untuk dipakai ulang.

## Latihan Mandiri

1. Apa perbedaan `CREATE TABLE` dan `INSERT` terhadap schema?
2. Mengapa `WHERE SUM(total) > 100000` tidak sesuai untuk filter kelompok?
3. Mengapa query left join menghitung `COUNT(o.id)` alih-alih `COUNT(*)`?
4. Dapatkah query `EXISTS` mengembalikan pelanggan yang sama dua kali karena punya dua pesanan, jika tiap pelanggan hanya memiliki satu baris di query luar?
5. Apa beda view biasa dari salinan fisik hasil query?

<details>
<summary>Kunci jawaban</summary>

1. `CREATE TABLE` mendefinisikan struktur. `INSERT` menambahkan isi ke struktur yang ada.
2. `WHERE` berlaku sebelum pengelompokan. Gunakan `HAVING` untuk menyaring nilai agregat per kelompok.
3. `COUNT(o.id)` mengabaikan `NULL` dari baris tanpa pasangan; `COUNT(*)` masih menghitung baris kiri tersebut.
4. Tidak karena `EXISTS` hanya menguji ada atau tidaknya hasil, bukan menggabungkan setiap baris pesanan dengan pelanggan.
5. View biasa menyimpan definisi query, bukan hasil fisiknya.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/08. Database Systems/index|Database Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/08. Database Systems/Data Modeling and Design|Data Modeling & Design]] — key dan constraint.
- [[01. Foundations/Computer Science/08. Database Systems/Database Internals|Database Internals]] — execution plan dan indeks.

## Referensi

1. PostgreSQL 18 Documentation, [Querying a Table](https://www.postgresql.org/docs/18/tutorial-select.html) dan [Data Manipulation](https://www.postgresql.org/docs/18/dml.html).
2. PostgreSQL 18 Documentation, [SELECT](https://www.postgresql.org/docs/18/sql-select.html), [Table Expressions](https://www.postgresql.org/docs/18/queries-table-expressions.html), dan [Subquery Expressions](https://www.postgresql.org/docs/18/functions-subquery.html).
3. PostgreSQL 18 Documentation, [Joins Between Tables](https://www.postgresql.org/docs/18/tutorial-join.html) dan [Aggregate Functions](https://www.postgresql.org/docs/18/tutorial-agg.html).
4. PostgreSQL 18 Documentation, [Data Definition](https://www.postgresql.org/docs/18/ddl.html), [GRANT](https://www.postgresql.org/docs/18/sql-grant.html), dan [Transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html).
5. PostgreSQL 18 Documentation, [Views](https://www.postgresql.org/docs/18/tutorial-views.html), [CREATE VIEW](https://www.postgresql.org/docs/18/sql-createview.html), dan [Materialized Views](https://www.postgresql.org/docs/18/rules-materializedviews.html).

Daftar rujukan umum: [[References & Research Sources]].
