---
title: Application Layer & Web Protocols
tags:
  - computer-science
  - networking
  - application-layer
  - http
---

## Gambaran Umum

Ketika browser meminta halaman web atau aplikasi email menyinkronkan kotak masuk, kedua pihak perlu sepakat tentang arti pesan yang dikirim. **Application layer** mendefinisikan aturan tersebut. HTTP, WebSocket, SMTP, IMAP, POP3, dan SSH memiliki pola komunikasi berbeda karena melayani kebutuhan yang berbeda.

## Tujuan Belajar

- Membaca method, status code, header, dan body HTTP.
- Membedakan koneksi yang dipakai ulang, sesi pengguna, dan kanal WebSocket.
- Menjelaskan bagaimana REST memakai antarmuka HTTP untuk mengakses resource.
- Memilih protokol yang sesuai untuk pengiriman email, pengelolaan mailbox, akses jarak jauh, dan transfer file.

## Prasyarat

Kenali perbedaan alamat IP, port, dan koneksi, serta fungsi DNS dan TLS. Lihat [[01. Foundations/Computer Science/02. Networking/DNS Domain and Hosting|DNS, Domain & Hosting]] dan [[01. Foundations/Computer Science/02. Networking/Network Security and TLS|Network Security & TLS]].

## 69. Application Layer Fundamentals

Protokol aplikasi menentukan bentuk pesan, arti operasi, dan urutan pertukaran yang dipahami oleh para pihak. Contohnya, TCP dapat mengirim rangkaian byte secara andal dan berurutan; HTTP mendefinisikan bahwa sebagian byte itu menyatakan permintaan terhadap resource, misalnya `GET /produk/42`. **Resource** adalah sesuatu yang diidentifikasi dengan URI, seperti produk atau koleksi produk. [1]

Protokol aplikasi juga menentukan peran pihak yang berbicara. Klien HTTP biasanya memulai permintaan, sedangkan pada WebSocket kedua pihak dapat mengirim pesan setelah kanal terbentuk. [1][6]

## 70. Request & Response

**Request** menyatakan tindakan yang diinginkan klien terhadap target tertentu. **Response** menyampaikan hasilnya lewat status, field HTTP, dan terkadang isi pesan. Keduanya dapat melewati perantara seperti **reverse proxy**, yaitu komponen yang menerima koneksi dari klien dan meneruskan permintaan ke layanan di belakangnya. Perantara juga dapat menjawab sendiri, misalnya dari cache. [1]

Diagram ini menunjukkan satu pertukaran lewat proxy tanpa cache hit. Koneksi browser–proxy dan koneksi proxy–aplikasi adalah dua jalur terpisah. [1]

```mermaid
sequenceDiagram
  participant B as Browser
  participant P as Reverse proxy
  participant A as Aplikasi
  B->>P: GET /produk/42
  P->>A: Teruskan permintaan
  A-->>P: 200 OK dan representasi produk
  P-->>B: 200 OK dan representasi produk
```

## 71. HTTP & HTTPS

**HTTP** mendefinisikan semantik seperti method dan status code. **HTTPS** memakai semantik yang sama dengan komunikasi yang dilindungi TLS. Verifikasi identitas server pada TLS membantu klien memastikan layanan yang dihubungi cocok dengan nama pada URL. [1][2]

Versi HTTP berbeda pada cara pesan dibawa. HTTP/1.1 memiliki format pesan berbasis baris di atas koneksi yang andal, HTTP/2 menyusun pesan dalam frame dan stream, sedangkan HTTP/3 menggunakan QUIC, yang berjalan di atas UDP dan mengintegrasikan TLS 1.3. Method seperti `GET` tetap memiliki arti yang sama lintas versi. [1][2]

## 72. HTTP Methods (GET, POST, PUT, PATCH, DELETE)

**Safe** berarti klien tidak meminta perubahan state sebagai bagian dari semantik method. Server masih bisa mencatat akses. **Idempotent** berarti efek yang diminta tetap sama ketika permintaan identik diulang; status respons tidak harus sama. [1][3]

| Method   | Tujuan umum                                                                                      | Jaminan semantik                                                 |
| -------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| `GET`    | Mengambil representasi resource.                                                                 | Safe dan idempotent.                                             |
| `POST`   | Meminta target memproses isi sesuai aturan layanan, misalnya membuat anggota baru dalam koleksi. | Tidak dijamin idempotent.                                        |
| `PUT`    | Membuat atau mengganti state target dengan representasi yang dikirim.                            | Idempotent.                                                      |
| `PATCH`  | Meminta perubahan sesuai instruksi dalam dokumen patch.                                          | Tidak dijamin idempotent; bergantung pada instruksi dan kontrak. |
| `DELETE` | Meminta penghapusan asosiasi resource dengan URI target.                                         | Idempotent.                                                      |

Sebagai contoh, patch yang menetapkan stok menjadi `10` dapat memiliki efek yang sama ketika diulang. Patch yang menambah stok sebesar `10` dapat mengubah nilai setiap kali diproses. Jika `POST` pembuatan pesanan timeout, klien belum tahu apakah server sempat membuat pesanan; kebijakan retry perlu mengikuti kontrak API. [1][3]

## 73. HTTP Status Codes

- **`1xx` – Informational:** informasi sementara, misalnya `100 Continue`.
- **`2xx` – Successful:** permintaan berhasil sesuai arti statusnya, misalnya `200 OK`, `201 Created`, atau `204 No Content`.
- **`3xx` – Redirection:** klien perlu mengikuti ketentuan tambahan, misalnya pindah ke URI lain dengan `301`; `304 Not Modified` memungkinkan penggunaan representasi yang sudah disimpan di cache.
- **`4xx` – Client Error:** server tidak dapat atau tidak mau memenuhi permintaan dalam kondisi tersebut. `401` menandakan kredensial autentikasi yang valid diperlukan, `403` menandakan server menolak memenuhi permintaan, dan `404` berarti representasi target tidak ditemukan atau server enggan mengungkap keberadaannya.
- **`5xx` – Server Error:** server gagal memenuhi permintaan, misalnya `500 Internal Server Error` atau `502 Bad Gateway`. [1, §15]

## 74. HTTP Headers & Body

**Header fields** membawa informasi tentang pesan, resource, atau cara menangani permintaan. **Body** membawa isi jika pesan memilikinya, misalnya JSON, formulir, atau data gambar. Pada HTTP/1.1, baris kosong memisahkan bagian header dari isi yang menyusul; HTTP/2 dan HTTP/3 memakai framing yang berbeda. [1][2]

- `Accept: application/json` menyatakan preferensi klien terhadap format jawaban.
- `Content-Type: application/json` menyatakan tipe media isi yang sedang dikirim.
- `Content-Length` menyatakan panjang dalam byte sesuai aturan pesan HTTP; header itu tidak selalu ada.
- `Location` dapat menunjukkan URI resource yang baru dibuat pada respons `201 Created`. [1]

Respons `204 No Content` tidak membawa isi. Respons `HEAD` juga tidak membawa body; header-nya umumnya sama dengan respons `GET`, meski beberapa header yang baru diketahui saat membuat isi boleh dihilangkan. [1]

## 75. Persistent Connections & Keep-Alive

**Persistent connection** memungkinkan beberapa pertukaran HTTP memakai koneksi yang sama, sehingga klien tidak harus membuat koneksi baru untuk setiap request. HTTP/1.1 umumnya persisten secara default, kecuali salah satu pihak menyatakan penutupan, misalnya lewat `Connection: close`. Koneksi tetap dapat ditutup karena batas waktu idle atau kondisi lain. [2]

HTTP/2 dan HTTP/3 dapat melakukan **multiplexing**: beberapa stream berbagi satu koneksi dan dapat aktif bersamaan. Jangan menyamakan mekanisme ini dengan header `Connection: keep-alive`; header pengaturan koneksi semacam itu tidak dipakai pada HTTP/2 dan HTTP/3. [2]

## 76. Cookies & Sessions

**Cookie** adalah data yang server minta klien simpan menggunakan `Set-Cookie`. Klien mengirim cookie yang sesuai lewat header `Cookie` pada request berikutnya. Dalam contoh **session** berbasis server, cookie membawa ID sesi; aplikasi memakai ID itu untuk menemukan state login atau keranjang yang disimpan di server. Sesi ini dapat berlanjut meski koneksi jaringan sebelumnya sudah ditutup. [4]

Atribut `Secure` membatasi pengiriman cookie ke koneksi aman, `HttpOnly` mencegah akses langsung lewat JavaScript, dan `SameSite` mengatur kapan cookie dikirim pada permintaan lintas situs. Aplikasi tetap harus memeriksa izin pada setiap operasi yang dilindungi. [4]

## 77. REST API Fundamentals

**Representational State Transfer (REST)** adalah gaya arsitektur dengan batasan seperti client–server, stateless, cache, uniform interface, dan layered system. Dalam konteks REST, **stateless** berarti setiap request membawa informasi yang diperlukan untuk memahaminya tanpa bergantung pada konteks percakapan yang disimpan server dari request sebelumnya. Server tetap dapat menyimpan state resource seperti pesanan dan produk. [5]

REST memisahkan resource dari representasinya. Misalnya, `/produk/42` mengidentifikasi produk dan respons dapat mengirim representasinya dalam JSON. Uniform interface juga mencakup pesan yang dapat dipahami dari semantiknya dan petunjuk navigasi lewat hypermedia. API yang memakai URL dan JSON belum otomatis memenuhi batasan REST. [1][5]

## 78. WebSocket Protocol

WebSocket membuka kanal **full-duplex**, sehingga klien dan server dapat mengirim pesan tanpa harus menunggu request baru dari pihak lain. Pada HTTP/1.1, pembukaan kanal memakai permintaan upgrade dan respons `101 Switching Protocols` jika diterima. Setelah handshake, kedua pihak bertukar frame WebSocket. Skema `wss://` memakai TLS. [6]

WebSocket sesuai untuk chat atau pembaruan status yang perlu dikirim server dengan segera. Koneksi terbuka juga punya siklus hidup: jika terputus, aplikasi perlu tersambung kembali dan menentukan apakah state perlu disinkronkan ulang. [6]

## 79. Email Protocols (SMTP, IMAP, POP3)

- **SMTP** digunakan untuk mengirim dan meneruskan pesan menuju sistem email penerima. [7]
- **IMAP** memungkinkan klien membaca dan mengelola mailbox di server, termasuk folder dan tanda seperti sudah dibaca. Ini membantu beberapa perangkat melihat state mailbox yang sama. [7]
- **POP3** berfokus pada pengambilan pesan dari maildrop. Pesan dapat ditandai untuk dihapus, tetapi pengambilan pesan tidak otomatis berarti pesan selalu hilang dari server. [7]

Misalnya, aplikasi ponsel mengirim email lewat SMTP dan membuka kembali inbox lewat IMAP. Memilih IMAP untuk inbox tidak menggantikan fungsi SMTP untuk pengiriman.

## 80. Application Protocols (SSH, FTP, SFTP)

- **SSH** menyediakan kanal aman untuk akses jarak jauh, misalnya menjalankan perintah pada server. [8]
- **FTP** memakai koneksi kontrol dan koneksi data terpisah. FTP dasar tidak mengenkripsi komunikasi; **FTPS** menambahkan perlindungan TLS pada FTP sesuai konfigurasi. [8]
- **SFTP** adalah protokol transfer dan pengelolaan file yang lazim berjalan sebagai subsystem SSH. Ia memakai kanal SSH dan berbeda dari FTPS. [8]

Gunakan protokol sesuai kebutuhan. Jika tugasnya mengunggah file melalui server yang hanya menyediakan SFTP, klien FTPS tidak dapat menggantikannya meskipun keduanya sama-sama menawarkan transfer terenkripsi.

## Contoh Praktis: Membuat Pesanan lewat HTTP

Contoh berikut memperlihatkan satu pesan request dan respons HTTP/1.1 yang disederhanakan. `Content-Length: 24` menghitung **24 byte** JSON ASCII pada request, tanpa newline tambahan setelah body. Tidak ada perhitungan panjang header dalam angka tersebut. [1][2]

```http
POST /pesanan HTTP/1.1
Host: toko.example.com
Content-Type: application/json
Accept: application/json
Content-Length: 24

{"produk":42,"jumlah":2}
```

```http
HTTP/1.1 201 Created
Date: Thu, 03 Dec 2026 09:00:00 GMT
Location: /pesanan/73
Content-Length: 0

```

`POST` meminta koleksi pesanan memproses data. `201 Created` menyatakan bahwa resource telah dibuat, dan `Location` menunjukkan URI pesanan yang bisa diakses pada permintaan berikutnya. Respons contoh ini tidak membawa JSON meskipun klien menyatakan preferensi terhadap JSON; tidak ada isi yang harus diformat. [1]

## Inti Materi

- Method menyatakan maksud klien; status menjelaskan hasilnya; field dan isi pesan membawa rincian tambahan.
- Semantik HTTP tetap berlaku meskipun versi HTTP memakai framing dan transport yang berbeda.
- Pemakaian ulang koneksi, sesi pengguna, dan komunikasi full-duplex menyelesaikan masalah yang berbeda.
- Pilih protokol berdasarkan operasi: HTTP untuk pertukaran request–response, WebSocket untuk pesan dua arah, SMTP untuk pengiriman email, dan IMAP atau POP3 untuk akses pesan.

## Latihan Mandiri

1. Klien mengulang `DELETE /produk/42`. Respons pertama `204`, yang kedua `404`. Mengapa perbedaan ini tetap sesuai dengan sifat idempotent?
2. Klien mengirim JSON dan menginginkan jawaban JSON. Apa fungsi `Content-Type` dan `Accept` pada request?
3. Pengguna masih login setelah browser membuat koneksi TCP baru. Bagaimana cookie dan sesi menjelaskan perilaku ini?
4. Dashboard perlu menerima perubahan status tanpa polling terus-menerus sekaligus mengirim perintah dari browser. Apa manfaat WebSocket pada skenario ini?
5. Sebuah aplikasi ingin menyinkronkan status “sudah dibaca” di laptop dan ponsel, serta mengirim pesan baru. Protokol mana yang cocok untuk masing-masing operasi?

<details>
<summary>Kunci jawaban</summary>

1. Efek yang diminta tetap sama: asosiasi resource dengan URI target sudah tidak ada. Respons kedua dapat melaporkan bahwa targetnya tidak ditemukan.
2. `Content-Type` menjelaskan format body yang dikirim. `Accept` menyatakan format respons yang diinginkan.
3. Browser dapat mengirim cookie sesi lagi pada request di koneksi baru. Server memakai ID sesi untuk menemukan state login yang masih berlaku.
4. Setelah kanal terbentuk, server dapat mengirim pembaruan kapan saja dan browser dapat mengirim perintah melalui kanal yang sama.
5. IMAP untuk menyinkronkan mailbox dan penanda pesan; SMTP untuk mengirim pesan baru.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/DNS Domain and Hosting|DNS, Domain & Hosting]] — pencarian alamat dan pemilihan situs web.
- [[01. Foundations/Computer Science/02. Networking/Network Security and TLS|Network Security & TLS]] — pembentukan dan autentikasi kanal HTTPS.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — menafsirkan kegagalan koneksi, TLS, dan status HTTP.

## Referensi

1. IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) (2022), terutama §6, §8–10, dan §15.
2. IETF, [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html), [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html), dan [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html) (2022).
3. IETF, [RFC 5789: PATCH Method for HTTP](https://www.rfc-editor.org/rfc/rfc5789.html) (2010), terutama §2.
4. IETF, [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265.html) (2011); MDN Web Docs, [`Set-Cookie`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie), untuk atribut cookie termasuk `SameSite`.
5. Roy T. Fielding, [_Architectural Styles and the Design of Network-based Software Architectures_](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) (2000), disertasi UC Irvine, Bab 5.
6. IETF, [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455.html) (2011), terutama §1, §4, dan §5.
7. IETF, [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321.html) (2008), [RFC 9051: Internet Message Access Protocol (IMAP) - Version 4rev2](https://www.rfc-editor.org/rfc/rfc9051.html) (2021), dan [RFC 1939: Post Office Protocol - Version 3](https://www.rfc-editor.org/rfc/rfc1939.html) (1996).
8. IETF, [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251.html) (2006), [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959.html) (1985), dan [RFC 4217: Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217.html) (2005); OpenBSD, [`sftp(1)`](https://man.openbsd.org/sftp.1).

Daftar rujukan umum: [[References & Research Sources]].
