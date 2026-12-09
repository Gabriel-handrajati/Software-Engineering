---
title: Variable Safety & Usage
tags:
  - programming-fundamentals
  - variables
  - readability
---

## Gambaran Umum

Variabel yang dibaca terlalu awal dapat menghasilkan error atau nilai default yang tampak sah. Penamaan yang jelas dan assignment pada semua jalur membantu membedakan data yang belum siap dari data yang benar-benar bernilai nol. [1][2][3]

## Tujuan Belajar

- Membedakan inisialisasi default dari aturan definite assignment.
- Menggunakan destructuring atau multiple assignment dengan bentuk data yang sesuai.
- Memilih nama variabel yang menjelaskan peran dan satuan.

## Prasyarat

Pahami deklarasi dan inisialisasi dari [[01. Foundations/Programming Fundamentals/01. Variables/Variable Fundamentals|Variable Fundamentals]].

## 36. Uninitialized Variables & Default Values

Default berlaku menurut bahasa dan jenis variabel. Java memberi field instance numerik nilai awal `0` dan field reference `null` bila tidak ada initializer eksplisit. Variabel lokal Java tidak boleh dibaca hanya karena telah dideklarasikan. Di JavaScript, `let total;` memberikan `undefined` ketika deklarasi berjalan, tetapi sebelum deklarasi binding tersebut masih berada di TDZ. [1][3]

## 37. Definite Assignment

**Definite assignment** adalah pemeriksaan alur yang memastikan variabel lokal sudah diberi nilai sebelum dibaca pada jalur yang dapat mencapai pembacaan. Pada Java, memberi nilai hanya di cabang `if` tidak cukup jika jalur `false` mencapai pembacaan tanpa assignment. Diagram menunjukkan apa yang perlu diperbaiki pada jalur itu. [2]

```mermaid
flowchart LR
  A["Deklarasi total"] --> B{"Kondisi?"}
  B -->|Ya| C["Beri nilai dari pesanan"]
  B -->|Tidak| D["Beri nilai yang sah atau keluar"]
  C --> E["Baca total"]
  D -->|jika nilai diberikan| E
```

### Contoh Praktis: Dua Jalur yang Memberi Nilai

```java
class HitungTotal {
    static int hitung(boolean adaPesanan, int nominalRupiah) {
        int totalRupiah;
        if (adaPesanan) {
            totalRupiah = nominalRupiah;
        } else {
            totalRupiah = 0;
        }
        return totalRupiah;
    }
}
```

`hitung(true, 5000)` mengembalikan `5000` dan `hitung(false, 5000)` mengembalikan `0`. Nol di sini adalah keputusan domain untuk keadaan “tidak ada pesanan”, bukan default compiler untuk variabel lokal. [2]

## 38. Destructuring & Multiple Assignment

**Destructuring** mengambil bagian nilai ke beberapa nama, misalnya `const { nama, harga } = produk;` di JavaScript. Jika properti tidak tersedia, binding terkait dapat menerima `undefined`; default destructuring JavaScript berlaku untuk `undefined`, bukan `null`. Pada Python, `a, b = b, a` mengevaluasi sisi kanan sebelum mengikat sisi kiri, sehingga dua nilai bisa bertukar tanpa variabel sementara. Unpacking biasa menuntut jumlah elemen yang cocok jika tidak memakai target berbintang. [4]

## 39. Variable Naming & Readability

Pilih nama menurut peran, misalnya `durasiMs`, `totalRupiah`, atau `pesananAktif`. Nama loop pendek seperti `i` dapat jelas bila lingkupnya sempit dan fungsinya nyata. Jaga konvensi proyek, hindari nama yang menutupi fungsi bawaan seperti `list` di Python tanpa alasan, dan batasi scope jika variabel hanya relevan untuk satu langkah. [5]

## Inti Materi

- Jangan mengandalkan default sebelum mengetahui aturan bahasa dan jenis variabel.
- Definite assignment menilai semua jalur yang bisa mencapai pembacaan.
- Destructuring membantu jika bentuk data diketahui; penamaan yang baik menjelaskan nilai yang diperoleh.

## Latihan Mandiri

1. Apa yang terjadi jika blok `else` contoh dihapus tetapi `return` tetap ada?
2. Jika `a = 1` dan `b = 2` di Python, apa hasil `a, b = b, a`?
3. Mana yang lebih informatif untuk interval timeout: `t` atau `timeoutMs`? Mengapa?

<details>
<summary>Kunci jawaban</summary>

1. Java menolak kompilasi karena jalur `false` bisa membaca `totalRupiah` sebelum assignment.
2. `a` menjadi `2` dan `b` menjadi `1`.
3. `timeoutMs` menjelaskan tujuan dan satuannya.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/01. Variables/index|Variables]]
- [[01. Foundations/Programming Fundamentals/01. Variables/Scope and Lifetime|Scope & Lifetime]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Quality|Function Quality]]

## Referensi

1. Oracle, _Java Language Specification_, Java SE 21, [Initial Values of Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.12.5).
2. Oracle, _Java Language Specification_, Java SE 21, [Definite Assignment](https://docs.oracle.com/javase/specs/jls/se21/html/jls-16.html).
3. MDN Web Docs, [`let`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let).
4. MDN Web Docs, [Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring); Python Software Foundation, [Assignment statements](https://docs.python.org/3/reference/simple_stmts.html#assignment-statements).
5. Guido van Rossum, Barry Warsaw, dan Alyssa Coghlan, [PEP 8 — Style Guide for Python Code](https://peps.python.org/pep-0008/), bagian _Naming Conventions_.
