---
title: Process Fundamentals
tags:
  - computer-science
  - processes
  - operating-systems
  - linux
---

## Gambaran Umum

Satu file program dapat dijalankan beberapa kali. OS perlu membedakan setiap instans yang berjalan agar dapat memberi waktu CPU, melacak resource yang dipakai, dan melaporkan kapan masing-masing selesai. **Process** adalah abstraksi yang dipakai untuk mengelola instans tersebut. Materi ini memakai Unix/Linux sebagai contoh konkret. [1][2]

## Tujuan Belajar

- Membedakan program dari proses dan menjelaskan resource yang dilacak OS.
- Menelusuri keadaan proses serta fungsi PID dan Process Control Block.
- Menjelaskan peran `fork()`, keluarga `exec`, dan `wait()` dari pembuatan sampai pengambilan status keluar.

## Prasyarat

Kenali fungsi kernel dan system call dari [[01. Foundations/Computer Science/01. Operating Systems/OS Fundamentals and Architecture|OS Fundamentals & Architecture]] serta [[01. Foundations/Computer Science/01. Operating Systems/Kernel and System Call Interface|Kernel & System Call Interface]].

## 1. What Is a Process?

**Process** adalah instans program yang sedang dijalankan beserta resource dan keadaan yang dikelola OS. Proses dapat memiliki ruang alamat, file terbuka, kredensial, dan satu atau lebih thread. Proses tetap ada saat tidak sedang memakai CPU, misalnya ketika menunggu data dari file. [1][2]

## 2. Program vs Process

**Program** adalah kumpulan instruksi yang dapat dijalankan, misalnya file executable pada penyimpanan. **Proses** adalah instans aktif dengan identitas dan keadaan eksekusi sendiri. Dua pengguna dapat menjalankan executable editor yang sama tetapi memperoleh proses berbeda; posisi eksekusi, dokumen terbuka, dan sebagian besar data yang berubah dikelola masing-masing. [1]

Satu proses juga dapat mengganti program yang dijalankannya dengan `exec` pada Unix. Ini menunjukkan bahwa identitas proses dan identitas program tidak selalu berubah bersama. [1][4]

## 3. Process Abstraction

Abstraksi proses memberi aplikasi konteks kerja: alamat virtual yang dapat digunakannya, akses ke resource menurut izin, dan kesempatan menjalankan instruksi. Kernel dapat berpindah di antara tugas yang siap sambil mempertahankan konteks masing-masing. Proses tidak perlu mengetahui siapa yang sebelumnya memakai core atau di mana setiap bagian datanya berada di RAM fisik. [1][2]

Isolasi ruang alamat tidak melarang kerja sama. Proses dapat berbagi data yang sengaja dipetakan atau bertukar data melalui kanal IPC. Lihat [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]]. [2]

## 4. Process States

- **New:** OS sedang menyiapkan instans dan konteksnya.
- **Ready:** tugas bisa dijalankan, tetapi menunggu jatah CPU.
- **Running:** tugas sedang mengeksekusi instruksi.
- **Blocked:** tugas belum bisa melanjutkan karena menunggu kejadian, misalnya I/O.
- **Terminated:** eksekusi sudah selesai. [1][2]

Model ini paling mudah dibaca untuk proses satu thread. Pada proses multithread, satu thread dapat blocked saat thread lain masih running. Linux juga memakai kategori yang tidak persis sama dengan model ini: `ps` dapat melaporkan `R` untuk tugas yang berjalan atau siap berjalan. [2][7]

## 5. Process Lifecycle

Diagram mengikuti proses satu thread dari pembuatan hingga selesai. Panah dari `Blocked` menuju `Ready` menunjukkan bahwa selesainya I/O membuat proses layak dijadwalkan, tetapi belum tentu langsung mendapat CPU. [1][2]

```mermaid
flowchart LR
  N["New"] --> Q["Ready"]
  Q -->|scheduler memberi CPU| R["Running"]
  R -->|jatah CPU diambil kembali| Q
  R -->|menunggu I/O| B["Blocked"]
  B -->|I/O siap| Q
  R -->|eksekusi berakhir| T["Terminated"]
```

Berakhirnya eksekusi tidak selalu langsung menghapus semua catatan proses. Pada alur Unix yang lazim, status keluar anak disimpan sampai induk mengambilnya. Fase pengambilan status dan pelepasan catatan itu disebut **reaping**. [5]

## 6. Process Control Block (PCB)

**Process Control Block (PCB)** adalah istilah konseptual untuk catatan yang dipakai kernel guna mengelola proses. Isinya dapat mencakup PID, referensi ruang alamat, daftar file terbuka, dan informasi penjadwalan. Untuk melanjutkan alur eksekusi setelah berhenti sementara, OS juga menyimpan konteks seperti register dan posisi instruksi. Pada OS multithread, konteks CPU disimpan per thread dan informasi proses dapat tersebar di beberapa struktur. [1][2]

## 7. Process Identifier (PID)

**PID** adalah nomor yang mengidentifikasi proses dalam ruang penomoran yang relevan. **PPID** adalah PID proses induk. PID berguna saat mengamati proses, tetapi nilainya dapat dipakai ulang setelah proses lama tidak lagi tercatat. Pada Linux, **PID namespace** memungkinkan satu proses terlihat dengan nomor berbeda dari ruang penomoran yang berbeda. [5][6][7]

## 8. Process Creation & Termination

Sebuah shell biasanya membuat proses untuk menjalankan perintah eksternal. Proses dapat berakhir secara normal, misalnya ketika program keluar dengan status tertentu, atau karena signal. Jika anak sudah selesai tetapi statusnya belum diambil, Linux dapat menampilkannya sebagai **zombie**. Zombie tidak mengeksekusi program lagi; catatan minimal masih ada agar statusnya dapat diambil. [1][5][7]

## 9. Process API (`fork`, `exec`, `wait`)

| Operasi                | Efek                                                                                       | Perilaku penting                                                                                                |
| ---------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `fork()`               | Membuat proses anak dengan PID baru.                                                       | Saat berhasil, induk menerima PID anak dan anak menerima `0`; keduanya melanjutkan dari titik setelah `fork()`. |
| `exec`                 | Mengganti program yang berjalan pada proses pemanggil.                                     | Pada Unix, keluarga `exec` tidak membuat proses baru. `execve()` yang berhasil tidak kembali ke program lama.   |
| `wait()` / `waitpid()` | Mengambil status anak yang berubah sesuai opsi, biasanya status terminasi pada contoh ini. | `waitpid()` bisa memilih anak tertentu dan dapat menunggu jika status yang diminta belum tersedia.              |

Pada Linux, `fork()` menggunakan **copy-on-write** untuk banyak halaman memori privat: isi halaman tidak harus langsung disalin saat proses anak dibuat. Jika halaman privat yang masih dibagi berubah, kernel dapat memisahkan isi yang terlihat oleh masing-masing proses. [3][4][5]

### Contoh Praktis: Ambil Status Keluar dari Shell

Contoh Bash berikut menjalankan proses anak `bash` di latar belakang, mencatat PID yang diberikan shell lewat `$!`, lalu menunggu hasilnya. Builtin `wait` memakai PID anak dan memberikan status keluar sebagai status perintah shell. [1][5][8]

```bash
bash -c 'exit 7' &
child_pid=$!

if wait "$child_pid"; then
  child_status=0
else
  child_status=$?
fi

printf 'PID anak: %s\nStatus keluar: %s\n' "$child_pid" "$child_status"
```

Angka PID berbeda tiap eksekusi; status keluar yang diharapkan adalah `7`. Contoh ini memperlihatkan pengamatan dari shell. Status yang dikembalikan builtin `wait` sudah ditafsirkan oleh shell; pada API C `waitpid()`, program membaca hasil melalui argumen status dan menggunakan makro seperti `WIFEXITED` dan `WEXITSTATUS`. [5][8]

## Inti Materi

- Program menyimpan instruksi; proses membawa identitas, keadaan, dan resource untuk menjalankannya.
- Ready berarti bisa berjalan dan menunggu CPU; blocked berarti masih menunggu suatu kejadian.
- `fork()` membuat proses baru, `exec` mengganti program, dan `wait` mengambil status anak.
- PID membantu OS dan pemakai membedakan proses, tetapi dapat dipakai ulang.

## Latihan Mandiri

1. Dua jendela terminal menjalankan executable yang sama sebagai dua proses. Sebutkan contoh keadaan yang bisa berbeda di antara keduanya.
2. Sebuah proses selesai menunggu pembacaan disk. Mengapa proses itu belum tentu langsung running?
3. Setelah `fork()` berhasil, apa arti nilai balik `0`? Apa arti nilai balik positif?
4. Proses dengan PID `4120` berhasil memanggil `execve()`. Apa yang terjadi pada PID dan programnya?
5. Mengapa proses anak yang sudah berhenti bisa masih muncul dengan status zombie?

<details>
<summary>Kunci jawaban</summary>

1. PID, posisi instruksi, isi memori privat, dan daftar file yang sedang dipakai bisa berbeda.
2. Selesainya I/O membuatnya ready. Scheduler masih perlu memilihnya untuk mendapat CPU.
3. `0` adalah hasil di proses anak. Nilai positif di induk adalah PID anak.
4. PID tetap `4120`, sedangkan program yang berjalan diganti dengan program baru.
5. Eksekusinya sudah selesai, tetapi status keluar masih disimpan karena belum diambil.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/06. Process and Thread/Thread Fundamentals|Thread Fundamentals]] — konteks eksekusi dalam satu proses.
- [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]] — scheduler, context switching, dan algoritme scheduling.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — ruang alamat dan copy-on-write.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [The Abstraction: The Process](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf) dan [Interlude: Process API](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-api.pdf).
2. Russ Cox, Frans Kaashoek, dan Robert Morris, [_xv6: A Simple, Unix-like Teaching Operating System_](https://pdos.csail.mit.edu/6.1810/2025/xv6/book-riscv-rev5.pdf), revisi 5 (2025), bab 1, 2, dan 7.
3. Linux man-pages, [`fork(2)`](https://man7.org/linux/man-pages/man2/fork.2.html), khususnya nilai balik dan implementasi copy-on-write di Linux.
4. Linux man-pages, [`execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html), untuk penggantian program dan identitas proses.
5. Linux man-pages, [`wait(2)`](https://man7.org/linux/man-pages/man2/wait.2.html), untuk `waitpid()`, makro status, dan zombie.
6. Linux man-pages, [`pid_namespaces(7)`](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html), untuk PID dalam namespace.
7. procps-ng, [`ps(1)`](https://man7.org/linux/man-pages/man1/ps.1.html), terutama _Process State Codes_ dan kolom PID/PPID.
8. The Open Group, POSIX.1-2024, [`wait`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/wait.html) dan [Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html), untuk status proses dan parameter `$!`.

Daftar rujukan umum: [[References & Research Sources]].
