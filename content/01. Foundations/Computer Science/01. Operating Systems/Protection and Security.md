---
title: Protection & Security
tags:
  - computer-science
  - operating-systems
  - linux
  - systems-security
  - access-control
---

## Gambaran Umum

Setelah pengguna berhasil login, sistem operasi masih harus memutuskan file mana yang boleh dibaca, proses mana yang boleh dikendalikan, dan operasi mana yang memerlukan hak tambahan. Di Linux, keputusan itu bisa melibatkan identitas proses, izin file, dan kebijakan keamanan yang diterapkan kernel. [1][2][3][7]

Materi ini memakai Linux sebagai contoh untuk memahami bagaimana lapisan pengamanan bekerja bersama, dari kontrol akses sehari-hari sampai pemeriksaan integritas saat boot.

## Tujuan Belajar

- Membedakan protection, security, authentication, dan authorization.
- Membaca izin Unix/Linux, ACL, dan bit khusus pada file atau direktori.
- Menjelaskan capabilities, least privilege, serta batas isolasi proses dan sandbox.
- Menjelaskan peran LSM, SELinux, AppArmor, dan Secure Boot dalam melindungi sistem.

## Prasyarat

Pahami pengguna, grup, `sudo`, dan proses dari [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]]. Untuk Secure Boot, pahami jalur firmware hingga kernel dari [[01. Foundations/Computer Science/01. Operating Systems/Boot Process and System Initialization|Boot Process & System Initialization]].

## 81. OS Protection vs. Security

**Protection** membahas mekanisme yang mengendalikan akses ke resource sistem. Contohnya, kernel menolak penulisan jika proses tidak punya izin ke file. **Security** lebih luas: bagaimana sistem menjaga **kerahasiaan**, **integritas**, dan **ketersediaan** data atau layanan terhadap risiko. Contohnya mencakup kontrol akses, pembaruan, audit, dan pemulihan. [1][3][7]

Protection mendukung security, tetapi satu mekanisme tidak menyelesaikan semua risiko. Izin baca-saja, misalnya, bisa mencegah perubahan oleh pengguna tertentu, tetapi tidak menjamin layanan tetap tersedia saat disk rusak.

## 82. Authentication vs. Authorization

| Konsep         | Pertanyaan yang dijawab                                 | Contoh                                                                  |
| -------------- | ------------------------------------------------------- | ----------------------------------------------------------------------- |
| Authentication | Apakah identitas yang diklaim dapat diverifikasi?       | Sistem memverifikasi identitas Ari saat login.                          |
| Authorization  | Apakah identitas tersebut boleh melakukan tindakan ini? | Proses milik Ari boleh membaca laporan, tetapi tidak boleh mengubahnya. |

Login yang berhasil memberi dasar untuk menilai izin, bukan izin ke semua resource. Dua pengguna yang sama-sama berhasil login dapat memperoleh keputusan akses berbeda. [1][2][3]

## 83. Users & Groups

Linux mengidentifikasi pengguna dengan **UID** dan grup dengan **GID**. Proses memiliki **credentials**, yaitu identitas dan atribut yang dipakai saat memeriksa izin. Credentials mencakup identitas pengguna, grup utama yang dipakai proses, dan grup tambahan. Pada operasi file, Linux memakai identitas filesystem yang biasanya sama dengan identitas efektif proses. [2]

Grup memudahkan pengelolaan akses bersama. Misalnya, laporan bisa dimiliki satu pengguna dan grup `proyek`, sehingga anggota grup mendapat izin yang sama tanpa mengubah pemilik setiap file. Jalankan `id` untuk melihat identitas dan grup pada sesi sendiri. `sudo` mengikuti kebijakan tersendiri; keanggotaan grup baru memberi hak `sudo` jika kebijakan mengaturnya. [2]

## 84. Unix/Linux File Permissions

Mode file dasar membagi hak menjadi **owner** (pemilik), **group** (grup pemilik), dan **other** (pengguna lain). Arti `r`, `w`, dan `x` bergantung pada jenis objek. [3]

| Bit | File biasa                             | Direktori                                                                                 |
| --- | -------------------------------------- | ----------------------------------------------------------------------------------------- |
| `r` | Membaca isi file.                      | Melihat nama entri.                                                                       |
| `w` | Mengubah isi file.                     | Bersama izin `x`, memungkinkan membuat atau menghapus entri jika aturan lain mengizinkan. |
| `x` | Meminta eksekusi file sebagai program. | Menelusuri direktori untuk mengakses entri berdasarkan nama.                              |

Contoh `-rw-r-----` dibaca `rw-`, `r--`, `---`: pemilik dapat membaca dan menulis; grup hanya dapat membaca; pengguna lain tidak punya izin dari mode ini. Dengan bobot `r=4`, `w=2`, `x=1`, modenya ditulis `0640` dalam oktal. Membaca file juga memerlukan izin `x` pada direktori yang harus dilalui dalam path. Menghapus nama file terutama bergantung pada izin direktori induk, dengan pembatas tambahan seperti sticky bit. [3]

## 85. Access Control Lists (ACL)

**Access Control List** (ACL) adalah daftar entri izin. ACL file bergaya POSIX di Linux dapat memberi izin kepada pengguna atau grup tertentu selain tiga kelas mode dasar. **Access ACL** mengatur akses pada objek sekarang; **default ACL** pada direktori memberi dasar ACL bagi objek baru di dalamnya. [4]

Cuplikan `getfacl` berikut menunjukkan cara membaca izin efektif untuk Ari. Mask membatasi entri pengguna bernama, entri grup bernama, dan entri grup pemilik; mask tidak membatasi entri pemilik file atau `other`. [4]

```text
user::rw-
user:ari:rw-             #effective:r--
group::r--
mask::r--
other::---
```

Entri Ari menyebut `rw-`, tetapi mask `r--` membatasi hak efektifnya menjadi baca-saja. Jika ACL memiliki mask, tiga bit grup pada mode file mencerminkan mask, sehingga `ls -l` saja belum menunjukkan rincian izin setiap pengguna bernama. [4]

## 86. Linux Capabilities

**Capabilities** pada Linux memecah banyak hak istimewa administratif menjadi hak yang lebih spesifik. Kernel melacak capability pada thread. Contohnya, `CAP_NET_BIND_SERVICE` berkaitan dengan izin memakai port Internet yang dikonfigurasi sebagai port berhak istimewa. [5]

Layanan yang hanya membutuhkan satu kemampuan sebaiknya tidak otomatis dijalankan dengan seluruh hak administratif. Capability tetap memberi hak tambahan; tinjau kebutuhan dan cakupannya sebelum memberikannya. Beberapa capability, seperti `CAP_SYS_ADMIN`, memiliki cakupan luas. [1][5]

## 87. SUID, SGID & Sticky Bit

Bit khusus berikut memiliki efek berbeda tergantung apakah objeknya file executable atau direktori. [3][5]

| Bit                   | Pada executable biasa                                                                | Pada direktori Linux                                                                |
| --------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| SUID (_set-user-ID_)  | Saat eksekusi yang mengizinkannya, identitas pengguna efektif menjadi pemilik file.  | Tidak dipakai untuk pewarisan pemilik pada direktori Linux biasa.                   |
| SGID (_set-group-ID_) | Saat eksekusi yang mengizinkannya, identitas grup efektif menjadi grup pemilik file. | Objek baru mewarisi grup direktori.                                                 |
| Sticky bit            | Bukan mekanisme izin eksekusi file Linux.                                            | Membatasi siapa yang boleh menghapus atau mengganti nama entri, di luar izin biasa. |

Contoh sticky bit adalah direktori sementara bersama dengan mode `1777`. Pengguna dapat membuat file sendiri, tetapi tidak bebas menghapus atau mengganti nama file milik orang lain. Pemilik entri, pemilik direktori, dan proses dengan privilege yang sesuai masih dapat melakukannya jika pemeriksaan lain mengizinkan. Sticky bit tidak memberi atau mencabut izin menulis isi file. [3]

Linux mengabaikan bit SUID dan SGID pada skrip. Untuk executable biner, efeknya juga dapat dibatasi; misalnya, opsi mount `nosuid` mencegah perubahan identitas akibat bit tersebut. [5]

## 88. Principle of Least Privilege

**Least privilege** berarti pengguna atau proses hanya diberi akses yang diperlukan untuk tugasnya. Untuk layanan pembuat laporan, itu bisa berarti akun layanan khusus, akses baca ke data masukan, dan akses tulis hanya ke direktori keluaran. Direktori konfigurasi layanan tidak harus ikut dapat ditulis. [1][2][5]

Mulai dari daftar operasi yang memang dibutuhkan, lalu berikan hak yang sesuai. Ini membatasi dampak jika aplikasi mengalami kesalahan dan memudahkan menjelaskan alasan setiap izin diberikan.

## 89. Process & Memory Isolation

Proses Linux biasanya memiliki **virtual address space** sendiri. Alamat virtual yang sama di dua proses tidak harus menunjuk ke lokasi fisik yang sama. Pemetaan halaman dan izinnya membantu memisahkan memori antarproses sekaligus memisahkan akses user space dari memori kernel. [6]

Isolasi tidak berarti tidak ada komunikasi. Proses dapat memakai mekanisme yang diizinkan, seperti shared memory yang sengaja dipetakan. Untuk menilai batas isolasi, periksa resource mana yang dibagi dan izin apa yang berlaku pada resource itu. [6][7]

## 90. Linux Security Modules (LSM)

**Linux Security Modules** menyediakan **hooks**, yaitu titik pemeriksaan keamanan dalam kernel. Implementasi keamanan seperti SELinux dan AppArmor memakai mekanisme ini untuk menerapkan kebijakan tambahan. **Discretionary access control** (DAC) mencakup izin yang dapat dikelola oleh pemilik sesuai aturan sistem; **mandatory access control** (MAC) menerapkan kebijakan yang tidak bisa diabaikan hanya dengan mengubah mode file. [3][7][8][9]

Contoh: izin Unix bisa memperbolehkan proses membaca sebuah file, tetapi kebijakan MAC masih dapat menolaknya. Pada sistem yang mengekspos `securityfs`, `cat /sys/kernel/security/lsm` menampilkan daftar LSM aktif. Daftar itu memberi tahu mekanisme yang aktif, bukan rincian kebijakan setiap proses. [7]

## 91. SELinux & AppArmor

| Mekanisme | Cara menyatakan kebijakan                                                                        | Mode yang umum                                                                                                                         |
| --------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| SELinux   | Kebijakan memakai label keamanan pada subjek dan objek, misalnya tipe proses dan tipe file.      | _Enforcing_ menerapkan kebijakan; _permissive_ melaporkan banyak penolakan yang akan terjadi tanpa menerapkannya.                      |
| AppArmor  | Profil membatasi perilaku program, termasuk akses file yang biasa dinyatakan dengan aturan path. | _Enforce_ menerapkan profil; _complain_ membantu mengamati pelanggaran kebijakan, dengan pengecualian seperti aturan `deny` eksplisit. |

Keduanya memakai kerangka LSM, tetapi aturan yang perlu diperiksa berbeda. Untuk diagnosis, identifikasi kebijakan yang aktif dan lihat apakah log menunjukkan penolakan pada operasi yang sedang diperiksa. [7][8][9]

## 92. Sandboxing & Security Boundaries

**Sandbox** membatasi interaksi program dengan lingkungan. **Security boundary** adalah batas tempat kebijakan akses ditegakkan, misalnya batas proses yang menentukan memori mana yang dapat diakses. Sandbox Linux dapat memadukan beberapa mekanisme: [6][7][10]

- **Namespaces** memisahkan tampilan resource tertentu, misalnya daftar proses yang terlihat.
- **Seccomp** menyaring system call. Ini salah satu bagian sandbox, bukan sandbox lengkap.
- **Cgroups** mengatur dan membatasi pemakaian resource seperti CPU atau memori. Batas pemakaian tidak sama dengan izin mengakses file.
- **Izin filesystem dan LSM** menentukan akses ke objek melalui kredensial dan kebijakan.

Container biasanya masih berbagi kernel host. Karena itu, kekuatan batasnya bergantung pada konfigurasi, izin, dan mekanisme yang benar-benar diterapkan. Jangan menganggap jumlah kontrol yang banyak otomatis berarti setiap resource sudah terisolasi. [7][10]

## 93. Secure Boot & Kernel Integrity

**UEFI Secure Boot** memverifikasi tanda tangan komponen boot yang dijalankan sesuai kebijakan kepercayaan firmware. Pada jalur Linux tertentu, firmware memverifikasi pemuat awal, lalu tahap berikutnya memverifikasi bootloader atau kernel sesuai kebijakan distribusi. Tujuannya menjaga **integritas dan asal komponen boot**, bukan mengenkripsi data pada disk. [11]

Setelah boot, **kernel module signing** dapat memeriksa tanda tangan modul saat dimuat. Apakah modul tanpa tanda tangan tepercaya ditolak bergantung pada konfigurasi penegakan kernel. Secure Boot bukan pemeriksaan otomatis terhadap setiap program user space; periksa cakupan rantai verifikasi pada sistem yang dipakai. [11]

## Contoh Praktis: Baca Izin Tanpa Mengubahnya

Pada Linux, pilih file milikmu atau file yang memang boleh kamu periksa. Perintah berikut membaca identitas dan metadata, tanpa mengubah izin. Jalankan `getfacl` jika utilitasnya terpasang; ACL tambahan bergantung pada dukungan filesystem dan konfigurasi mount. [2][3][4]

```bash
path="./laporan.txt"
id
ls -ld -- "$path"
stat -c '%A %a %U %G %n' -- "$path"
getfacl -- "$path"
```

1. Cocokkan pengguna dan grup dari `id` dengan pemilik dan grup file.
2. Baca mode dasar dari `stat`; jika ada ACL, periksa entri yang cocok dan pembatas `mask`.
3. Jika hasilnya masih tidak menjelaskan penolakan, periksa izin penelusuran pada direktori induk dan log kebijakan LSM bila tersedia.

## Kesalahan Umum

- **Menganggap login yang berhasil berarti semua akses diizinkan.** Autentikasi memverifikasi identitas; otorisasi memeriksa tindakan tertentu.
- **Menyamakan `x` pada file dengan `x` pada direktori.** Pada direktori, `x` berarti izin menelusuri path.
- **Mengabaikan ACL mask atau kebijakan MAC.** Membaca mode file saja belum tentu cukup untuk mengetahui akses efektif.
- **Menganggap Secure Boot mengenkripsi disk.** Secure Boot memverifikasi komponen boot; kerahasiaan data disk memerlukan mekanisme lain.

## Inti Materi

- Keputusan akses mempertimbangkan identitas proses, objek yang diakses, operasi yang diminta, dan kebijakan yang berlaku.
- Mode file, ACL, dan bit khusus mengatur akses dengan cara berbeda; pahami konteks file atau direktori sebelum membacanya.
- Least privilege dan isolasi membatasi dampak; sandbox biasanya memakai beberapa mekanisme sekaligus.
- Secure Boot dan penandatanganan modul melindungi bagian berbeda dari rantai kepercayaan sistem.

## Latihan Mandiri

1. Ari berhasil login, tetapi tidak bisa mengubah laporan. Pemeriksaan apa yang berhasil, dan pemeriksaan apa yang kemungkinan menolak perubahan?
2. File memiliki mode `0640`. Apa hak pemilik, grup, dan pengguna lain menurut mode dasar?
3. ACL berisi `user:ari:rw-` dan `mask::r--`. Apa hak efektif Ari menurut cuplikan itu?
4. Mengapa membatasi memori container dengan cgroups tidak otomatis mencegahnya membaca file yang dapat dijangkau?
5. Apa yang bisa diverifikasi Secure Boot, dan mengapa fitur itu tidak cukup untuk menjaga kerahasiaan file pada disk?

<details>
<summary>Kunci jawaban</summary>

1. Autentikasi berhasil, tetapi otorisasi untuk menulis laporan ditolak.
2. Pemilik bisa membaca dan menulis, grup bisa membaca, dan pengguna lain tidak diberi akses oleh mode dasar.
3. Baca-saja (`r--`), karena mask membatasi izin `rw-` dari entri bernama.
4. Cgroups membatasi pemakaian resource. Akses file tetap ditentukan oleh tampilan filesystem, kredensial, izin, dan kebijakan keamanan.
5. Secure Boot memverifikasi tanda tangan komponen dalam rantai boot sesuai kebijakan kepercayaan. Verifikasi ini tidak mengubah byte file menjadi ciphertext; kerahasiaan file memerlukan enkripsi yang sesuai.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Linux Fundamentals and Administration|Linux Fundamentals & Administration]] — UID, grup, proses, log, dan pemeriksaan layanan.
- [[01. Foundations/Computer Science/01. Operating Systems/Boot Process and System Initialization|Boot Process & System Initialization]] — alur firmware, bootloader, kernel, dan init.
- [[01. Foundations/Computer Science/05. Data Representations/Data Formats and Serialization|Data Formats & Serialization]] — perbedaan enkripsi dan transformasi data lain.

## Referensi

1. NIST CSRC Glossary — [Information Security](https://csrc.nist.gov/glossary/term/information_security), [Authentication](https://csrc.nist.gov/glossary/term/authentication), [Authorization](https://csrc.nist.gov/glossary/term/authorization), dan [Least Privilege](https://csrc.nist.gov/glossary/term/least_privilege).
2. Linux man-pages — [`credentials(7)`](https://man7.org/linux/man-pages/man7/credentials.7.html), bagian identitas real, efektif, filesystem, dan supplementary group; Sudo Project — [`sudo(8)`](https://www.sudo.ws/docs/man/sudo.man/).
3. Linux man-pages — [`inode(7)`](https://man7.org/linux/man-pages/man7/inode.7.html), bagian mode dan bit khusus; [`path_resolution(7)`](https://man7.org/linux/man-pages/man7/path_resolution.7.html), bagian permissions; GNU Project — [GNU Coreutils Manual: `stat`](https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html).
4. Linux manual pages — [`acl(5)`](https://man7.org/linux/man-pages/man5/acl.5.html), bagian _ACL Entries_, _Access Check Algorithm_, dan _Correspondence Between ACL Entries and File Permission Bits_; [`getfacl(1)`](https://man7.org/linux/man-pages/man1/getfacl.1.html).
5. Linux man-pages — [`capabilities(7)`](https://man7.org/linux/man-pages/man7/capabilities.7.html) dan [`execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html), bagian perubahan identitas efektif dan pembatas eksekusi.
6. The Linux Kernel Documentation — [Memory Management Concepts Overview](https://docs.kernel.org/admin-guide/mm/concepts.html), bagian _Virtual Memory_.
7. The Linux Kernel Documentation — [Linux Security Module Usage](https://docs.kernel.org/admin-guide/LSM/index.html) dan [Linux Security Modules: General Security Hooks for Linux](https://docs.kernel.org/security/lsm.html).
8. Fedora Project — [Getting Started with SELinux](https://docs.fedoraproject.org/en-US/quick-docs/selinux-getting-started/), bagian mode dan kebijakan; SELinux Project — [The SELinux Notebook: Overview](https://github.com/SELinuxProject/selinux-notebook/blob/main/src/selinux_overview.md).
9. Canonical, Ubuntu Security Documentation — [AppArmor](https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/), untuk profil dan mode kebijakan.
10. Linux man-pages — [`namespaces(7)`](https://man7.org/linux/man-pages/man7/namespaces.7.html); The Linux Kernel Documentation — [Seccomp BPF](https://docs.kernel.org/userspace-api/seccomp_filter.html) dan [Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html).
11. Canonical, Ubuntu Security Documentation — [UEFI Secure Boot](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/), untuk contoh rantai boot; The Linux Kernel Documentation — [Kernel Module Signing Facility](https://docs.kernel.org/admin-guide/module-signing.html), bagian opsi permissive dan restrictive.

Daftar rujukan umum: [[References & Research Sources]].
