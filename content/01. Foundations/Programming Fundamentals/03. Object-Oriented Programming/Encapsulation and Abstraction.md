---
title: Encapsulation & Abstraction
tags:
  - programming-fundamentals
  - oop
  - java
---

## Gambaran Umum

Layanan pemesanan perlu mengetahui apakah stok berhasil dipesan. Ia tidak perlu mengetahui bagaimana jumlah stok disimpan. **Encapsulation** membantu objek menjaga aturan saat state berubah, sedangkan **abstraction** memberi pemanggil kontrak yang dapat dipakai tanpa mengetahui rincian implementasi. [1][2]

## Tujuan Belajar

- Membedakan encapsulation, data hiding, dan abstraction.
- Menjelaskan mengapa `private` saja belum cukup untuk menjaga state.
- Memilih interface atau abstract class sesuai kebutuhan desain.

## Prasyarat

Pahami field, visibilitas, dan aliasing dari [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Classes and Objects|Classes & Objects]].

## 17. Encapsulation

**Encapsulation** menyatukan state dan operasi yang bertanggung jawab atasnya. Misalnya, objek stok menyediakan operasi `pesan(jumlah)` yang memeriksa permintaan sebelum mengurangi stok. Ia menjaga **invariant**, yaitu kondisi yang harus tetap benar pada keadaan stabil objek: stok tidak boleh negatif. Setter yang mengizinkan angka apa pun justru memberi jalan melewati aturan tersebut. [1][2]

## 18. Data Hiding

**Data hiding** membatasi akses langsung ke detail internal. Field `private` mencegah pemanggil luar mengubah field secara langsung, tetapi jika method mengembalikan reference ke list internal yang mutable, pemanggil masih bisa mengubah isi list. Batasi operasi yang ditawarkan, atau kembalikan salinan bila pemanggil memang perlu melihat data. `List.copyOf()` menghasilkan list yang tidak dapat diubah strukturnya; elemen mutable yang disimpan di dalamnya tidak otomatis ikut disalin. [1][2][3]

## 19. Abstraction

**Abstraction** menyatakan apa yang dapat diamati dan diandalkan pemanggil. Untuk `pesan(jumlah)`, tentukan kapan hasilnya `true`, kapan `false`, dan apa yang terjadi pada stok. Pemanggil tidak perlu bergantung pada representasi, misalnya apakah implementasi memakai satu integer atau menjumlahkan stok dari beberapa rak. [1][4]

## 20. Interfaces

Di Java, **interface** mendefinisikan tipe yang dapat diimplementasikan beberapa class. Pemanggil dapat memakai tipe `Stok` tanpa mengikat diri ke `StokLokal`. Interface modern juga dapat memiliki method `default`, `static`, dan `private` sesuai aturan Java; interface tidak menyediakan field state per instance seperti class. Kompiler memeriksa bentuk method, tetapi kontrak perilaku seperti “penolakan tidak mengurangi stok” tetap perlu ditegakkan implementasi. [2][4]

## 21. Abstract Classes & Abstract Methods

**Abstract class** tidak bisa dibuat langsung dengan `new`, tetapi dapat memiliki constructor, field instance, serta method konkret. **Abstract method** mendeklarasikan operasi tanpa menyediakan body; subclass konkret harus memiliki implementasi method abstrak yang menjadi kewajibannya. Gunakan interface ketika berbagai implementasi perlu berbagi peran; pertimbangkan abstract class ketika keluarga subtype juga perlu berbagi state atau alur kerja. Java membolehkan class mengimplementasikan beberapa interface tetapi hanya memperluas satu superclass langsung. [2]

### Contoh Praktis: Kontrak Stok

Diagram menunjukkan bahwa pemanggil bergantung pada kontrak `Stok`. Hanya `StokLokal` yang mengetahui dan mengubah field `tersedia`.

```mermaid
flowchart LR
  A["Pemanggil"] --> B["Kontrak Stok"]
  C["StokLokal"] -->|mengimplementasikan| B
  C --> D["State privat: tersedia"]
```

```java
interface Stok {
    // Kurangi stok jika jumlah positif dan tersedia; jika ditolak, jangan ubah stok.
    boolean pesan(int jumlah);
}

final class StokLokal implements Stok {
    private int tersedia;

    StokLokal(int tersedia) {
        if (tersedia < 0) {
            throw new IllegalArgumentException("Stok awal harus nonnegatif");
        }
        this.tersedia = tersedia;
    }

    @Override
    public boolean pesan(int jumlah) {
        if (jumlah <= 0 || jumlah > tersedia) {
            return false;
        }
        tersedia -= jumlah;
        return true;
    }
}
```

Dengan stok awal `3`, rangkaian `pesan(2)`, `pesan(2)`, dan `pesan(1)` menghasilkan `true`, `false`, `true`. Permintaan kedua ditolak tanpa menghabiskan satu unit yang tersisa. Contoh ini mengasumsikan pemanggilan berurutan; visibilitas `private` tidak menyediakan sinkronisasi antarthread.

## Inti Materi

- Encapsulation menempatkan aturan perubahan pada pemilik state.
- Data hiding membatasi akses ke representasi, termasuk akses tak langsung melalui alias.
- Interface menyatakan peran; abstract class juga bisa menyediakan state dan implementasi bersama.

## Latihan Mandiri

1. Mengapa setter yang menerima stok negatif merusak invariant meski field bersifat `private`?
2. Jika sebuah method mengembalikan list internal, bagaimana pemanggil masih bisa mengubah state?
3. Dua implementasi perlu state berbeda tetapi kontrak pemanggilan sama. Mana titik awal yang lebih cocok: interface atau abstract class?
4. Pada contoh stok awal `3`, mengapa `pesan(0)` tidak menghalangi `pesan(3)` setelahnya?

<details>
<summary>Kunci jawaban</summary>

1. Setter tetap menjadi jalur publik untuk menulis nilai yang dilarang.
2. Pemanggil dapat memutasi objek list yang sama melalui reference yang diterima.
3. Interface, karena yang dibutuhkan adalah kontrak bersama tanpa kewajiban berbagi state.
4. `pesan(0)` ditolak tanpa mengubah stok, sehingga tiga unit masih tersedia.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/index|Object-Oriented Programming (OOP)]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Inheritance and Polymorphism|Inheritance & Polymorphism]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Design and Recursion|Function Design & Recursion]]

## Referensi

1. MIT 6.031 Software Construction (Spring 2021), [Abstract Data Types](https://web.mit.edu/6.031/www/sp21/classes/10-abstract-data-types/).
2. Oracle, _Java Language Specification_, Java SE 21, [Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html) dan [Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html).
3. Oracle, Java SE 21 API, [`List`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html), bagian _Unmodifiable Lists_.
4. MIT 6.031 Software Construction (Spring 2021), [Specifications](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/) dan [Interfaces, Generics, Enums](https://web.mit.edu/6.031/www/sp21/classes/12-interfaces-generics-enums/).
