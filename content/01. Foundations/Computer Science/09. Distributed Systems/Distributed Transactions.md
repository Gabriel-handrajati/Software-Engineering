---
title: Distributed Transactions
tags:
  - computer-science
  - distributed-systems
  - transactions
  - saga
---

## Gambaran Umum

Pembuatan pesanan dapat melibatkan layanan pesanan, stok, dan pembayaran yang menyimpan data masing-masing. Jika pembayaran gagal setelah stok dipesan, sistem perlu menentukan apa yang dibatalkan dan status apa yang dilihat pengguna. **Two-phase commit (2PC)** mengoordinasikan satu keputusan commit atau abort. **Saga** membagi pekerjaan menjadi transaksi lokal dan menyediakan kompensasi bisnis jika rangkaian tidak dapat diteruskan. [1][2][3]

## Tujuan Belajar

- Menjelaskan masalah koordinasi perubahan di beberapa penyimpanan.
- Menelusuri prepare dan keputusan 2PC serta menjelaskan kapan peserta bisa tertahan.
- Merancang hasil antara, kompensasi, dan penyelarasan ulang pada saga.

## Prasyarat

Pahami commit dan rollback dari [[01. Foundations/Computer Science/08. Database Systems/Transactions and Concurrency|Transactions & Concurrency]], serta retry, idempotency, dan pengiriman ulang dari [[01. Foundations/Computer Science/09. Distributed Systems/Reliability and Scalability|Reliability & Scalability]] dan [[01. Foundations/Computer Science/09. Distributed Systems/Communication|Communication]].

## 39. Distributed Transactions

**Distributed transaction** adalah unit kerja yang melibatkan lebih dari satu sistem yang mengelola perubahan sendiri. Contohnya, dua database perlu menyimpan bagian berbeda dari satu kejadian bisnis. Atomicity pada satu database tidak otomatis membuat commit di database lain ikut berhasil. Desain perlu memilih apakah para peserta harus mencapai satu keputusan commit global atau proses bisnis boleh bergerak melalui keadaan antara dengan pemulihan eksplisit. [1][2][3]

## 40. Two-Phase Commit (2PC)

**Two-phase commit** memakai coordinator dan sejumlah participant. Kedua fasenya adalah: [1][4]

1. **Prepare:** coordinator meminta participant memeriksa dan menyiapkan perubahan. Participant yang menjawab `yes` sudah menyimpan keadaan yang diperlukan untuk menyelesaikan commit atau abort nanti. Perubahan tersebut belum menjadi commit final.
2. **Decision:** coordinator memilih commit jika semua participant telah menyatakan siap; jika prepare gagal atau syarat commit tidak terpenuhi, ia dapat memilih abort. Coordinator menyimpan keputusan secara durabel dan menyampaikannya agar participant menerapkan keputusan yang sama, termasuk setelah pemulihan.

Jika participant sudah menjawab `yes` tetapi belum mengetahui keputusan dan coordinator tidak dapat dihubungi, participant dapat tertahan. Ia tidak boleh menyimpulkan abort hanya dari timeout karena keputusan commit mungkin sudah dicatat atau diterima peserta lain. Pada PostgreSQL, prepared transaction dapat menahan lock sampai diselesaikan; `PREPARE TRANSACTION` menyediakan bagian participant, sedangkan koordinasi global dikelola oleh transaction manager. 2PC membahas atomic commit, bukan dengan sendirinya aturan isolasi untuk operasi global. [1][4]

## 41. Saga Pattern

**Saga** menjalankan transaksi lokal dalam beberapa langkah. Langkah yang sudah commit dapat terlihat sebelum seluruh proses selesai. Jika langkah berikutnya gagal dan proses harus dibatalkan, **compensating transaction** memberi efek bisnis yang mengimbangi langkah sebelumnya. Misalnya, melepas reservasi stok adalah operasi baru, bukan rollback yang menghapus fakta bahwa stok pernah dipesan. [2][3]

Pada **orchestration**, coordinator menentukan langkah berikutnya dan mengirim perintah. Pada **choreography**, layanan bereaksi terhadap event dari layanan lain. Keduanya tetap memerlukan state yang dapat dilacak, serta aturan untuk retry, duplikasi pesan, dan kegagalan kompensasi. [3]

### Contoh Praktis: Pesanan Dibatalkan Setelah Pembayaran Ditolak

Alur berikut memakai orchestrator. Pesanan dimulai dengan status `pending`. Pembayaran secara pasti ditolak, sehingga reservasi dilepas sebelum status diubah menjadi `dibatalkan`. Jika pembayaran hanya timeout, penolakan belum diketahui dan status perlu diperiksa sebelum memutuskan kompensasi. [3][5]

```mermaid
sequenceDiagram
  participant O as Orchestrator
  participant P as Layanan pesanan
  participant S as Layanan stok
  participant B as Layanan pembayaran
  O->>P: Buat pesanan pending
  O->>S: Reservasi stok
  S-->>O: Reservasi berhasil
  O->>B: Minta pembayaran
  B-->>O: Pembayaran ditolak
  O->>S: Kompensasi dengan melepas reservasi
  S-->>O: Reservasi dilepas
  O->>P: Tandai pesanan dibatalkan
```

## 42. Eventual Consistency in Transactions

Dalam workflow yang terkoordinasi secara asynchronous, tampilan dari layanan lain mungkin belum mengejar perubahan terakhir. Sebagai contoh, layanan stok sudah mencatat reservasi saat layanan pesanan masih menampilkan `pending`. **Eventual consistency** berarti tampilan yang merepresentasikan fakta terkait dapat menyelaraskan hasil jika pesan berhasil diproses, gangguan berhenti, dan tidak ada pembaruan baru yang terus mengubah target. Ini tidak menjanjikan bahwa semua perubahan terlihat serentak. State `pending`, `berhasil`, atau `dibatalkan` membantu aplikasi menjelaskan kondisi sementara tersebut. [3][6]

Salah satu cara mencegah celah antara perubahan lokal dan niat mengirim event ialah **transactional outbox**: simpan perubahan bisnis dan record event dalam transaksi lokal yang sama, lalu teruskan record event lewat proses terpisah. Relay masih dapat mengirim ulang, sehingga consumer tetap perlu menangani duplikasi. Jika langkah atau kompensasi terus gagal, workflow membutuhkan **rekonsiliasi**: membandingkan catatan yang semestinya sesuai lalu menuntaskan selisihnya. [3][5]

## Inti Materi

- 2PC mengikat peserta pada satu keputusan commit atau abort, tetapi dapat menahan peserta yang sudah prepare saat keputusan belum diketahui.
- Saga mengelola beberapa commit lokal dan memakai kompensasi bisnis, sehingga keadaan antara bisa terlihat.
- Outbox membantu penerbitan event yang dapat dipulihkan; idempotency dan rekonsiliasi tetap diperlukan bila ada duplikasi atau langkah yang gagal.

## Latihan Mandiri

1. Mengapa dua commit lokal yang dieksekusi berurutan tidak otomatis menjamin satu commit global?
2. Participant 2PC sudah menjawab `yes`, lalu coordinator tidak dapat dijangkau. Mengapa timeout belum cukup untuk memutuskan abort?
3. Pada contoh saga, mengapa melepas stok bukan rollback database terhadap reservasi yang sudah di-commit?
4. Pesan pembayaran timeout. Mengapa langsung menandai pesanan gagal bisa keliru?
5. Apa celah yang dikurangi transactional outbox, dan mengapa ia tidak menjamin consumer menerima pesan tepat sekali?

<details>
<summary>Kunci jawaban</summary>

1. Commit pertama dapat bertahan walaupun commit kedua gagal. Keduanya membutuhkan koordinasi atau penanganan workflow.
2. Coordinator mungkin sudah menyimpan keputusan commit atau mengirimkannya ke participant lain.
3. Pelepasan adalah transaksi baru dengan efek bisnis yang mengimbangi reservasi sebelumnya.
4. Pembayaran mungkin berhasil dan balasannya saja yang hilang. Status aktual perlu diperiksa.
5. Outbox mengikat perubahan lokal dan record event dalam satu transaksi. Relay dapat mengirim ulang jika tidak tahu apakah pengiriman sebelumnya berhasil.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/09. Distributed Systems/index|Distributed Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/09. Distributed Systems/Data Distribution|Data Distribution]] — model consistency dari sudut client.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Coordination|Distributed Coordination]] — leader dan consensus, yang berbeda dari memilih commit atau abort.
- [[01. Foundations/Computer Science/08. Database Systems/Transactions and Concurrency|Transactions & Concurrency]] — transaksi lokal dan isolation level.

## Referensi

1. PostgreSQL 18 Documentation, [Two-Phase Transactions](https://www.postgresql.org/docs/18/two-phase.html) dan [PREPARE TRANSACTION](https://www.postgresql.org/docs/18/sql-prepare-transaction.html).
2. Hector Garcia-Molina dan Kenneth Salem, [Sagas](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf), ACM SIGMOD, 1987.
3. AWS Prescriptive Guidance, [Saga orchestration pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html) dan [Saga choreography pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-choreography.html).
4. Jim Gray dan Leslie Lamport, [Consensus on Transaction Commit](https://arxiv.org/abs/cs/0408036), _ACM Transactions on Database Systems_, 31(1), 2006, untuk 2PC dan peserta yang tertahan.
5. AWS Prescriptive Guidance, [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html); Amazon Builders’ Library, [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
6. Werner Vogels, [Eventually Consistent](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html), 2008.

Daftar rujukan umum: [[References & Research Sources]].
