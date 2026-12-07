---
title: Reliability & Scalability
tags:
  - computer-science
  - distributed-systems
  - reliability
  - scalability
---

## Gambaran Umum

Menambah instance bisa membantu layanan menerima lebih banyak trafik, tetapi tidak cukup jika semua instance tetap menunggu dependency yang sama. Teknik reliability dan scalability menangani sisi berbeda: membagi beban, mengurangi pekerjaan berulang, memulihkan layanan setelah gagal, dan membatasi dampak kegagalan yang sedang terjadi. [1][2][3]

## Tujuan Belajar

- Menjelaskan fungsi load balancing, caching, redundancy, dan failover.
- Merancang hubungan timeout, retry, dan idempotency pada satu permintaan.
- Membedakan circuit breaker dari retry dan service discovery dari load balancing.

## Prasyarat

Pahami scaling dari [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Fundamentals|Distributed Systems Fundamentals]] dan partial failure dari [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Challenges|Distributed Systems Challenges]].

## 31. Load Balancing

**Load balancer** memilih backend untuk melayani trafik menurut kebijakan, misalnya round robin atau jumlah request aktif. Sistem juga dapat menghindari backend yang gagal pemeriksaan kesehatan. Kebijakan yang baik bergantung pada biaya pekerjaan: giliran merata tidak menjamin beban merata bila sebagian request jauh lebih berat. Load balancing tidak menambah kapasitas dependency yang dipakai semua backend. [1][2]

## 32. Caching

**Cache** menyimpan salinan hasil agar permintaan berikutnya tidak selalu diteruskan ke sumber. **Cache hit** dapat mengurangi waktu respons dan beban backend. **TTL** membatasi masa berlaku menurut kebijakan cache; ia tidak membuat perubahan sumber langsung terlihat. Invalidation atau revalidation dapat dipakai bila ketepatan versi penting. Pada layanan yang sibuk, banyak entri yang kedaluwarsa bersamaan juga bisa memicu lonjakan ke sumber. [2][4]

### Contoh Praktis: Hitung Beban Setelah Cache

Dari `1.000` permintaan baca, anggap `70%` menjadi cache hit dan setiap miss memerlukan tepat satu permintaan ke origin. Backend menerima `300` permintaan, bukan `1.000`. Angka ini berlaku untuk pola akses tersebut dan belum memasukkan retry atau pengisian cache tambahan. Saat cache dingin atau banyak key kedaluwarsa, proporsi hit dapat berubah. [2][4]

## 33. Redundancy

**Redundancy** menempatkan lebih dari satu komponen untuk fungsi yang sama, misalnya beberapa instance aplikasi atau salinan data. Analisis juga **failure domain**: dua mesin yang berbagi listrik, koneksi, atau database tidak independen terhadap kegagalan pada dependency tersebut. Redundansi perlu ditempatkan sesuai jenis kegagalan yang ingin ditoleransi. [2][7]

## 34. Failover

**Failover** mengalihkan peran atau trafik ketika komponen utama tidak dapat digunakan. Pada aplikasi stateless, alih trafik dapat cukup untuk request baru. Pada database, sistem juga perlu memastikan peran penulis, posisi data replica, dan penanganan primary lama agar dua node tidak bebas menulis secara bertentangan. Pada replikasi asynchronous, perubahan yang belum diterima pengganti bisa tidak tersedia setelah failover. [7]

## 35. Retry & Timeout

**Timeout** membatasi lama menunggu, bukan membuktikan operasi server gagal. **Retry** mencoba lagi ketika kegagalan diperkirakan sementara. Batasi jumlah percobaan sesuai deadline keseluruhan; tambahkan jeda yang meningkat (**backoff**) dan variasi (**jitter**) agar banyak client tidak mencoba lagi bersamaan. Retry pada beberapa lapisan dapat melipatgandakan trafik yang sampai ke dependency. [2][3]

## 36. Idempotency

Operasi **idempotent** memiliki efek yang diminta sama bila dilakukan sekali atau diulang dengan maksud yang sama. Responsnya tidak perlu identik. Saat create tidak idempotent secara alami, server dapat menerima **idempotency key**. Untuk satu key dan permintaan yang sama, server perlu mencatat serta memeriksa hasil dengan cara yang terkoordinasi dengan perubahan data. Key sendiri tidak mencegah dua pemrosesan jika keduanya bisa lolos pemeriksaan secara bersamaan. [3][5]

## 37. Circuit Breaker

**Circuit breaker** mengurangi permintaan ke dependency yang sering gagal. Diagram menyederhanakan tiga keadaan: `closed` mengizinkan trafik, `open` cepat menolak panggilan, dan `half-open` mengizinkan probe terbatas. Hasil probe menentukan apakah trafik normal dapat dibuka lagi. Retry mencoba ulang suatu operasi; breaker memutuskan apakah panggilan selanjutnya layak diteruskan saat ini. [6]

```mermaid
flowchart LR
  C["Closed: teruskan trafik"] -->|ambang kegagalan tercapai| O["Open: gagal cepat"]
  O -->|jeda berakhir| H["Half-open: probe terbatas"]
  H -->|probe berhasil sesuai kebijakan| C
  H -->|probe gagal| O
```

## 38. Service Discovery

**Service discovery** memberi cara menemukan endpoint untuk suatu nama layanan meski instance berubah. Dalam Kubernetes, `Service` menyediakan identitas jaringan yang stabil dan mendefinisikan kumpulan backend; client dapat menemukan alamat layanan melalui DNS cluster. Discovery membantu menemukan tujuan. Load balancing memilih ke mana suatu permintaan dikirim, walaupun satu platform dapat menangani keduanya bersama. [8]

## Inti Materi

- Load balancing membagi trafik, sedangkan caching dapat mengurangi pekerjaan yang mencapai sumber.
- Redundancy menyediakan alternatif; failover mengatur perpindahan ke alternatif itu.
- Retry perlu deadline dan aturan idempotency; circuit breaker menahan panggilan yang berisiko menambah beban saat dependency bermasalah.

## Latihan Mandiri

1. Mengapa round robin belum tentu memberi beban yang sama ke dua backend?
2. Berapa request origin dari `1.000` request jika hit rate `85%` dan tiap miss meminta origin sekali?
3. Dua replica memakai satu pusat data. Kegagalan apa yang masih bisa memengaruhi keduanya?
4. Mengapa retry create setelah timeout sebaiknya memakai identitas operasi yang sama bila API mendukungnya?
5. Apa peran half-open pada circuit breaker?

<details>
<summary>Kunci jawaban</summary>

1. Request dapat berbeda ukuran, durasi, dan resource yang dipakai.
2. `1.000 × 0,15 = 150` request.
3. Gangguan bersama seperti listrik atau jaringan pusat data dapat menghentikan kedua replica.
4. Percobaan pertama mungkin sudah berhasil. Identitas yang sama membantu server mengenali pengulangan.
5. Menguji apakah dependency mulai pulih dengan sejumlah panggilan terbatas sebelum trafik normal kembali.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/09. Distributed Systems/index|Distributed Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/09. Distributed Systems/Communication|Communication]] — pengiriman ulang pesan dan acknowledgement.
- [[01. Foundations/Computer Science/09. Distributed Systems/Data Distribution|Data Distribution]] — replication dan consistency saat giliran penulis berubah.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Transactions|Distributed Transactions]] — retry langkah dan kompensasi.

## Referensi

1. Google, _Site Reliability Engineering_, [Load Balancing in the Datacenter](https://sre.google/sre-book/load-balancing-datacenter/).
2. Google, _Site Reliability Engineering_, [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/), untuk overload, cold cache, dan retry.
3. Amazon Builders’ Library, [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
4. IETF, [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) (2022), untuk contoh freshness, invalidation, dan revalidation.
5. IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) (2022), §9.2.2 untuk idempotent methods.
6. Microsoft Azure Architecture Center, [Circuit Breaker Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker).
7. PostgreSQL 18 Documentation, [Log-Shipping Standby Servers](https://www.postgresql.org/docs/18/warm-standby.html) dan [Failover](https://www.postgresql.org/docs/18/warm-standby-failover.html), untuk contoh replica, promosi, dan penulis lama.
8. Kubernetes Documentation, [Service](https://kubernetes.io/docs/concepts/services-networking/service/).

Daftar rujukan umum: [[References & Research Sources]].
