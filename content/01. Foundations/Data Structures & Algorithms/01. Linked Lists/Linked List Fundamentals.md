---
title: Linked List Fundamentals
tags:
  - data-structures
  - linked-list
---

## Gambaran Umum

Linked list menyimpan urutan elemen dengan menghubungkan satu **node** ke node berikutnya. Untuk membaca elemen ketiga, kita mengikuti dua hubungan dari node pertama. Cara ini berbeda dari array, yang dapat mengakses elemen langsung berdasarkan indeks. [1][2]

## Tujuan Belajar

- Membedakan struktur data, abstract data type (ADT), dan implementasinya.
- Menelusuri node melalui `head`, `next`, dan penanda akhir.
- Membandingkan biaya akses serta perubahan pada array dan linked list.

## Prasyarat

Pahami perbedaan nilai, reference, dan objek dari [[01. Foundations/Programming Fundamentals/01. Variables/References and Memory|References & Memory]].

## 1. What Is a Data Structure?

**Struktur data** adalah cara mengatur data agar operasi tertentu dapat dilakukan. Pemilihannya bergantung pada operasi yang paling sering dilakukan: mengakses posisi tertentu, menambah elemen di ujung, atau menyisipkan elemen setelah posisi yang sudah diketahui. [1][3]

## 2. Abstract Data Type (ADT)

**Abstract data type** mendefinisikan operasi yang tersedia dan perilakunya. Sebagai contoh, Queue menetapkan bahwa elemen yang masuk lebih dahulu keluar lebih dahulu (**FIFO**). Queue dapat diimplementasikan dengan linked list atau array melingkar; aturan FIFO tetap sama meskipun cara penyimpanan dan biaya operasinya berbeda. [1]

## 3. What Is a Linked List?

**Linked list** adalah struktur data yang merepresentasikan urutan lewat hubungan antarnode. Pada **linear singly linked list**, setiap node menyimpan reference `next`. Traversal, yaitu penelusuran urutan node, dimulai dari `head` dan mengikuti `next` hingga mencapai `null`. [2]

Diagram berikut mengikuti urutan pada gambar. `tail` ditampilkan sebagai reference tambahan sehingga node terakhir dapat diakses langsung.

```mermaid
flowchart LR
  H["head"] --> N1["Node 1: data = 10"]
  N1 -->|next| N2["Node 2: data = 20"]
  N2 -->|next| N3["Node 3: data = 30"]
  N3 -->|next| X["null"]
  T["tail"] --> N3
```

## 4. Nodes & Data Fields

**Node** adalah unit penyusun list. Ia memisahkan **data** atau **payload** (nilai yang disimpan) dari field penghubung, seperti `next`. Dua node dapat sama-sama menyimpan `10`, tetapi tetap merupakan objek berbeda dan bisa berada di posisi yang berbeda. [2]

## 5. Pointers & References

`next` merujuk node berikutnya. Dalam bahasa seperti C, hubungan ini lazim direpresentasikan dengan pointer; contoh JavaScript di bawah memakai reference ke objek. Menetapkan `node.next = penerus` membentuk hubungan ke objek `penerus` yang sudah ada tanpa menyalin isi objek tersebut. [2][4]

## 6. Head, Tail & Null

`head` merujuk node pertama. **Tail** adalah node terakhir; implementasi dapat menyimpan reference `tail` agar node itu bisa langsung dijangkau. Dalam list linear tanpa sentinel, `tail.next` adalah `null`. Jika list kosong, `head` dan `tail` sama-sama `null` bila keduanya dipelihara. Jika hanya ada satu node, `head` dan `tail` merujuk node yang sama. [2]

## 7. Memory Representation

Node tidak harus berdampingan di memori. `10 → 20 → 30` menunjukkan urutan logis yang dibentuk oleh `next`, bukan urutan alamat fisik. Dibandingkan dengan array yang menyimpan slot berurutan pada model dasar, linked list menambah field penghubung per node dan dapat memiliki locality yang lebih rendah: mengunjungi satu node belum tentu membawa node berikutnya ke cache. [1][2]

## 8. Array vs Linked List

Tabel membandingkan array berindeks dengan **linear singly linked list** tanpa sentinel. `n` adalah jumlah elemen. Biaya `O(1)` berarti jumlah langkah tetap terhadap `n`; biaya `O(n)` dapat bertambah sebanding dengan `n`. [1][2]

| Operasi                                      | Array                                         | Singly linked list                             |
| -------------------------------------------- | --------------------------------------------- | ---------------------------------------------- |
| Baca elemen pada indeks tertentu             | `O(1)`                                        | `O(n)` dalam kasus terburuk                    |
| Cari nilai pada data tak terurut             | `O(n)` dalam kasus terburuk                   | `O(n)` dalam kasus terburuk                    |
| Sisipkan setelah posisi yang sudah diketahui | `O(n)` dalam kasus terburuk karena pergeseran | `O(1)` jika reference node sebelumnya tersedia |
| Hapus elemen pertama sambil menjaga urutan   | `O(n)` karena elemen berikutnya bergeser      | `O(1)` dengan memperbarui `head`               |

Sisipan `O(1)` hanya menghitung perubahan hubungan. Jika posisi masih harus dicari dari `head`, pencariannya dapat membutuhkan `O(n)`. [2]

### Contoh Praktis: Susun dan Telusuri Tiga Node

```javascript
const tail = { data: 30, next: null }
const tengah = { data: 20, next: tail }
const head = { data: 10, next: tengah }

function keArray(head) {
  const hasil = []
  for (let saatIni = head; saatIni !== null; saatIni = saatIni.next) {
    hasil.push(saatIni.data)
  }
  return hasil
}

console.log(keArray(head)) // [10, 20, 30]
console.log(keArray(null)) // []
```

Contoh membangun rantai dari belakang agar setiap `next` bisa langsung diisi. Traversal membaca dari depan. Untuk list kosong, kondisi loop langsung gagal dan tidak ada node yang dibaca.

## Inti Materi

- ADT menjelaskan perilaku operasi; struktur data menentukan cara data disusun.
- `head` memberi titik awal dan `next` menentukan urutan.
- Linked list dapat menyisipkan elemen dengan cepat setelah node yang sudah diketahui, tetapi tidak menawarkan akses langsung melalui indeks.

## Latihan Mandiri

1. Apa nilai `head.next.next.data` pada contoh? Berapa hubungan `next` yang diikuti?
2. Jika list hanya berisi satu node, bagaimana hubungan `head`, `tail`, dan `next`?
3. Jika diminta menyisipkan setelah nilai `20` dan hanya diberi `head`, mengapa total biayanya belum tentu `O(1)`?

<details>
<summary>Kunci jawaban</summary>

1. `30`, setelah mengikuti dua hubungan `next`.
2. `head` dan `tail` merujuk node yang sama, dan `next` pada node itu adalah `null`.
3. Node berisi `20` mungkin perlu dicari melalui traversal. Setelah node ditemukan, perubahan hubungan dapat dilakukan dalam `O(1)`.

</details>

## Topik Terkait

- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/index|Linked Lists]]
- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Types of Linked Lists|Types of Linked Lists]]
- [[01. Foundations/Data Structures & Algorithms/02. Queue/index|Queue]]

## Referensi

1. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [Interfaces](https://opendatastructures.org/ods-java/1_2_Interfaces.html) dan [Array-Based Lists](https://opendatastructures.org/ods-java/2_Array_Based_Lists.html).
2. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [SLList: A Singly-Linked List](https://opendatastructures.org/ods-java/3_1_SLList_Singly_Linked_Li.html).
3. NIST, _Dictionary of Algorithms and Data Structures_, [Data Structure](https://xlinux.nist.gov/dads/HTML/datastructur.html).
4. MDN Web Docs, [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects), bagian _Comparing objects_.
