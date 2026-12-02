---
title: I/O & Device Management
tags:
  - computer-science
  - operating-systems
  - linux
  - device-management
  - io
---

## Gambaran Umum

Saat aplikasi membaca file atau saat USB baru dicolokkan, sistem operasi perlu menjembatani permintaan program dengan perangkat. **I/O** (_input/output_) mencakup pemindahan data masuk atau keluar serta pengelolaan status perangkat. Kernel menyediakan antarmuka bagi program, driver menerjemahkan permintaan, dan controller menjalankan operasi pada perangkat. [1][2][3]

Dengan memahami jalurnya, kamu bisa membedakan masalah seperti perangkat belum terdeteksi, driver belum cocok, atau perangkat sudah tersedia tetapi filesystem-nya belum dipasang.

## Tujuan Belajar

- Menjelaskan alur I/O dan membedakan controller, driver, serta device file.
- Membedakan character device dan block device, serta polling, interrupt, dan DMA.
- Menjelaskan peran buffering, caching, spooling, dan I/O scheduling.
- Menelusuri deteksi perangkat Linux melalui `sysfs`, `udev`, dan perintah baca-saja.

## Prasyarat

Pahami perbedaan kernel dan user space serta fungsi `/dev` dan `/sys` dari [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]]. Contoh pemeriksaan di sini menggunakan Linux; `udevadm` berlaku pada sistem yang menyediakan udev.

## 70. I/O System Architecture

Program biasanya meminta layanan I/O melalui **system call**, misalnya `read()`, daripada mengendalikan perangkat langsung. Untuk pembacaan file biasa pada SSD, permintaan melewati **VFS** (_Virtual File System_, lapisan antarmuka filesystem), filesystem konkret, lapisan block I/O, lalu driver. Diagram ini menggambarkan jalur saat data belum tersedia di cache. [1][2][7]

```text
Aplikasi → read() → VFS / filesystem → block I/O → driver
                                                      ↓ perintah
                                               controller → SSD
```

Jika data sudah ada dalam page cache, pembacaan dapat dilayani dari memori tanpa meminta SSD membaca ulang. Perangkat nonpenyimpanan tidak harus memakai lapisan block I/O; misalnya driver perangkat serial melayani arus byte. [1][2][4]

## 71. Device Controllers

**Device controller** adalah bagian perangkat keras yang menerima perintah, mengatur operasi perangkat, dan melaporkan status. Controller sering menyediakan **register**, yaitu lokasi yang dapat diakses untuk mengirim perintah atau memeriksa keadaan. Ia juga dapat mengelola pemindahan data ke dan dari perangkat. [1]

Contohnya, driver memberi controller penyimpanan permintaan untuk membaca data. Controller menjalankan operasi tersebut dan memberi tahu sistem ketika selesai. Pada SSD, controller bisa menjadi bagian dari perangkat itu sendiri. [1]

## 72. Device Drivers

**Device driver** adalah perangkat lunak yang mengetahui cara berkomunikasi dengan perangkat atau keluarga perangkat. Pada Linux, driver kernel bisa tertanam di kernel atau tersedia sebagai modul. Ketika perangkat ditemukan, kernel dapat mencocokkan informasi perangkat dengan driver yang mendukungnya (**binding**). Driver kemudian dapat melakukan **probe**, yaitu memeriksa dan menyiapkan perangkat tersebut. [1][3]

| Komponen   | Peran                                                                                        |
| ---------- | -------------------------------------------------------------------------------------------- |
| Controller | Menjalankan operasi dan menyediakan status dari sisi perangkat keras.                        |
| Driver     | Mengubah permintaan kernel menjadi perintah yang dipahami controller dan menangani hasilnya. |

Perangkat dapat dideteksi melalui **bus**, seperti USB, sebelum driver berhasil terikat. Karena itu, “terdeteksi” dan “siap dipakai” bukan keadaan yang sama. [3]

## 73. Character Devices vs. Block Devices

Kedua kategori ini menggambarkan antarmuka yang ditawarkan kernel. [1][2][4]

| Aspek                    | Character device                                              | Block device                                                                   |
| ------------------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Cara umum mengakses data | Operasi terhadap aliran byte atau antarmuka khusus perangkat. | Akses penyimpanan menurut blok yang dapat dialamati melalui lapisan block I/O. |
| Contoh                   | Terminal, port serial, `/dev/null`.                           | SSD, hard disk, dan partisinya.                                                |
| Di awal keluaran `ls -l` | `c`                                                           | `b`                                                                            |

Klasifikasi character tidak menjamin perangkat selalu hanya bisa dibaca berurutan; perilakunya bergantung pada driver. Sebaliknya, aplikasi tetap dapat meminta jumlah byte tertentu dari file biasa pada block device: filesystem dan kernel menangani detail blok di bawahnya. [1][2]

## 74. Device Files (`/dev`)

**Device file** atau **device node** adalah entri khusus, biasanya di `/dev`, yang menyediakan jalur akses program ke perangkat. Ia bukan salinan isi perangkat. Kernel membedakan perangkat character dan block menggunakan tipe node serta pasangan **major/minor number**. Secara umum, major memilih kelompok perangkat atau penangan driver, sedangkan minor membedakan perangkat atau fungsi dalam kelompok tersebut. [2][4]

```bash
ls -l /dev/null
```

Perintah itu hanya menampilkan metadata node. `/dev/null` adalah perangkat virtual: pembacaan langsung menghasilkan akhir data, dan data yang ditulis kepadanya dibuang. Tidak semua perangkat memiliki node yang dapat dipakai aplikasi; misalnya antarmuka jaringan umumnya diakses lewat socket dan alat jaringan. [4]

## 75. Polling vs. Interrupt-Driven I/O

| Metode           | Cara mengetahui perangkat siap                                                           | Trade-off                                                                                            |
| ---------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Polling          | CPU atau driver memeriksa status perangkat berulang kali.                                | Bisa responsif jika perangkat segera siap, tetapi pemeriksaan yang terus berjalan memakan waktu CPU. |
| Interrupt-driven | Perangkat memberi notifikasi melalui interrupt; kernel menjalankan penangan yang sesuai. | CPU bisa mengerjakan hal lain sambil menunggu, tetapi menangani banyak interrupt juga punya biaya.   |

Keduanya dapat dipadukan. Pada jaringan Linux, **NAPI** dapat menggunakan interrupt sebagai pemicu awal lalu melakukan polling untuk memproses sejumlah event dalam satu putaran. Ini mengurangi kebutuhan menangani satu notifikasi terpisah untuk setiap pekerjaan. [1][5]

## 76. Direct Memory Access (DMA)

**DMA** memungkinkan perangkat atau mesin transfer memindahkan data antara perangkat dan memori tanpa CPU menyalin setiap byte. Driver tetap menyiapkan buffer dan pemetaan alamat, memulai operasi, dan memeriksa kapan transfer selesai. [1][6]

Sebagai ilustrasi pembacaan dari perangkat:

1. Driver menyiapkan area memori tujuan.
2. Controller memindahkan data ke area itu melalui DMA.
3. Driver mengetahui bahwa data siap, misalnya melalui interrupt, lalu melanjutkan pemrosesan.

DMA menjawab **siapa yang memindahkan data**. Interrupt atau polling menjawab **bagaimana sistem mengetahui status operasi**. DMA dapat dipakai bersama salah satunya. [1][6]

## 77. I/O Buffering, Caching & Spooling

Ketiganya dapat melibatkan penyimpanan sementara, tetapi menyelesaikan masalah yang berbeda. [1][2][8]

| Teknik    | Tujuan                                                                           | Contoh                                                      |
| --------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Buffering | Menampung data sementara untuk menyesuaikan laju atau ukuran transfer.           | Mengumpulkan data dari beberapa operasi tulis kecil.        |
| Caching   | Menyimpan data yang mungkin dipakai lagi agar akses berikutnya lebih cepat.      | Page cache menyimpan data file yang sudah dibaca.           |
| Spooling  | Mengantrekan pekerjaan agar perangkat atau layanan dapat memprosesnya saat siap. | Print spooler menyimpan job cetak saat printer masih sibuk. |

Buffer dan cache dapat tumpang tindih dalam implementasi. Pada penyimpanan, keberhasilan `write()` juga belum tentu berarti data sudah mencapai media; data bisa masih menunggu pengiriman. Jika aplikasi perlu memastikan data tersimpan, diperlukan langkah sinkronisasi yang sesuai, seperti `fsync()`. [8]

## 78. I/O Scheduling

**I/O scheduling** menentukan bagaimana permintaan yang menunggu dipilih atau diurutkan. Pada block I/O, scheduler dapat menggabungkan permintaan yang berdekatan atau membatasi lamanya suatu permintaan menunggu. Sasaran utamanya bisa berbeda: **latency** adalah waktu menyelesaikan satu permintaan, sedangkan **throughput** adalah jumlah data atau pekerjaan yang diselesaikan per satuan waktu. [7]

Linux menggunakan **blk-mq**, mekanisme antrean block I/O yang dapat menyalurkan permintaan dari antrean perangkat lunak ke antrean pengiriman perangkat. Pilihan scheduler bergantung pada perangkat dan sistem; contohnya `mq-deadline`, atau `none` jika tidak memakai scheduler I/O tambahan. `none` tidak berarti perangkat tidak memiliki antrean. [7]

## 79. Device Discovery & Hotplug

**Device discovery** adalah proses menemukan perangkat dan mendaftarkannya ke model perangkat OS. **Hotplug** berarti perangkat dapat ditambah atau dilepas ketika sistem sedang berjalan, jika bus, perangkat, dan driver mendukungnya. Saat USB penyimpanan dipasang, bus mengidentifikasi perangkat, kernel mencari driver yang cocok, lalu perangkat storage dapat muncul sebagai block device. [3][4][9]

Mendeteksi perangkat, membuat node, dan memasang filesystem (**mount**) adalah tahap berbeda. Sebuah disk bisa sudah terlihat di `lsblk` tanpa ada filesystem yang terpasang. Hotplug juga tidak menjamin aman langsung dicabut saat penulisan belum selesai; gunakan unmount atau fitur eject yang sesuai sebelum melepas penyimpanan. [8][9]

## 80. udev & sysfs

**sysfs** adalah filesystem virtual yang biasanya dipasang di `/sys`. Kernel menampilkan objek perangkat, hubungan, dan atributnya di sana. **udev** bekerja di user space: menerima **uevent** (notifikasi perangkat dari kernel) dan menerapkan aturan, misalnya menyesuaikan izin node atau membuat symlink bernama stabil. Pada sistem Linux umum, kernel menyediakan node awal melalui `devtmpfs`, lalu udev dapat melengkapinya. [4][9]

```text
Perangkat terpasang
  → kernel mendaftarkan perangkat dan memperbarui /sys
  → kernel mengirim uevent
  → udev menerapkan aturan, misalnya menambah symlink di /dev
```

`/sys` dipakai untuk memahami **atribut atau keadaan** perangkat. `/dev` menyediakan **node akses** bagi perangkat yang memiliki antarmuka tersebut. Keduanya bukan direktori yang saling menggantikan. [4][9]

## Contoh Praktis: Periksa Deteksi Perangkat Tanpa Menulis ke Disk

Pada Linux dengan udev, gunakan perintah berikut untuk membaca daftar block device dan mengamati event. Keluar dari `udevadm monitor` dengan **Ctrl+C**. [9]

```bash
lsblk -o NAME,TYPE,SIZE,TRAN,MOUNTPOINTS
udevadm monitor --kernel --udev --subsystem-match=block
```

Gunakan `lsblk` sebelum dan sesudah memasang perangkat untuk membandingkan daftar. Kolom `MOUNTPOINTS` yang kosong pada partisi berarti `lsblk` tidak menunjukkan filesystem yang terpasang di sana. Pada monitor, event `KERNEL` menunjukkan notifikasi kernel, sedangkan event `UDEV` muncul setelah udev memprosesnya. Pemeriksaan ini membantu membedakan “belum terdeteksi” dari “sudah terdeteksi, tetapi belum dipasang”. [9]

## Kesalahan Umum

- **Menyamakan driver dengan controller.** Driver adalah perangkat lunak; controller mengendalikan operasi perangkat dari sisi perangkat keras.
- **Mengira DMA menggantikan interrupt.** DMA memindahkan data; interrupt dapat melaporkan kemajuan atau penyelesaian.
- **Menganggap file di `/dev` menyimpan isi perangkat.** Device node adalah antarmuka akses.
- **Menganggap disk yang terdeteksi pasti sudah dipasang.** Discovery membuat perangkat dikenal; mount memasukkan filesystem ke hierarki direktori.

## Inti Materi

- Kernel menyediakan jalur I/O bagi program; driver dan controller menangani detail perangkat.
- Polling dan interrupt melaporkan status, sedangkan DMA membantu memindahkan data.
- Buffer, cache, spool, dan scheduler memecahkan kebutuhan berbeda dalam aliran I/O.
- Pada Linux, `sysfs` memperlihatkan perangkat dan atributnya; udev memproses perubahan perangkat dan menerapkan aturan user space.

## Latihan Mandiri

1. Aplikasi membaca file dua kali dan pembacaan kedua tidak memicu akses SSD. Lapisan apa yang mungkin melayaninya?
2. Mengapa sebuah perangkat bisa muncul pada tahap discovery tetapi belum siap untuk operasi I/O?
3. Driver menggunakan DMA, lalu menerima interrupt saat selesai. Tugas apa yang dilakukan DMA dan apa yang dilakukan interrupt?
4. Printer sedang sibuk, tetapi sistem tetap menerima lima dokumen cetak. Teknik apa yang menyimpan pekerjaan itu, dan mengapa ini berbeda dari caching?
5. `lsblk` menampilkan disk USB dan partisinya, tetapi `MOUNTPOINTS` pada partisi kosong. Apa yang telah berhasil, dan apa yang belum ditunjukkan oleh hasil itu?

<details>
<summary>Kunci jawaban</summary>

1. Page cache dapat memberi data dari memori, sehingga sistem tidak perlu meminta SSD membacanya ulang.
2. Bus dan kernel mungkin sudah mengenali perangkat, tetapi binding ke driver atau inisialisasi driver bisa belum berhasil.
3. DMA memindahkan data antara perangkat dan memori. Interrupt memberi notifikasi kepada CPU atau kernel bahwa operasi telah selesai.
4. Spooling mengantrekan pekerjaan yang menunggu perangkat. Caching menyimpan data agar akses berikutnya lebih cepat.
5. Kernel telah mengenali disk dan partisinya. Keluaran belum menunjukkan filesystem yang dipasang pada partisi tersebut.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]] — pengenalan `/dev`, `/sys`, dan perintah pemeriksaan Linux.
- [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] — kontrol akses ke file dan perangkat.
- [[01. Foundations/Computer Science/01. Operating Systems/Boot Process and System Initialization|Boot Process & System Initialization]] — peran driver dan perangkat penyimpanan saat boot.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Bab 36: I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf), §36.1–36.7: arsitektur I/O, controller, polling, interrupt, DMA, dan driver.
2. The Linux Kernel Documentation — [Overview of the Linux Virtual File System](https://docs.kernel.org/filesystems/vfs.html), bagian _Introduction_, _Address Space Object_, dan _File Object_.
3. The Linux Kernel Documentation — [Driver Binding](https://docs.kernel.org/driver-api/driver-model/binding.html), bagian pencocokan driver dan pemanggilan `probe`.
4. The Linux Kernel Documentation — [Linux Allocated Devices](https://docs.kernel.org/admin-guide/devices.html), major/minor dan kategori perangkat; Linux kernel — [`devtmpfs.c`](https://github.com/torvalds/linux/blob/master/drivers/base/devtmpfs.c), penyediaan node awal; Linux man-pages — [`null(4)`](https://man7.org/linux/man-pages/man4/null.4.html).
5. The Linux Kernel Documentation — [NAPI](https://docs.kernel.org/networking/napi.html), bagian _Basic Operation_.
6. The Linux Kernel Documentation — [Dynamic DMA Mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html), bagian pemetaan alamat dan buffer DMA.
7. The Linux Kernel Documentation — [Multi-Queue Block I/O Queueing Mechanism](https://docs.kernel.org/block/blk-mq.html) dan [Switching Scheduler](https://docs.kernel.org/block/switching-sched.html).
8. OpenPrinting — [Overview of CUPS](https://openprinting.github.io/cups/doc/overview.html), antrean cetak; Linux man-pages — [`write(2)`](https://man7.org/linux/man-pages/man2/write.2.html) dan [`fsync(2)`](https://man7.org/linux/man-pages/man2/fsync.2.html), status penulisan dan sinkronisasi data.
9. The Linux Kernel Documentation — [sysfs](https://docs.kernel.org/filesystems/sysfs.html); systemd Project — [`udev(7)`](https://www.freedesktop.org/software/systemd/man/latest/udev.html) dan [`udevadm(8)`](https://www.freedesktop.org/software/systemd/man/latest/udevadm.html), khususnya `monitor`; util-linux — [`lsblk(8)`](https://man7.org/linux/man-pages/man8/lsblk.8.html), untuk daftar perangkat dan mount point.

Daftar rujukan umum: [[References & Research Sources]].
