---
title: Function Quality
tags:
  - programming-fundamentals
  - functions
  - testing
---

## Gambaran Umum

Fungsi yang baik memberi pemanggil kontrak yang jelas dan mudah diuji. Dokumentasi menyatakan perilaku, test memeriksa contoh perilaku, dan debugging mencari penyebab ketika hasil aktual berbeda. [1][2][3][4]

## Tujuan Belajar

- Menulis docstring yang menjelaskan hasil dan batas masukan.
- Menguji kasus normal, batas, dan gagal serta menelusuri kegagalan.
- Memilih nama dan tanggung jawab fungsi agar logika inti dapat diuji langsung.

## Prasyarat

Pahami kontrak fungsi dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Design and Recursion|Function Design & Recursion]].

## 27. Function Documentation & Docstrings

**Docstring** adalah string literal pertama pada body fungsi Python yang tersedia sebagai dokumentasi fungsi. Ringkas kegunaannya, lalu jelaskan informasi yang tidak tampak dari signature, seperti satuan, batas masukan, nilai balik, exception, dan efek samping yang penting. Jangan sekadar mengulang nama parameter. [1][2]

## 28. Function Testing & Debugging

**Testing** membandingkan perilaku aktual dengan kontrak. Pilih kasus normal, nilai tepat di batas, dan masukan yang dijanjikan akan ditolak. **Debugging** mencari sebab kegagalan: reproduksi kasusnya, baca traceback bila ada, periksa nilai perantara, dan gunakan breakpoint bila dibutuhkan. Setelah perbaikan, jalankan ulang kasus tersebut dan test terkait. [3][4]

### Contoh Praktis: Uji Ongkir di Batas Gratis

Simpan contoh sebagai `test_ongkir.py` lalu jalankan `python -m unittest test_ongkir` dari folder yang sama. Perhatikan perbedaan `99999` dan `100000`; pasangan ini dapat menangkap kesalahan memakai `>` alih-alih `>=`. [3]

```python
import unittest


def hitung_ongkir(total: int) -> int:
    """Kembalikan ongkir dalam rupiah untuk total rupiah yang tidak negatif.

    Ongkir gratis mulai dari 100000 rupiah.
    Raise ValueError jika total negatif.
    """
    if total < 0:
        raise ValueError("Total tidak boleh negatif")
    return 0 if total >= 100000 else 10000


class TestOngkir(unittest.TestCase):
    def test_di_bawah_batas(self):
        self.assertEqual(hitung_ongkir(50000), 10000)
        self.assertEqual(hitung_ongkir(99999), 10000)

    def test_tepat_di_batas(self):
        self.assertEqual(hitung_ongkir(100000), 0)

    def test_total_negatif(self):
        with self.assertRaises(ValueError):
            hitung_ongkir(-1)
```

Diagram menunjukkan bagaimana kasus gagal menjadi titik awal debugging. Test memastikan hasil contoh; ia tidak membuktikan kebenaran untuk semua masukan. [3][4]

```mermaid
flowchart LR
  A["Tentukan perilaku dari kontrak"] --> B["Jalankan test"]
  B --> C{"Hasil sesuai?"}
  C -->|Ya| D["Periksa kasus lain"]
  C -->|Tidak| E["Telusuri nilai dan jalur eksekusi"]
  E --> F["Perbaiki penyebab"]
  F --> B
```

## 29. Function Design Principles

Gunakan nama yang menyatakan maksud, berikan satu tanggung jawab yang jelas, dan buat masukan serta hasil penting terlihat pada antarmuka. Pisahkan perhitungan dari I/O bila pemisahan itu memudahkan penggunaan ulang dan pengujian. Pada contoh, `hitung_ongkir()` tidak mencetak pesan atau membaca input; UI dapat menentukan cara menampilkan hasil dan menangani `ValueError`. Ukuran fungsi bukan ukuran kualitas tunggal: pecah fungsi ketika tanggung jawab atau kontraknya lebih jelas setelah dipisah. [1][2]

## Inti Materi

- Dokumentasikan satuan, batas, dan perilaku error yang dapat diandalkan pemanggil.
- Uji batas inklusif dan jalur gagal selain contoh normal.
- Fungsi perhitungan lebih mudah diuji langsung jika I/O ditangani terpisah.

## Latihan Mandiri

1. Mengapa test `100000` penting walaupun `150000` sudah menghasilkan ongkir `0`?
2. Apa yang perlu didokumentasikan untuk membedakan `total=100000` dari `total=100000` dalam mata uang lain?
3. Jika test batas gagal, apa langkah pertama yang membantu menemukan penyebab?
4. Mengapa keputusan menampilkan pesan error dapat diletakkan di UI?

<details>
<summary>Kunci jawaban</summary>

1. Nilai tepat di batas membedakan aturan `>=` dari `>`, yang sama-sama lolos untuk `150000`.
2. Nyatakan bahwa masukan dan hasil menggunakan rupiah.
3. Reproduksi kasus itu dan periksa kondisi yang memilih cabang ongkir.
4. Fungsi perhitungan cukup memberi hasil atau exception yang terdokumentasi. UI dapat memilih teks dan media yang sesuai.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/02. Functions/index|Functions]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Design and Recursion|Function Design & Recursion]]
- [[01. Foundations/Programming Fundamentals/05. Exception Handling/index|Exception Handling]]

## Referensi

1. David Goodger dan Guido van Rossum, [PEP 257 — Docstring Conventions](https://peps.python.org/pep-0257/) (2001).
2. MIT 6.005 Software Construction (Fall 2016), [Specifications](https://web.mit.edu/6.005/www/fa16/classes/06-specifications/).
3. Python Software Foundation, [`unittest`](https://docs.python.org/3/library/unittest.html), Python 3.
4. Python Software Foundation, [`pdb`](https://docs.python.org/3/library/pdb.html), Python 3.
