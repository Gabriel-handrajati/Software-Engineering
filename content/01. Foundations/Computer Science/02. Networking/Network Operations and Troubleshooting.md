---
title: Network Operations & Troubleshooting
tags:
  - computer-science
  - networking
  - troubleshooting
---

## Gambaran Umum

Ketika aplikasi menampilkan “tidak bisa terhubung”, penyebabnya bisa berada pada link lokal, rute IP, resolusi nama, koneksi ke port, TLS, atau layanan aplikasi. **Network operations** menjaga konektivitas dan layanan tetap dapat diamati dan berfungsi. **Troubleshooting** memakai bukti untuk mempersempit letak masalah, menguji dugaan, dan memastikan layanan pulih.

## Tujuan Belajar

- Membentuk baseline dari pengukuran jaringan dan mengenali perubahan yang relevan.
- Memilih pengujian yang sesuai untuk link, rute, DNS, TCP, TLS, dan HTTP.
- Menafsirkan hasil alat diagnostik tanpa menarik kesimpulan melebihi buktinya.
- Memverifikasi pemulihan dari sisi pengguna dan mencatat temuan.

## Prasyarat

Kenali alamat IP, port, dan perbedaan dasar antara TCP dan HTTP. **Default gateway** adalah perangkat yang biasa dipakai untuk meneruskan paket ke tujuan di luar jaringan langsung ketika tidak ada rute yang lebih spesifik. **DNS** membantu menerjemahkan nama host menjadi alamat IP. Untuk konteks penggunaan terminal dan layanan Linux, lihat [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]].

## 1. Network Operations: Baseline, Monitoring, dan Alert

**Baseline** adalah gambaran perilaku normal pada kondisi tertentu. **Probe** adalah permintaan uji dengan hasil yang bisa diamati, misalnya permintaan HTTP ke endpoint kesehatan. Catat titik pengukuran, tujuan, jenis probe, waktu, dan beban. Dengan demikian, kenaikan latensi pada jam sibuk dapat dibandingkan dengan jam sibuk sebelumnya. Satu pengukuran dari laptop admin belum tentu mewakili pengguna di lokasi atau jaringan lain.

| Ukuran                         | Apa yang diamati                                                                                          | Cara membacanya                                                                                                  |
| ------------------------------ | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Availability                   | Proporsi probe layanan yang berhasil.                                                                     | Ukur operasi yang relevan, misalnya endpoint kesehatan dengan respons yang diharapkan.                           |
| Latency                        | Waktu respons. **RTT** adalah waktu pergi-pulang suatu probe.                                             | Bandingkan probe sejenis. RTT `ping` tidak mencakup waktu pemrosesan HTTP. [1][3]                                |
| Packet loss                    | Proporsi paket uji yang tidak sampai atau probe yang tidak mendapat balasan dalam batas waktu pengukuran. | Sebutkan metode dan interval. Kehilangan balasan ICMP tidak otomatis sama dengan kehilangan trafik aplikasi. [3] |
| Throughput dan error antarmuka | Laju data aktual serta perubahan penghitung error atau discard.                                           | Bandingkan selisih penghitung selama interval yang sama. Periksa apakah penghitung sempat direset. [2]           |

Contoh: jika penghitung penerimaan bertambah `15.000.000` byte dalam `10` detik, laju rata-ratanya `12 Mb/s` (`15.000.000 × 8 ÷ 10`). Angka itu tidak menunjukkan kapasitas maksimum link atau throughput satu aplikasi. [2]

Hubungkan **alert** dengan dampak dan durasi, misalnya beberapa kegagalan probe HTTPS berturut-turut. Catat perubahan konfigurasi dan waktu kejadian untuk membantu korelasi. Korelasi waktu memberi petunjuk; pengujian lanjutan menentukan apakah perubahan itu benar-benar berhubungan dengan kegagalan.

## 2. Alur Troubleshooting

Mulai dengan mencatat pengguna atau lokasi yang terdampak, waktu mulai, layanan dan port tujuan, serta pesan kesalahan lengkap. Bandingkan satu klien yang gagal dengan satu yang berhasil jika tersedia. Uji dari posisi jaringan klien yang terdampak agar rute, resolver, dan kebijakannya relevan.

Diagram ini menunjukkan urutan diagnosis yang umum untuk HTTPS melalui TCP. Mulai dari pemeriksaan yang paling sesuai dengan bukti awal. Jika sudah menerima status HTTP, misalnya, periksa layanan yang memberi respons atau dependensinya. [3][4][5][6]

```mermaid
flowchart TD
  A["Catat gejala dan cakupan"] --> B{"Link, alamat, dan rute sesuai?"}
  B -->|Tidak| C["Periksa interface, konfigurasi IP, dan gateway"]
  B -->|Ya| D{"Nama menghasilkan alamat yang diharapkan?"}
  D -->|Tidak| E["Periksa resolver dan jawaban DNS"]
  D -->|Ya| F{"Koneksi TCP dan TLS berhasil?"}
  F -->|Tidak| G["Bedakan masalah port, jalur, dan TLS"]
  F -->|Ya| H["Periksa status HTTP, isi respons, dan log"]
  C --> I["Uji dugaan dengan bukti tambahan"]
  E --> I
  G --> I
  H --> I
  I --> J["Ulangi pengujian dari sisi pengguna setelah perbaikan"]
```

### Link, Alamat IP, dan Rute

Pada Linux dengan iproute2, `ip -br link` menampilkan ringkasan status antarmuka, `ip -br addr` menampilkan alamat, dan `ip route get <IP-tujuan>` menunjukkan keputusan rute kernel untuk alamat tertentu. Ganti `<IP-tujuan>` dengan alamat yang ingin diperiksa. Keputusan rute yang terlihat benar belum membuktikan paket sampai. [3]

Gunakan `ping` untuk menguji balasan **ICMP Echo** dan mengamati RTT. `traceroute` memakai probe dengan **TTL** (_Time to Live_) yang dinaikkan bertahap untuk mengamati router yang mengirim balasan. Tanda `*` berarti probe itu tidak mendapat balasan tepat waktu. Jika hop berikutnya tetap merespons, tanda tersebut sendiri tidak membuktikan jalur putus pada hop itu. [3]

### Resolusi Nama

Pada Linux, `getent ahosts <nama-host>` memeriksa hasil resolusi melalui mekanisme sistem (**Name Service Switch**). `dig <nama-host> A` menanyakan record IPv4 lewat DNS; ganti `A` dengan `AAAA` untuk IPv6. Hasilnya bisa berbeda karena sistem atau aplikasi dapat memakai sumber nama lain, cache, atau resolver sendiri. Bandingkan alamat yang dikembalikan dengan konfigurasi yang diharapkan. [4]

Jika nama gagal tetapi endpoint tetap bisa dijangkau melalui alamat yang benar, penyelidikan dapat difokuskan pada resolusi nama. Untuk HTTPS, membuka URL dengan alamat IP dapat mengubah nama yang diperiksa pada sertifikat dan layanan virtual yang dipilih. Jika perlu menguji satu alamat dengan `curl`, gunakan `--resolve` untuk mempertahankan nama host pada URL sambil menetapkan alamat untuk pasangan host dan port itu. [5][6]

### TCP, TLS, dan HTTP

Di server Linux, `ss -ltn` menampilkan socket TCP yang sedang **listening** beserta alamat dan port numeriknya. Perhatikan apakah layanan mendengarkan di alamat yang dapat dijangkau klien. Socket pada `127.0.0.1` saja biasanya hanya bisa dijangkau dari mesin itu sendiri melalui loopback. Dari klien, `curl -v` dapat membantu melihat tahapan koneksi, TLS, dan respons HTTP. [3][5][6]

| Gejala                                      | Bukti yang diperoleh dan pemeriksaan berikutnya                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Koneksi TCP ditolak                         | Periksa apakah port benar, layanan sedang listening pada alamat yang sesuai, atau ada perangkat yang aktif menolak koneksi.                |
| Koneksi TCP tidak terbentuk hingga timeout  | Periksa rute, penyaringan paket, dan apakah tujuan tersedia. Timeout saja tidak menunjukkan komponen mana yang gagal.                      |
| TCP tersambung, verifikasi sertifikat gagal | Periksa nama host, masa berlaku, rantai kepercayaan, dan waktu sistem. Ulangi pengujian dengan verifikasi tetap aktif.                     |
| HTTP `502 Bad Gateway`                      | Komponen yang bertindak sebagai gateway atau proxy melaporkan respons upstream yang tidak valid. Periksa log gateway dan layanan upstream. |

**Upstream** adalah layanan yang dituju oleh gateway atau proxy saat meneruskan permintaan. Status HTTP menunjukkan bahwa ada komponen HTTP yang menjawab. Untuk menyatakan layanan pengguna pulih, periksa pula respons dan operasi yang sebenarnya dibutuhkan pengguna. [5][6]

## 3. Contoh Praktis: Bedakan Koneksi TCP dan Hasil HTTP

Gunakan dua terminal Bash pada mesin dengan Node.js dan `curl`. Pada terminal pertama, jalankan server demo yang hanya mendengarkan di loopback. Jika `8088` sudah dipakai, ganti port pada server dan kedua URL.

```bash
node -e 'require("node:http").createServer((req, res) => { res.statusCode = req.url === "/health" ? 200 : 404; res.end("demo\n"); }).listen(8088, "127.0.0.1");'
```

Pada terminal kedua, jalankan:

```bash
curl --noproxy "*" --verbose --connect-timeout 2 --max-time 5 http://127.0.0.1:8088/health
curl --noproxy "*" --verbose --connect-timeout 2 --max-time 5 http://127.0.0.1:8088/wrong
```

Keduanya membentuk koneksi TCP. Endpoint `/health` mengembalikan `200`, sedangkan `/wrong` mengembalikan `404`. Hentikan server demo dengan `Ctrl+C`, lalu ulangi permintaan `/health`. Jika tidak ada proses lain yang mengambil port, koneksi gagal sebelum ada respons HTTP. Pesan yang muncul bisa berupa penolakan koneksi atau timeout, bergantung pada lingkungan. Nama host, TLS, dan jalur keluar mesin tidak diuji pada demo ini. `--noproxy "*"` memastikan permintaan demo tidak dikirim melalui proxy. [5][6]

## 4. Verifikasi Pemulihan dan Catat Insiden

Ulangi pengujian yang semula gagal dari lokasi pengguna dengan nama host, port, dan operasi yang sama. Periksa status dan isi respons yang diharapkan, lalu pantau apakah metrik kembali mendekati baseline selama interval yang relevan. Catat dampak, urutan kejadian, bukti yang membedakan dugaan, perubahan yang dilakukan, dan hasil verifikasi. Jika penyebab belum dipastikan, catat sebagai dugaan.

## Inti Materi

- Pakai baseline yang sebanding dan ukur dari titik pengamatan yang relevan.
- Keputusan rute, balasan ICMP, hasil DNS, koneksi TCP, dan respons HTTP menjawab pertanyaan berbeda.
- Bandingkan kasus gagal dan berhasil untuk mempersempit cakupan masalah.
- Verifikasi perbaikan dengan mengulangi operasi yang terdampak dan memeriksa hasilnya.

## Latihan Mandiri

1. `ping` berhasil, tetapi koneksi TCP ke port `443` ditolak. Apa yang perlu diperiksa berikutnya?
2. Hop keempat pada `traceroute` menampilkan `*`, tetapi hop kelima dan tujuan menjawab. Apa yang bisa disimpulkan?
3. Nama host tidak bisa di-resolve oleh klien, tetapi `curl --resolve` berhasil mencapai endpoint HTTPS dengan sertifikat valid. Apa yang diperiksa berikutnya?
4. Penghitung penerimaan bertambah `6.000.000` byte dalam `4` detik. Berapa laju rata-ratanya dalam `Mb/s`?
5. Setelah perubahan, endpoint kesehatan merespons `200` dari mesin admin. Apa bukti tambahan yang diperlukan jika pengguna dari kantor cabang sebelumnya gagal membuka aplikasi?

<details>
<summary>Kunci jawaban</summary>

1. Periksa port dan alamat tujuan, socket yang listening, serta kemungkinan penolakan aktif. Balasan ICMP saja tidak menguji port `443`.
2. Probe untuk hop keempat tidak mendapat balasan dalam waktu yang ditentukan. Karena hop berikutnya merespons, bukti itu saja tidak menunjukkan putusnya jalur di hop keempat.
3. Bandingkan hasil resolver yang dipakai klien dengan jawaban DNS yang diharapkan. Periksa konfigurasi resolver, record, dan cache.
4. `6.000.000 × 8 ÷ 4 = 12.000.000 bit/s`, yaitu `12 Mb/s`.
5. Ulangi operasi yang gagal dari kantor cabang dengan nama host, port, dan jalur pengguna yang sama; periksa isi hasil dan pantau apakah pemulihan bertahan.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Kernel and System Call Interface|Kernel & System Call Interface]] — antarmuka aplikasi ke kernel dan operasi socket.
- [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] — kontrol akses dan isolasi pada sistem operasi.

## Referensi

1. IETF, [RFC 2681: A Round-trip Delay Metric for IPPM](https://www.rfc-editor.org/rfc/rfc2681.html) (1999).
2. IETF, [RFC 2863: The Interfaces Group MIB](https://www.rfc-editor.org/rfc/rfc2863.html) (2000), untuk penghitung trafik, error, dan discard.
3. Manual Linux: iproute2 — [`ip-link(8)`](https://man7.org/linux/man-pages/man8/ip-link.8.html), [`ip-address(8)`](https://man7.org/linux/man-pages/man8/ip-address.8.html), [`ip-route(8)`](https://man7.org/linux/man-pages/man8/ip-route.8.html), dan [`ss(8)`](https://man7.org/linux/man-pages/man8/ss.8.html); iputils — [`ping(8)`](https://man7.org/linux/man-pages/man8/ping.8.html); [`traceroute(8)`](https://man7.org/linux/man-pages/man8/traceroute.8.html).
4. IETF, [RFC 1034: Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034.html) (1987); GNU C Library — [`getent(1)`](https://man7.org/linux/man-pages/man1/getent.1.html); Internet Systems Consortium, _BIND 9.20.11 Administrator Reference Manual_ — [`dig`](https://bind9.readthedocs.io/en/v9.20.11/manpages.html#dig-dns-lookup-utility).
5. IETF, [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html) (2022), [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) (2018), dan [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) (2022), §15 untuk status HTTP; Linux man-pages — [`connect(2)`](https://man7.org/linux/man-pages/man2/connect.2.html), bagian error.
6. curl Project, [curl man page](https://curl.se/docs/manpage.html), terutama `--resolve`, `--noproxy`, `--verbose`, `--connect-timeout`, dan `--max-time`.

Daftar rujukan umum: [[References & Research Sources]].
