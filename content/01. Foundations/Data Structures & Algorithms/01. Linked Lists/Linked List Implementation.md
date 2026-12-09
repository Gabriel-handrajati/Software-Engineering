---
title: Linked List Implementation
tags:
  - data-structures
  - linked-list
  - typescript
---

## Gambaran Umum

Satu node menyimpan payload dan link; class list mengatur bagaimana node-node itu membentuk urutan. Dengan menyimpan `head`, `tail`, dan `size` sebagai state internal, class dapat memperbarui semuanya bersama-sama dan memberi pemanggil akses ke payload lewat iterator. [1][2]

## Tujuan Belajar

- Memisahkan representasi node dari API linked list.
- Menjaga konsistensi reference saat list kosong, berisi satu node, atau berisi banyak node.
- Menjelaskan alokasi, pelepasan memori, generics, dan iterator.

## Prasyarat

Pahami perubahan reference pada [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Linked List Operations|Linked List Operations]].

## 25. Node Class / Structure

Sebuah node dapat direpresentasikan sebagai class, `struct`, atau tipe objek, sesuai bahasa. Tipe `ListNode<T>` pada contoh memakai `data: T` untuk payload dan `next: ListNode<T> | null` untuk penerus. Node adalah bagian dari implementasi; pemanggil list bekerja dengan nilai `T`. [1][2]

## 26. Linked List Class

Class list menyimpan state yang berlaku untuk keseluruhan rantai. **Invariant** adalah aturan yang harus berlaku sebelum dan sesudah operasi publik. Pada contoh ini: [1]

- Jika `size` adalah `0`, `head` dan `tail` sama-sama `null`.
- Jika list tidak kosong, `head` merujuk node pertama dan `tail` merujuk node terakhir dengan `tail.next === null`.
- Jumlah node yang bisa dijangkau dari `head` sama dengan `size`.

Diagram memperlihatkan perubahan saat menambah elemen pertama dan menghapus satu-satunya elemen. Pada state satu elemen, `head` dan `tail` menunjuk objek yang sama.

```mermaid
stateDiagram-v2
  state "Kosong: head dan tail null, size 0" as Kosong
  state "Satu node: head sama dengan tail, size 1" as Satu
  [*] --> Kosong
  Kosong --> Satu: append pertama
  Satu --> Kosong: shift terakhir
```

## 27. Pointer & Reference Manipulation

Simpan jalan menuju node yang masih diperlukan sebelum mengganti link. Saat menghapus `head`, kode menyimpan `pertama`, lalu memindahkan `head` ke `pertama.next`. Jika penerus tidak ada, set `tail` ke `null`. Aturan yang sama berlaku untuk pointer pada bahasa seperti C, tetapi program C juga harus memastikan pointer tidak dipakai setelah memori node dilepas. [1][3]

## 28. Dynamic Memory Allocation

Jumlah node dapat berubah selama runtime. Saat `append` dijalankan, contoh membuat objek node baru; node berikutnya dapat dibuat ketika `append` dipanggil lagi. Dalam C, `malloc` meminta ruang untuk node dan dapat gagal, sehingga hasilnya perlu diperiksa sebelum node diisi atau disambungkan. Lihat [[01. Foundations/Computer Science/03. Memory/Memory Allocation and Management|Memory Allocation & Management]] untuk detail alokasi. [3][4]

## 29. Memory Deallocation & Garbage Collection

Melepas node dari rantai memutus akses dari list. Di runtime JavaScript, node dapat direklamasi oleh **garbage collector** ketika tidak lagi dapat dijangkau dari reference yang masih aktif; waktu reklamasi tidak dijamin tepat setelah `shift()` atau `clear()`. Iterator yang sedang dijeda, misalnya, dapat masih memegang reference ke suatu node. Di C, blok hasil alokasi harus dilepas melalui `free` tepat sekali ketika program tidak lagi membutuhkannya. Simpan penerus sebelum melepas node, karena mengakses `node->next` setelah `free(node)` tidak sah. [3][4]

## 30. Generic Linked Lists

**Generics** memberi parameter tipe pada implementasi. `LinkedList<number>` dan `LinkedList<string>` memakai algoritma yang sama dengan kontrak payload berbeda. TypeScript memeriksa kontrak itu saat type checking; parameter `T` tidak memvalidasi data saat runtime. [2]

## 31. Iterators

**Iterator** menghasilkan satu elemen per langkah. Di JavaScript, `Symbol.iterator` menyediakan iterator untuk `for...of` dan spread (`[...list]`). Generator pada contoh menelusuri link dan `yield` tiap payload tanpa terlebih dahulu menyalin seluruh rantai. Setiap pemanggilan menyediakan iterator baru. Contoh mengasumsikan list tidak dimutasi selama iterasi; kode ini tidak membuat snapshot. [5]

### Contoh Praktis: List Generik dengan Iterator

```typescript
type ListNode<T> = {
  data: T
  next: ListNode<T> | null
}

class LinkedList<T> implements Iterable<T> {
  private head: ListNode<T> | null = null
  private tail: ListNode<T> | null = null
  private jumlah = 0

  get size(): number {
    return this.jumlah
  }

  isEmpty(): boolean {
    return this.head === null
  }

  append(data: T): void {
    const baru: ListNode<T> = { data, next: null }
    if (this.tail === null) {
      this.head = baru
    } else {
      this.tail.next = baru
    }
    this.tail = baru
    this.jumlah++
  }

  shift(): T {
    const pertama = this.head
    if (pertama === null) {
      throw new RangeError("List kosong")
    }

    this.head = pertama.next
    if (this.head === null) {
      this.tail = null
    }
    this.jumlah--
    return pertama.data
  }

  clear(): void {
    this.head = null
    this.tail = null
    this.jumlah = 0
  }

  *[Symbol.iterator](): IterableIterator<T> {
    for (let node = this.head; node !== null; node = node.next) {
      yield node.data
    }
  }
}

const daftar = new LinkedList<number>()
daftar.append(10)
daftar.append(20)
console.log(daftar.shift()) // 10
console.log([...daftar], daftar.size) // [20] 1
daftar.clear()
console.log(daftar.isEmpty()) // true
```

`shift()` melempar `RangeError` pada list kosong supaya keadaan kosong tidak tercampur dengan payload `undefined`, yang bisa sah jika `T` mengizinkannya. `append`, `shift`, dan reset state oleh `clear` memerlukan `O(1)` langkah; membaca semua elemen lewat iterator memerlukan `O(n)`. Spread membuat array baru dari hasil traversal.

## Inti Materi

- Lindungi `head`, `tail`, dan penghitung dengan API yang menjaga invariant.
- Melepas node dari rantai berbeda dari mereklamasi memorinya.
- Generics menjaga kontrak tipe payload; iterator memberi akses berurutan tanpa mengekspos node.

## Latihan Mandiri

1. Sebuah `shift()` mengosongkan list tetapi lupa mereset `tail`. Apa yang terjadi pada `append()` berikutnya?
2. Mengapa `clear()` tidak menjamin memori semua node langsung direklamasi?
3. Jika `daftar` berupa `LinkedList<number>`, kapan `daftar.append("20")` ditolak? Apa yang terjadi jika kode melewati pemeriksaan tipe?
4. Mengapa dua loop `for...of` yang berjalan bergantian pada list yang tidak berubah bisa mempunyai posisi traversal berbeda?

<details>
<summary>Kunci jawaban</summary>

1. `append()` masuk ke cabang `else` dan menautkan node baru setelah `tail` lama. Karena `head` masih `null`, node baru tidak bisa dijangkau dari list.
2. Node mungkin masih dapat dijangkau lewat reference lain. Jika sudah tidak dapat dijangkau, garbage collector tetap menentukan kapan memori direklamasi.
3. Type checker TypeScript menolak string untuk parameter `number`. Tanpa pemeriksaan tipe, implementasi JavaScript yang dihasilkan tidak menolak string secara otomatis.
4. Setiap loop memperoleh iterator baru yang menyimpan posisi traversal sendiri.

</details>

## Topik Terkait

- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/index|Linked Lists]]
- [[01. Foundations/Data Structures & Algorithms/01. Linked Lists/Types of Linked Lists|Types of Linked Lists]]
- [[01. Foundations/Programming Fundamentals/01. Variables/References and Memory|References & Memory]]

## Referensi

1. Pat Morin, _Open Data Structures: An Introduction_, edisi Java, [SLList: A Singly-Linked List](https://opendatastructures.org/ods-java/3_1_SLList_Singly_Linked_Li.html).
2. Microsoft, _TypeScript Handbook_, [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html).
3. Linux man-pages, [`malloc(3)`](https://man7.org/linux/man-pages/man3/malloc.3.html), termasuk `free()` dan penanganan kegagalan alokasi.
4. MDN Web Docs, [Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Memory_management).
5. MDN Web Docs, [Iteration Protocols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols).
