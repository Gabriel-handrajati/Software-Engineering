---
title: Boot Process & System Initialization
tags:
  - computer-science
  - operating-systems
  - linux
  - boot-process
  - systemd
---

## Gambaran Umum

Saat komputer dinyalakan, Linux belum berjalan. **Firmware** memilih jalur boot, **bootloader** dapat memuat kernel, lalu kernel menyiapkan sistem hingga program **init** bisa menjalankan layanan yang dibutuhkan. Setiap tahap menyerahkan kendali ke tahap berikutnya. [1][2][3][5]

Urutan ini membantu membedakan masalah yang kelihatannya sama: logo firmware yang macet, menu GRUB yang hilang, root filesystem yang tidak ditemukan, dan layanan yang gagal setelah Linux sudah berjalan. Catatan ini memakai contoh PC dengan Linux dan systemd; bootloader dan init dapat berbeda pada sistem lain.

## Tujuan Belajar

- Menjelaskan alur dari firmware hingga layar login atau layanan siap.
- Membedakan BIOS, UEFI, bootloader, kernel, dan initramfs.
- Menjelaskan hubungan PID 1, systemd, service, daemon, dan target.
- Menggunakan pemeriksaan baca-saja untuk menelusuri tahap boot dan menjelaskan shutdown yang teratur.

## Prasyarat

Pahami perbedaan kernel dan distribusi, konsep proses, serta perintah dasar `ps`, `systemctl`, dan `journalctl`. Contohnya ada di [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]].

## 94. What Is Booting?

**Booting** adalah proses menyiapkan komputer untuk menjalankan sistem operasi, baik setelah dinyalakan maupun setelah restart. Pada jalur Linux yang umum, firmware memilih perangkat atau entri boot, kernel mulai berjalan, lalu user space menyiapkan filesystem dan layanan. **User space** adalah lingkungan tempat program biasa berjalan di luar kernel. [1][5]

Diagram ini menyoroti penyerahan kendali. Tahap dalam kurung siku dapat berbeda atau dilewati, tergantung konfigurasi.

```text
Komputer menyala atau di-reset
  → firmware (BIOS atau UEFI)
  → [bootloader, misalnya GRUB]
  → kernel Linux
  → [lingkungan awal dari initramfs]
  → system init (PID 1, misalnya systemd)
  → layanan dan target: login teks, desktop, atau layanan server
```

Pada sebagian sistem UEFI, kernel dengan **EFI boot stub** dapat dimuat sebagai program EFI. Dalam jalur itu, bootloader terpisah seperti GRUB tidak diperlukan. [1][3]

## 95. BIOS vs. UEFI

**BIOS** (_Basic Input/Output System_) dan **UEFI** (_Unified Extensible Firmware Interface_) berkaitan dengan **firmware**, yaitu perangkat lunak tingkat awal yang berjalan sebelum OS. Perbedaannya di sini ada pada cara firmware menemukan dan menjalankan kode boot. [1][2][3]

| Aspek                      | Legacy BIOS                                                     | UEFI                                                                      |
| -------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Jalur boot yang umum di PC | Menjalankan kode kecil dari sektor boot perangkat yang dipilih. | Firmware Boot Manager memilih entri boot dan memuat program EFI.          |
| Contoh pada disk lokal     | Kode awal GRUB dapat dimulai dari sektor pertama disk.          | Program EFI biasanya disimpan di EFI System Partition (ESP).              |
| Pemilihan tujuan           | Urutan perangkat di firmware menentukan perangkat yang dicoba.  | Entri firmware seperti `Boot0001` dapat diprioritaskan lewat `BootOrder`. |

Skema partisi **MBR** (_Master Boot Record_) dan **GPT** (_GUID Partition Table_) membahas cara partisi disk dideskripsikan; BIOS dan UEFI membahas firmware dan cara boot. Keduanya terkait dalam praktik, tetapi tidak identik. Misalnya, GRUB dapat melakukan boot BIOS dari disk GPT jika konfigurasi yang dibutuhkan, seperti BIOS Boot Partition, tersedia. [1][2]

## 96. Bootloader (GRUB)

**Bootloader** menyiapkan penyerahan kendali ke sistem operasi. GRUB dapat menampilkan menu pilihan OS atau versi kernel, memuat kernel Linux, memberikan parameter boot, dan memuat image awal seperti initramfs jika diperlukan. [2]

Sesudah memilih Linux, GRUB biasanya meneruskan parameter seperti `root=...`, yang membantu Linux atau lingkungan awal menemukan filesystem utama. GRUB tidak mengelola login ataupun layanan sistem setelah kernel mengambil alih. [2][3]

## 97. Kernel Loading & Initialization

**Loading** adalah menyiapkan image kernel agar bisa dijalankan. **Initialization** dimulai saat kernel mengambil kendali dan menyiapkan subsystem seperti pengelolaan memori, penjadwalan, dan driver yang tersedia. Setelah kernel dapat menjalankan program user space, ia menjalankan program awal yang diperlukan untuk melanjutkan boot. [3][4][5]

Pada tahap ini, kernel bisa sudah berjalan meskipun filesystem utama belum siap. Misalnya, driver atau konfigurasi penyimpanan yang diperlukan untuk menemukan root filesystem dapat disiapkan melalui lingkungan awal. [4]

## 98. initramfs / initrd

**Root filesystem** adalah filesystem yang menjadi akar `/`. Saat boot, Linux dapat memakai lingkungan sementara di memori untuk menemukan dan memasang root filesystem utama. Dua bentuk yang berkaitan punya mekanisme berbeda: [4]

| Bentuk      | Bagaimana digunakan                                                                        |
| ----------- | ------------------------------------------------------------------------------------------ |
| `initrd`    | Model lama: image filesystem ditempatkan pada perangkat blok virtual di RAM lalu dipasang. |
| `initramfs` | Arsip `cpio` diekstrak ke `rootfs` awal; kernel dapat menjalankan program `/init` di sana. |

Program awal dapat memuat modul penyimpanan atau menyiapkan perangkat root, lalu berpindah ke root filesystem utama dan menjalankan init sistem. Nama file `initrd.img` atau perintah GRUB `initrd` tidak membuktikan bahwa isinya memakai model perangkat blok lama; nama dan mekanisme perlu dibedakan. Sistem yang sudah bisa memasang root secara langsung tidak selalu membutuhkan lingkungan awal terpisah. [2][4][5]

## 99. Init Process (PID 1)

**Init** adalah program user space pertama dalam jalur boot sistem, dengan **PID 1**. Ia mengoordinasikan kelanjutan inisialisasi. Saat ada initramfs, `/init` menjadi program awal; saat ia menggantikan dirinya dengan init dari root utama lewat `exec`, PID-nya tetap `1`. [4][5]

`PID 1` adalah identitas proses, sedangkan **systemd** adalah salah satu program yang dapat menjalankan peran tersebut. Sistem lain dapat memakai implementasi init berbeda, seperti SysV init. Untuk memeriksa proses PID 1 pada sistem sendiri: [5][7][8]

```bash
ps -p 1 -o pid,comm,args
```

## 100. systemd & Service Manager

Saat menjadi PID 1, **systemd** bertindak sebagai init dan system service manager. Ia mengelola **unit**, yaitu objek seperti `.service` untuk layanan, `.mount` untuk filesystem yang dipasang, dan `.target` untuk mengelompokkan unit. Unit yang tidak saling bergantung bisa dijalankan paralel. [5][6]

Bedakan **dependency** dan **ordering**. Misalnya, jika A memiliki `Wants=B.service`, systemd mencoba ikut memulai B ketika A dimulai. `After=B.service` mengatur agar A dimulai setelah B **jika keduanya dijadwalkan**; aturan ini sendiri tidak meminta B dijalankan. [6]

## 101. Services & Daemons

**Daemon** adalah program yang berjalan untuk menyediakan fungsi sistem, sering kali dalam jangka panjang tanpa interaksi langsung. Contohnya, `systemd-journald` mengumpulkan log. **Service** di systemd adalah unit yang mendeskripsikan bagaimana suatu pekerjaan atau program dijalankan dan dikelola. [6]

Daemon yang dikelola systemd tidak harus melepaskan diri ke background; ia bisa tetap berjalan sebagai proses utama unit layanan. Sebaliknya, unit bertipe `oneshot` dapat menjalankan tugas singkat lalu selesai. Karena itu, tidak semua service berarti ada daemon yang terus berjalan. [6]

## 102. Runlevels & Targets

**Runlevel** adalah mode operasi bernomor pada SysV init. Arti nomor dapat berbeda menurut distribusi. Pada systemd, **target** adalah unit bernama yang mengelompokkan unit lain atau menjadi titik sinkronisasi. Target dapat saling bergantung; `graphical.target`, misalnya, membangun lingkungan grafis di atas `multi-user.target`. [5][7]

| Target              | Peran yang umum                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------ |
| `multi-user.target` | Keadaan multi-pengguna tanpa meminta desktop grafis sebagai bagian dari target.                        |
| `graphical.target`  | Keadaan multi-pengguna dengan layanan untuk login grafis.                                              |
| `rescue.target`     | Lingkungan penyelamatan dengan layanan dasar dan shell administrasi.                                   |
| `default.target`    | Target yang diminta saat boot normal, umumnya alias untuk `multi-user.target` atau `graphical.target`. |

`systemctl get-default` menunjukkan target bawaan untuk boot normal. Nilai itu tidak selalu menggambarkan seluruh unit yang aktif saat ini. [7][8]

## 103. Shutdown & Reboot Process

**Shutdown** yang teratur menghentikan sistem dengan memberi layanan kesempatan untuk selesai dan menyimpan perubahan. Pada systemd, pekerjaan shutdown menghentikan unit, lalu tahap akhir mencoba melepas atau memasang ulang filesystem sebagai read-only, menonaktifkan swap, dan menyelesaikan pelepasan resource sebelum tindakan akhir. [5][9]

`systemctl poweroff` meminta sistem dimatikan; `systemctl reboot` meminta sistem dimulai ulang. Keduanya mengubah keadaan mesin. Perbedaannya ada pada tindakan setelah penutupan layanan dan filesystem: reboot memulai siklus boot baru, sedangkan poweroff berakhir dengan daya sistem dimatikan. [8][9]

## Contoh Praktis: Telusuri Boot Tanpa Mengubah Sistem

Pada Linux yang menjalankan systemd, coba pemeriksaan berikut. Dukungan informasi timing dan izin membaca log bergantung pada sistem. [8][10]

```bash
ps -p 1 -o pid,comm,args
systemctl get-default
systemd-analyze time
systemd-analyze critical-chain
journalctl -b -p warning --no-pager
```

1. `ps` dan `get-default` mengonfirmasi init yang berjalan serta target boot bawaan.
2. `systemd-analyze time` membagi waktu startup ke tahap yang bisa diukur oleh sistem. `critical-chain` membantu melihat urutan unit yang memengaruhi waktu pencapaian target. Baca bersama log karena beberapa unit dapat berjalan paralel atau menunggu aktivasi dengan cara yang berbeda.
3. `journalctl -b` membaca log boot sekarang. Untuk boot sebelumnya, periksa `journalctl --list-boots` lalu gunakan `journalctl -b -1` jika lognya masih tersedia. Jika proses berhenti sebelum journal tersedia, lihat pesan firmware, bootloader, atau konsol kernel terlebih dahulu.

## Kesalahan Umum

- **Menyamakan UEFI dengan GRUB.** UEFI adalah firmware dan aturan boot; GRUB adalah bootloader yang bisa dijalankan di atasnya.
- **Menganggap root filesystem langsung tersedia setelah kernel mulai.** Linux mungkin masih perlu initramfs untuk menemukan perangkat root.
- **Menganggap service selalu berupa daemon jangka panjang.** Tugas singkat juga bisa dikelola sebagai unit service.
- **Mengartikan `After=` sebagai perintah untuk menjalankan unit lain.** Gunakan aturan dependency bila unit lain juga perlu ikut dijadwalkan.

## Inti Materi

- Mengetahui tahap terakhir yang berhasil mempersempit tempat mencari penyebab kegagalan boot.
- Firmware memilih jalur boot, kernel menyiapkan sistem, dan PID 1 mengoordinasikan layanan user space.
- Initramfs menyediakan lingkungan sementara ketika root filesystem utama belum siap.
- Target mengatur keadaan yang ingin dicapai; shutdown menutup layanan dan filesystem sebelum reboot atau poweroff.

## Latihan Mandiri

1. Menu GRUB muncul dan kernel mulai mencetak pesan, tetapi gagal menemukan root filesystem. Tahap mana yang patut diperiksa lebih dulu?
2. Mengapa `initrd.img` belum cukup untuk menyimpulkan bahwa file itu berisi image perangkat blok initrd lama?
3. Unit A mencantumkan `After=B.service`, tetapi B tidak diminta oleh target atau unit lain. Apakah memulai A pasti akan menjalankan B?
4. Apa hubungan `default.target`, `graphical.target`, dan `multi-user.target` saat boot ke layar login grafis?
5. Kamu ingin mencari warning dari boot sebelumnya. Perintah apa yang dipakai, dan kapan hasilnya mungkin tidak tersedia?

<details>
<summary>Kunci jawaban</summary>

1. Firmware, bootloader, dan awal eksekusi kernel sudah berhasil dilewati. Periksa tahap penyiapan root: parameter `root=`, driver penyimpanan, atau pesan initramfs.
2. Nama lama bisa tetap dipakai untuk arsip initramfs. Ciri mekanismenya adalah apakah isinya menjadi image filesystem pada perangkat blok RAM atau arsip yang diekstrak ke `rootfs`.
3. Tidak. `After=` hanya mengatur urutan jika kedua unit dijadwalkan. Gunakan dependency seperti `Wants=` bila A juga perlu meminta B dimulai.
4. `default.target` dapat menunjuk ke `graphical.target`. `graphical.target` membawa lingkungan `multi-user.target` dan menambahkan kebutuhan login grafis.
5. Lihat `journalctl --list-boots`, lalu pakai `journalctl -b -1 -p warning`. Hasil mungkin tidak tersedia karena journal boot sebelumnya tidak disimpan, sudah dibersihkan, atau tidak dapat dibaca dengan izin saat ini.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]] — perintah proses, layanan, log, dan pemeriksaan resource.

## Referensi

1. ArchWiki, [Arch Boot Process](https://wiki.archlinux.org/title/Arch_boot_process), bagian _BIOS_, _UEFI_, dan alur boot; upstream `efibootmgr`, [README: Displaying the Current Boot Settings](https://github.com/rhboot/efibootmgr), untuk entri UEFI dan `BootOrder`.
2. GNU Project, _GNU GRUB Manual_, versi 2.16 — [Introduction](https://www.gnu.org/software/grub/manual/grub/html_node/Introduction.html), [BIOS Installation](https://www.gnu.org/software/grub/manual/grub/html_node/BIOS-installation.html), dan [Booting GNU/Linux](https://www.gnu.org/software/grub/manual/grub/html_node/GNU_002fLinux.html).
3. The Linux Kernel Documentation — [The EFI Boot Stub](https://docs.kernel.org/admin-guide/efi-stub.html) dan [The Linux/x86 Boot Protocol](https://docs.kernel.org/arch/x86/boot.html).
4. The Linux Kernel Documentation — [Ramfs, Rootfs and Initramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html) dan [Using the Initial RAM Disk (initrd)](https://docs.kernel.org/admin-guide/initrd.html).
5. systemd Project — [`bootup(7)`](https://www.freedesktop.org/software/systemd/man/latest/bootup.html) dan [`systemd(1)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.html), untuk alur boot dan PID 1.
6. systemd Project — [`systemd.unit(5)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html), [`systemd.service(5)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html), dan [`daemon(7)`](https://www.freedesktop.org/software/systemd/man/latest/daemon.html), untuk ordering, dependency, tipe service, dan daemon.
7. Debian Manpages, SysV init — [`init(8)`](https://manpages.debian.org/bookworm/sysvinit-core/init.8.en.html), bagian runlevel; systemd Project — [`systemd.target(5)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.target.html) dan [`systemd.special(7)`](https://www.freedesktop.org/software/systemd/man/latest/systemd.special.html), untuk target bawaan dan khusus.
8. procps-ng — [`ps(1)`](https://man7.org/linux/man-pages/man1/ps.1.html); systemd Project — [`systemctl(1)`](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html), perintah `get-default`, `poweroff`, dan `reboot`.
9. systemd Project — [`systemd-shutdown(8)`](https://www.freedesktop.org/software/systemd/man/latest/systemd-shutdown.html), bagian _Description_.
10. systemd Project — [`systemd-analyze(1)`](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html) dan [`journalctl(1)`](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html), perintah `time`, `critical-chain`, `--boot`, dan `--list-boots`.

Daftar rujukan umum: [[References & Research Sources]].
