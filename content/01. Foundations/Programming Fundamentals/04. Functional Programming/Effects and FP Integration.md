---
title: Effects & FP Integration
tags:
  - programming-fundamentals
  - functional-programming
  - effects
---

## Gambaran Umum

Aplikasi perlu berinteraksi dengan dunia luar, misalnya membaca konfigurasi dan menyimpan pesanan. Prinsip FP tetap berguna jika aturan hitung dipisahkan dari langkah tersebut. Haskell juga menyediakan cara menyusun komputasi dengan konteks seperti kegagalan atau I/O melalui Functor, Applicative, dan Monad. [1][2][3]

## Tujuan Belajar

- Memisahkan perhitungan domain dari pembacaan dan penulisan eksternal.
- Membedakan transformasi, penggabungan, dan langkah bergantung dalam konteks.
- Menggabungkan objek sebagai port I/O dengan fungsi murni sebagai logika inti.

## Prasyarat

Pahami purity dan perubahan state dari [[01. Foundations/Programming Fundamentals/04. Functional Programming/Pure Functions and Immutability|Pure Functions & Immutability]], serta tipe sum dari [[01. Foundations/Programming Fundamentals/04. Functional Programming/Types and Functional Reasoning|Types & Functional Reasoning]].

## 38. I/O & Side-Effect Management

**I/O** memasukkan data dari atau mengirimkannya ke luar perhitungan, seperti membaca file dan menulis laporan. Satu pola memisahkan bagian pengatur I/O dari fungsi hitung: baca data, berikan nilai yang telah dibaca ke fungsi, lalu tangani penyimpanan atau output di pemanggil. Fungsi hitung dapat diuji langsung dengan nilai contoh. Di Haskell, `IO a` menandai suatu **aksi** yang dapat menghasilkan `a`, bukan nilai `a` yang bisa diambil oleh fungsi murni sesuka hati. [1][2]

```mermaid
flowchart LR
  A["Batas I/O: baca pesanan"] --> B["Nilai masukan"]
  B --> C["Fungsi murni: hitung total"]
  C --> D["Nilai hasil"]
  D --> E["Batas I/O: simpan atau tampilkan"]
```

## 39. Functor, Applicative & Monad

Ketiganya adalah **type class** Haskell dengan operasi dan hukum yang berbeda. Untuk pengantar, gunakan konteks `Maybe`: `Just x` memuat nilai, sedangkan `Nothing` menyatakan tidak ada hasil. `Maybe` tidak melakukan I/O. [3][4]

- **Functor** memakai `fmap` untuk mengubah nilai yang dibawa konteks: `fmap (+ 1) (Just 2)` memberi `Just 3`; `Nothing` tetap `Nothing`.
- **Applicative** dapat menggabungkan komputasi yang strukturnya sudah diketahui tanpa memakai hasil sebelumnya untuk memilih komputasi berikutnya. `pure (+) <*> Just 2 <*> Just 3` memberi `Just 5`; jika salah satu masukan `Nothing`, hasilnya `Nothing`.
- **Monad** menyediakan `>>=` (_bind_): hasil langkah pertama dapat menentukan langkah berikutnya dalam konteks yang sama. `Just 2 >>= (\n -> if n > 0 then Just (div 10 n) else Nothing)` memilih langkah berdasarkan `n` dan memberi `Just 5`; `Nothing` tidak menjalankan fungsi lanjutan untuk `Maybe`. [3][4]

Ringkasnya, pilih `fmap` untuk mengubah isi, Applicative jika komputasi yang digabung sudah dapat ditentukan tanpa membaca hasil satu sama lain, dan bind ketika nilai sebelumnya menentukan aksi lanjutan. Applicative tidak otomatis berarti aksi berjalan paralel. Pada `IO`, operasi serupa menyusun aksi tanpa menghilangkan efeknya. [2][3][4]

## 40. Functional & Object-Oriented Integration

Objek dapat menangani dependency seperti repository, sementara fungsi murni menangani kebijakan domain. Dalam contoh, service mengarahkan I/O baca dan simpan; `total_lunas()` hanya menghitung. Repository bisa diganti saat menguji service. Pengujian fungsi hitung tidak perlu repository sama sekali. [1][5]

```python
def total_lunas(pesanan):
    return sum(nominal for status, nominal in pesanan if status == "lunas")


class LayananLaporan:
    def __init__(self, repositori):
        self.repositori = repositori

    def buat_laporan(self):
        pesanan = self.repositori.baca_pesanan()
        total = total_lunas(pesanan)
        self.repositori.simpan_total(total)
        return total
```

Untuk input `[("lunas", 120), ("batal", 30)]`, fungsi hitung memberi `120`. `buat_laporan()` juga mengembalikan `120` jika baca dan simpan berhasil, tetapi method itu memiliki efek karena memanggil repository.

## Inti Materi

- Pisahkan perhitungan dari I/O agar aturan bisnis dapat diuji dengan nilai biasa.
- `Maybe` menunjukkan komposisi konteks tanpa I/O: ubah isi, gabungkan input, atau pilih langkah berdasarkan hasil.
- Objek dan fungsi murni dapat dipakai bersama dengan tanggung jawab berbeda.

## Latihan Mandiri

1. Mengapa `buat_laporan()` tidak murni walaupun fungsi hitungnya murni?
2. Mana yang cocok jika operasi berikutnya dipilih berdasarkan isi hasil langkah sebelumnya: Applicative atau bind?
3. Apa hasil `pure (+) <*> Just 2 <*> Nothing` pada `Maybe`?

<details>
<summary>Kunci jawaban</summary>

1. Method berinteraksi dengan repository untuk membaca data dan menyimpan laporan.
2. Bind, karena langkah lanjutan bergantung pada nilai yang baru diperoleh.
3. `Nothing`.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/04. Functional Programming/index|Functional Programming]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Types and Functional Reasoning|Types & Functional Reasoning]]
- [[01. Foundations/Programming Fundamentals/03. Object-Oriented Programming/OOP Design and Runtime|OOP Design & Runtime]]

## Referensi

1. Python Software Foundation, [Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html), Python 3.
2. Simon Marlow (ed.), [_Haskell 2010 Language Report_](https://www.haskell.org/onlinereport/haskell2010/haskellch7.html) (2010), Bab 7 tentang I/O.
3. GHC `base`, [Control.Applicative](https://hackage.haskell.org/package/base/docs/Control-Applicative.html), superclass `Functor`, operasi Applicative, dan hukumnya.
4. GHC `base`, [Control.Monad](https://hackage.haskell.org/package/base/docs/Control-Monad.html), operasi bind dan kelas Monad.
5. MIT 6.031 Software Construction (Spring 2021), [Abstract Data Types](https://web.mit.edu/6.031/www/sp21/classes/10-abstract-data-types/), untuk pemisahan antarmuka dari implementasi.
