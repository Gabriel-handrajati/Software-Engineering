---
title: DNS, Domain & Hosting
tags:
  - computer-science
  - networking
  - dns
  - web-hosting
---

## Gambaran Umum

Saat pengguna membuka `https://www.example.com/produk`, DNS membantu browser menemukan alamat yang dapat dihubungi. Registrasi memberi pengelola hak untuk memakai nama domain sesuai ketentuan pendaftaran, sedangkan hosting menyediakan tempat untuk menjalankan layanan. Ketiganya bekerja bersama, tetapi perubahan pada salah satunya tidak otomatis mengubah dua lainnya. [1][2][7][8]

## Tujuan Belajar

- Menelusuri resolusi nama dari klien melalui resolver hingga server authoritative.
- Memilih record DNS yang sesuai dan memperkirakan dampak TTL saat perubahan.
- Menjelaskan apa yang dilindungi oleh DoH dan DoT.
- Membedakan registrasi domain, layanan DNS, hosting, dan pemrosesan permintaan web.

## Prasyarat

Kenali fungsi alamat IPv4 dan IPv6 serta perbedaan DNS, TCP, TLS, dan HTTP. Untuk konteks diagnosis, lihat [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]].

## 81. DNS (Domain Name System)

**Domain Name System (DNS)** adalah sistem penamaan terdistribusi yang menyimpan data terkait nama domain. DNS dapat memberikan alamat IP untuk situs web, menunjukkan server yang menerima email, atau menyimpan data teks untuk verifikasi layanan. Jawaban bergantung pada **record type** yang diminta; satu nama bisa punya beberapa jenis record. [1][2]

DNS tidak memproses URL secara utuh. Dalam `https://www.example.com/produk`, yang ditanyakan untuk resolusi alamat adalah nama `www.example.com`. Skema `https` dan path `/produk` dipakai pada tahap koneksi dan permintaan web. [1][8]

## 82. Domain Names & FQDN

Nama DNS terdiri dari **label** yang dipisahkan titik. Dalam `www.example.com.`, label `com` berada paling dekat dengan root, diikuti `example` dan `www`. Titik terakhir menandai label root yang kosong. **Fully Qualified Domain Name (FQDN)** menyatakan nama lengkap hingga root. Dalam penggunaan sehari-hari, titik akhir sering dihilangkan ketika nama tetap dimaksudkan sebagai nama lengkap. [1]

Nama relatif seperti `www` dapat dilengkapi dengan **search suffix** oleh resolver lokal, bergantung pada konfigurasi. Karena itu, hasil pencarian `www` di dua jaringan bisa berbeda. [1]

## 83. DNS Hierarchy (Root, TLD, Authoritative)

**Zone** adalah bagian dari hierarki DNS yang dikelola sebagai satu unit. Dengan **delegation**, zone induk menunjuk nameserver yang berwenang untuk zone anak. Contoh alur untuk `www.example.com.`: [1][2]

1. **Root** memberi _referral_ atau petunjuk menuju nameserver untuk `.com`.
2. **Top-Level Domain (TLD)** `.com` memberi petunjuk menuju nameserver untuk zone `example.com.`.
3. **Authoritative nameserver** untuk `example.com.` menjawab berdasarkan data zone yang dilayaninya, misalnya record alamat bagi `www.example.com.`.

Root dan TLD memberikan petunjuk ke bagian hierarki berikutnya dalam contoh ini; keduanya tidak perlu menyimpan alamat setiap situs. [1][2]

## 84. Recursive vs. Iterative DNS Queries

Pada **recursive query**, klien meminta resolver memberi hasil akhir atau menyatakan bahwa pencarian gagal. Jika belum punya jawaban di cache, resolver yang melakukan resolusi sendiri biasanya mengirim **iterative queries** ke server DNS: tiap server memberikan jawaban yang ia ketahui atau referral yang diikuti resolver. [1][2]

Diagram ini menyederhanakan pencarian record `A` saat resolver belum memiliki jawaban maupun referral yang diperlukan di cache. Dalam praktik, resolver juga bisa memakai referral yang masih tersimpan atau meneruskan permintaan ke resolver lain. [1][2]

```mermaid
sequenceDiagram
  participant C as Klien
  participant R as Recursive resolver
  participant Root as Root DNS
  participant T as Nameserver .com
  participant A as Authoritative example.com
  C->>R: Minta A untuk www.example.com.
  R->>Root: Tanyakan nama
  Root-->>R: Referral ke .com
  R->>T: Tanyakan nama
  T-->>R: Referral ke example.com.
  R->>A: Tanyakan A untuk www.example.com.
  A-->>R: Jawaban A dan TTL
  R-->>C: Kembalikan jawaban
```

## 85. DNS Resolver & Nameserver

**Stub resolver** adalah komponen pada perangkat atau aplikasi yang umumnya menyerahkan pencarian ke recursive resolver. **Recursive resolver** mencari jawaban atas nama klien dan biasanya menyimpan hasil sementara. **Authoritative nameserver** menerbitkan data zone yang dilayaninya. Istilah _nameserver_ dapat digunakan secara luas, jadi periksa peran yang dimaksud ketika membaca konfigurasi. [1][2]

Saat mendiagnosis perubahan DNS, bandingkan jawaban resolver yang dipakai klien dengan data authoritative. Jika authoritative sudah benar tetapi resolver masih menunjukkan jawaban lama, cache adalah salah satu penjelasan yang perlu diperiksa. [1][5]

## 86. DNS Record Types (A, AAAA, CNAME, MX, NS, TXT)

Contoh berikut memakai `example.com` dan alamat dokumentasi; nilainya ilustratif. [3][4][9]

| Record  | Fungsi                                                                     | Contoh                                        |
| ------- | -------------------------------------------------------------------------- | --------------------------------------------- |
| `A`     | Memetakan nama ke alamat IPv4.                                             | `web.example.com.` → `203.0.113.10`           |
| `AAAA`  | Memetakan nama ke alamat IPv6.                                             | `web.example.com.` → `2001:db8::10`           |
| `CNAME` | Mendefinisikan sebuah nama sebagai alias untuk nama lain.                  | `www.example.com.` → `web.example.com.`       |
| `MX`    | Menunjuk host penerima email. Nilai preferensi lebih kecil diprioritaskan. | `example.com.` → `10 mail.example.com.`       |
| `NS`    | Menunjuk nameserver authoritative untuk zone.                              | `example.com.` → `ns1.example.com.`           |
| `TXT`   | Menyimpan satu atau beberapa string teks.                                  | `example.com.` → `"site-verification=contoh"` |

`CNAME` mengarahkan resolusi ke **nama** lain, sedangkan HTTP redirect menginstruksikan klien untuk membuka URL lain. Dalam DNS standar, nama dengan `CNAME` tidak sekaligus memiliki record biasa seperti `A` atau `MX`. Karena puncak zone (_zone apex_) sudah memerlukan `SOA` dan `NS`, `CNAME` biasa tidak dapat ditempatkan di sana. **SOA** (_Start of Authority_) memuat metadata pengelolaan zone. [2][3][5][8]

## 87. DNS Caching & TTL

**Time to Live (TTL)** menyatakan berapa detik data DNS dapat dipertahankan dalam cache sebelum kedaluwarsa. Resolver menghitung umur data sejak menyimpannya, sehingga dua resolver dapat menunjukkan sisa TTL berbeda. Jawaban negatif seperti `NXDOMAIN` (nama tidak ada) juga dapat di-cache berdasarkan aturan tersendiri. [1][5]

Misalnya, resolver mengambil alamat lama pada pukul 09.00 dengan TTL `3.600` detik. Jika alamat diganti pukul 09.10, resolver itu masih dapat memakai alamat lama dengan sisa TTL `3.000` detik. Menurunkan TTL saat mengganti alamat tidak memperpendek TTL salinan yang sudah di-cache. Untuk migrasi terencana, turunkan TTL terlebih dahulu, beri waktu agar salinan lama kedaluwarsa, lalu ubah record. TTL lebih rendah memperpendek umur cache, tetapi dapat menambah jumlah query. [1][5]

## 88. DNS over HTTPS (DoH) & DNS over TLS (DoT)

**DNS over HTTPS (DoH)** mengirim pesan DNS melalui HTTPS. **DNS over TLS (DoT)** mengirim pesan DNS melalui koneksi TLS khusus yang umumnya menggunakan port TCP `853`. Jika koneksi TLS memverifikasi identitas resolver, keduanya membantu melindungi query dari pengamatan dan perubahan pada jalur antara klien dan resolver itu. [6]

Resolver tetap dapat membaca query karena ia perlu memprosesnya. DoH dan DoT juga tidak mengharuskan setiap jalur lanjutan dari resolver ikut terenkripsi. **DNSSEC** punya fungsi berbeda: memvalidasi asal dan integritas data DNS bertanda tangan. Lihat [[01. Foundations/Computer Science/02. Networking/Network Security and TLS|Network Security & TLS]]. [1][6]

## 89. Domain Registration (Registrar & Registry)

- **Registrant** adalah pihak yang mendaftarkan nama domain.
- **Registrar** menerima pendaftaran dan mengelola perubahan atas nama registrant.
- **Registry** mengelola data pendaftaran untuk suatu TLD dan menyediakan infrastruktur publikasi DNS TLD sesuai perannya. [7]

Sebagai contoh, pemilik situs mendaftarkan domain lewat registrar, menentukan nameserver untuk delegasi domain, lalu mengelola record pada penyedia DNS authoritative. Penyedia registrar, DNS, dan hosting bisa sama atau berbeda. Mengganti alamat `A` dilakukan di pengelola zone; mengganti nameserver yang didelegasikan perlu perubahan yang diteruskan ke induk melalui jalur pendaftaran. [1][2][7]

## 90. Web Hosting & Web Servers

**Web hosting** menyediakan resource agar situs atau aplikasi bisa diakses. **Web server** menerima permintaan HTTP dan dapat mengirim file statis atau meneruskan permintaan ke aplikasi. Satu alamat IP bisa melayani beberapa nama. Pada HTTPS, server dapat menggunakan **SNI** (_Server Name Indication_) dari awal koneksi TLS untuk memilih konfigurasi sertifikat; setelah itu, `Host` atau `:authority` dalam HTTP membantu menentukan situs yang diminta. [8]

Record DNS yang menunjuk ke IP benar belum memastikan situs tampil. Jika server tidak mengenali nama itu atau sertifikatnya tidak cocok, permintaan bisa mendapat situs default atau gagal saat verifikasi TLS. [8]

## Contoh Praktis: Pindahkan Situs Tanpa Memindahkan Email

Misalkan `www.example.com.` menjadi alias untuk `web.example.com.`, sedangkan `MX` domain menunjuk `mail.example.com.`. Tim ingin mengganti hosting situs, sementara layanan email tetap di penyedia lama.

1. Siapkan hosting baru agar menerima `www.example.com` dan menyajikan sertifikat yang cocok. Uji respons web sebelum memindahkan trafik pengguna. [8]
2. Jika perlu, turunkan TTL record alamat lebih awal, lalu arahkan `A` dan `AAAA` milik `web.example.com.` ke hosting baru sesuai dukungan IPv4 dan IPv6. `CNAME` bisa tetap sama karena target namanya tidak berubah. [3][4][5]
3. Pertahankan `MX` dan alamat host email bila keduanya tidak terkait dengan perpindahan. Verifikasi jawaban DNS dan respons HTTPS dari sisi pengguna; resolver yang masih punya data lama mungkin sementara tetap mengarahkan trafik ke hosting lama. [3][5][8]

## Inti Materi

- Resolver mencari jawaban untuk klien; nameserver authoritative menyajikan data zone.
- Jenis record menentukan informasi yang dipublikasikan. TTL mengatur umur salinan di cache.
- DoH dan DoT melindungi jalur ke resolver. DNSSEC memvalidasi data DNS yang ditandatangani.
- Registrasi, DNS, konfigurasi TLS, dan hosting punya tanggung jawab terpisah, sekalipun dikelola satu penyedia.

## Latihan Mandiri

1. Resolver punya referral `.com` dan `example.com.` yang masih berlaku, tetapi tidak punya record untuk `www.example.com.`. Apakah harus query ke root lagi?
2. Domain memakai `www.example.com. CNAME web.example.com.`. Di nama mana record alamat ditempatkan? Apakah browser otomatis mengganti URL menjadi `web.example.com`?
3. Resolver menyimpan record dengan TTL `600` detik. Record diubah `200` detik kemudian. Berapa sisa TTL salinan lama jika tidak diperbarui?
4. Jika perangkat memakai DoH, apakah operator recursive resolver masih bisa membaca nama yang ditanyakan?
5. DNS dari sisi pengguna sudah mengembalikan alamat hosting baru, tetapi HTTPS gagal karena sertifikat tidak cocok. Lapisan mana yang diperiksa?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Resolver dapat memakai referral yang masih berlaku untuk menghubungi nameserver authoritative.
2. Letakkan `A` dan/atau `AAAA` pada `web.example.com.`. Browser tetap memakai URL awal kecuali menerima redirect HTTP atau navigasi yang mengubah URL.
3. `600 − 200 = 400` detik pada saat perubahan.
4. Ya. Koneksi terenkripsi berakhir di resolver, sehingga resolver tetap menerima isi query.
5. Periksa konfigurasi TLS pada hosting baru: nama situs, pemilihan sertifikat, dan apakah sertifikat mencakup nama URL yang dipakai klien.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/Network Security and TLS|Network Security & TLS]] — verifikasi identitas layanan dan perlindungan data DNS.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — membedakan kegagalan DNS, koneksi, TLS, dan HTTP.

## Referensi

1. IETF, [RFC 9499: DNS Terminology](https://www.rfc-editor.org/rfc/rfc9499.html) (2024).
2. IETF, [RFC 1034: Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034.html) (1987), terutama §4–5 tentang zone dan resolver.
3. IETF, [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035.html) (1987), terutama §3.3–3.4 tentang resource record.
4. IETF, [RFC 3596: DNS Extensions to Support IP Version 6](https://www.rfc-editor.org/rfc/rfc3596.html) (2003), §2 tentang `AAAA`.
5. IETF, [RFC 2181: Clarifications to the DNS Specification](https://www.rfc-editor.org/rfc/rfc2181.html) (1997), §8 dan §10.1 tentang TTL dan alias; [RFC 2308: Negative Caching of DNS Queries (DNS NCACHE)](https://www.rfc-editor.org/rfc/rfc2308.html) (1998), §3 dan §5.
6. IETF, [RFC 8484: DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/rfc/rfc8484.html) (2018), [RFC 7858: Specification for DNS over Transport Layer Security (TLS)](https://www.rfc-editor.org/rfc/rfc7858.html) (2016), dan [RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033.html) (2005).
7. ICANN, [Domain Name Registration Process](https://www.icann.org/resources/pages/domain-name-registration-process-2023-11-02-en) (2023).
8. IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) (2022), terutama §4 dan §7.2; [RFC 6066: Transport Layer Security (TLS) Extensions: Extension Definitions](https://www.rfc-editor.org/rfc/rfc6066.html) (2011), §3 tentang SNI; NGINX, [How nginx processes a request](https://nginx.org/en/docs/http/request_processing.html).
9. IANA, [IANA-managed Reserved Domains](https://www.iana.org/help/example-domains); IETF, [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737.html) (2010) dan [RFC 3849: IPv6 Address Prefix Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc3849.html) (2004).

Daftar rujukan umum: [[References & Research Sources]].
