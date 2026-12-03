---
title: Virtualization & Containers
tags:
  - computer-science
  - operating-systems
  - virtualization
  - containers
  - linux
---

## Gambaran Umum

Satu mesin fisik dapat menjalankan beberapa lingkungan aplikasi. **Virtual machine** menyediakan mesin virtual tempat guest OS menjalankan kernelnya sendiri. **Container** Linux menjalankan proses dengan tampilan resource dan pembatasan yang diatur oleh kernel bersama. Perbedaan ini memengaruhi kompatibilitas, pemakaian resource, dan batas isolasi. [1][7]

Memahami kedua model membantu memilih lingkungan untuk pengujian OS, menjalankan layanan, atau mengatur batas CPU dan memori aplikasi.

## Tujuan Belajar

- Membedakan hypervisor, guest OS, virtual machine, dan container Linux.
- Menjelaskan hubungan full virtualization, para-virtualization, dan bantuan perangkat keras.
- Menjelaskan fungsi namespaces, cgroups, image, dan container runtime.
- Membandingkan batas isolasi VM dan container untuk kebutuhan penggunaan yang berbeda.

## Prasyarat

Pahami kernel dan user space dari [[01. Foundations/Computer Science/01. Operating Systems/OS Fundamentals and Architecture|OS Fundamentals & Architecture]], alokasi dan translasi memori dari [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]], serta least privilege dari [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]].

## 121. What Is Virtualization?

**Virtualization** membuat tampilan logis atas resource nyata. Sebagai contoh, beberapa OS dapat melihat CPU, RAM, dan disk virtual masing-masing, walaupun semuanya memakai perangkat fisik yang sama. Lapisan virtualisasi menghubungkan operasi terhadap resource virtual dengan resource yang dialokasikan untuknya. [1]

Virtualisasi bisa dilakukan pada tingkat mesin maupun tingkat OS. Di bagian berikut, VM membahas virtualisasi mesin; container membahas isolasi proses pada tingkat OS. [1][7]

## 122. Hypervisors (Type 1 & Type 2)

**Hypervisor** atau **virtual machine monitor** mengelola eksekusi VM dan aksesnya ke resource. Klasifikasi berikut melihat letak lapisan hypervisor, bukan mengukur tingkat keamanan atau performanya. [1]

| Jenis                 | Susunan umum                                                                         | Implikasi                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| Type 1 (_bare-metal_) | Hypervisor berjalan langsung di atas hardware.                                       | Virtualisasi menjadi fungsi utama platform, yang masih bisa memiliki komponen pengelolaan tambahan. |
| Type 2 (_hosted_)     | Virtualisasi disajikan sebagai aplikasi di atas host OS, misalnya Oracle VirtualBox. | Memanfaatkan lingkungan host yang sudah berjalan, praktis untuk eksperimen di workstation.          |

Produk nyata dapat membagi pekerjaan antara modul kernel, proses user space, dan layanan pengelolaan. Linux KVM menyediakan antarmuka kernel `/dev/kvm`, sedangkan QEMU dapat memakai KVM untuk mempercepat eksekusi CPU guest sambil menyediakan model perangkat virtual. Jangan menilai seluruh susunan hanya dari nama satu komponennya. [2][3]

## 123. Virtual Machines

**Virtual machine** (VM) adalah lingkungan eksekusi dengan CPU virtual (**vCPU**), memori, dan perangkat virtual. **Guest OS** diboot di dalam VM dan mengelola aplikasi dengan kernel guest. Hypervisor membatasi akses guest ke resource host dan VM lain sesuai konfigurasi. [1][3]

Misalnya, satu mesin pengembangan dapat menjalankan Linux sebagai host dan VM untuk menguji kernel guest yang berbeda. vCPU adalah unit eksekusi yang dilihat guest; satu vCPU tidak selalu berarti satu core fisik khusus. [1][3]

## 124. Full vs. Para-Virtualization

**Full virtualization** memberikan antarmuka mesin yang memungkinkan guest OS berjalan tanpa harus diubah khusus agar tahu dirinya berada dalam VM. Pada **para-virtualization**, guest atau drivernya sadar akan antarmuka virtualisasi dan bekerja sama dengan lapisan virtualisasi. [1][4]

Kedua pendekatan bisa dipakai bersama. Guest dapat berjalan di VM tanpa modifikasi kernel khusus, tetapi memakai driver **virtio** untuk I/O jika tersedia. Driver itu berbicara ke perangkat virtual yang dirancang untuk guest, alih-alih meniru persis perangkat fisik lama. [3][4]

## 125. Hardware-Assisted Virtualization

**Hardware-assisted virtualization** memakai fitur prosesor seperti Intel VT-x atau AMD-V untuk membantu menjalankan kode guest dan mengalihkan operasi tertentu ke hypervisor saat perlu penanganan. Bantuan hardware juga dapat mencakup translasi memori bertingkat, misalnya EPT pada Intel atau NPT pada AMD. [1][3]

```text
Alamat virtual guest → alamat fisik menurut guest → alamat fisik host
                    page table guest           pemetaan tingkat kedua
```

Diagram ini menunjukkan bahwa alamat yang dipandang “fisik” oleh guest masih perlu diterjemahkan ke resource fisik host. Bantuan hardware tidak menghilangkan peran hypervisor, dan tidak meniadakan penggunaan driver para-virtual untuk I/O. [3][4]

## 126. Containers vs. Virtual Machines

Diagram membandingkan dua susunan yang umum. Container Linux menjalankan proses dengan kernel Linux yang sama; VM menjalankan kernel guest tersendiri. [1][7]

```mermaid
flowchart LR
  subgraph VM["Virtual machine"]
    GuestApp["Aplikasi guest"] --> GuestKernel["Kernel guest"]
  end
  subgraph CT["Container Linux"]
    ContainerApp["Proses dalam container"]
  end
  GuestKernel --> Hypervisor["Hypervisor"]
  ContainerApp --> HostKernel["Kernel Linux bersama"]
  Hypervisor --> Hardware["Resource fisik"]
  HostKernel --> Hardware
```

| Aspek                | Container Linux                                                           | Virtual machine                                                             |
| -------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Kernel               | Berbagi kernel dengan lingkungan Linux yang menjalankannya.               | Guest membawa kernel sendiri.                                               |
| Startup dan resource | Biasanya lebih ringan karena tidak membungkus boot guest OS.              | Menyediakan mesin virtual dan guest OS, sehingga ada resource tambahan.     |
| Pilihan penggunaan   | Mengemas aplikasi dan dependensi untuk lingkungan kernel yang kompatibel. | Menguji kernel berbeda atau memisahkan lingkungan pada batas mesin virtual. |

Jika container Linux dijalankan di platform non-Linux, lingkungan yang menyediakannya dapat berupa VM Linux. Container di dalam VM itu tetap berbagi kernel **guest Linux**. [1][7]

## 127. Linux Namespaces

**Namespace** membatasi tampilan suatu kelas resource kernel. Proses yang berada pada namespace tertentu bisa melihat himpunan resource berbeda dari proses di luar namespace itu. Contohnya: [5]

- **PID namespace** memberi tampilan terpisah atas nomor dan daftar proses.
- **Mount namespace** memberi tampilan mount yang dapat berbeda.
- **Network namespace** memisahkan antarmuka, rute, dan state jaringan tertentu.
- **User namespace** dapat memetakan UID dan GID di dalamnya ke identitas berbeda di luar namespace.

Namespace bukan salinan kernel. Ia juga tidak otomatis membatasi berapa banyak CPU atau RAM yang dapat dipakai oleh proses. [5][6]

## 128. Control Groups (cgroups)

**Cgroups** mengelompokkan proses agar kernel dapat mengukur dan mengendalikan pemakaian resource kelompok. Pada **cgroup v2**, contoh pengaturnya ialah `cpu.max` untuk kuota waktu CPU per periode, `memory.max` untuk batas memori, dan `pids.max` untuk batas jumlah task. [6]

Contohnya, `cpu.max` dengan nilai `50000 100000` memberi kelompok kuota `50 ms` waktu CPU setiap periode `100 ms` untuk tugas yang memakai penjadwalan kelas fair. Itu membatasi jatah waktu CPU, bukan menetapkan bahwa proses harus berjalan pada satu core tertentu. [6]

Namespace menjawab **resource apa yang terlihat**, sedangkan cgroups menjawab **berapa banyak resource yang dapat dipakai**. Container bisa memakai keduanya: PID namespace membatasi tampilan proses, sementara `memory.max` membatasi penggunaan memori kelompok. [5][6]

## 129. Container Runtimes & Images

**Image** adalah paket yang berisi konfigurasi dan lapisan filesystem aplikasi. **Container** adalah instans yang memakai image itu. Dua container bisa dibuat dari image yang sama dengan konfigurasi runtime berbeda, misalnya batas memori atau mount berbeda. [8]

1. Pengelola seperti **containerd** dapat mengambil image dari registry dan menyiapkan filesystem untuk container.
2. Konfigurasi runtime menjelaskan proses apa yang akan dimulai serta lingkungan yang disediakan.
3. Runtime tingkat rendah seperti **runc** membuat dan menjalankan container sesuai konfigurasi dalam standar OCI. [8]

Standar **OCI Image Specification** mendeskripsikan bentuk image, sedangkan **OCI Runtime Specification** mendeskripsikan konfigurasi dan siklus hidup container. Nama image yang sama tidak menentukan izin atau resource runtime yang sama. [8]

## 130. Container Isolation & Security

Container berbagi kernel Linux. Namespaces dan cgroups memberi pemisahan tampilan dan batas resource, tetapi bukan seluruh kebijakan keamanan. Izin file, capabilities, filter system call seperti seccomp, dan kebijakan LSM dapat membatasi akses lainnya sesuai konfigurasi. [5][6][7][9]

Terapkan **least privilege** pada runtime: gunakan identitas dengan izin yang diperlukan, hindari hak istimewa luas untuk aplikasi biasa, dan pilih mount serta akses perangkat sesuai kebutuhan. Tinjau juga asal image dan pembaruannya. VM memberi batas berbeda melalui kernel guest, tetapi VM tetap bergantung pada keamanan hypervisor dan konfigurasi aksesnya. [1][7][9]

## Contoh Praktis: Amati Namespace dan Cgroup Sendiri

Pada Linux, baca informasi berikut dari Bash di host atau container. Perintah tidak menjalankan container baru dan tidak mengubah pengaturannya. [5][6]

```bash
ls -l "/proc/$$/ns/"{pid,mnt,net,user}
cat "/proc/$$/cgroup"
```

Tautan di `/proc` menunjukkan identitas namespace shell. Jika platform mendukungnya, bandingkan hasil antar dua shell untuk melihat mana yang berbagi namespace. File `cgroup` menunjukkan keanggotaan kelompok, bukan batas numerik yang diterapkan. Salah satu hasil saja tidak membuktikan bahwa proses berjalan di container atau bahwa isolasinya sudah memadai. [5][6]

## Kesalahan Umum

- **Menyamakan container dengan VM kecil.** Container Linux berbagi kernel; VM membawa kernel guest.
- **Menganggap para-virtualization dan bantuan hardware saling meniadakan.** Fitur CPU virtualisasi dapat dipakai bersama driver virtio.
- **Menganggap namespace membatasi RAM.** Batas memori kelompok ditetapkan lewat pengatur resource seperti cgroup.
- **Menganggap image menentukan keamanan runtime.** Identitas, mount, perangkat, dan kebijakan runtime juga menentukan akses aktual.

## Inti Materi

- Hypervisor mengelola mesin virtual; guest OS mengelola aplikasinya dengan kernel sendiri.
- Container mengemas dan menjalankan proses di lingkungan kernel bersama.
- Namespaces memisahkan tampilan resource; cgroups mengukur dan membatasi pemakaian.
- Pilih VM atau container berdasarkan kebutuhan kernel, beban resource, dan batas isolasi yang dibutuhkan.

## Latihan Mandiri

1. Kamu perlu menguji dua versi kernel Linux tanpa mengganti kernel mesin utama. Mengapa VM lebih cocok daripada dua container Linux biasa?
2. Apakah guest yang memakai VT-x masih bisa memakai driver virtio untuk disk? Jelaskan peran keduanya.
3. Dua proses melihat daftar PID berbeda, tetapi keduanya masih dapat memakai banyak RAM. Mekanisme mana yang memisahkan daftar PID, dan mana yang dapat membatasi RAM?
4. Dua container dibuat dari image yang sama. Apakah keduanya pasti mendapat mount dan batas CPU yang sama?
5. Sebuah container tidak kehabisan kuota memori, tetapi aplikasi masih dapat membaca direktori host yang dipasang. Mengapa cgroup tidak mencegah akses tersebut?

<details>
<summary>Kunci jawaban</summary>

1. VM membolehkan setiap guest menjalankan kernelnya sendiri. Container Linux biasa berbagi kernel dari lingkungan yang menjalankannya.
2. Bisa. VT-x membantu eksekusi CPU guest; virtio memberi antarmuka I/O para-virtual antara driver guest dan platform virtual.
3. PID namespace memisahkan tampilan daftar proses. Memory cgroup dapat membatasi penggunaan memori.
4. Tidak. Image mendefinisikan paket dan konfigurasi image, tetapi mount dan kuota dapat ditentukan terpisah pada runtime.
5. Cgroup mengatur pemakaian resource. Akses file ditentukan oleh tampilan filesystem, konfigurasi mount, kredensial, izin, dan kebijakan keamanan.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/01. Operating Systems/index|Operating Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/01. Operating Systems/Memory Management|Memory Management]] — translasi alamat, alokasi halaman, dan OOM.
- [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]] — proses, thread, dan pembagian waktu CPU.
- [[01. Foundations/Computer Science/01. Operating Systems/Protection and Security|Protection & Security]] — least privilege, seccomp, LSM, dan batas isolasi.

## Referensi

1. NIST, [SP 800-125: Guide to Security for Full Virtualization Technologies](https://csrc.nist.gov/pubs/sp/800/125/final) (2011), bagian _Understanding Full Virtualization_.
2. Oracle, _Oracle VirtualBox User Manual_ — [Chapter 1: First Steps](https://www.virtualbox.org/manual/ch01.html), bagian terminologi host, guest, dan virtual machine.
3. QEMU Project — [About QEMU](https://www.qemu.org/docs/master/about/index.html), bagian _System Emulation_; The Linux Kernel Documentation — [KVM API](https://docs.kernel.org/virt/kvm/api.html) dan [The x86 KVM Shadow MMU](https://docs.kernel.org/virt/kvm/x86/mmu.html).
4. OASIS, [Virtual I/O Device (VIRTIO) Version 1.2](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html) (2022), bagian _Introduction_.
5. Linux man-pages — [`namespaces(7)`](https://man7.org/linux/man-pages/man7/namespaces.7.html), jenis namespace dan `/proc/pid/ns/`.
6. The Linux Kernel Documentation — [Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html), bagian CPU, memory, dan PID controller.
7. NIST, [SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final) (2017), bagian model container, risiko, dan pengendalian keamanan.
8. Open Container Initiative — [Image Specification](https://specs.opencontainers.org/image-spec/) dan [Runtime Specification](https://specs.opencontainers.org/runtime-spec/); [containerd](https://containerd.io/) dan [`runc`](https://github.com/opencontainers/runc), untuk peran implementasi.
9. The Linux Kernel Documentation — [Seccomp BPF](https://docs.kernel.org/userspace-api/seccomp_filter.html) dan [Linux Security Module Usage](https://docs.kernel.org/admin-guide/LSM/index.html).

Daftar rujukan umum: [[References & Research Sources]].
