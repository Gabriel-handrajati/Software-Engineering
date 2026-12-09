---
title: Classes & Objects
tags:
  - programming-fundamentals
  - oop
  - java
---

## Gambaran Umum

Class menyatakan state yang dapat disimpan oleh objek dan operasi yang boleh dipanggil. Contoh Java berikut menelusuri pembuatan objek, pemberian keadaan awal, dan perubahan yang dapat terlihat dari lebih dari satu reference. [1][2]

## Tujuan Belajar

- Membedakan field, method, constructor, instantiation, dan initialization.
- Menentukan apakah sebuah member bersifat instance atau static dan memilih visibilitasnya.
- Memprediksi efek aliasing dan memahami `this`, `self`, serta `super`.

## Prasyarat

Pahami class, state, dan identity dari [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/OOP Fundamentals|OOP Fundamentals]].

## 8. Fields / Attributes

**Field** adalah variabel anggota class dalam Java. Field instance menyimpan bagian dari state per objek, misalnya `nilai` pada penghitung. **Attribute** adalah istilah yang lebih luas dan pemakaiannya berbeda antarbahasa. [1][4]

## 9. Methods

**Method** adalah operasi yang dideklarasikan pada tipe. Method instance bekerja dengan objek penerima dan dapat membaca atau mengubah field-nya. Misalnya, `penghitung.tambah()` mengubah state penghitung tersebut, sementara method pembaca dapat mengembalikan nilai tanpa mengubahnya. [1]

## 10. Constructors

**Constructor** membantu menyiapkan objek saat dibuat. Pada Java, nama constructor sama dengan nama class dan tidak memiliki tipe balik, bahkan `void`. Constructor dapat menerima masukan dan menolaknya bila keadaan awal melanggar aturan class. [1]

## 11. Object Instantiation

**Instantiation** adalah pembuatan instance. Dalam Java, ekspresi `new Penghitung(2)` mengalokasikan instance, menjalankan proses inisialisasi yang sesuai, dan menghasilkan reference jika berhasil. Dua evaluasi `new` yang berhasil membuat dua objek terpisah. [2]

## 12. Object Initialization

**Initialization** menetapkan state awal. Field instance Java mula-mula memiliki nilai default, seperti `0` untuk `int`; initializer dan constructor dapat menetapkan nilai yang dibutuhkan sebelum instance digunakan. Nilai default bahasa belum tentu memenuhi kontrak bisnis, sehingga constructor dapat memastikan invariant atau menolak masukan. [1][2]

## 13. Instance vs Static Members

Field **instance** memiliki nilai per objek. Field **static** terkait class, sehingga bukan salinan terpisah pada setiap objek. Method static tidak memiliki penerima instance implisit; ia dapat bekerja dengan objek jika diberi reference secara eksplisit. [1]

## 14. Access Modifiers & Visibility

Di Java, `public` membuka akses sesuai batas visibilitas tipe, `private` membatasi akses pada lingkup class terluar yang mendeklarasikan member beserta tipe bersarangnya, dan tanpa modifier biasanya berlaku akses satu package. `protected` memberi akses satu package serta akses tertentu bagi subclass di package lain; aturan receiver lintas package tetap berlaku. Batasi akses sesuai kebutuhan agar pemanggil memakai operasi yang menjaga state. [3]

## 15. `this` / `self` & `super`

Dalam method instance Java, `this` merujuk objek saat ini. `this.nilai = nilai` membedakan field dari parameter bernama sama. `super.metode()` memanggil implementasi superclass yang dipilih, sedangkan `super(...)` memanggil constructor superclass. Dalam Python, `self` adalah nama konvensional untuk parameter penerima; `super()` mengikuti urutan pencarian method (MRO), yang tidak selalu berarti satu parent langsung. [1][2][4]

## 16. Object References & Aliasing

**Aliasing** terjadi saat beberapa reference menunjuk objek yang sama. Di Java, assignment `b = a` menyalin reference dan tidak membuat salinan objek. Diagram menunjukkan bahwa mutasi melalui `b` juga dapat diamati melalui `a`. [2]

```mermaid
flowchart LR
  A["a"] --> O["Objek Penghitung yang sama"]
  B["b"] --> O
  C["c"] --> P["Objek Penghitung terpisah"]
```

### Contoh Praktis: Dua Nama, Satu Penghitung

```java
class Penghitung {
    private int nilai;
    static final int LANGKAH = 1;

    Penghitung(int nilai) {
        this.nilai = nilai;
    }

    void tambah() {
        nilai += LANGKAH;
    }

    int nilai() {
        return nilai;
    }

    public static void main(String[] args) {
        Penghitung a = new Penghitung(2);
        Penghitung b = a;
        Penghitung c = new Penghitung(2);
        b.tambah();
        System.out.println(a.nilai()); // 3
        System.out.println(c.nilai()); // 2
    }
}
```

## Inti Materi

- Instantiation membuat objek; initialization memberi keadaan awal.
- Field instance terpisah per objek, sedangkan static member terkait class.
- Assignment reference tidak menyalin objek. Periksa alias sebelum mengasumsikan mutasi bersifat lokal.

## Latihan Mandiri

1. Apa perbedaan constructor dan method yang mengembalikan `void`?
2. Apa yang berubah jika `b = a` diganti dengan `b = new Penghitung(2)`?
3. Mengapa `LANGKAH` dapat dinyatakan `static final` dalam contoh?

<details>
<summary>Kunci jawaban</summary>

1. Constructor menyiapkan instance yang sedang dibuat dan tidak mendeklarasikan tipe balik. Method `void` adalah operasi biasa tanpa nilai balik.
2. `b` menunjuk objek terpisah; mutasi itu tidak lagi menaikkan nilai `a`.
3. Semua instance memakai konstanta langkah yang sama dan tidak perlu menyimpannya per objek.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/index|Object-Oriented Programming (OOP)]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Object Relationships|Object Relationships]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Scope and Execution|Function Scope & Execution]]

## Referensi

1. Oracle, _Java Language Specification_, Java SE 21, [Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html).
2. Oracle, _Java Language Specification_, Java SE 21, [Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html), [Execution](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html), dan [Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html).
3. Oracle, _Java Language Specification_, Java SE 21, [Access Control](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6).
4. Python Software Foundation, [Classes](https://docs.python.org/3/tutorial/classes.html) dan [`super()`](https://docs.python.org/3/library/functions.html#super).
