---
title: OOP Design & Runtime
tags:
  - programming-fundamentals
  - oop
  - java
  - testing
---

## Gambaran Umum

Desain objek menentukan siapa yang menjaga aturan data. Runtime menentukan bagaimana objek dibuat, digunakan, dan akhirnya tidak lagi dibutuhkan. Pengujian menghubungkan keduanya dengan memeriksa perilaku yang dijanjikan ketika state berubah. [1][2][3]

## Tujuan Belajar

- Membagi tanggung jawab dan menilai apakah hierarki class masuk akal.
- Menjelaskan lifecycle, alokasi objek, dan pelepasan resource pada Java.
- Menguji keadaan awal, transisi, dan operasi yang ditolak.

## Prasyarat

Pahami constructor dan reference dari [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Classes and Objects|Classes & Objects]] serta kepemilikan dari [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/Object Relationships|Object Relationships]].

## 33. Object Decomposition & Responsibility

Pecah sistem berdasarkan keputusan yang perlu dijaga. Pada pemesanan ruang, `Reservasi` dapat menjaga perubahan statusnya, sedangkan pengirim notifikasi menangani penyampaian pesan. Jika beberapa pemanggil perlu menjaga invariant yang sama, letakkan aturan pada operasi pemilik state, bukan ulangi aturan tersebut di masing-masing pemanggil. **Invariant** adalah kondisi yang harus berlaku pada keadaan stabil objek. [1]

## 34. Class Hierarchy Design

Gunakan hierarki ketika subtype dapat memenuhi kontrak tipe induk. Jika semua `Pengirim` menjanjikan pengiriman atau pelaporan kegagalan, implementasi yang diam-diam membuang pesan tidak memenuhi kontrak itu. Kemiripan kode saja belum menjadi alasan membuat subclass; helper atau delegasi bisa berbagi implementasi tanpa menjanjikan substitusi tipe. [1][2]

## 35. Object Lifecycle

Lifecycle umum mencakup pembuatan, inisialisasi, penggunaan, dan akhir kebutuhan terhadap objek. Aturan domain dapat membedakan status seperti `DRAF`, `DIKONFIRMASI`, dan `DIBATALKAN`. Status bisnis tidak menentukan apakah objek masih ada di memori. Objek yang dibatalkan tetap dapat dipakai untuk menampilkan riwayat. [1][2]

Diagram menunjukkan lifecycle domain dalam contoh. Setelah konfirmasi, pemanggilan konfirmasi ulang sengaja ditolak. [1]

```mermaid
stateDiagram-v2
  [*] --> Draf
  Draf --> Dikonfirmasi: konfirmasi
  Draf --> Dibatalkan: batalkan
```

## 36. Object Allocation & Memory Management

Di Java, `new` membuat instance secara konseptual. Jangan menyimpulkan dari kode sumber bahwa setiap reference berada di stack atau setiap `new` harus menghasilkan alokasi fisik yang sama; JVM dapat mengoptimalkan implementasinya. Garbage collector dapat mereklamasi penyimpanan objek yang tidak lagi reachable, tanpa menjamin kapan reklamasi terjadi. Untuk resource eksternal seperti file, gunakan `try`-with-resources pada `AutoCloseable` agar `close()` dipanggil saat keluar dari blok, termasuk ketika operasi gagal. [2][3][4]

## 37. Object-Oriented Testing

Uji operasi melalui antarmuka objek. Periksa keadaan awal, transisi sah, dan kegagalan beserta state setelah kegagalan. Setiap kasus sebaiknya memperoleh instance sendiri jika state antar-test tidak boleh terbawa. Pada kelas yang bekerja dengan kolaborator eksternal, pengganti sederhana dapat membantu memeriksa kontrak tanpa membuka koneksi sungguhan. [1][5]

### Contoh Praktis: Uji Transisi Reservasi

```java
class Reservasi {
    enum Status { DRAF, DIKONFIRMASI, DIBATALKAN }

    private Status status = Status.DRAF;

    Status status() {
        return status;
    }

    void konfirmasi() {
        ubahDariDraf(Status.DIKONFIRMASI);
    }

    void batalkan() {
        ubahDariDraf(Status.DIBATALKAN);
    }

    private void ubahDariDraf(Status tujuan) {
        if (status != Status.DRAF) {
            throw new IllegalStateException("Reservasi bukan draf");
        }
        status = tujuan;
    }
}
```

Tiga skenario yang dapat diperiksa: instance baru berstatus `DRAF`; `konfirmasi()` membuatnya `DIKONFIRMASI`; `batalkan()` setelah konfirmasi melempar `IllegalStateException` dan status tetap `DIKONFIRMASI`. Untuk jalur lain, panggil `batalkan()` pada instance baru dan pastikan status menjadi `DIBATALKAN`.

## Inti Materi

- Letakkan invariant pada objek yang memiliki state.
- Hierarki harus menjaga kontrak subtype, bukan hanya berbagi kode.
- Lifecycle domain, reklamasi memori, dan penutupan resource adalah tiga hal berbeda.
- Uji hasil yang dapat diamati, termasuk state setelah operasi ditolak.

## Latihan Mandiri

1. Mengapa aturan transisi sebaiknya ada di `Reservasi`, bukan hanya pada layar?
2. Apakah status `DIBATALKAN` otomatis membuat objek siap direklamasi?
3. Setelah `konfirmasi()`, apa yang harus diuji jika pemanggil mencoba `batalkan()`?
4. Mengapa penutupan file perlu ditangani meski Java memiliki garbage collector?

<details>
<summary>Kunci jawaban</summary>

1. Semua pemanggil, bukan hanya layar, harus tunduk pada aturan yang sama.
2. Tidak. Objek bisa masih reachable untuk ditampilkan atau diolah.
3. Operasi melempar exception yang dijanjikan dan status tetap `DIKONFIRMASI`.
4. Reklamasi memori tidak menjamin resource eksternal ditutup tepat waktu. `try`-with-resources menyediakan batas penutupan yang jelas.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/index|Object-Oriented Programming (OOP)]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Quality|Function Quality]]
- [[01. Foundations/Computer Science/03. Memory/Memory Allocation and Management|Memory Allocation & Management]]

## Referensi

1. MIT 6.031 Software Construction (Spring 2021), [Abstract Data Types](https://web.mit.edu/6.031/www/sp21/classes/10-abstract-data-types/) dan [Specifications](https://web.mit.edu/6.031/www/sp21/classes/06-specifications/).
2. Oracle, _Java Language Specification_, Java SE 21, [Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html) dan [Execution](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html).
3. Oracle, _Java Virtual Machine Specification_, Java SE 21, [Run-Time Data Areas](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5).
4. Oracle, Java SE 21 API, [`AutoCloseable`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/AutoCloseable.html).
5. JUnit, [JUnit 5 User Guide](https://docs.junit.org/5.11.4/user-guide/), versi 5.11.4, bagian test instance lifecycle dan assertions.
