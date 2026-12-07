---
title: Concurrency & Parallelism
tags:
  - computer-science
  - concurrency
  - parallelism
  - threads
---

## Gambaran Umum

Sebuah editor bisa tetap menerima input sambil menunggu file dibaca. Sebuah program pengolah gambar bisa memakai beberapa core untuk menghitung bagian yang berbeda pada saat yang sama. Kedua contoh melibatkan banyak pekerjaan, tetapi yang pertama menekankan **concurrency** dan yang kedua juga memanfaatkan **parallelism**. Saat pekerjaan berbagi data, urutan operasi dapat menentukan benar atau salahnya hasil. [1][2][3]

## Tujuan Belajar

- Membedakan concurrency, parallelism, multitasking, dan eksekusi asynchronous.
- Menelusuri bagaimana instruction interleaving menghasilkan urutan yang berbeda.
- Menjelaskan thread safety serta membedakan race condition dan data race.

## Prasyarat

Kenali proses, thread, scheduling, dan context switch dari [[01. Foundations/Computer Science/01. Operating Systems/Process and CPU Management|Process & CPU Management]].

## 39. What Is Concurrency?

**Concurrency** berarti beberapa tugas sedang berlangsung dalam rentang waktu yang tumpang tindih. Ketika satu tugas menunggu, tugas lain dapat maju. Pada satu core yang menjalankan satu alur instruksi pada satu waktu, kemajuan tugas-tugas concurrent dapat terjadi secara bergantian. [1][2]

## 40. What Is Parallelism?

**Parallelism** berarti pekerjaan benar-benar dieksekusi pada waktu yang sama. Misalnya, dua core menghitung piksel dari dua bagian gambar secara bersamaan. Pembagian ini dapat mempersingkat waktu selesai apabila pekerjaannya cukup independen dan biaya koordinasinya tidak terlalu besar. [2]

## 41. Concurrency vs Parallelism

| Pertanyaan              | Concurrency                                                        | Parallelism                                                                  |
| ----------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| Apa fokusnya?           | Mengelola kemajuan beberapa tugas yang berlangsung tumpang tindih. | Menjalankan beberapa pekerjaan secara serentak.                              |
| Apakah satu core cukup? | Ya, misalnya lewat pergantian giliran pada satu alur eksekusi.     | Memerlukan resource eksekusi yang dapat bekerja serentak, misalnya dua core. |
| Contoh                  | Aplikasi melayani input saat operasi I/O belum selesai.            | Dua core menghitung bagian gambar pada saat yang sama.                       |

Sebuah sistem bisa memiliki banyak tugas concurrent tetapi hanya beberapa yang berjalan paralel pada satu waktu. Contohnya, sepuluh tugas dapat aktif dalam satu periode, tetapi hanya dua yang mengeksekusi instruksi pada saat yang sama jika hanya ada dua core dan tiap core menjalankan satu alur. [1][2]

## 42. Multitasking

**Multitasking** adalah kemampuan OS mengelola beberapa tugas sehingga semuanya dapat membuat kemajuan dalam satu periode. Scheduler memilih tugas yang siap. Satu tugas dapat kehilangan giliran karena **preemption**, yaitu OS mengambil kembali CPU, atau berhenti sementara karena menunggu I/O. Ketika CPU beralih tugas, OS menyimpan dan memulihkan konteks eksekusi yang diperlukan. [1][2]

## 43. Multicore Processing

Prosesor **multicore** memiliki beberapa core yang bisa menjalankan alur kerja berbeda secara serentak. OS dapat menjadwalkan thread dari proses yang sama atau dari proses berbeda ke beberapa core. Menambah core tidak otomatis mempercepat seluruh program: tahap serial, ketidakseimbangan beban, atau perebutan data bersama dapat membatasi manfaatnya. [2]

## 44. Synchronous vs Asynchronous Execution

Pada operasi **synchronous**, pemanggilan baru kembali setelah pekerjaan selesai atau gagal. Pada operasi **asynchronous**, pemanggilan dapat kembali sebelum pekerjaan selesai. Pemanggil bisa mengerjakan hal lain dan menerima hasil melalui mekanisme seperti callback atau promise. **Promise** adalah objek yang mewakili hasil yang mungkin baru tersedia nanti. [3]

Sebagai contoh, Node.js menyediakan operasi baca file synchronous yang menahan eksekusi JavaScript pemanggil sampai selesai dan API asynchronous yang melaporkan hasil kemudian. Asynchronous menjelaskan cara hasil ditunggu atau diterima; cara itu tidak otomatis membuat dua callback JavaScript berjalan paralel. [3]

## 45. Instruction Interleaving

**Interleaving** adalah susunan operasi dari beberapa alur eksekusi yang saling berselang. Model sederhana ini menunjukkan dua thread menaikkan penghitung awal `0`. Setiap thread memiliki langkah baca, hitung, dan tulis. Jika keduanya membaca sebelum ada yang menulis, pembaruan kedua dihitung dari nilai lama dan menimpa pembaruan pertama. [1]

```mermaid
sequenceDiagram
  participant A as Thread A
  participant K as Penghitung bersama
  participant B as Thread B
  A->>K: Baca dan dapat 0
  B->>K: Baca dan dapat 0
  A->>K: Tulis 1
  B->>K: Tulis 1
  Note over A,B: Hasil akhir 1, satu pembaruan hilang
```

Diagram ini adalah simulasi urutan operasi, bukan jaminan hasil dari program C++ yang mengakses variabel biasa tanpa sinkronisasi. Aturan bahasa juga menentukan apa yang boleh diasumsikan tentang eksekusi program. [4]

## 46. Nondeterministic Execution

**Nondeterministic execution** berarti input yang sama tidak selalu menghasilkan urutan eksekusi yang sama. Waktu selesainya I/O dan pilihan scheduler dapat berbeda. Pada contoh penghitung, jika A menyelesaikan semua langkah sebelum B mulai membaca, hasilnya `2`; jika keduanya membaca sebelum salah satu menulis, model menghasilkan `1`. Karena itu, satu pengujian yang menghasilkan `2` belum menunjukkan bahwa implementasi aman untuk semua interleaving. [1][2]

## 47. Thread Safety

Kode **thread-safe** mempertahankan perilaku yang dijanjikan ketika beberapa thread memakainya sesuai kontrak. Salah satu cara adalah menghindari mutasi bersama. Cara lain adalah menempatkan rangkaian operasi yang harus utuh dalam **critical section**, bagian kode yang dilindungi dengan mekanisme seperti mutex. Untuk penghitung, lindungi seluruh baca–ubah–tulis atau gunakan operasi atomic increment yang melakukan penambahan sebagai satu operasi. Mengunci pembacaan dan penulisan secara terpisah masih bisa membiarkan pembaruan hilang. [1][4]

## 48. Race Conditions

**Race condition** terjadi ketika kebenaran hasil bergantung pada urutan relatif kejadian. Contoh: dua thread sama-sama melihat satu slot masih tersedia, lalu masing-masing mengambil keputusan sebelum hasil thread lain terlihat. Jika pemeriksaan dan pengambilan slot merupakan dua langkah terpisah, keduanya dapat mengklaim slot yang sama walau setiap akses individu memakai operasi atomik. Perbaikannya perlu mencakup aturan “periksa dan ambil” sebagai satu tindakan logis. [1][4]

## 49. Data Races

Dalam C++, **data race** terjadi jika dua tindakan yang berpotensi berjalan bersamaan bertentangan pada lokasi memori yang sama, setidaknya satu bukan atomik, dan keduanya tidak diurutkan oleh **happens-before**, relasi urutan yang ditentukan model memori. Contohnya, satu thread menulis `int` biasa sementara thread lain membacanya tanpa sinkronisasi. Data race menyebabkan **undefined behavior** dalam C++, sehingga hasil tidak dapat diprediksi dengan memilih salah satu interleaving ilustratif. [4]

Data race adalah kategori yang diperiksa model memori. Race condition lebih luas: contoh dua thread yang sama-sama mengklaim satu slot bisa salah walaupun setiap aksesnya atomik. Lihat [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] untuk happens-before dan deteksi dengan ThreadSanitizer.

## Inti Materi

- Concurrency membahas kemajuan tugas yang bertumpang tindih; parallelism membahas eksekusi serentak.
- Asynchronous tidak menjamin parallelism, dan satu core tetap dapat menjalankan tugas secara concurrent.
- Operasi gabungan perlu dilindungi secara utuh jika kebenarannya bergantung pada perubahan state bersama.
- Tidak adanya data race belum membuktikan tidak adanya race condition.

## Latihan Mandiri

1. Pada satu core, editor menangani input saat operasi baca file masih menunggu. Apa yang membuatnya concurrent?
2. Sebuah API mengembalikan promise. Apakah ini membuktikan callback-nya akan berjalan di core lain?
3. Penghitung awal `0`. A membaca `0` dan tertunda; B membaca `0` dan menulis `1`; A kemudian menulis `1`. Berapa hasil model, dan operasi apa yang perlu dilindungi?
4. Dua thread memakai load dan store atomik untuk memeriksa lalu menandai sebuah slot. Mengapa slot masih bisa diklaim dua kali?
5. Dalam C++, satu thread menulis `int` biasa dan thread lain membacanya tanpa sinkronisasi. Mengapa hasilnya tidak boleh disimpulkan dari urutan baca dan tulis di diagram saja?

<details>
<summary>Kunci jawaban</summary>

1. Interval pekerjaan baca file dan pemrosesan input bertumpang tindih. CPU bisa mengerjakan input saat baca file menunggu.
2. Tidak. Promise menjelaskan bagaimana hasil tersedia kemudian, bukan di core mana callback berjalan.
3. Hasilnya `1`. Lindungi keseluruhan baca–ubah–tulis atau gunakan atomic increment.
4. Atomisitas masing-masing akses tidak menggabungkan pemeriksaan dan pengambilan menjadi satu operasi. Keduanya dapat mengamati slot kosong sebelum salah satu menandainya.
5. Jika aksesnya bertentangan dan tidak terurut oleh happens-before, terjadi data race dan perilaku C++ tidak terdefinisi.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/06. Process and Thread/index|Processes & Threads]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/06. Process and Thread/Inter-Process Communication|Inter-Process Communication (IPC)]] — komunikasi dan koordinasi ketika pekerjaan berada pada proses berbeda.
- [[01. Foundations/Computer Science/06. Process and Thread/Advanced Concurrency and Multicore|Advanced Concurrency & Multicore]] — memory ordering, lock-free, dan false sharing.

## Referensi

1. Remzi H. Arpaci-Dusseau dan Andrea C. Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) dan [Locks](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf).
2. Arpaci-Dusseau dan Arpaci-Dusseau, _Operating Systems: Three Easy Pieces_ — [Mechanism: Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf) dan [Multiprocessor Scheduling](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-multi.pdf).
3. Node.js, [File system](https://nodejs.org/api/fs.html), bagian API synchronous, callback, dan promise; [Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop).
4. ISO/IEC JTC 1/SC 22/WG 21, _Working Draft, Standard for Programming Language C++_ — [`[intro.races]`](https://eel.is/c++draft/intro.races) dan [`[atomics.order]`](https://eel.is/c++draft/atomics.order), salinan draft daring.

Daftar rujukan umum: [[References & Research Sources]].
