---
title: Linked List Operations
tags:
  - data-structures
  - linked-list
---

## Gambaran Umum

Operasi linked list biasanya terdiri dari dua langkah: menemukan posisi, lalu membaca data atau mengubah hubungan antarnode. Menyambung ulang `next` bisa dilakukan dalam waktu tetap, tetapi menemukan node yang tepat masih bisa memerlukan traversal. [1][2]

## Tujuan Belajar

- Menelusuri list untuk membaca elemen atau mencari nilai.
- Menjelaskan perubahan `head`, `tail`, dan `next` saat menyisipkan serta menghapus node.
- Menghitung biaya operasi dan menangani list kosong atau berisi satu node.

## Prasyarat

Pahami komponen dari [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Fundamentals|Linked List Fundamentals]] dan varian dari [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Types of Linked Lists|Types of Linked Lists]].

Contoh memakai **linear singly linked list** tanpa sentinel yang menyimpan `head`, `tail`, dan penghitung `size`. Posisi dimulai dari `0`. Untuk `n` elemen, indeks baca, ubah, dan hapus adalah `0 ≤ i < n`; indeks sisip adalah `0 ≤ i ≤ n`. Periksa batas sebelum mengubah list. [1]

## 14. List Traversal

Mulai dari `head`, proses `data` pada node saat ini, lalu lanjut ke `next`. Berhenti saat reference menjadi `null`. List kosong tidak melakukan iterasi, sedangkan traversal lengkap mengunjungi `n` node dalam `O(n)`. Pada list circular, gunakan kondisi berhenti yang sesuai dengan variannya. [1][2]

## 15. Element Access

Untuk mengambil elemen pada indeks `i`, ikuti `next` sebanyak `i` kali dari `head`. Pembacaan indeks `0` langsung; pembacaan indeks sembarang membutuhkan `O(n)` pada kasus terburuk. Jika indeks terakhir sudah dikenali lewat `size`, `tail` dapat dipakai sebagai jalan pintas. [1]

## 16. Searching

Pencarian berdasarkan nilai atau kondisi membandingkan setiap payload hingga menemukan kecocokan atau mencapai akhir. Tentukan kontraknya: pencarian pertama pada `[10, 20, 10]` mengembalikan posisi `0` untuk nilai `10`; pencarian semua kecocokan perlu melanjutkan hingga akhir. Pencarian linear membutuhkan `O(n)` pada kasus terburuk. [1]

## 17. Insertion at Beginning

Isi `baru.next` dengan `head` lama, lalu pindahkan `head` ke `baru`. Jika sebelumnya kosong, pindahkan juga `tail` ke `baru`. Tambah `size` sekali. Operasi ini `O(1)`. [1]

## 18. Insertion at End

Node baru punya `next = null`. Jika list tidak kosong, hubungkan `tail.next` ke node baru, lalu geser `tail`. Jika kosong, arahkan `head` dan `tail` ke node baru. Biayanya `O(1)` dengan `tail` tersimpan; tanpa `tail`, mencari node terakhir dapat membutuhkan `O(n)`. [1]

## 19. Insertion at Specific Position

Untuk sisipan di tengah, cari node `sebelum` pada indeks `i - 1`. Isi `baru.next` dari `sebelum.next` sebelum mengganti `sebelum.next` dengan `baru`. Jika urutannya terbalik tanpa menyimpan penerus lama, sisa rantai bisa kehilangan jalur dari `head`. Indeks `0` memakai sisipan awal; indeks `n` pada list tak kosong memakai sisipan akhir. [1][2]

Diagram menunjukkan sisipan `20` setelah `10`. Node `30` dipertahankan dengan mengisi `next` pada node baru terlebih dahulu.

```mermaid
flowchart LR
  A["Awal: 10 → 30"] --> B["1. Atur 20.next ke 30"]
  B --> C["2. Atur 10.next ke 20"]
  C --> D["Hasil: 10 → 20 → 30"]
```

## 20. Deletion at Beginning

Pada list tak kosong, simpan `head` lama jika payload-nya akan dikembalikan, lalu jadikan `head.next` sebagai `head` baru. Kurangi `size`. Jika node terakhir ikut terhapus sehingga `head` menjadi `null`, set `tail` ke `null`. Operasi ini `O(1)`. [1]

## 21. Deletion at End

Pada list berisi lebih dari satu node, cari pendahulu `tail`, set `next`-nya ke `null`, lalu jadikan ia `tail` baru. `tail` saja tidak memberi jalan mundur, sehingga biayanya `O(n)` pada singly linked list. Pada doubly linked list, `tail.prev` memberi akses langsung ke pendahulu sehingga operasi dapat `O(1)`. Saat hanya ada satu node, penghapusan mengosongkan `head` dan `tail`. [1][2]

## 22. Deletion by Value or Position

Untuk menghapus kecocokan pertama berdasarkan nilai, telusuri list sambil menyimpan node saat ini dan pendahulunya. Untuk menghapus berdasarkan indeks, cari pasangan tersebut menurut posisi. Hubungkan pendahulu ke `target.next` dan, jika target adalah `tail`, perbarui `tail`. Penghapusan `head` memakai aturan penghapusan awal. Jika nilai tidak ditemukan, list tetap sama; indeks tidak valid ditangani sesuai kontrak API. [1][2]

### Contoh Praktis: Sisipkan dan Hapus Node Tengah

```javascript
const tail = { data: 30, next: null }
const head = { data: 10, next: tail }

const baru = { data: 20, next: head.next }
head.next = baru
console.log(head.next.data) // 20

head.next = baru.next
console.log(head.next.data) // 30
```

Kedua perubahan jalur `next` di atas `O(1)` karena pendahulunya sudah diketahui. Contoh hanya memanipulasi rantai tengah; class yang menyimpan `size` juga harus memperbarui penghitungnya.

## 23. Updating Nodes

Ubah payload dengan `node.data = nilaiBaru`. Node tetap berada di tempat yang sama karena `next` tidak berubah. Pembaruan itu `O(1)` jika node sudah diketahui; jika hanya indeks yang diketahui, tambahkan biaya untuk mencarinya. Pada list yang harus selalu terurut, mengganti payload dapat melanggar urutan sehingga node mungkin perlu diposisikan ulang.

## 24. List Size, IsEmpty & Clear

- **`size`** dapat diperoleh dengan menghitung node (`O(n)`) atau membaca penghitung tersimpan (`O(1)`). Penghitung harus berubah tepat sekali untuk setiap sisipan atau penghapusan yang berhasil.
- **`isEmpty`** dapat memeriksa `head === null` dalam `O(1)`.
- **`clear`** dapat mengatur `head` dan `tail` ke `null` serta `size` ke `0` dalam `O(1)` untuk memutus akses dari list. Biaya dan waktu reklamasi memori dibahas pada [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Implementation|Linked List Implementation]]. [1][3]

## Inti Materi

- Bedakan biaya menemukan posisi dari biaya mengubah link.
- Sisipan awal, sisipan akhir dengan `tail`, dan penghapusan awal dapat dilakukan dalam `O(1)`.
- Saat list menjadi kosong, `head`, `tail`, dan `size` harus konsisten.

## Latihan Mandiri

1. Pada `10 → 20 → 30`, berapa langkah `next` untuk membaca indeks `2`? Apa yang berubah jika API langsung mengenali indeks tersebut sebagai posisi terakhir?
2. Mengapa `tail` tidak cukup untuk menghapus node terakhir secara `O(1)` pada singly linked list?
3. Apa state `head`, `tail`, dan `size` setelah satu-satunya elemen dihapus?

<details>
<summary>Kunci jawaban</summary>

1. Dua langkah dari `head`. Jika API memakai `tail` untuk indeks terakhir, tidak ada langkah `next`.
2. Penghapusan perlu menjadikan pendahulu sebagai `tail` baru, tetapi node terakhir tidak memiliki `prev`.
3. `head` dan `tail` menjadi `null`, dan `size` menjadi `0`.

</details>

## Topik Terkait

- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/index|Linked Lists]]
- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Implementation|Linked List Implementation]]
- [[01. Foundations/Data Structures & Algorithms/05. Searching/index|Searching]]

## Referensi

1. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [SLList: A Singly-Linked List](https://opendatastructures.org/ods-java/3_1_SLList_Singly_Linked_Li.html).
2. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [DLList: A Doubly-Linked List](https://opendatastructures.org/ods-java/3_2_DLList_Doubly_Linked_Li.html).
3. MDN Web Docs, [Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Memory_management).
