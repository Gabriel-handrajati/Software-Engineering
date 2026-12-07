---
title: Data Distribution
tags:
  - computer-science
  - distributed-systems
  - replication
  - sharding
  - consistency
---

## Gambaran Umum

Data dapat disalin agar tetap tersedia saat node gagal, atau dibagi agar tidak semua pekerjaan jatuh pada satu node. Kedua teknik bisa dipakai bersama. Ketika salinan tidak langsung menerima semua pembaruan, sistem perlu menentukan versi apa yang boleh dibaca dan kapan sebuah operasi dinyatakan berhasil. [1][2][4]

## Tujuan Belajar

- Membedakan replication, partitioning, dan sharding.
- Menjelaskan linearizability, eventual consistency, dan trade-off saat partisi jaringan.
- Menghitung persinggungan quorum dan menyebutkan asumsi yang dibutuhkannya.

## Prasyarat

Pahami network partition dan partial failure dari [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Challenges|Distributed Systems Challenges]], serta replication dasar dari [[01. Foundations/Computer Science/08. Database Systems/Database Types and Technologies|Database Types & Technologies]].

## 19. Data Replication

**Replication** menyimpan beberapa salinan atas bagian data yang sama. Replikasi dapat mendukung failover, yaitu memakai node pengganti ketika node utama gagal, atau melayani sebagian pembacaan dari salinan lain. Pada replikasi asynchronous, replica bisa tertinggal setelah primary mengakui penulisan. Replikasi synchronous menunggu konfirmasi sesuai aturan sistem; tahap konfirmasi tidak selalu sama dengan pembaruan siap dibaca di replica. [1]

## 20. Data Partitioning

**Data partitioning** membagi dataset menjadi bagian. **Horizontal partitioning** membagi baris, misalnya pelanggan ID `1–999` dan `1000–1999`. **Vertical partitioning** membagi kolom yang diakses dengan pola berbeda, sambil mempertahankan key yang memungkinkan hubungannya dirangkai kembali. Partitioning adalah pembagian logis dan tidak selalu berarti bagian-bagiannya berada di mesin berbeda. [2][3]

Data partitioning berbeda dari **network partition**. Yang pertama adalah keputusan desain; yang kedua adalah kondisi komunikasi terputus.

## 21. Sharding

**Sharding** dalam catatan ini berarti membagi data secara horizontal dan menempatkan bagian-bagiannya di beberapa node. **Shard key** menentukan lokasi data. Pembagian berdasarkan rentang bisa memudahkan query rentang, sementara hashing bisa menyebarkan key dengan lebih rata jika distribusinya sesuai. Shard key yang membuat sebagian besar operasi menuju satu shard dapat menghasilkan **hotspot**, yaitu penumpukan beban pada bagian tertentu. [2][4]

Diagram menunjukkan satu skema sederhana. Routing memilih shard berdasarkan key, lalu tiap shard dapat memiliki salinannya sendiri. Replikasi satu shard tidak membuatnya menyimpan data shard lain. [1][2]

```mermaid
flowchart LR
  C["Permintaan dengan key"] --> R["Routing berdasarkan shard key"]
  R --> A["Shard A: kelompok key pertama"]
  R --> B["Shard B: kelompok key kedua"]
  A --> AR["Replica data shard A"]
  B --> BR["Replica data shard B"]
```

## 22. Data Consistency

**Consistency model** menyatakan hasil apa yang boleh diamati client ketika data dibaca dan ditulis. Misalnya, setelah menulis status pesanan, apakah pembacaan dari node lain wajib langsung melihat status baru? Pertanyaan tersebut berbeda dari **consistency** pada ACID yang membahas pemeliharaan aturan data. Sebuah sistem perlu menyebut operasi dan lingkup yang diberi jaminan, misalnya pembacaan dan penulisan satu key. [4][5][6]

## 23. Strong vs Eventual Consistency

Di sini **strong consistency** merujuk pada **linearizability**: operasi tampak berlaku pada satu titik antara mulai dan selesai, dan urutannya menghormati urutan waktu yang tidak tumpang tindih. Jika sebuah write selesai sebelum read dimulai, read tidak boleh kembali ke versi yang lebih lama dari write itu. Ini tidak berarti semua salinan fisik selalu berubah pada saat yang sama. [5][6]

**Eventual consistency** mengizinkan pembacaan sementara berbeda. Jika tidak ada pembaruan baru dan sistem dapat menyebarkan serta menyelesaikan pembaruan sesuai asumsi protokol, replica pada akhirnya mencapai keadaan yang konsisten. Definisi ini tidak menentukan batas waktu tetap atau menjamin sebuah client langsung membaca tulisannya sendiri. [4][7]

## 24. CAP Theorem

Dalam model CAP untuk operasi baca dan tulis, **C** adalah konsistensi atomik atau linearizability. **A** berarti setiap permintaan yang diterima node yang tidak gagal pada akhirnya harus mendapat respons sesuai operasi. **P** menyatakan sistem perlu menghadapi partisi komunikasi. Selama partisi dapat membuat node tidak saling berkomunikasi, sistem tidak dapat sekaligus menjamin linearizability dan availability untuk setiap operasi dalam model tersebut. [5]

Contoh: bila kedua sisi partisi tidak tahu apakah sisi lain telah menerima tulisan baru, melayani setiap read dari salinan lokal dapat mengembalikan nilai lama. Menahan atau menolak operasi pada sebagian node dapat mempertahankan jaminan konsistensi, dengan mengorbankan availability untuk operasi itu. CAP membahas trade-off saat partisi, bukan aturan bahwa sistem hanya boleh memilih dua sifat pada setiap keadaan. [5][6]

## 25. Quorum

**Quorum** adalah sekumpulan peserta yang cukup untuk menyelesaikan operasi menurut protokol. Pada model dengan `N` replica tetap untuk satu key, `W` adalah jumlah replica yang perlu mengakui write dan `R` jumlah replica yang dilibatkan pada read. Jika `R + W > N`, setiap himpunan baca dan tulis itu beririsan. Hasil ini mengasumsikan keduanya dipilih dari kumpulan replica yang sama. [4]

### Contoh Praktis: Tiga Replica untuk Satu Key

Ada replica A, B, dan C dengan `N = 3`, `W = 2`, dan `R = 2`. Write pada A dan B serta read dari B dan C beririsan di B. Irisan itu memberi kesempatan read melihat versi yang sudah diakui, tetapi bukan jaminan linearizability dengan sendirinya. Protokol masih perlu aturan untuk memilih versi, menangani write concurrent, dan menjaga asumsi keanggotaan. Jika `R = 1`, read yang hanya menghubungi C bisa tidak beririsan dengan write pada A dan B. [4][6]

## Inti Materi

- Partitioning membagi data; replication membuat salinan. Shard dapat direplikasi.
- Consistency menentukan hasil yang boleh dilihat client, bukan sekadar keadaan fisik setiap replica.
- CAP membatasi kombinasi jaminan saat terjadi partisi jaringan.
- Irisan quorum berguna, tetapi aturan versi dan keanggotaan tetap menentukan jaminan protokol.

## Latihan Mandiri

1. Dataset dibagi menjadi dua shard, masing-masing punya dua salinan. Apakah setiap node harus berisi seluruh dataset?
2. Mengapa shard key yang sangat populer dapat membuat penambahan node tidak banyak membantu beban itu?
3. Read dimulai setelah write selesai dan mengembalikan versi yang lebih lama, tanpa write lain. Apakah ini sesuai dengan linearizability?
4. Jika semua node tetap menjawab read dari salinan lokal selama partisi, apa risiko jika write sudah diterima di sisi lain?
5. Untuk `N = 5` dan `W = 3`, berapa `R` minimum agar read quorum selalu beririsan dengan write quorum?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Salinan suatu shard menyimpan data shard itu, bukan semua shard.
2. Banyak operasi tetap dirutekan ke shard yang sama, sehingga beban tidak terbagi merata.
3. Tidak. Urutan waktu dari operasi yang sudah selesai harus dihormati.
4. Sebagian read dapat melihat versi lama dan tidak memenuhi jaminan konsistensi kuat.
5. `R = 3`, karena `3 + 3 > 5`, sedangkan `2 + 3 = 5` belum menjamin irisan.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/09. Distributed Systems/index|Distributed Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Challenges|Distributed Systems Challenges]] — kegagalan komunikasi dan batas timeout.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Coordination|Distributed Coordination]] — quorum untuk pemilihan dan konsensus.
- [[01. Foundations/Computer Science/08. Database Systems/Transactions and Concurrency|Transactions & Concurrency]] — ACID, transaksi, dan isolasi.

## Referensi

1. PostgreSQL 18 Documentation, [High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/18/high-availability.html) dan [Log-Shipping Standby Servers](https://www.postgresql.org/docs/18/warm-standby.html).
2. MongoDB Manual, [Sharding](https://www.mongodb.com/docs/manual/sharding/), untuk shard key, partisi horizontal, dan replica pada shard.
3. Microsoft Azure Well-Architected Framework, [Data partitioning recommendations for reliability](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/partition-data), untuk horizontal dan vertical partitioning.
4. Giuseppe DeCandia dkk., [Dynamo: Amazon’s Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf), ACM SOSP, 2007, untuk partitioning dan operasi quorum-like. Implementasi Dynamo juga mendiskusikan _sloppy quorum_, yang berbeda dari asumsi kumpulan replica tetap pada contoh.
5. Seth Gilbert dan Nancy Lynch, [Brewer’s Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf), _ACM SIGACT News_, 33(2), 2002.
6. Jepsen, [Linearizability](https://jepsen.io/consistency/models/linearizable), untuk batas waktu dan urutan operasi.
7. Werner Vogels, [Eventually Consistent](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html), 2008, untuk eventual consistency dan model lain dari sudut client.

Daftar rujukan umum: [[References & Research Sources]].
