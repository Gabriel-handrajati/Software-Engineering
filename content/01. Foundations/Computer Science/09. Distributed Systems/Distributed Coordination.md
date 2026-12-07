---
title: Distributed Coordination
tags:
  - computer-science
  - distributed-systems
  - consensus
  - raft
  - paxos
---

## Gambaran Umum

Jika beberapa server menyimpan log yang sama, mereka perlu menyepakati pembaruan mana yang berlaku. Memilih satu leader dapat menyederhanakan alur, tetapi leader bisa terputus dari kelompoknya dan belum menyadarinya. Protokol koordinasi mengatur cara memilih leader, menyepakati nilai, dan melindungi resource dari tindakan pemegang lock lama. [1][2][3]

## Tujuan Belajar

- Membedakan leader election dari consensus.
- Menjelaskan peran term, quorum, dan log pada Raft, serta proposal pada Paxos.
- Menjelaskan mengapa lease saja belum cukup dan bagaimana fencing membantu.

## Prasyarat

Pahami timeout dan partisi dari [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Challenges|Distributed Systems Challenges]] serta replication dan quorum dari [[01. Foundations/Computer Science/09. Distributed Systems/Data Distribution|Data Distribution]].

## 26. Leader Election

**Leader election** memilih satu node untuk menjalankan peran tertentu, seperti mengoordinasikan perubahan log. Protokol dapat memakai **term**, yaitu nomor periode kepemimpinan, agar pesan dari periode sebelumnya dapat dikenali. Timeout hanya memicu dugaan bahwa leader tidak dapat dijangkau; ia bukan bukti leader lama sudah berhenti. Pemilihan yang aman bergantung pada aturan suara dan quorum yang dipakai. [1]

## 27. Distributed Consensus

**Consensus** memungkinkan beberapa node menyepakati nilai atau keputusan menurut aturan tertentu. **Agreement** berarti tidak ada dua peserta yang memutuskan nilai yang bertentangan untuk keputusan yang sama. Protokol juga mendefinisikan nilai mana yang boleh diputuskan dan kapan kemajuan dapat dijamin. Menentukan siapa leader tidak otomatis menentukan pembaruan mana yang sudah disepakati. Jika quorum yang diperlukan tidak dapat berkomunikasi, protokol dapat berhenti menerima keputusan baru agar agreement tetap terjaga. [1][2]

## 28. Raft Algorithm

**Raft** mengelola **replicated log**, yaitu urutan perintah yang direplikasi ke beberapa server. Node dapat berperan sebagai follower, candidate, atau leader. Jika follower tidak mendapat heartbeat dalam batas waktu, ia dapat menaikkan term, menjadi candidate, dan meminta suara. Node memberi paling banyak satu suara per term, dan aturan pemilihan memperhitungkan keterkinian log kandidat. Kandidat dengan suara mayoritas menjadi leader. [1]

Diagram menunjukkan satu entri **term saat ini** pada cluster tiga node. Leader dapat menandainya committed setelah entri tereplikasi ke mayoritas, termasuk dirinya sendiri. Follower lain dapat menyusul kemudian. Entri dari term lama tidak ditandai committed hanya dengan menghitung salinan entri lama itu; commit entri term saat ini juga mencakup prefix log sebelumnya. [1]

```mermaid
sequenceDiagram
  participant L as Leader
  participant F as Follower A
  participant G as Follower B
  Note over L: Simpan entri term saat ini
  L->>F: AppendEntries membawa entri baru
  F-->>L: Entri diterima
  Note over L: Leader dan A sudah mayoritas, entri committed
  L->>G: Replikasi dan beri tahu batas commit
```

### Contoh Praktis: Lima Node Terpisah Menjadi Dua dan Tiga

Cluster beranggotakan A, B, C, D, dan E memerlukan `3` suara untuk mayoritas. A adalah leader sebelum jalur terputus dan kini hanya dapat menghubungi B. Sisi A–B tidak dapat meng-commit entri baru karena hanya memiliki `2` node, walaupun A belum menyadari pergantian leader. Sisi C–D–E dapat memilih leader baru jika ada kandidat yang memenuhi aturan pemilihan dan ketiganya dapat berkomunikasi. Pemilihan tidak membatalkan entri yang sebelumnya sudah committed. [1]

## 29. Paxos Algorithm

**Basic Paxos** menjelaskan cara memilih satu nilai. **Proposer** menawarkan nilai, **acceptor** ikut membuat keputusan, dan **learner** mengetahui nilai yang telah dipilih. Pada alur umum: [2]

1. Proposer memilih nomor proposal unik dan mengirim **prepare**. Acceptor dapat menyetujui prepare dengan nomor lebih tinggi daripada yang sudah dijanjikannya. Ia berjanji tidak menerima proposal bernomor lebih rendah dan melaporkan proposal bernomor tertinggi yang sudah ia terima pada fase accept, jika ada.
2. Setelah mendapat janji dari mayoritas, proposer memakai nilai dari proposal bernomor tertinggi yang dilaporkan sudah diterima, jika ada. Jika tidak ada, proposer boleh memakai nilai baru. Ia kemudian mengirim **accept request** dengan nomor proposal dan nilai itu.
3. Nilai dipilih setelah mayoritas acceptor menerima proposal. Acceptor dapat menolak bila telah berjanji pada nomor yang lebih tinggi.

Persinggungan mayoritas dan aturan memilih nilai yang sudah diterima membantu menjaga satu keputusan. Basic Paxos memilih satu nilai; menyusun log memerlukan rangkaian keputusan atau protokol turunannya. Raft membahas replicated log dengan pemilihan leader sebagai bagian eksplisit dari protokol. [1][2]

## 30. Distributed Locks

**Distributed lock** mengoordinasikan siapa yang boleh mengakses resource di antara beberapa proses atau mesin. Sebagian layanan memberi hak dengan **lease** yang dapat kedaluwarsa. Namun pemegang lama dapat berhenti sementara dan baru melanjutkan setelah lease habis. Ia mungkin masih sempat mengirim permintaan tanpa mengetahui bahwa lock telah diberikan kepada pemegang baru. [3]

Salah satu pola pengamanan adalah **fencing token**, yaitu nomor yang naik setiap lock diberikan kembali. Resource tujuan memeriksa token sebagai bagian dari penerimaan perubahan. Misalnya, setelah menerima operasi bertoken `42`, resource menolak operasi yang datang kemudian dengan token `41`. Mekanisme ini hanya membantu bila resource tujuan benar-benar menegakkan pemeriksaan tersebut; pemberian token di layanan lock saja tidak menyaring permintaan lama. [3][4]

## Inti Materi

- Pemilihan menentukan siapa yang mengoordinasikan; consensus menentukan keputusan yang disepakati.
- Mayoritas mencegah dua kelompok terpisah memperoleh quorum untuk keputusan yang sama pada keanggotaan tetap.
- Raft mengelola replicated log; Basic Paxos memilih satu nilai.
- Lease membatasi masa hak memakai lock, sedangkan pemeriksaan fencing membantu menolak permintaan pemegang lama.

## Latihan Mandiri

1. Mengapa timeout pemilihan tidak membuktikan leader lama berhenti?
2. Cluster Raft empat node terpisah menjadi dua kelompok masing-masing dua node. Berapa mayoritas yang diperlukan, dan apakah salah satu sisi dapat meng-commit entri baru?
3. Apa perbedaan antara menjadi leader dan meng-commit suatu entri?
4. Mengapa proposer Paxos dapat harus mengusulkan nilai yang diterima pada proposal sebelumnya?
5. Pemegang baru sudah menulis dengan token `42`. Bagaimana resource yang menegakkan fencing harus menangani permintaan terlambat dengan token `41`?

<details>
<summary>Kunci jawaban</summary>

1. Leader lama bisa lambat atau masih berjalan di sisi lain partisi. Timeout hanya menunjukkan pesan tidak tiba tepat waktu.
2. Mayoritas adalah `3`. Tidak ada sisi yang dapat meng-commit entri baru dengan hanya dua node.
3. Leader terpilih untuk mengoordinasikan log. Entri masih harus memenuhi aturan commit, termasuk replikasi ke mayoritas untuk entri term saat ini.
4. Nilai itu mungkin sudah menjadi bagian dari keputusan yang dipilih. Aturan proposal tertinggi yang dilaporkan menjaga agar keputusan tidak berubah.
5. Tolak permintaan dengan token `41` karena lebih lama daripada token yang sudah diterima.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/09. Distributed Systems/index|Distributed Systems]] — daftar materi bab ini.
- [[01. Foundations/Computer Science/09. Distributed Systems/Data Distribution|Data Distribution]] — quorum, replikasi, dan consistency.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Challenges|Distributed Systems Challenges]] — partisi dan ketidakpastian timeout.
- [[01. Foundations/Computer Science/06. Process and Thread/Synchronization and Coordination|Synchronization & Coordination]] — perbandingan dengan penguncian pada shared memory.

## Referensi

1. Diego Ongaro dan John Ousterhout, [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf), USENIX ATC 2014, versi diperluas, terutama §5 tentang election, replikasi, dan safety.
2. Leslie Lamport, [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf), _ACM SIGACT News_, 32(4), 2001.
3. Mike Burrows, [The Chubby Lock Service for Loosely-Coupled Distributed Systems](https://research.google.com/archive/chubby-osdi06.pdf), USENIX OSDI 2006, bagian lock dan sequencer untuk pemeriksaan permintaan di resource tujuan.
4. Martin Kleppmann, [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html), 2016, untuk contoh fencing token dan pemegang lease yang terlambat.

Daftar rujukan umum: [[References & Research Sources]].
