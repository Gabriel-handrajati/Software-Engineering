---
title: Transactions & Concurrency
tags:
  - computer-science
  - databases
  - transactions
  - concurrency
---

## Gambaran Umum

Pemindahan dana memiliki dua perubahan yang perlu diperlakukan sebagai satu pekerjaan: mengurangi saldo asal dan menambah saldo tujuan. Jika beberapa transaksi mengakses data pada saat bersamaan, DBMS juga perlu menentukan perubahan mana yang boleh dilihat dan kapan operasi harus menunggu. [1][2][3]

## Tujuan Belajar

- Menjelaskan transaksi, commit, rollback, dan ACID.
- Membandingkan isolation level serta membaca contoh snapshot.
- Membedakan lock, deadlock transaksi, dan MVCC.

## Prasyarat

Pahami perintah perubahan data dari [[01. Foundations/Computer Science/08. Database Systems/SQL Fundamentals|SQL Fundamentals]] dan siklus tunggu dari [[01. Foundations/Computer Science/06. Process and Thread/Deadlocks and Liveness|Deadlocks & Liveness]].

## 31. What Is a Transaction?

**Transaction** adalah unit kerja logis yang dapat mencakup beberapa statement. `BEGIN` memulai blok transaksi, `COMMIT` menyelesaikannya dengan menerima perubahan, dan `ROLLBACK` membatalkan perubahan pada transaksi yang belum di-commit. Pada contoh transfer, aplikasi melakukan kedua pembaruan dan pemeriksaan yang diperlukan dalam satu transaksi. Jika salah satu langkah gagal, transfer tidak boleh tersimpan separuh. [1]

## 32. ACID Properties

- **Atomicity:** perubahan dalam transaksi berlaku sebagai satu kesatuan atau dibatalkan.
- **Consistency:** transaksi yang benar mempertahankan aturan yang ditetapkan, misalnya constraint saldo atau hubungan data. DBMS tidak bisa menegakkan aturan bisnis yang tidak dinyatakan.
- **Isolation:** aturan visibilitas dan interaksi transaksi concurrent bergantung pada isolation level yang dipakai.
- **Durability:** perubahan yang sudah di-commit harus dapat bertahan sesuai jaminan penyimpanan dan konfigurasi sistem. Ini berbeda dari memiliki cadangan terpisah. [1][2][4]

## 33. Transaction Isolation Levels

Standar SQL mendefinisikan beberapa level. **Dirty read** membaca data belum commit; **nonrepeatable read** terjadi bila pembacaan ulang data yang sama mendapat hasil berbeda akibat commit transaksi lain; **phantom read** terjadi bila pembacaan ulang sekumpulan baris yang memenuhi predikat melihat perubahan keanggotaan kelompok. [2]

- **Read Uncommitted:** standar mengizinkan dirty read, tetapi PostgreSQL memperlakukannya seperti Read Committed.
- **Read Committed:** dirty read dicegah. Di PostgreSQL, `SELECT` biasa memperoleh snapshot baru tiap statement, sehingga dua pembacaan dalam satu transaksi dapat berbeda.
- **Repeatable Read:** dirty read dan nonrepeatable read dicegah. PostgreSQL memberikan snapshot yang stabil untuk pembacaan transaksi dan juga mencegah phantom read pada level ini. Perilaku tersebut lebih kuat daripada persyaratan minimum standar untuk phantom.
- **Serializable:** hasil transaksi yang berhasil harus setara dengan suatu urutan serial. DBMS dapat membatalkan transaksi yang tidak dapat dipertahankan; aplikasi dapat perlu mencoba ulang seluruh transaksi. [2]

## 34. Locks & Concurrency Control

**Concurrency control** mencakup cara menjaga interaksi transaksi tetap benar. **Lock** membatasi operasi yang berkonflik. Di PostgreSQL, dua transaksi yang ingin memperbarui baris yang sama dapat saling menunggu. `SELECT ... FOR UPDATE` meminta lock pada baris yang dipilih agar perubahan berkonflik tertahan; pembacaan biasa tetap dapat mengikuti aturan snapshot MVCC. [2][3]

## 35. Deadlocks in Databases

Deadlock terjadi bila transaksi saling menunggu dalam siklus. Contohnya, T1 memegang lock baris A lalu meminta B, sedangkan T2 memegang B lalu meminta A. PostgreSQL dapat mendeteksinya dan membatalkan salah satu transaksi. Mengambil lock dalam urutan yang sama dapat menghindari siklus jenis ini. Jika operasi boleh diulang, penanganan mencoba ulang transaksi dari awal, bukan sekadar statement terakhir yang gagal. [3]

## 36. MVCC (Multi-Version Concurrency Control)

**MVCC** memungkinkan beberapa versi dari suatu baris. Pembacaan memakai **snapshot**, yaitu pandangan tentang versi mana yang terlihat. Dengan demikian, pembaca biasa dapat melihat versi yang sah sambil transaksi lain menyiapkan perubahan. Hal ini tidak menghapus konflik antarpenulis atau kebutuhan isolation level yang tepat. [2][3]

### Contoh Praktis: Baca Saldo Dua Kali

Saldo awal `100`. T1 membaca saldo. T2 mengubahnya ke `80` dan melakukan commit sebelum T1 membaca ulang. Diagram menunjukkan hasil T1 pada **Read Committed** PostgreSQL. [2]

```mermaid
sequenceDiagram
  participant A as Transaksi T1
  participant D as DBMS
  participant B as Transaksi T2
  A->>D: SELECT saldo
  D-->>A: 100 pada snapshot statement pertama
  B->>D: UPDATE saldo menjadi 80
  B->>D: COMMIT
  A->>D: SELECT saldo lagi
  D-->>A: 80 pada snapshot statement berikutnya
```

Pada **Repeatable Read** PostgreSQL, T1 yang hanya membaca akan tetap melihat `100` dalam snapshot yang sama. Pada kedua skenario, T1 tidak membaca perubahan T2 sebelum commit. Perbedaannya terletak pada kapan snapshot diperbarui. [2]

## Inti Materi

- Transaksi memberi batas commit dan rollback untuk satu unit kerja.
- Isolation level menentukan interaksi yang dapat terlihat; aturan per produk tetap perlu diperiksa.
- Lock mengatur konflik, terutama antarpenulis; MVCC membantu pembacaan versi yang sah.

## Latihan Mandiri

1. Mengapa kedua perubahan saldo pada transfer perlu satu transaksi?
2. Apakah membaca `80` setelah commit T2 pada Read Committed termasuk dirty read?
3. Pada Repeatable Read PostgreSQL, versi mana yang dilihat T1 saat pembacaan kedua pada contoh?
4. Bagaimana urutan pengambilan lock yang tetap membantu menghindari deadlock?
5. Apakah MVCC membuat dua penulis bebas memperbarui baris yang sama tanpa konflik?

<details>
<summary>Kunci jawaban</summary>

1. Atomicity memastikan perubahan tidak tersimpan separuh saat langkah lain gagal.
2. Tidak. Nilai `80` baru dibaca setelah commit T2.
3. `100`, karena T1 memakai snapshot yang sama dan tidak mengubah saldo.
4. Jika semua transaksi mengambilnya dalam urutan yang sama, siklus dari urutan terbalik tidak terbentuk.
5. Tidak. Kedua perubahan masih dapat berkonflik dan memerlukan penantian atau penanganan lain.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/08. Database Systems/index|Database Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/08. Database Systems/Database Internals|Database Internals]] — storage, log, dan plan.
- [[01. Foundations/Computer Science/06. Process and Thread/Deadlocks and Liveness|Deadlocks & Liveness]] — graph siklus tunggu dan pemulihan.

## Referensi

1. PostgreSQL 18 Documentation, [Transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html).
2. PostgreSQL 18 Documentation, [Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html).
3. PostgreSQL 18 Documentation, [Concurrency Control: Introduction](https://www.postgresql.org/docs/18/mvcc-intro.html) dan [Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html).
4. PostgreSQL 18 Documentation, [Write-Ahead Logging](https://www.postgresql.org/docs/18/wal-intro.html), untuk durabilitas melalui log.

Daftar rujukan umum: [[References & Research Sources]].
