---
title: Types of Linked Lists
tags:
  - data-structures
  - linked-list
---

## Gambaran Umum

Varian linked list berbeda pada arah penelusuran dan cara mengenali akhir urutan. Penambahan `prev` memungkinkan traversal mundur; penyambungan node terakhir ke awal membentuk lingkaran. **Sentinel** adalah node penanda yang dapat menyederhanakan perubahan hubungan di ujung list. [1][2][3]

## Tujuan Belajar

- Membedakan singly dan doubly linked list.
- Menentukan kondisi berhenti untuk list linear dan circular.
- Menjelaskan cara sentinel menangani list kosong dan ujung list.

## Prasyarat

Pahami node, `head`, `tail`, dan traversal dari [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Fundamentals|Linked List Fundamentals]].

## 9. Singly Linked List

Setiap node menyimpan `next`. Pada versi linear biasa, `tail.next` adalah `null`. Traversal maju dapat dimulai dari `head`, tetapi node tidak dapat langsung menemukan pendahulunya. Jika hanya diberi reference node yang hendak dihapus, umumnya perlu mencari pendahulunya untuk menyambungkan ulang rantai, kecuali node tersebut adalah `head`. [1]

## 10. Doubly Linked List

Setiap node menyimpan `next` dan `prev`. Pada versi linear tanpa sentinel, `head.prev` dan `tail.next` adalah `null`. Kedua arah memungkinkan traversal maju dan mundur. Jika reference node yang akan dihapus sudah tersedia, kedua tetangganya dapat ditemukan tanpa pencarian. Biayanya adalah satu reference tambahan per node dan lebih banyak hubungan yang harus diperbarui. [2]

## 11. Circular Singly Linked List

Setiap node tetap memiliki satu `next`, tetapi `tail.next` merujuk `head` pada list tak kosong. Jika hanya ada satu node, `next` merujuk node itu sendiri. Untuk menelusuri tepat satu putaran, tangani list kosong terlebih dahulu, lalu berhenti ketika reference node kembali ke node awal. Pemeriksaan `data` tidak cukup karena beberapa node bisa menyimpan nilai yang sama. [3]

## 12. Circular Doubly Linked List

Setiap node punya `next` dan `prev`. Pada versi tanpa sentinel yang tidak kosong, `tail.next` merujuk `head` dan `head.prev` merujuk `tail`. Traversal dapat berputar ke kedua arah. Untuk menjaga kedua arah konsisten, jika `A.next` adalah `B`, `B.prev` harus kembali ke `A`. [2][3]

| Bentuk tanpa sentinel | Arah traversal | Berhenti setelah satu kali penelusuran                                        |
| --------------------- | -------------- | ----------------------------------------------------------------------------- |
| Linear singly         | Maju           | Mencapai `null` melalui `next`                                                |
| Linear doubly         | Maju, mundur   | Mencapai `null` melalui `next` atau `prev`                                    |
| Circular singly       | Maju           | Kembali ke node awal melalui `next`, setelah menangani list kosong            |
| Circular doubly       | Maju, mundur   | Kembali ke node awal melalui arah yang dipilih, setelah menangani list kosong |

## 13. Sentinel / Dummy Nodes

**Sentinel** atau **dummy node** adalah node tambahan yang bukan elemen pengguna. Pada circular doubly linked list dengan satu sentinel, `sentinel.next` menunjuk elemen pertama dan `sentinel.prev` menunjuk elemen terakhir. Jika list kosong, keduanya kembali ke sentinel. Jika tidak kosong, hubungan dari node terakhir ke node pertama melewati sentinel. Traversal berhenti saat kembali ke sentinel sehingga nilai sentinel tidak ikut terbaca. [2]

Diagram menunjukkan dua node data. Panah `next` mengikuti satu arah lingkaran; setiap `prev` kembali ke node asal panah tersebut.

```mermaid
flowchart LR
  S["Sentinel"] -->|next| A["10"]
  A -->|next| B["20"]
  B -->|next| S
  A -. prev .-> S
  B -. prev .-> A
  S -. prev .-> B
```

### Contoh Praktis: Tambahkan Elemen Sebelum Sentinel

```javascript
const sentinel = {}
sentinel.next = sentinel
sentinel.prev = sentinel

function tambahAkhir(data) {
  const terakhir = sentinel.prev
  const baru = { data, prev: terakhir, next: sentinel }
  terakhir.next = baru
  sentinel.prev = baru
}

function keArray() {
  const hasil = []
  for (let node = sentinel.next; node !== sentinel; node = node.next) {
    hasil.push(node.data)
  }
  return hasil
}

console.log(keArray()) // []
tambahAkhir(10)
tambahAkhir(20)
console.log(keArray()) // [10, 20]
```

Pada sisipan pertama, `terakhir` adalah sentinel. Baris `terakhir.next = baru` otomatis membuat `sentinel.next` menunjuk elemen pertama. Pada sisipan berikutnya, baris yang sama menghubungkan node data terakhir ke node baru. Kedua kasus menempuh langkah yang sama tanpa cabang khusus. [2]

## Inti Materi

- `prev` memungkinkan traversal mundur dan membantu penghapusan node yang referensinya sudah diketahui.
- List circular tidak memakai `null` sebagai penanda akhir putaran; bandingkan identitas node atau gunakan sentinel.
- Sentinel menyederhanakan operasi di ujung list dan tidak dihitung sebagai elemen data.

## Latihan Mandiri

1. Mengapa menghapus node yang referensinya sudah diketahui lebih mudah pada doubly linked list?
2. Apa yang terjadi jika traversal circular singly linked list tak kosong hanya berhenti saat `node === null`?
3. Tepat setelah sisipan pertama pada contoh, ke mana `sentinel.next`, `sentinel.prev`, `baru.next`, dan `baru.prev` menunjuk?

<details>
<summary>Kunci jawaban</summary>

1. `prev` dan `next` memberi akses langsung ke kedua tetangga, sehingga tidak perlu mencari pendahulu dari `head`.
2. Traversal terus berputar karena hubungan `next` kembali ke `head`.
3. `sentinel.next` dan `sentinel.prev` menunjuk `baru`; `baru.next` dan `baru.prev` menunjuk sentinel.

</details>

## Topik Terkait

- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/index|Linked Lists]]
- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Fundamentals|Linked List Fundamentals]]
- [[01. Foundations/Data Structures & Algorithms/02. Queue/index|Queue]]

## Referensi

1. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [SLList: A Singly-Linked List](https://opendatastructures.org/ods-java/3_1_SLList_Singly_Linked_Li.html).
2. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [DLList: A Doubly-Linked List](https://opendatastructures.org/ods-java/3_2_DLList_Doubly_Linked_Li.html).
3. NIST, _Dictionary of Algorithms and Data Structures_, [Circular List](https://xlinux.nist.gov/dads/HTML/circularlist.html).
