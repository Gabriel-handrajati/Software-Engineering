---
title: IP Addressing & Network Layer
tags:
  - computer-science
  - networking
  - ip-addressing
  - routing
---

## Gambaran Umum

Jika perangkat tujuan tidak berada pada link lokal, paket perlu diteruskan melalui satu atau beberapa router. **Network Layer** menyediakan pengalamatan dan penerusan lintas jaringan. Materi ini mengikuti keputusan itu mulai dari menentukan subnet, memilih next hop, sampai memahami bagaimana router memperoleh rute dari OSPF atau BGP. [1][2][8][10][11]

## Tujuan Belajar

- Membaca alamat IPv4, IPv6, dan prefix CIDR, lalu membagi subnet IPv4 sederhana.
- Menjelaskan fungsi default gateway, konfigurasi alamat, DHCP, NAT, dan ICMP.
- Menelusuri pemilihan rute dan memahami pengaruh MTU pada pengiriman paket.
- Membedakan routing statik, routing dinamis, OSPF, dan BGP.

## Prasyarat

Pahami layer jaringan dan enkapsulasi dari [[01. Foundations/Computer Science/02. Networking/Network Architecture and Models|Network Architecture & Models]], serta frame dan ARP dari [[01. Foundations/Computer Science/02. Networking/Physical and Data Link Layer|Physical & Data Link Layer]].

## 34. Network Layer Fundamentals

**Internet Protocol (IP)** membawa paket dengan alamat sumber dan tujuan. Router membaca informasi tujuan dan memilih cara meneruskan paket ke jaringan atau router berikutnya. Layanan IP bersifat **best effort**: IP tidak menjamin paket tiba, hanya tiba satu kali, atau tiba dalam urutan pengiriman. Aplikasi dan protokol transport dapat menambahkan jaminan yang dibutuhkan. [1][8]

## 35. IP Address

**IP address** adalah alamat logis yang dipakai untuk mengidentifikasi antarmuka atau tujuan sesuai jenis alamatnya. Perangkat dapat memiliki beberapa antarmuka dan beberapa alamat. **Prefix** menyatakan berapa bit awal yang mengidentifikasi suatu blok alamat; informasi itu membantu host dan router menentukan apakah tujuan berada pada jaringan yang terhubung, atau perlu dicapai melalui next hop. IP berbeda dari MAC yang dipakai untuk pengiriman frame pada link. [1][2][8]

## 36. IPv4

IPv4 memakai alamat **32 bit**, lazim ditulis sebagai empat oktet desimal. Dalam `192.0.2.70`, setiap angka mewakili delapan bit dan bernilai `0–255`. IPv4 mendukung unicast (satu tujuan), multicast (kelompok), dan broadcast dalam konteks yang sesuai. `192.0.2.0/24` adalah blok khusus dokumentasi, sehingga alamat contoh ini tidak mewakili alamat layanan publik. [1][12]

## 37. IPv6

IPv6 memakai alamat **128 bit** dalam kelompok heksadesimal. Pada `2001:db8:0:0:0:0:0:25`, nol di depan tiap kelompok boleh dihilangkan dan deret kelompok nol yang berurutan dapat disingkat satu kali dengan `::`, menjadi `2001:db8::25`. IPv6 menggunakan multicast untuk beberapa fungsi yang pada IPv4 memakai broadcast; IPv6 tidak memiliki alamat broadcast. Prefix `2001:db8::/32` dikhususkan untuk dokumentasi. [1][12]

## 38. Public vs. Private IP Address

Alamat IPv4 publik yang dialokasikan untuk penggunaan global dapat dirutekan di Internet jika prefix-nya diumumkan dan diizinkan. **Private-use IPv4** menyediakan blok yang dapat dipakai ulang pada jaringan yang berbeda: `10.0.0.0/8`, `172.16.0.0/12`, dan `192.168.0.0/16`. Alamat privat dapat dirutekan di jaringan internal, tetapi tidak dimaksudkan untuk dirutekan secara global. Alamat di luar tiga blok ini belum tentu publik; ada blok dengan tujuan khusus, seperti alamat dokumentasi dan loopback. [3][12]

## 39. Static vs. Dynamic IP Address

Alamat **static** biasa dikonfigurasi manual agar perangkat memiliki alamat tetap. Alamat **dynamic** diperoleh melalui mekanisme otomatis, misalnya DHCP dengan masa sewa, dan dapat berubah. DHCP juga dapat memberi klien alamat yang konsisten lewat reservasi, meskipun cara konfigurasinya tetap otomatis. IPv6 mendukung **SLAAC** (_Stateless Address Autoconfiguration_), yang memungkinkan host membentuk alamat dengan informasi prefix yang diumumkan router. [4]

## 40. Subnet Mask

**Subnet mask** IPv4 menyatakan bagian prefix dalam bentuk bit `1` berurutan, diikuti bit `0`. `255.255.255.192` berarti ada 26 bit prefix, karena tiga oktet awal masing-masing memiliki delapan bit `1` dan oktet terakhir `192` adalah `11000000`. Operasi **bitwise AND** antara IP dan mask menghasilkan alamat subnet: `192.0.2.70 AND 255.255.255.192 = 192.0.2.64`. [2]

## 41. CIDR Notation

**Classless Inter-Domain Routing (CIDR)** menuliskan panjang prefix sebagai angka setelah garis miring. `192.0.2.64/26` mencakup alamat dengan 26 bit awal yang sama. Karena tersisa 6 bit, blok itu berisi `2⁶ = 64` alamat. Prefix IPv6 juga memakai bentuk ini, contohnya `2001:db8:12::/64`. [1][2]

## 42. Subnetting

**Subnetting** membagi blok menjadi blok yang lebih kecil. Meminjam dua bit dari bagian alamat pada `192.0.2.0/24` menghasilkan empat subnet `/26`: [2]

| Subnet           | Host yang dapat dipakai     | Broadcast     |
| ---------------- | --------------------------- | ------------- |
| `192.0.2.0/26`   | `192.0.2.1`–`192.0.2.62`    | `192.0.2.63`  |
| `192.0.2.64/26`  | `192.0.2.65`–`192.0.2.126`  | `192.0.2.127` |
| `192.0.2.128/26` | `192.0.2.129`–`192.0.2.190` | `192.0.2.191` |
| `192.0.2.192/26` | `192.0.2.193`–`192.0.2.254` | `192.0.2.255` |

Setiap subnet contoh memiliki 62 alamat host, setelah mengurangi alamat subnet dan broadcast. Rumus pengurangan dua ini berlaku untuk contoh subnet broadcast IPv4 biasa; prefix `/31` pada link point-to-point memiliki aturan khusus. [2]

## 43. Default Gateway

**Default gateway** adalah router next hop untuk **default route**, rute yang dipakai bila tidak ada rute lebih spesifik. Dalam konfigurasi Ethernet sederhana, jika host `192.0.2.70/26` memakai `192.0.2.65` sebagai gateway, host bisa menghubungi `192.0.2.90` langsung. Untuk `203.0.113.50` tanpa rute lain, frame ditujukan ke MAC gateway, sedangkan IP tujuan paket tetap `203.0.113.50`. [2][8][12]

## 44. DHCP (Dynamic Host Configuration Protocol)

**DHCP** memasok konfigurasi jaringan, misalnya alamat IPv4, subnet mask, router default, dan DNS. Pertukaran awal DHCPv4 yang umum adalah **Discover → Offer → Request → ACK**: client mencari server, server menawarkan konfigurasi, client meminta konfigurasi yang dipilih, dan server mengonfirmasi. Alamat dinamis memiliki **lease**, yaitu masa berlaku yang dapat diperbarui. Tidak setiap perpanjangan mengulang alur lengkap tersebut. [4]

## 45. NAT & PAT

**Network Address Translation (NAT)** menerjemahkan alamat IP ketika paket melewati perangkat penerjemah. **Port Address Translation (PAT)**, juga disebut **NAPT**, menerjemahkan alamat dan port agar beberapa koneksi bisa berbagi satu alamat eksternal. Perangkat menyimpan pemetaan untuk mengarahkan trafik balasan kembali ke aliran yang tepat. [5]

Misalnya, dua host dapat memakai port lokal yang sama untuk mengakses server yang sama. PAT dapat memberi keduanya port sumber eksternal berbeda. Penerjemahan alamat dan kebijakan firewall adalah fungsi yang berbeda, meski satu perangkat bisa menerapkan keduanya. [5]

## 46. ICMP (Internet Control Message Protocol)

**ICMP** membawa informasi kendali dan kesalahan, seperti **Destination Unreachable** dan **Time Exceeded**. `ping` biasanya memakai **Echo Request** dan **Echo Reply**. ICMPv6 juga menyediakan pesan **Packet Too Big**, yang dipakai untuk menemukan ukuran paket yang dapat melewati jalur. Tidak menerima balasan Echo saja tidak membuktikan layanan tujuan mati; jaringan dapat memperlakukan ICMP dan trafik aplikasi secara berbeda. [6][7]

## 47. IP Packet & Header

Paket IP memiliki **header** dengan informasi untuk pemrosesan, diikuti muatan. IPv4 antara lain membawa alamat sumber dan tujuan, **TTL** yang dibatasi pada setiap hop, field **Protocol** untuk mengenali muatan, serta header checksum. IPv6 memakai header dasar berukuran `40 byte` dengan **Hop Limit** dan **Next Header**, dan dapat membawa header ekstensi. IPv6 tidak memiliki checksum pada header dasar. [1]

## 48. MTU & IP Fragmentation

Dalam konteks IP, **Maximum Transmission Unit (MTU)** suatu link adalah ukuran paket IP terbesar yang dapat dibawa utuh pada link tersebut. **Path MTU** adalah MTU terkecil di sepanjang jalur. Sebagai contoh, paket IP berukuran `1.500 byte` tidak muat utuh melalui hop dengan MTU `1.400 byte`. [1][7]

- **IPv4:** router dapat memfragmentasi bila diizinkan. Jika bit **Don't Fragment (DF)** aktif dan paket terlalu besar, router membuangnya dan biasanya mengirim pesan ICMP yang menyatakan fragmentasi diperlukan.
- **IPv6:** router tidak memfragmentasi paket. Router membuang paket yang terlalu besar dan mengirim ICMPv6 **Packet Too Big**; sumber dapat menyesuaikan ukuran paket atau, jika diperlukan, melakukan fragmentasi sendiri. [1][7]

## 49. Routing & Forwarding

**Routing** menentukan rute yang akan tersedia dari konfigurasi atau informasi protokol. **Forwarding** menerapkan keputusan itu pada paket yang datang. Router mencocokkan IP tujuan, memilih next hop dan antarmuka keluar, lalu meneruskan paket melalui link yang sesuai. Jika tidak ada rute yang cocok, paket dibuang dan router dapat melaporkan kesalahan melalui ICMP. [8][9]

Diagram ini memisahkan sumber informasi rute dari keputusan yang diambil untuk satu paket. [8][9]

```mermaid
flowchart TD
  A["Antarmuka aktif, konfigurasi, dan protokol routing"] --> B["Pilih rute dan siapkan tabel forwarding"]
  P["Paket masuk"] --> C{"Ada rute yang cocok dengan IP tujuan?"}
  B --> C
  C -->|Ya| D["Pilih prefix terpanjang, next hop, dan antarmuka"]
  C -->|Tidak ada rute| E["Buang paket dan laporkan bila sesuai"]
  D --> F["Bungkus paket untuk link berikutnya"]
```

## 50. Routing Tables

Entri rute biasanya memuat prefix tujuan, antarmuka keluar, dan next hop bila diperlukan. Tabel rute menyimpan informasi yang dipilih atau dipelajari; router dapat memakai tabel **forwarding** terpisah untuk lookup paket. **Longest prefix match** memilih prefix paling spesifik di antara entri yang cocok, misalnya `/26` sebelum `/24` sebelum default `/0`. Proses pemilihan di antara beberapa kandidat untuk **prefix yang sama** bergantung pada kebijakan atau metrik yang berlaku. [2][8][9]

### Contoh Praktis: Pilih Rute dan Next Hop

Anggap router memiliki rute `192.0.2.64/26` via R2, `192.0.2.0/24` via R1, dan `0.0.0.0/0` via R3. Paket untuk `192.0.2.70` cocok dengan ketiganya, tetapi memilih R2. Paket untuk `192.0.2.130` memilih R1 karena di luar rentang `/26` tersebut. Paket untuk `203.0.113.50` memakai R3 karena hanya cocok dengan default. [2][8][12]

## 51. Static vs. Dynamic Routing

**Static routing** memakai rute yang ditetapkan secara manual. Ini sederhana untuk jalur yang sedikit dan stabil, tetapi perubahan topologi dapat memerlukan perubahan konfigurasi. **Dynamic routing** memakai protokol yang bertukar informasi dan menyesuaikan rute ketika keadaan berubah. Penyesuaian membutuhkan waktu untuk **convergence**, yaitu saat perangkat mencapai pandangan rute yang konsisten setelah perubahan. [9]

## 52. Routing Algorithms

- **Distance vector:** router bertukar perkiraan jarak atau biaya menuju tujuan dengan tetangga, lalu memperbarui pilihan berdasarkan biaya setempat dan informasi tetangga.
- **Link state:** router mendistribusikan informasi keadaan dan biaya link, membangun peta topologi untuk lingkupnya, lalu menghitung jalur biaya minimum, misalnya dengan algoritme Dijkstra.
- **Path vector:** informasi rute membawa atribut jalur yang dapat dipakai untuk kebijakan dan mendeteksi loop; BGP membawa **AS_PATH**, yaitu daftar AS pada jalur yang diumumkan. [9][10][11]

## 53. OSPF (Open Shortest Path First)

**OSPF** adalah protokol link-state yang umumnya dipakai di dalam satu **Autonomous System (AS)**, yaitu kumpulan jaringan di bawah suatu administrasi dan kebijakan routing bersama. Router bertukar informasi link, lalu menghitung jalur biaya minimum berdasarkan biaya yang dikonfigurasi. OSPF membagi topologi menjadi **area** untuk membatasi lingkup informasi; di dalam satu area, router menghitung jalur berdasarkan peta area itu. OSPFv2 dan OSPFv3 ditentukan dalam spesifikasi berbeda. [10][11]

## 54. BGP (Border Gateway Protocol)

**BGP** bertukar informasi keterjangkauan prefix beserta atribut jalur. **eBGP** bekerja antarsistem otonom, sedangkan **iBGP** mendistribusikan informasi BGP di dalam suatu AS. BGP mempertimbangkan kebijakan operator, sehingga rute yang dipilih tidak selalu memiliki jumlah hop, panjang AS_PATH, atau latensi paling kecil. Contohnya, operator dapat memilih jalur ke suatu prefix lewat penyedia yang lebih diutamakan oleh kebijakannya. [11]

## Inti Materi

- Prefix menentukan cakupan alamat; longest prefix match menentukan rute paling spesifik yang cocok.
- DHCP menyediakan konfigurasi, ARP mencari MAC IPv4 lokal, dan router meneruskan paket ke next hop.
- MTU membatasi ukuran paket; IPv4 dan IPv6 menangani fragmentasi router dengan cara berbeda.
- OSPF membangun rute berbasis biaya dalam lingkupnya, sementara BGP menukar keterjangkauan prefix dengan atribut untuk keputusan berbasis kebijakan.

## Latihan Mandiri

1. Host `192.0.2.70/26` ingin mengirim ke `192.0.2.127`. Apa peran khusus alamat tujuan tersebut dalam subnet itu?
2. Host `192.0.2.70/26` mengirim ke server di subnet lain melalui gateway. Alamat IP siapa yang tetap menjadi tujuan paket, dan MAC siapa yang menjadi tujuan frame pertama?
3. Router tahu `192.0.2.0/24` dan `192.0.2.64/26`. Mana yang dipilih untuk `192.0.2.126`? Bagaimana untuk `192.0.2.128`?
4. Router IPv6 perlu meneruskan paket `1.500 byte` ke link ber-MTU `1.400 byte`. Apa yang terjadi dan siapa yang dapat menyesuaikan ukuran?
5. Tim ingin memilih jalur internal menurut biaya link, dan mengatur prioritas koneksi ke beberapa ISP menurut kebijakan. Protokol apa yang cocok untuk masing-masing kebutuhan?

<details>
<summary>Kunci jawaban</summary>

1. `192.0.2.127` adalah alamat broadcast untuk subnet `192.0.2.64/26`, bukan alamat host biasa.
2. IP tujuan tetap alamat server, sedangkan MAC tujuan frame pertama adalah MAC gateway pada link lokal.
3. `192.0.2.126` memakai `/26`; `192.0.2.128` berada di luar `/26` itu, sehingga memakai `/24`.
4. Router membuang paket dan mengirim ICMPv6 Packet Too Big. Sumber dapat menyesuaikan ukuran paket.
5. OSPF untuk jalur internal berdasarkan biaya. BGP untuk pertukaran keterjangkauan dan kebijakan rute dengan ISP.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/02. Networking/index|Computer Networking]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/02. Networking/Physical and Data Link Layer|Physical & Data Link Layer]] — ARP, switching, dan VLAN.
- [[01. Foundations/Computer Science/02. Networking/Network Operations and Troubleshooting|Network Operations & Troubleshooting]] — memeriksa IP, rute, dan konektivitas dengan alat diagnostik.

## Referensi

1. [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791.html) (1981); IETF, [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200.html) (2017), dan [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291.html) (2006).
2. IETF, [RFC 4632: Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan](https://www.rfc-editor.org/rfc/rfc4632.html) (2006), serta [RFC 3021: Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://www.rfc-editor.org/rfc/rfc3021.html) (2000).
3. IETF, [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918.html) (1996).
4. IETF, [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131.html) (1997), [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132.html) (1997), dan [RFC 4862: IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862.html) (2007).
5. IETF, [RFC 3022: Traditional IP Network Address Translator (Traditional NAT)](https://www.rfc-editor.org/rfc/rfc3022.html) (2001), untuk NAT dan NAPT.
6. [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792.html) (1981); IETF, [RFC 4443: Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc4443.html) (2006).
7. IETF, [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191.html) (1990) dan [RFC 8201: Path MTU Discovery for IP version 6](https://www.rfc-editor.org/rfc/rfc8201.html) (2017).
8. IETF, [RFC 1812: Requirements for IP Version 4 Routers](https://www.rfc-editor.org/rfc/rfc1812.html) (1995), terutama §5.2 untuk forwarding.
9. Larry L. Peterson dan Bruce S. Davie, _Computer Networks: A Systems Approach_ — [Routing](https://book.systemsapproach.org/internetworking/routing.html), untuk distance vector, link state, dan pemilihan rute.
10. IETF, [RFC 2328: OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328.html) (1998) dan [RFC 5340: OSPF for IPv6](https://www.rfc-editor.org/rfc/rfc5340.html) (2008).
11. IETF, [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271.html) (2006), terutama §1.1, §5, dan §9.
12. IETF, [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737.html) (2010) dan [RFC 3849: IPv6 Address Prefix Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc3849.html) (2004).

Daftar rujukan umum: [[References & Research Sources]].
