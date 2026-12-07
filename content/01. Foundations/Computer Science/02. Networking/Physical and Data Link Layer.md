---
title: Physical & Data Link Layer
tags:
  - computer-science
  - networking
  - ethernet
  - wi-fi
---

## Gambaran Umum

Untuk mengirim paket IP ke perangkat berikutnya, jaringan perlu melakukan dua hal: membentuk **frame** yang bisa dikenali pada link itu, lalu mengirimkannya sebagai sinyal melalui media. **Data Link Layer** menangani frame dan aturan akses lokal. **Physical Layer** menangani representasi data sebagai sinyal dan cara sinyal itu dikirim serta diterima. [1][2]

## Tujuan Belajar

- Membedakan media transmisi, encoding, dan modulasi.
- Menjelaskan fungsi NIC, alamat MAC, frame, dan pemeriksaan error.
- Menelusuri cara switch belajar alamat serta bagaimana ARP menemukan MAC next hop IPv4.
- Membandingkan akses media Ethernet dan Wi-Fi serta menjelaskan batas broadcast VLAN.

## Prasyarat

Kenali link dan topologi dari [[01. Foundations/Computer Science/02. Networking/Networking Fundamentals|Networking Fundamentals]], serta bit, frame, dan paket dari [[01. Foundations/Computer Science/02. Networking/Network Architecture and Models|Network Architecture & Models]].

## 20. Physical Layer Fundamentals

Physical Layer mendefinisikan bagaimana data direpresentasikan sebagai sinyal listrik, cahaya, atau radio. Penerima perlu mengenali simbol dan waktunya untuk memperoleh kembali data digital. Standar fisik menetapkan detail seperti pensinyalan dan laju yang didukung oleh pasangan perangkat dan medianya. Link yang aktif menunjukkan perangkat setempat dapat berkomunikasi melalui media; itu belum membuktikan IP atau layanan di ujung lain berfungsi. [1][2]

## 21. Transmission Media (Copper, Fiber, Wireless)

| Media    | Cara membawa sinyal                                                   | Pertimbangan                                                                                                                |
| -------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Copper   | Perubahan sinyal listrik pada konduktor, misalnya kabel twisted pair. | Praktis untuk koneksi kantor; jarak dan laju bergantung pada standar dan jenis kabel.                                       |
| Fiber    | Cahaya merambat melalui serat optik.                                  | Mendukung jangkauan panjang dengan perangkat optik yang sesuai dan tidak terganggu interferensi elektromagnetik pada serat. |
| Wireless | Gelombang radio merambat tanpa kabel penghubung.                      | Mendukung mobilitas, tetapi kapasitas dipengaruhi interferensi, jarak, penghalang, dan pemakaian kanal bersama.             |

Memilih media berarti mencocokkan kebutuhan jarak, kapasitas, mobilitas, dan kondisi pemasangan dengan standar fisik yang dipakai. [1][2]

## 22. Signal, Encoding & Modulation

**Signal** adalah besaran fisik yang berubah untuk membawa informasi. **Encoding** memetakan bit ke pola atau simbol yang dapat dibedakan penerima; pemetaan juga dapat membantu sinkronisasi. **Modulation** mengubah sifat gelombang pembawa, misalnya amplitudo atau fase, sesuai simbol yang dikirim. Beberapa simbol dapat mewakili lebih dari satu bit, sehingga satuan **baud** (simbol per detik) tidak selalu sama angkanya dengan bit per detik. [1]

## 23. Network Interface Card (NIC)

**NIC** adalah antarmuka perangkat keras untuk mengirim dan menerima data jaringan. NIC dapat terpasang di motherboard, berupa kartu tambahan, atau berbentuk adaptor eksternal. Contohnya, NIC Ethernet mengolah frame dan berkomunikasi dengan bagian **PHY**, yaitu komponen yang berhubungan dengan media fisik. Driver OS menyediakan cara untuk mengirim dan menerima data melalui perangkat itu. [1][2]

## 24. MAC Address

**Media Access Control (MAC) address** adalah alamat yang dipakai protokol link seperti Ethernet dan Wi-Fi untuk mengidentifikasi pengirim dan penerima frame. Format yang umum adalah 48 bit, misalnya `02:00:00:00:00:10`. Alamat dapat ditetapkan secara lokal; MAC tidak selalu permanen. `ff:ff:ff:ff:ff:ff` adalah alamat broadcast Ethernet, untuk semua penerima dalam domain broadcast yang sama. [1][2]

Alamat IP menunjukkan tujuan pada jalur lintas jaringan. Pada Ethernet, MAC tujuan menunjukkan penerima frame di link yang sedang dipakai. Untuk tujuan luar subnet, penerima frame biasanya router next hop, bukan host tujuan akhir. [2][4]

## 25. Ethernet (IEEE 802.3)

**Ethernet** adalah keluarga standar IEEE 802.3 untuk komunikasi yang mencakup aturan MAC dan berbagai teknologi fisik, misalnya Ethernet melalui twisted pair dan fiber. LAN modern sering memakai link point-to-point full-duplex antara host dan switch, sehingga kedua pihak dapat mengirim bersamaan pada link itu. [1][2]

## 26. Wi-Fi (IEEE 802.11)

**Wi-Fi** yang dibahas di sini memakai keluarga IEEE 802.11 untuk wireless LAN. Dalam mode infrastruktur, perangkat klien berasosiasi dengan **access point (AP)**. Klien berbagi waktu transmisi pada kanal radio, sehingga laju yang diterima aplikasi bergantung pada kondisi sinyal dan aktivitas perangkat lain. Frame Wi-Fi memiliki format sendiri; ketika AP menjembatani trafik ke Ethernet, Ethernet memakai format frame Ethernet. [1][2]

## 27. Frames & Frame Structure

Satu frame Ethernet tanpa tag, dengan payload IPv4, dapat disederhanakan menjadi susunan berikut. Contoh berfokus pada isi frame dari alamat tujuan sampai **Frame Check Sequence (FCS)**. [1][2]

```text
MAC tujuan | MAC sumber | EtherType | Payload (paket IPv4) | FCS
```

EtherType menunjukkan protokol yang dibawa, seperti IPv4. Jika yang dipakai adalah field panjang, nilainya menyatakan panjang, bukan EtherType. Frame pendek dapat memerlukan padding, dan frame bertag 802.1Q membawa informasi VLAN. FCS memberi penerima cara memeriksa apakah frame rusak saat diterima. [1][2][5]

## 28. Hubs, Switches & Access Points

- **Hub** adalah repeater multiport: ia mengulang sinyal ke port lain tanpa membaca MAC tujuan. Perangkat pada Ethernet berbasis hub berbagi domain collision.
- **Switch** membaca frame dan meneruskannya berdasarkan alamat MAC tujuan serta konteks VLAN. Link Ethernet yang tersambung ke switch umumnya dapat berjalan full-duplex.
- **Access point** melayani perangkat Wi-Fi dan biasanya menjembatani trafik ke jaringan distribusi, misalnya Ethernet. AP dan router dapat berada dalam satu perangkat rumahan, tetapi fungsi akses nirkabel dan perutean IP berbeda. [1][2][3][5]

## 29. Ethernet Switching & MAC Address Table

Switch belajar dari **MAC sumber** frame yang masuk: ia mencatat port dan VLAN tempat alamat itu terakhir terlihat. Untuk meneruskan frame, switch mencari **MAC tujuan** dalam tabel. Jika tujuan diketahui, frame dikirim ke port yang sesuai. Jika tujuan unicast belum diketahui, switch biasanya melakukan **flooding**: menyalin frame ke port forwarding lain dalam VLAN yang sama. Entri yang tidak diperbarui dapat kedaluwarsa. [3][5]

## 30. ARP (Address Resolution Protocol)

**ARP** mencari alamat link untuk alamat IPv4 pada jaringan lokal, misalnya MAC milik gateway. Jika pemetaan belum tersedia, host menyiarkan ARP Request; perangkat yang memiliki alamat yang dicari biasanya membalas langsung dengan ARP Reply. Host dapat menyimpan pemetaan itu pada cache ARP. Tabel ARP menghubungkan **IPv4 ke MAC**; tabel switch menghubungkan **MAC ke port dalam konteks VLAN**. IPv6 menggunakan **Neighbor Discovery**, bukan ARP. [3][4]

Diagram ini mengikuti ARP saat host A dan B berada di VLAN yang sama. IP B sudah diketahui, tetapi MAC B belum ada di cache A. [3][4][5]

```mermaid
sequenceDiagram
  participant A as Host A
  participant S as Switch
  participant B as Host B
  A->>S: ARP Request broadcast untuk IPv4 B
  Note over S: Pelajari MAC A dari frame masuk
  S->>B: Teruskan broadcast dalam VLAN
  B->>S: ARP Reply unicast berisi MAC B
  Note over S: Pelajari MAC B dari frame masuk
  S->>A: Teruskan balasan ke port A
  A->>S: Frame unicast ke MAC B
  S->>B: Teruskan lewat port B
```

## 31. Error Detection (Checksum & CRC)

**Checksum** adalah nilai pemeriksaan yang dihitung dari data, misalnya dengan penjumlahan pada Internet checksum. **Cyclic Redundancy Check (CRC)** memakai perhitungan polinomial atas bit dan efektif untuk mendeteksi banyak pola error, termasuk error beruntun. Ethernet memakai CRC dalam FCS. Penerima menghitung ulang dan dapat membuang frame yang gagal pemeriksaan. CRC mendeteksi kerusakan yang sesuai dengan kemampuannya; ia bukan mekanisme untuk membuktikan identitas pengirim. [1][2]

## 32. VLAN (Virtual LAN)

**VLAN** membagi LAN yang dijembatani menjadi domain broadcast terpisah. Port yang melayani endpoint biasanya menempatkan frame tanpa tag ke VLAN yang dikonfigurasi. Link antarswitch dapat membawa beberapa VLAN menggunakan tag IEEE 802.1Q untuk menandai keanggotaan frame. Host pada VLAN berbeda biasanya berkomunikasi melalui perangkat routing, dengan kebijakan yang berlaku pada jalur itu. [3][5]

### Contoh Praktis: Bedakan Dua Host di Satu Switch

Host A dan B berada di VLAN 10, sedangkan host C di VLAN 20. ARP broadcast A untuk IPv4 B bisa mencapai B tetapi tidak mencapai C lewat switching biasa. Jika C berada di subnet lain, A memilih rute melalui gateway VLAN 10 dan mencari MAC gateway, bukan MAC C. Pasangan konsep ini membantu membedakan masalah segmentasi VLAN dari masalah routing antar-subnet. [3][4][5]

## 33. CSMA/CD & CSMA/CA

**CSMA** (_Carrier Sense Multiple Access_) mengatur akses ke media bersama dengan memperhatikan apakah media sedang dipakai. Pada Ethernet half-duplex berbasis media bersama, **CSMA/CD** (_Collision Detection_) mendeteksi tabrakan saat transmisi dan menjadwalkan percobaan ulang. Pada Ethernet switch full-duplex modern tidak ada perebutan media semacam itu pada link point-to-point. [1][2]

Wi-Fi memakai mekanisme **CSMA/CA** (_Collision Avoidance_): perangkat memeriksa kanal dan memakai waktu tunggu acak untuk mengurangi peluang tabrakan. Banyak frame unicast memperoleh ACK sebagai konfirmasi penerimaan. Cara ini mengurangi peluang tabrakan; dua perangkat tetap bisa mengirim pada saat yang bertabrakan. [1][2]

## Inti Materi

- Physical Layer membawa sinyal; Data Link Layer membentuk frame dan mengatur komunikasi pada link.
- Switch belajar dari sumber dan meneruskan berdasarkan tujuan; ARP menyediakan pemetaan IPv4 ke MAC next hop lokal.
- Frame Ethernet dan Wi-Fi memiliki format dan kondisi akses media yang berbeda.
- VLAN membatasi broadcast; routing diperlukan untuk mencapai subnet lain.

## Latihan Mandiri

1. Wi-Fi menunjukkan sinyal kuat, tetapi layanan web tidak merespons. Mengapa hasil itu belum membuktikan layanan dapat dijangkau?
2. Switch kosong menerima frame dari A untuk MAC B yang belum dikenal. Alamat siapa yang dipelajari dan ke mana frame diteruskan?
3. A ingin mengirim ke host di luar subnet melalui gateway. MAC siapa yang dicari A dengan ARP?
4. Dua host memakai switch fisik yang sama tetapi VLAN berbeda. Bisakah broadcast Ethernet dari satu VLAN langsung diterima host di VLAN lain?
5. Mengapa link Ethernet full-duplex tidak membutuhkan deteksi collision seperti Ethernet berbasis hub?

<details>
<summary>Kunci jawaban</summary>

1. Indikator sinyal hanya menjelaskan kondisi radio setempat. Alamat IP, rute, DNS, koneksi transport, atau aplikasi masih dapat gagal.
2. Switch belajar MAC A dari port masuk. Karena MAC B belum dikenal, frame biasanya disebarkan ke port forwarding lain dalam VLAN tersebut.
3. MAC gateway pada link lokal. Paket IP tetap membawa tujuan akhir.
4. Tidak melalui switching normal. VLAN memisahkan domain broadcast.
5. Link switch–host full-duplex mendukung pengiriman kedua arah bersamaan tanpa perebutan media bersama seperti pada hub.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/IP Addressing and Network Layer|IP Addressing & Network Layer]] — pemilihan next hop, subnet, dan routing.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — memeriksa link, alamat, dan rute saat terjadi gangguan.

## Referensi

1. Larry L. Peterson dan Bruce S. Davie, _Computer Networks: A Systems Approach_ — [Perspectives on Connecting](https://book.systemsapproach.org/direct/perspective.html), [Encoding](https://book.systemsapproach.org/direct/encoding.html), [Framing](https://book.systemsapproach.org/direct/framing.html), [Error Detection](https://book.systemsapproach.org/direct/error.html), [Multi-Access Networks](https://book.systemsapproach.org/direct/ethernet.html), dan [Wireless Networks](https://book.systemsapproach.org/direct/wireless.html).
2. IEEE, [IEEE 802.3 Ethernet Working Group](https://www.ieee802.org/3/) dan [IEEE 802.11 Wireless LAN Working Group](https://www.ieee802.org/11/), untuk keluarga standar Ethernet dan wireless LAN.
3. Peterson dan Davie, _Computer Networks: A Systems Approach_ — [Switching](https://book.systemsapproach.org/internetworking/switching.html), terutama pembelajaran alamat dan forwarding pada bridge.
4. David C. Plummer, [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826.html) (1982); IETF, [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861.html) (2007), terutama §7.
5. IEEE 802.1, [IEEE 802.1Q: Bridges and Bridged Networks](https://www.ieee802.org/1/pages/802.1Q.html), untuk bridging dan VLAN.

Daftar rujukan umum: [[References & Research Sources]].
