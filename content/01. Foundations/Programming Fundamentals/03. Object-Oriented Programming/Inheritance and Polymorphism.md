---
title: Inheritance & Polymorphism
tags:
  - programming-fundamentals
  - oop
  - java
---

## Gambaran Umum

Satu pemanggilan `biaya()` dapat menghasilkan tarif berbeda untuk pengiriman reguler dan ekspres. Java memilih bentuk method yang berlaku saat kompilasi, lalu dapat memilih implementasi method instance berdasarkan objek sebenarnya saat runtime. Materi ini membedakan kedua keputusan tersebut. [1][2]

## Tujuan Belajar

- Membedakan inheritance, subtyping, dan substitutability.
- Menelusuri overriding serta dynamic dispatch.
- Memprediksi overloading berdasarkan tipe yang diketahui saat kompilasi.

## Prasyarat

Pahami constructor, tipe instance, dan interface dari [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Classes and Objects|Classes & Objects]] dan [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Encapsulation and Abstraction|Encapsulation & Abstraction]].

## 22. Inheritance

**Inheritance** memungkinkan class turunan mewarisi anggota tertentu dari superclass. Di Java, `extends` menyatakan hubungan ini. Constructor tidak diwariskan, dan anggota `private` tidak diwariskan sebagai anggota subclass. Objek subclass tetap memiliki state superclass yang dapat dikelola melalui operasi superclass yang sesuai. [1]

## 23. Superclass & Subclass

Pada `class Ekspres extends Pengiriman`, `Pengiriman` adalah **superclass** dan `Ekspres` adalah **subclass**. Reference bertipe `Pengiriman` dapat menunjuk instance `Ekspres`, tetapi operasi yang bisa dipanggil melalui reference tersebut diperiksa menurut tipe yang diketahui saat kompilasi. Pemanggilan `super(...)` bisa meneruskan data ke constructor superclass. [1][3]

## 24. Method Overriding

**Overriding** terjadi ketika subclass menyediakan implementasi pengganti untuk method instance yang dapat dioverride menurut aturan Java. `@Override` meminta compiler memeriksa bahwa hubungan itu memang ada. Method `static` dapat disembunyikan (_hidden_), dan method `final` tidak dapat dioverride. Mengubah daftar tipe parameter biasanya membuat overload, bukan override. [1]

## 25. Dynamic Binding & Dynamic Dispatch

**Dynamic dispatch** memilih implementasi method instance yang dapat dioverride berdasarkan class objek penerima saat runtime. **Dynamic binding** di sini berarti pemanggilan dikaitkan ke implementasi itu saat program berjalan. Diagram memisahkan pemilihan method yang dipanggil dari pemilihan implementasi yang menjalankannya. [2]

```mermaid
flowchart LR
  A["Pemanggilan melalui tipe Pengiriman"] --> B["Compiler memilih bentuk method biaya"]
  B --> C["Runtime melihat objek Ekspres"]
  C --> D["Jalankan override biaya milik Ekspres"]
```

## 26. Polymorphism

**Subtype polymorphism** memungkinkan kode memakai satu tipe umum untuk objek dengan implementasi berbeda. Misalnya, fungsi perhitungan tagihan dapat menerima `Pengiriman` dan memanggil `biaya()` tanpa memeriksa setiap subtype dengan `if`. Masing-masing subtype menentukan tarifnya sesuai kontrak. [1][3][4]

## 27. Subtyping & Substitutability

**Subtyping** membuat nilai subtype dapat digunakan di tempat yang mengharapkan supertype menurut aturan tipe. **Substitutability** juga menuntut perilaku: penggantian tidak boleh merusak asumsi yang dijanjikan kontrak. Jika `biaya()` menjanjikan tarif rupiah nonnegatif tanpa input tambahan, subtype yang mengembalikan nilai negatif atau mewajibkan setup tambahan melanggar kontrak itu meski signature cocok. Subtype boleh menghasilkan tarif berbeda jika keduanya memenuhi kontrak. [3][4]

## 28. Method Overloading

**Overloading** memakai nama method yang sama dengan bentuk parameter berbeda. Dalam Java, resolusi overload terjadi saat kompilasi berdasarkan tipe argumen dan aturan kecocokan; tipe balik saja tidak cukup untuk membedakan overload. Setelah overload dipilih, dynamic dispatch masih dapat menentukan implementasinya jika method terpilih merupakan method instance yang dioverride. [1][2]

### Contoh Praktis: Satu Objek, Dua Cara Pemilihan

```java
abstract class Pengiriman {
    // Kembalikan tarif dalam rupiah, tanpa mengubah objek.
    abstract int biaya();
}

final class Ekspres extends Pengiriman {
    @Override
    int biaya() {
        return 25000;
    }
}

class DemoPengiriman {
    static String label(Pengiriman pengiriman) {
        return "Pengiriman";
    }

    static String label(Ekspres pengiriman) {
        return "Ekspres";
    }

    public static void main(String[] args) {
        Pengiriman layanan = new Ekspres();
        System.out.println(layanan.biaya()); // 25000
        System.out.println(label(layanan)); // Pengiriman
        System.out.println(label(new Ekspres())); // Ekspres
    }
}
```

`layanan.biaya()` menjalankan override `Ekspres` karena objeknya bertipe `Ekspres`. Sebaliknya, `label(layanan)` memilih overload `label(Pengiriman)` karena ekspresi `layanan` bertipe `Pengiriman` saat kompilasi. Pada `label(new Ekspres())`, tipe ekspresinya `Ekspres`, sehingga overload yang lebih spesifik dipilih. [2]

## Inti Materi

- Inheritance berbagi struktur atau perilaku; substitutability menjaga kontrak ketika tipe diganti.
- Overriding memberi implementasi baru untuk method instance yang sama.
- Overload dipilih saat kompilasi, sedangkan implementasi override dipilih saat runtime.

## Latihan Mandiri

1. Kenapa `layanan.biaya()` menjalankan method `Ekspres` meski tipe variabelnya `Pengiriman`?
2. Mengapa `label(layanan)` dan `label(new Ekspres())` bisa mencetak hasil berbeda?
3. Dapatkah dua method Java dioverload hanya dengan mengganti tipe balik?
4. Apakah subtype dengan tarif negatif dapat menggantikan supertype yang menjanjikan tarif nonnegatif?

<details>
<summary>Kunci jawaban</summary>

1. Pemanggilan method instance yang dioverride memakai class objek penerima saat runtime.
2. Pemilihan overload memakai tipe ekspresi saat kompilasi; kedua ekspresi punya tipe berbeda.
3. Tidak. Tipe balik saja tidak membedakan signature method yang diperlukan.
4. Tidak secara perilaku. Ia melanggar kontrak walau compiler menerima hubungan tipenya.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/index|Object-Oriented Programming (OOP)]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Encapsulation and Abstraction|Encapsulation & Abstraction]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Object Relationships|Object Relationships]]

## Referensi

1. Oracle, _Java Language Specification_, Java SE 21, [Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html), terutama §8.4.8–8.4.9 tentang inheritance, overriding, hiding, dan overloading.
2. Oracle, _Java Language Specification_, Java SE 21, [Method Invocation Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12), terutama langkah kompilasi dan evaluasi runtime.
3. Oracle, _Java Language Specification_, Java SE 21, [Subtyping](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.10).
4. MIT 6.031 Software Construction (Spring 2021), [Specifications](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/) dan [Interfaces, Generics, Enums](https://web.mit.edu/6.031/www/sp21/classes/12-interfaces-generics-enums/).
