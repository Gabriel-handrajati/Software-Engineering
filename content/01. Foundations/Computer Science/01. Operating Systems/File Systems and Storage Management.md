---
title: File Systems & Storage Management
tags:
  - computer-science
  - operating-systems
  - linux
  - filesystem
  - storage
---

## Gambaran Umum

Ketika program membuka `laporan.txt`, ia bekerja dengan nama file dan urutan byte. Sistem operasi perlu menerjemahkan nama itu menjadi objek, menyimpan metadata, dan menemukan data yang diperlukan. **File system** menyediakan aturan untuk pekerjaan tersebut. Pada Linux, beberapa filesystem dapat dipasang ke satu pohon direktori yang sama. [1][5]

Pemahaman ini berguna untuk mendiagnosis masalah penyimpanan: file belum tentu hilang ketika mount point berubah, penulisan yang berhasil belum tentu bertahan setelah listrik padam, dan RAID tidak menggantikan backup.

## Tujuan Belajar

- Menjelaskan hubungan nama file, inode, file descriptor, dan path.
- Membedakan VFS, filesystem, mount point, partisi, dan block device.
- Menjelaskan alokasi ruang, page cache, journaling, dan pemulihan setelah crash.
- Membedakan hard link, symbolic link, dan beberapa tingkat RAID.

## Prasyarat

Pahami `/`, path, dan perintah dasar Linux dari [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]]. Dasar block device dan alur request penyimpanan dibahas di [[01. Foundations/Computer Science/01. Operating Systems/I-O and Device Management|I/O & Device Management]].

## 53. What Is a File System?

**File system** atau filesystem menentukan bagaimana file, direktori, dan metadata diatur dan diakses. Pada filesystem berbasis disk seperti ext4, format juga menetapkan struktur untuk menyimpan data dan mencatat blok yang masih kosong. Di Linux ada pula filesystem virtual seperti `/proc`, yang menampilkan informasi kernel tanpa menyimpannya sebagai file biasa di disk. [1][5][6]

## 54. File & Directory Abstraction

**File biasa** tampak bagi program sebagai urutan byte. Program dapat membaca byte pada posisi tertentu tanpa mengetahui blok mana yang menyimpannya. **Direktori** mengelompokkan nama yang merujuk ke file atau subdirektori. Ini disebut **abstraksi** karena antarmuka menyembunyikan detail penyimpanan dari pemakai. [1][4]

## 55. File Metadata & Inodes

**Metadata** menjelaskan objek, misalnya tipe, ukuran, pemilik, mode izin, timestamp, dan jumlah hard link. Pada filesystem Unix-like seperti ext4, **inode** adalah struktur metadata yang juga membantu menemukan data file. Nama file biasanya berada pada entri direktori, terpisah dari inode. Karena itu, beberapa nama bisa menunjuk inode yang sama. [1][2][6]

Nomor inode hanya unik **di dalam filesystem-nya**. Jika membandingkan dua file yang mungkin berada pada filesystem berbeda, cek identitas filesystem dan nomor inode sekaligus. [2]

## 56. File Descriptors & Open File Tables

**File descriptor** (FD) adalah nomor kecil dalam tabel descriptor suatu proses. FD merujuk ke **open file description**, yaitu entri kernel yang antara lain menyimpan offset baca/tulis saat ini dan status pembukaan file. Diagram ini menunjukkan dua cara dua FD dapat terhubung ke satu file. [3]

```text
FD 3 ─┐
      ├─ open file description A (offset bersama) ─┐
FD 4 ─┘  dibuat lewat dup(3)                        ├─ objek file yang sama
FD 5 ─── open file description B (offset sendiri) ─┘
         dibuat lewat open() terpisah
```

Jika `read()` lewat FD `3` memajukan offset, pembacaan lewat FD `4` akan memakai offset baru yang sama. `open()` terpisah membuat entri baru sehingga offset FD `5` tidak ikut berubah. Nomor FD sendiri bukan nomor inode. [2][3]

## 57. File Operations (`open`, `read`, `write`, `close`)

| Operasi           | Fungsi                                                                                       |
| ----------------- | -------------------------------------------------------------------------------------------- |
| `open(path, ...)` | Membuka objek berdasarkan path dan menghasilkan FD jika berhasil.                            |
| `read(fd, ...)`   | Menyalin byte dari file ke buffer program dan mengembalikan jumlah yang dibaca.              |
| `write(fd, ...)`  | Mengirim byte dari buffer program dan mengembalikan jumlah yang berhasil ditulis.            |
| `close(fd)`       | Melepaskan FD dari proses; pemakai lain mungkin masih memegang referensi ke entri yang sama. |

Untuk permintaan baca berukuran bukan nol pada file biasa, hasil `0` menandakan akhir file. `read()` atau `write()` bisa memindahkan lebih sedikit byte daripada yang diminta. Keberhasilan `write()` atau `close()` tidak otomatis berarti data sudah tersimpan tahan crash. [3]

## 58. Directory Structure & Path Resolution

**Path resolution** adalah proses menelusuri komponen nama dari kiri ke kanan. Path absolut seperti `/var/log/app.log` mulai dari akar `/`. Path relatif seperti `logs/app.log` pada operasi biasa mulai dari direktori kerja proses. `.` merujuk direktori saat ini dan `..` merujuk induk menurut aturan penelusuran. [4]

Kernel dapat mengikuti symbolic link atau menyeberang ke filesystem yang terpasang di suatu direktori. Izin `x` pada direktori diperlukan untuk menelusuri komponen path, sehingga file yang dapat dibaca tetap bisa tidak terjangkau dari path tertentu. [4]

## 59. Virtual File System (VFS)

**VFS** adalah lapisan kernel Linux yang menyediakan antarmuka operasi file bersama untuk berbagai filesystem. Linux dapat meneruskan pembacaan ke ext4, XFS, atau implementasi lain tanpa mengubah cara aplikasi memanggil `read()`. [5]

VFS memakai objek seperti **dentry** untuk pengaitan nama dan **inode** untuk mewakili objek filesystem. Implementasi konkret menentukan bagaimana lookup nama dan akses data dilakukan. VFS sendiri bukan format yang ditulis ke disk. [5]

## 60. Mounting & Mount Points

**Mounting** menghubungkan akar suatu filesystem ke pohon direktori. Direktori tempat ia terhubung disebut **mount point**. Misalnya, jika filesystem USB dipasang di `/media/usb`, membaca path itu akan menampilkan isi filesystem USB. Isi lama pada direktori mount point tertutup selama mount aktif; mount tidak menghapusnya. [4][5]

Satu sistem bisa memiliki beberapa filesystem, seperti ext4 pada `/`, filesystem eksternal pada `/media/usb`, dan procfs pada `/proc`. Mount mengubah cara path ditelusuri, tidak membuat filesystem baru. [5]

## 61. File System Types (ext4, XFS, Btrfs, FAT, NTFS)

Tabel ini membandingkan fitur yang membantu menentukan format sesuai kebutuhan dan dukungan platform. [6][7]

| Tipe  | Ciri utama                                                                   | Pertimbangan                                                                                                   |
| ----- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| ext4  | Filesystem Linux dengan extents dan journal.                                 | Pilihan umum untuk penyimpanan Linux; perilaku journaling data bergantung pada mode.                           |
| XFS   | Filesystem dengan journaling metadata, dirancang untuk skalabilitas.         | Pertimbangkan dukungan alat dan kebutuhan beban kerja.                                                         |
| Btrfs | Copy-on-write, mendukung snapshot serta checksum data dan metadata.          | Snapshot membantu mempertahankan keadaan sebelumnya; snapshot pada media yang sama bukan backup terpisah.      |
| FAT32 | Varian FAT yang luas kompatibilitasnya; satu file harus kurang dari `4 GiB`. | Cocok untuk pertukaran jika perangkat tidak mendukung format lain dan batas ukuran file tidak menjadi masalah. |
| NTFS  | Filesystem Windows dengan ACL dan journaling metadata.                       | Periksa dukungan driver jika file akan dibaca dan ditulis dari OS lain.                                        |

**Copy-on-write** menulis salinan blok yang berubah sebelum memperbarui referensi ke versi baru. **Snapshot** mempertahankan tampilan data pada suatu keadaan, dengan berbagi blok yang belum berubah jika implementasinya mendukung. [7]

## 62. Disk Partitioning & Formatting

**Partitioning** membagi ruang disk menjadi rentang alamat yang dicatat dalam tabel partisi seperti GPT atau MBR. **Formatting** membangun struktur filesystem pada target penyimpanan, misalnya pada satu partisi. Setelah itu, **mounting** mengaitkan filesystem dengan path yang bisa dipakai aplikasi. [5][8]

```text
Disk → tabel partisi → partisi → filesystem yang dibuat saat format
                                             ↓ mount
                                          /media/data
```

Diagram menunjukkan contoh umum, bukan syarat bahwa setiap filesystem harus berada pada partisi disk fisik. Mengubah tabel partisi atau memformat target dapat membuat data lama tidak dapat diakses. Periksa disk dan filesystem dengan perintah baca-saja sebelum mengubah layout. [8][13]

## 63. File Allocation & Free-Space Management

**File allocation** menentukan blok mana yang menyimpan data file. Sebuah **extent** menggambarkan satu rentang blok berurutan, sehingga filesystem tidak harus mencatat alamat terpisah untuk setiap blok pada rentang itu. Contoh ext4: sebuah extent dapat memetakan sepuluh blok file berturut-turut ke sepuluh blok penyimpanan berturut-turut. [1][6]

Filesystem juga harus mencatat ruang kosong. **Bitmap** memakai satu bit per unit yang dilacak untuk menyatakan apakah unit tersebut tersedia. Ext4 memakai bitmap blok dan inode pada kelompok bloknya. Jika ruang kosong tersebar, satu file dapat membutuhkan beberapa extent terpisah; ini salah satu bentuk fragmentasi. [1][6]

## 64. Journaling & Crash Consistency

**Crash consistency** membahas keadaan data dan metadata jika sistem berhenti di tengah pembaruan. Misalnya, pembuatan file memerlukan perubahan pada direktori, inode, dan catatan blok kosong. **Journal** mencatat pembaruan dalam transaksi sehingga filesystem dapat memutar ulang perubahan yang sudah tercatat lengkap setelah crash. [6][9]

Yang dicatat bergantung pada filesystem dan mode. Pada ext4, `data=ordered` mencatat metadata ke journal dan menulis data terkait ke lokasi penyimpanannya sebelum transaksi metadata di-commit. Journal membantu menjaga konsistensi struktur filesystem; ia tidak menjamin semua perubahan terbaru aplikasi sudah tersimpan dan bukan salinan cadangan. [6][9]

## 65. File System Recovery (`fsck`)

Pemulihan dapat mencakup **journal replay** untuk menerapkan transaksi yang sudah tercatat dan **pemeriksaan konsistensi** untuk mencari struktur yang tidak cocok. `fsck` di Linux adalah antarmuka yang memilih pemeriksa sesuai tipe filesystem; ext4, misalnya, memakai `e2fsck`. Alat serta langkah pemulihan bergantung pada format, jadi jangan menganggap satu perintah cocok untuk semua filesystem. [10]

Alat repair dapat mengubah metadata. Pemeriksaan dan perbaikan perlu mengikuti dokumentasi format; misalnya `e2fsck` umumnya tidak aman dijalankan pada filesystem yang masih terpasang. Pemulihan struktur filesystem juga berbeda dari mengembalikan isi file yang sudah hilang. [10]

## 66. Hard Links & Symbolic Links

| Aspek                    | Hard link                                    | Symbolic link                                                 |
| ------------------------ | -------------------------------------------- | ------------------------------------------------------------- |
| Yang dirujuk             | Objek yang sama melalui inode yang sama.     | Path target yang disimpan sebagai teks.                       |
| Melintasi filesystem     | Tidak bisa.                                  | Bisa jika path target dapat dijangkau.                        |
| Jika nama target dihapus | Nama hard link lain masih menunjuk ke objek. | Bisa menjadi _dangling link_ jika path target tidak lagi ada. |

Hard link lain bukan salinan independen: perubahan isi melalui satu nama terlihat melalui nama lainnya. Symbolic link relatif ditafsirkan dari direktori tempat link berada. Menghapus nama lewat `unlink` juga tidak langsung membebaskan objek jika masih ada hard link lain atau proses masih menahannya terbuka. [4][11]

## 67. Page Cache & Buffer Cache

**Page cache** Linux menyimpan data file dalam memori untuk pembacaan dan penulisan biasa. Pembacaan berikutnya bisa dilayani tanpa akses ulang ke perangkat. Data yang sudah berubah di memori tetapi belum dikirim ke penyimpanan disebut **dirty**. [12]

**Buffer cache** adalah istilah untuk penyimpanan sementara yang berorientasi pada blok. Dalam Linux modern, struktur seperti _buffer head_ dapat melacak bagian blok yang berkaitan dengan page cache; jangan menganggap selalu ada dua salinan data file di dua cache independen. Untuk kebutuhan ketahanan data, `fsync()` meminta sinkronisasi file; pada Linux, entri direktori yang baru dibuat bisa memerlukan sinkronisasi direktori secara terpisah. [12]

## 68. Block Layer & Storage Devices

**Block layer** berada di bawah filesystem untuk penyimpanan berbasis blok. Ia menangani request baca/tulis dan meneruskannya ke driver perangkat. Pada Linux, `blk-mq` mengelola antrean request. Filesystem menentukan **blok mana** yang memuat data, sedangkan block layer membantu mengatur **bagaimana request ke perangkat dikirim**. [5][13]

```text
Aplikasi → VFS → filesystem → block layer → driver → SSD / HDD
                 ↕
             page cache
```

Diagram ini menyederhanakan jalur file biasa pada perangkat blok; pembacaan yang sudah dipenuhi oleh page cache tidak harus mencapai perangkat.

## 69. RAID & Storage Redundancy

**RAID** (_Redundant Array of Independent Disks_) menggabungkan beberapa perangkat penyimpanan. **Striping** menyebar data ke beberapa disk, **mirroring** menyimpan salinan, dan **parity** menyimpan informasi tambahan untuk menghitung ulang data jika disk gagal. Tidak semua tingkat RAID memberi redundansi. [14]

| Tingkat | Cara menyusun data                                    | Toleransi kegagalan disk pada susunan umum                                                    |
| ------- | ----------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| RAID 0  | Striping tanpa redundansi.                            | Tidak ada.                                                                                    |
| RAID 1  | Mirroring.                                            | Satu disk pada mirror dua disk.                                                               |
| RAID 5  | Striping dengan satu set parity terdistribusi.        | Satu disk.                                                                                    |
| RAID 6  | Striping dengan dua set parity terdistribusi.         | Dua disk.                                                                                     |
| RAID 10 | Striping di atas pasangan mirror pada susunan klasik. | Satu disk per pasangan; kehilangan kedua disk pada satu pasangan menyebabkan kehilangan data. |

Dengan empat disk masing-masing `1 TB`, kapasitas nominal RAID 5 sekitar `3 TB` dan RAID 6 sekitar `2 TB`, sebelum overhead. Pilih berdasarkan toleransi terhadap kegagalan, kapasitas, dan performa. RAID membantu menghadapi kegagalan disk; backup diperlukan untuk memulihkan data yang terhapus atau versi lama. [14]

## Contoh Praktis: Kenali Penyimpanan untuk Direktori Kerja

Perintah Linux berikut membaca informasi filesystem dan metadata tanpa mengubah penyimpanan. [2][8][13]

```bash
findmnt --target "$PWD" --output TARGET,SOURCE,FSTYPE,OPTIONS
lsblk -f
stat --format='device=%d inode=%i links=%h path=%n' -- .
```

`findmnt` menunjukkan filesystem yang menampung direktori kerja. `lsblk -f` menunjukkan perangkat blok dan informasi filesystem yang tersedia. `stat` menunjukkan identitas perangkat, nomor inode, dan jumlah hard link dari objek `.`. Jika `findmnt` menunjukkan filesystem virtual atau jaringan, `SOURCE`-nya tidak harus muncul sebagai perangkat blok di `lsblk`.

## Kesalahan Umum

- **Menyamakan nama file, inode, dan FD.** Nama adalah entri direktori; inode mewakili objek; FD adalah pegangan proses setelah membuka file.
- **Menganggap mount menghapus isi direktori.** Isi lama biasanya hanya tertutup sampai filesystem dilepas.
- **Menganggap journal menjamin semua perubahan terbaru tersimpan.** Journal menjaga konsistensi sesuai mode, sedangkan aplikasi punya kebutuhan sinkronisasi sendiri.
- **Menganggap RAID adalah backup.** Redundansi disk tidak menyediakan versi lama yang terpisah.

## Inti Materi

- Aplikasi memakai path dan FD, sementara kernel mengelola objek file, metadata, dan pemetaan blok.
- Partisi membagi ruang, format membuat filesystem, dan mount mengaitkannya dengan pohon direktori.
- Cache mempercepat akses; journaling dan alat recovery menangani konsistensi setelah gangguan.
- Hard link berbagi objek, symbolic link menyimpan path, dan redundansi RAID melindungi dari jenis kegagalan yang terbatas.

## Latihan Mandiri

1. Program membuka file sekali, lalu menggandakan FD-nya dengan `dup()`. Setelah membaca lewat FD pertama, apakah offset FD kedua ikut berubah? Bagaimana jika ia membuka file lagi dengan `open()`?
2. Direktori `/media/data` sudah berisi file. Apa yang terjadi pada file itu ketika filesystem lain di-mount di sana?
3. Jika satu nama dihapus, kenapa hard link lain masih dapat dibuka tetapi symlink yang menunjuk ke nama itu bisa gagal?
4. Program berhasil `write()` dan `close()`, lalu listrik padam. Mengapa keberadaan journal belum membuktikan data terbaru tersimpan?
5. Dengan empat disk masing-masing `2 TB`, berapa kapasitas nominal RAID 5 dan RAID 6? Mana yang dapat menoleransi kegagalan dua disk?

<details>
<summary>Kunci jawaban</summary>

1. FD dari `dup()` berbagi open file description, sehingga offset ikut berubah. `open()` terpisah membuat offset independen.
2. Isi lama tertutup selama filesystem yang baru dipasang. Setelah dilepas, isi lama kembali terlihat jika tidak ada perubahan lain.
3. Hard link menunjuk ke objek yang sama melalui inode, sedangkan symlink menyimpan path. Menghapus nama target bisa membuat path itu tidak bisa ditemukan.
4. Keluaran bisa masih ada di cache saat listrik padam. Journal mencakup pembaruan sesuai mode filesystem, bukan jaminan bahwa setiap byte terbaru sudah mencapai penyimpanan.
5. RAID 5: sekitar `6 TB`; RAID 6: sekitar `4 TB`, sebelum overhead. RAID 6 dapat menoleransi kegagalan dua disk.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/I-O and Device Management|I/O & Device Management]] — antrean I/O, driver, dan deteksi perangkat.
- [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] — izin file, penelusuran direktori, dan ACL.
- [[01. Foundations/Computer Science/01. Operating Systems/Boot Process and System Initialization|Boot Process & System Initialization]] — peran root filesystem dan mount saat boot.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Files and Directories](https://pages.cs.wisc.edu/~remzi/OSTEP/file-intro.pdf) dan [File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf).
2. Linux man-pages — [`inode(7)`](https://man7.org/linux/man-pages/man7/inode.7.html), bagian _Inode metadata_; GNU Project — [GNU Coreutils Manual: `stat`](https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html).
3. Linux man-pages — [`open(2)`](https://man7.org/linux/man-pages/man2/open.2.html), [`dup(2)`](https://man7.org/linux/man-pages/man2/dup.2.html), [`read(2)`](https://man7.org/linux/man-pages/man2/read.2.html), [`write(2)`](https://man7.org/linux/man-pages/man2/write.2.html), dan [`close(2)`](https://man7.org/linux/man-pages/man2/close.2.html).
4. Linux man-pages — [`path_resolution(7)`](https://man7.org/linux/man-pages/man7/path_resolution.7.html), langkah pencarian path dan izin direktori.
5. The Linux Kernel Documentation — [Overview of the Linux Virtual File System](https://docs.kernel.org/filesystems/vfs.html), bagian dentry dan inode; util-linux — [`mount(8)`](https://man7.org/linux/man-pages/man8/mount.8.html).
6. The Linux Kernel Documentation, ext4 — [High Level Design](https://docs.kernel.org/filesystems/ext4/overview.html), [The Contents of `inode.i_block`](https://docs.kernel.org/filesystems/ext4/ifork.html), [Block and inode Bitmaps](https://docs.kernel.org/filesystems/ext4/bitmaps.html), dan [Journal (jbd2)](https://docs.kernel.org/filesystems/ext4/journal.html).
7. The Linux Kernel Documentation — [XFS Logging Design](https://docs.kernel.org/filesystems/xfs/xfs-delayed-logging-design.html); [Btrfs Documentation: Introduction](https://btrfs.readthedocs.io/en/latest/Introduction.html); Microsoft Learn — [File System Functionality Comparison](https://learn.microsoft.com/en-us/windows/win32/fileio/filesystem-functionality-comparison), untuk FAT32 dan NTFS.
8. util-linux — [`fdisk(8)`](https://man7.org/linux/man-pages/man8/fdisk.8.html), [`mkfs(8)`](https://man7.org/linux/man-pages/man8/mkfs.8.html), dan [`findmnt(8)`](https://man7.org/linux/man-pages/man8/findmnt.8.html).
9. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Crash Consistency: FSCK and Journaling](https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf).
10. util-linux — [`fsck(8)`](https://man7.org/linux/man-pages/man8/fsck.8.html); e2fsprogs — [`e2fsck(8)`](https://man7.org/linux/man-pages/man8/e2fsck.8.html), untuk journal replay dan batas pemeriksaan filesystem yang masih terpasang.
11. Linux man-pages — [`symlink(7)`](https://man7.org/linux/man-pages/man7/symlink.7.html) dan [`unlink(2)`](https://man7.org/linux/man-pages/man2/unlink.2.html).
12. The Linux Kernel Documentation — [Page Cache](https://docs.kernel.org/mm/page_cache.html) dan [Buffer Heads](https://docs.kernel.org/filesystems/buffer.html); Linux man-pages — [`fsync(2)`](https://man7.org/linux/man-pages/man2/fsync.2.html).
13. The Linux Kernel Documentation — [Multi-Queue Block I/O Queueing Mechanism (blk-mq)](https://docs.kernel.org/block/blk-mq.html); util-linux — [`lsblk(8)`](https://man7.org/linux/man-pages/man8/lsblk.8.html).
14. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Redundant Arrays of Inexpensive Disks (RAIDs)](https://pages.cs.wisc.edu/~remzi/OSTEP/file-raid.pdf); The Linux Kernel Documentation — [MD Administration](https://docs.kernel.org/admin-guide/md.html).

Daftar rujukan umum: [[References & Research Sources]].
