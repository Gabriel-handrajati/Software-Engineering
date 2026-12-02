---
title: Linux Fundamentals & Administration
tags:
  - computer-science
  - operating-systems
  - linux
  - system-administration
---

## Gambaran Umum

Saat aplikasi di Linux berhenti merespons, penyebabnya bisa berada di beberapa tempat: prosesnya gagal, layanan belum berjalan, atau filesystem kehabisan ruang. Administrasi Linux dimulai dengan mengetahui **lapisan mana yang perlu diperiksa** dan memilih perintah yang menjawab pertanyaan tersebut. [7][8][12]

Contoh di sini memakai **GNU/Linux dengan Bash**. Perintah `systemctl` dan `journalctl` dibahas untuk sistem yang memakai **systemd**. Nama paket, nama layanan, dan lokasi log dapat berbeda antar distribusi. [2][4][8][9]

## Tujuan Belajar

- Membedakan UNIX, kernel Linux, dan distribusi Linux.
- Menavigasi filesystem dan menjalankan perintah Bash dengan argumen yang benar.
- Memeriksa identitas pengguna, proses, layanan, log, dan resource sistem.
- Menulis skrip Bash kecil untuk mengulang pemeriksaan dengan parameter.

## Prasyarat

Cukup pahami file, direktori, dan satuan ukuran data. Jika perlu, ulangi bagian byte dan satuan ukuran di [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]]. Untuk mencoba perintah, gunakan distribusi Linux; Git Bash di Windows dapat dipakai untuk latihan sintaks Bash, tetapi tidak menyediakan kernel Linux atau layanan systemd. Jika memakai WSL, dukungan systemd bergantung pada pengaturannya. [4][13]

## 104. Linux vs. Unix

**Unix** merujuk pada sistem dan tradisi desain sistem operasi yang melahirkan banyak antarmuka seperti shell, model proses, dan filesystem hierarkis. **UNIX®** juga merupakan merek sertifikasi untuk produk yang memenuhi spesifikasi The Open Group. **Linux** adalah kernel yang dikembangkan secara terpisah dan bersifat **Unix-like**: banyak konsepnya serupa, tetapi nama Linux saja tidak berarti suatu produk bersertifikasi UNIX. [1][2]

**POSIX** menstandarkan sejumlah antarmuka dan utilitas agar program lebih mudah dipindah antar sistem. Perintah atau perilaku yang khusus untuk Linux belum tentu ada di sistem Unix-like lain. [1]

## 105. Linux Kernel vs. Linux Distribution

**Kernel** adalah inti sistem operasi yang mengelola CPU, memori, proses, dan perangkat. Aplikasi berjalan di **user space** dan meminta layanan kernel lewat **system call**, misalnya untuk membaca file. **Linux distribution** menggabungkan kernel dengan perangkat lunak user space, pengelola paket, konfigurasi bawaan, dan repositori. [2]

```text
Aplikasi, shell, dan utilitas     ← user space
                ↓ system call
Kernel Linux                     ← mengelola proses, memori, dan perangkat
                ↓
Perangkat keras
```

Distribusi menyiapkan lingkungan yang bisa dipakai pengguna. Bash, pengelola paket, dan systemd merupakan perangkat lunak user space, sehingga ketersediaannya bergantung pada sistem yang dipasang. [2][4][8][9]

## 106. Linux Distributions

Distribusi bisa berbeda dalam pilihan repositori, versi paket, kebijakan pembaruan, dan konfigurasi bawaan. Debian dan Ubuntu umumnya memakai APT, Fedora memakai DNF, dan Arch Linux memakai `pacman`. Pilih panduan yang sesuai distribusi dan versinya sebelum menjalankan perintah administrasi. [2][9]

```bash
cat /etc/os-release  # informasi distribusi, misalnya PRETTY_NAME
uname -r             # versi kernel yang sedang berjalan
```

Keduanya menjawab pertanyaan berbeda: nama distribusi tidak sama dengan versi kernel. [5][8]

## 107. Linux Filesystem Hierarchy (FHS)

**Filesystem Hierarchy Standard** (FHS) menjelaskan fungsi banyak direktori pada sistem Linux. Semua path absolut dimulai dari `/`. Tabel ini memberi titik awal untuk mencari file menurut fungsinya. [3]

| Path                    | Fungsi umum                                                                  |
| ----------------------- | ---------------------------------------------------------------------------- |
| `/`                     | Akar hierarki filesystem.                                                    |
| `/etc`                  | Konfigurasi sistem yang spesifik untuk mesin.                                |
| `/home`                 | Biasanya berisi direktori pengguna biasa.                                    |
| `/usr`                  | Banyak program, pustaka, dan data bersama dari paket.                        |
| `/var`                  | Data yang berubah, seperti cache, antrean, dan log.                          |
| `/tmp`                  | File sementara yang tidak boleh diandalkan untuk penyimpanan jangka panjang. |
| `/proc`, `/sys`, `/dev` | Antarmuka ke proses, kernel, dan perangkat; lihat subbab 115.                |

Sebagian distribusi memiliki layout **merged `/usr`**; misalnya `/bin` menjadi symlink (tautan ke path lain) ke `/usr/bin`. Fungsi direktori dapat tetap sama walaupun letak file fisiknya berbeda. [3]

## 108. Shell & Terminal

**Terminal** adalah antarmuka tempat kita mengetik dan membaca keluaran. **Shell** adalah program penafsir perintah yang berjalan di dalamnya, seperti Bash. Shell memecah input menjadi nama perintah dan argumen, menangani kutipan, serta menghubungkan keluaran perintah melalui **pipe** (`|`). [4]

Contoh `ls -l | head -n 5` menghubungkan keluaran standar `ls` ke masukan standar `head`. Kutipan juga penting: `cd "catatan kuliah"` memberi Bash satu argumen path, bukan dua. [4][5]

## 109. Essential Linux Commands

| Pertanyaan                                | Perintah                                             | Kegunaan                                            |
| ----------------------------------------- | ---------------------------------------------------- | --------------------------------------------------- |
| Sedang berada di mana?                    | `pwd`                                                | Tampilkan direktori kerja.                          |
| Apa isi direktori ini?                    | `ls -la`                                             | Daftar isi, termasuk nama yang diawali titik.       |
| Bagaimana menuju direktori lain?          | `cd "catatan kuliah"`                                | Pindah direktori dengan nama yang mengandung spasi. |
| Bagaimana melihat awal file?              | `head -n 10 catatan.txt`                             | Tampilkan 10 baris pertama.                         |
| Bagaimana mencari baris tertentu?         | `grep -n 'error' aplikasi.log`                       | Cari `error` dan tampilkan nomor baris.             |
| Bagaimana menyalin atau memindahkan file? | `cp catatan.txt salinan.txt`, `mv lama.txt baru.txt` | Buat salinan atau pindahkan/ganti nama.             |

Gunakan `man nama-perintah` jika halaman manualnya terpasang. Beberapa perintah, seperti `cd`, merupakan **shell builtin** (dijalankan oleh shell itu sendiri); di Bash, `help cd` memberi dokumentasinya. `rm` menghapus entri file tanpa memindahkannya ke Trash, jadi periksa target sebelum menjalankannya. [4][5]

## 110. Users, Groups & sudo

Linux memakai **UID** untuk identitas pengguna dan **GID** untuk identitas grup. Kepemilikan dan izin dasar file dibedakan untuk pemilik, grup, dan pengguna lain. `id` menampilkan UID dan grup yang terkait dengan sesi pengguna. Akun `root` memiliki UID `0`. [5][6]

`sudo` menjalankan perintah sebagai pengguna lain jika kebijakan mengizinkan, biasanya sebagai `root` bila tidak ada target lain. `sudo -l` menampilkan perintah yang diizinkan kebijakan untuk pengguna tersebut dan bisa meminta autentikasi. Gunakan hak tambahan hanya ketika tugas memerlukannya; `id` dan banyak pemeriksaan status tidak memerlukan `sudo`. [6]

## 111. Process Inspection (`ps`, `top`, `htop`)

**Proses** adalah program yang sedang berjalan; **PID** adalah nomor identitasnya pada sistem. `ps` memberi snapshot, `top` memperbarui tampilan proses secara berkala, dan `htop` memberi tampilan interaktif tambahan jika terpasang. [7]

```bash
ps -eo pid,ppid,user,stat,%cpu,%mem,comm --sort=-%cpu | head -n 11
top
```

Perintah `ps` menampilkan sampai 10 proses teratas menurut kolom `%CPU`, ditambah header. `PPID` adalah PID proses induk. Gunakan `q` untuk keluar dari `top`. Persentase CPU di `ps` dihitung terhadap umur proses, jadi nilainya tidak harus sama dengan pengukuran per interval di `top`. [7]

## 112. Signals & Job Control

**Signal** adalah notifikasi yang dikirim ke proses. `SIGTERM` meminta proses berhenti dan bisa ditangani oleh aplikasi. `SIGKILL` menghentikannya tanpa kesempatan menjalankan penangan signal, jadi proses tidak dapat menjalankan pembersihannya sendiri. Pada terminal interaktif, **Ctrl+C** biasanya mengirim `SIGINT` ke job foreground, sedangkan **Ctrl+Z** biasanya menjedanya dengan `SIGTSTP`. [4][7]

**Job control** mengatur perintah yang dijalankan dari shell tersebut. `jobs` menampilkan job milik shell, `fg %1` membawa job nomor 1 ke foreground, dan `bg %1` melanjutkan job nomor 1 di background. Nomor job seperti `%1` berbeda dari PID. [4]

```bash
sleep 120 &       # mulai proses latihan milik sendiri di background
pid=$!            # PID dari perintah background terakhir
jobs
kill -TERM "$pid" # minta proses latihan berhenti
```

## 113. Package Management

**Package manager** memasang perangkat lunak dari repositori dan menangani **dependency**, yaitu paket lain yang dibutuhkan. Jalankan hanya baris untuk distribusi yang dipakai. Contoh instalasi berikut mengubah sistem; cukup jalankan pencarian jika masih latihan membaca informasi paket. [9]

| Keluarga      | Cari `htop`       | Pasang `htop`           |
| ------------- | ----------------- | ----------------------- |
| Debian/Ubuntu | `apt search htop` | `sudo apt install htop` |
| Fedora        | `dnf search htop` | `sudo dnf install htop` |
| Arch          | `pacman -Ss htop` | `sudo pacman -S htop`   |

Pada APT, `sudo apt update` mengambil daftar paket terbaru, sedangkan `sudo apt upgrade` menangani pembaruan paket yang sudah terpasang. Perintah dengan nama yang mirip tidak selalu punya fungsi yang persis sama di pengelola paket lain. [9]

## 114. System Logs (`journalctl`, `/var/log`)

**Log** mencatat kejadian, misalnya aplikasi gagal membuka konfigurasi atau layanan berhenti. Pada sistem yang menggunakan `systemd-journald`, gunakan `journalctl` untuk membaca dan menyaring journal. Sebagian aplikasi juga menulis file log di `/var/log`; sumber dan izin membacanya bergantung pada konfigurasi. [3][8]

```bash
journalctl -b -p warning --no-pager
journalctl -u systemd-journald.service --since "1 hour ago" --no-pager
```

Perintah pertama mencari pesan dari boot saat ini dengan tingkat warning atau lebih serius. Perintah kedua membatasi hasil ke satu unit dan rentang waktu. Jika tidak ada keluaran, periksa nama unit, rentang waktu, serta izin membaca journal. [8]

## 115. `/proc`, `/sys` & `/dev`

| Path    | Apa yang diberikan                                               | Contoh              |
| ------- | ---------------------------------------------------------------- | ------------------- |
| `/proc` | Tampilan informasi proses dan keadaan kernel saat ini.           | `cat /proc/meminfo` |
| `/sys`  | Hierarki objek kernel dan atribut perangkat atau subsistem.      | `ls /sys/class`     |
| `/dev`  | Entri perangkat dan perangkat virtual yang dapat dibuka program. | `ls -l /dev/null`   |

`/proc` dan `/sys` bukan kumpulan file data biasa yang tersimpan di disk; kernel menghasilkan isi antarmuka virtual itu. Beberapa entri dapat berfungsi sebagai kontrol konfigurasi, jadi contoh di atas hanya membacanya. [3][10]

## 116. Kernel Modules (`lsmod`, `modprobe`)

**Kernel module** adalah bagian kode kernel yang dapat dimuat terpisah, misalnya driver yang tidak dibangun langsung ke kernel. `lsmod` menampilkan modul yang sedang dimuat. Fitur yang sudah tertanam di kernel tidak harus muncul di daftar itu. `modprobe` memuat atau melepas modul dan memperhitungkan dependensinya. [2][11]

```bash
lsmod
modprobe -n -v dummy
```

`-n` berarti **dry run**: tampilkan atau periksa tindakan tanpa benar-benar memuat modul. Modul `dummy` belum tentu tersedia. Memuat modul secara nyata mengubah keadaan kernel dan umumnya memerlukan hak administratif. [11]

## 117. Service Management (`systemctl`)

Di systemd, **unit** adalah objek yang dikelola; unit bertipe `.service` mengatur layanan. `systemctl status` menunjukkan keadaan saat ini, sedangkan `systemctl is-enabled` melaporkan bagaimana unit terhubung ke mekanisme aktivasi, seperti apakah unit di-enable untuk boot. Layanan bisa **aktif sekarang** walaupun tidak di-enable. [8]

```bash
systemctl status systemd-journald.service --no-pager
systemctl is-enabled systemd-journald.service
```

Untuk unit yang mendukungnya, `systemctl start nama.service` menjalankan layanan sekarang, sedangkan `systemctl enable nama.service` mengatur aktivasi berikutnya sesuai definisi unit. `enable --now` menggabungkan enable dan start. Perintah yang mengubah layanan sistem mungkin membutuhkan izin tambahan. [8]

## 118. Environment Variables & Shell Configuration

**Environment variable** adalah nilai bernama yang tersedia bagi program. Contohnya `HOME` untuk direktori pengguna dan `PATH` untuk daftar direktori pencarian executable. Di Bash, `MODE=dev` membuat variabel shell; `export MODE=dev` meneruskannya ke proses anak yang dimulai sesudahnya. Itu tidak mengubah environment proses lain yang sudah berjalan. [4]

Untuk Bash interaktif non-login, `~/.bashrc` biasanya dibaca. Bash login membaca `/etc/profile`, lalu file pertama yang tersedia dan dapat dibaca di antara `~/.bash_profile`, `~/.bash_login`, dan `~/.profile`. Banyak konfigurasi login memanggil `.bashrc` dari salah satu file itu; jangan menganggap semua shell membaca file yang sama. [4]

## 119. Basic Shell Scripting

Skrip Bash dapat menerima argumen (`$1`), membuat keputusan (`if`), dan mengembalikan **exit status**: `0` berarti berhasil, selain `0` menandakan kondisi lain, umumnya kegagalan. Gunakan kutipan pada ekspansi variabel path agar spasi tidak memecah argumen. [4][5]

Simpan contoh berikut sebagai `cek-disk.sh`, lalu jalankan `bash cek-disk.sh /var`. Jika tidak diberi path, skrip memeriksa direktori saat ini. Skrip ini membaca penggunaan filesystem tanpa mengubah file.

```bash
#!/usr/bin/env bash
target=${1:-.}

if [[ ! -d "$target" ]]; then
  printf 'Bukan direktori: %s\n' "$target" >&2
  exit 1
fi

df -h -- "$target"
```

`>&2` mengarahkan pesan kesalahan ke _standard error_. `--` menandai akhir opsi `df`, sehingga path yang bernama seperti sebuah opsi tetap diperlakukan sebagai argumen. [4][5]

## 120. System Monitoring & Resource Usage

Mulai dari gejala dan pilih ukuran yang menjawabnya. Tabel ini membedakan beberapa perintah yang sering tertukar. [5][7][12]

| Gejala atau pertanyaan                               | Perintah         | Yang dibaca                                                                                         |
| ---------------------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------- |
| Aplikasi lambat; proses mana yang aktif?             | `top`            | Pemakaian CPU, memori, dan proses yang sedang berjalan.                                             |
| Berapa memori yang masih bisa dipakai aplikasi baru? | `free -h`        | Kolom `available` memperkirakan memori yang tersedia, termasuk bagian cache yang dapat direklamasi. |
| Filesystem hampir penuh?                             | `df -h /var`     | Ruang terpakai dan tersisa pada filesystem yang menampung `/var`.                                   |
| Berapa ruang yang dipakai satu direktori?            | `du -sh "$HOME"` | Perkiraan penggunaan ruang disk oleh isi direktori tersebut.                                        |
| Bagaimana beban sistem belakangan ini?               | `uptime`         | Load average selama 1, 5, dan 15 menit.                                                             |

Di Linux, **load average** mencakup task yang siap berjalan dan task dalam tidur tak terinterupsi, misalnya saat menunggu I/O tertentu. Angkanya bukan persentase CPU; baca bersama metrik CPU dan I/O sebelum menyimpulkan penyebab. [12]

## Kesalahan Umum

- **Menganggap `uname -r` menunjukkan versi distribusi.** Itu menampilkan versi kernel; lihat `/etc/os-release` untuk distribusi.
- **Menyamakan `ps` dengan `jobs`.** `ps` melihat proses sistem sesuai pilihannya; `jobs` hanya menampilkan job yang dikelola shell tersebut.
- **Menganggap unit `enabled` pasti sudah berjalan.** Cek status aktif dan pengaturan enable secara terpisah.
- **Menyamakan `df` dan `du`.** `df` mengukur filesystem; `du` mengukur penggunaan oleh file atau direktori yang ditelusuri.

## Inti Materi

- Kernel Linux mengelola resource; distribusi menentukan paket, konfigurasi, dan banyak perintah yang tersedia.
- Shell menafsirkan perintah, terminal menjadi antarmukanya, dan privilege menentukan tindakan yang boleh dilakukan.
- Proses, job, dan service saling terkait tetapi memiliki identitas serta cara pemeriksaan yang berbeda.
- Gabungkan status, log, dan metrik resource untuk menguji dugaan saat mendiagnosis masalah.

## Latihan Mandiri

1. Seorang teman memakai Fedora. Mengapa instruksi `apt install htop` dari tutorial Debian tidak langsung berlaku? Bagaimana cara memastikan distribusi yang sedang dipakai?
2. Apa perbedaan antara `jobs` dan `ps` saat kamu menjalankan `sleep 120 &` dari satu shell lalu membuka shell lain?
3. Sebuah unit systemd terlihat `active`, tetapi `is-enabled` menampilkan `disabled`. Apa yang bisa disimpulkan dari keduanya?
4. `/var` dilaporkan hampir penuh. Perintah mana yang dipakai untuk memeriksa kapasitas filesystem, dan mana untuk menaksir ruang yang dipakai satu subdirektori?
5. Apa yang terjadi ketika menjalankan `bash cek-disk.sh "belum ada"` jika direktori itu memang tidak ada? Mengapa kutipan diperlukan?

<details>
<summary>Kunci jawaban</summary>

1. Fedora memakai DNF, sedangkan tutorial itu memakai APT. Baca `cat /etc/os-release` untuk memeriksa distribusi, lalu gunakan panduan paket yang sesuai.
2. `jobs` di shell baru tidak menampilkan job milik shell pertama. `ps` dapat menampilkan proses `sleep` jika filter perintahnya mencakup proses tersebut.
3. Layanan sedang aktif, tetapi unit tidak di-enable. Ia mungkin dimulai secara manual atau diaktifkan oleh unit lain.
4. Pakai `df -h /var` untuk kapasitas filesystem dan `du -sh path-subdirektori` untuk penggunaan ruang pada path tersebut.
5. Skrip menerima path itu sebagai satu argumen, menulis pesan ke standard error, dan keluar dengan status `1` tanpa menjalankan `df`.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]] — ukuran data dan perbedaan satuan desimal serta biner.

## Referensi

1. The Open Group — [The UNIX® Standard](https://www.opengroup.org/unix) dan [The Open Group Base Specifications, Issue 8 / POSIX.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/).
2. The Linux Kernel Documentation — [Linux Kernel Release 6.x: README](https://www.kernel.org/doc/html/latest/admin-guide/README.html); Debian Project — [About Debian](https://www.debian.org/intro/about).
3. Linux Foundation, [Filesystem Hierarchy Standard, versi 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) (2015); freedesktop.org — [The Case for the `/usr` Merge](https://www.freedesktop.org/wiki/Software/systemd/TheCaseForTheUsrMerge/).
4. GNU Project, _Bash Reference Manual_, versi 5.3 — [Bash Startup Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html), [Job Control Basics](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html), dan [Shell Parameters](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameters.html).
5. GNU Project — [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/html_node/index.html), bagian _File commands_, `df`, `du`, `id`, dan `uname`; [GNU Grep Manual](https://www.gnu.org/software/grep/manual/html_node/index.html).
6. Sudo Project — [`sudo(8)`](https://www.sudo.ws/docs/man/sudo.man/), bagian _Description_ dan opsi `-l`; Linux man-pages — [`credentials(7)`](https://man7.org/linux/man-pages/man7/credentials.7.html).
7. procps-ng — [`ps(1)`](https://man7.org/linux/man-pages/man1/ps.1.html) dan [`top(1)`](https://man7.org/linux/man-pages/man1/top.1.html); [htop](https://htop.dev/); Linux man-pages — [`signal(7)`](https://man7.org/linux/man-pages/man7/signal.7.html).
8. systemd Project — [`systemctl(1)`](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html), [`journalctl(1)`](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html), dan [`os-release(5)`](https://www.freedesktop.org/software/systemd/man/latest/os-release.html).
9. Debian Manpages — [`apt(8)`](https://manpages.debian.org/trixie/apt/apt.8.en.html), Debian 13; DNF5 — [Command Reference](https://dnf5.readthedocs.io/en/latest/commands/index.html); Arch manual pages — [`pacman(8)`](https://man.archlinux.org/man/pacman.8.en).
10. The Linux Kernel Documentation — [The `/proc` Filesystem](https://docs.kernel.org/filesystems/proc.html) dan [sysfs: The Filesystem for Exporting Kernel Objects](https://docs.kernel.org/filesystems/sysfs.html).
11. kmod — [`lsmod(8)`](https://man7.org/linux/man-pages/man8/lsmod.8.html) dan [`modprobe(8)`](https://man7.org/linux/man-pages/man8/modprobe.8.html), khususnya opsi `--dry-run` dan `--verbose`.
12. procps-ng — [`free(1)`](https://man7.org/linux/man-pages/man1/free.1.html) dan [`uptime(1)`](https://man7.org/linux/man-pages/man1/uptime.1.html); Linux man-pages — [`proc_loadavg(5)`](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html).
13. Microsoft Learn — [Use systemd to Manage Linux Services with WSL](https://learn.microsoft.com/en-us/windows/wsl/systemd), bagian mengaktifkan systemd pada distro WSL.

Daftar rujukan umum: [[References & Research Sources]].
