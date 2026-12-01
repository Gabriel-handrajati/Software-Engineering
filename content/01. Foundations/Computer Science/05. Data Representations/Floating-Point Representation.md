---
title: Floating-Point Representation
tags:
  - computer-science
  - data-representation
  - floating-point
  - ieee-754
---

## Gambaran Umum

Komputer perlu menyimpan nilai yang sangat kecil, sangat besar, atau punya bagian pecahan. **Floating-point** memakai significand untuk menyimpan digit penting dan eksponen untuk mengatur skalanya. Cara ini memberi rentang luas dengan jumlah bit tetap, tetapi hanya sebagian nilai yang bisa disimpan persis. Sebagai contoh, `0,125` bisa direpresentasikan persis dalam biner, sementara `0,1` biasanya disimpan sebagai nilai terdekat yang tersedia. [1][3][4]

Perbedaan itu berpengaruh saat membandingkan hasil perhitungan, mengolah pengukuran, atau menyimpan nilai yang harus mengikuti aturan pembulatan tertentu.

## Tujuan Belajar

- Membedakan fixed-point, floating-point biner, dan aritmetika desimal.
- Mengubah pecahan sederhana ke biner dan membaca komponennya dalam format IEEE 754.
- Menjelaskan batas presisi, pembulatan, overflow, underflow, dan nilai khusus.
- Memilih cara membandingkan hasil perhitungan sesuai kebutuhan.

## Prasyarat

Pahami nilai posisi dan pangkat dua dari [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]], serta integer berlebar tetap dari [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]].

## 34. Fixed-Point Representation

**Fixed-point** memakai skala tetap untuk seluruh nilai dalam suatu format. Simpan bilangan bulat `N`, kemudian baca nilainya sebagai `N × skala`. Misalnya, dengan skala `0,01`, integer `1234` berarti `12,34`. Jarak antar nilai yang bisa disimpan selalu `0,01`. [5]

Penjumlahan dua nilai berskala sama bisa dilakukan dengan menjumlahkan integer penyimpannya selama hasil masih muat. Perkalian dua nilai berskala `0,01` menghasilkan skala `0,0001`; untuk kembali ke skala semula, hasil perlu dibagi dan dibulatkan jika tidak habis. Memilih skala lebih kecil membuat langkah nilai lebih rapat, tetapi memperkecil rentang jika lebar integer tetap.

## 35. Floating-Point Representation

Floating-point menyimpan nilai menggunakan bentuk **significand × basis^eksponen** dengan tanda. Dua nilai dalam format yang sama dapat memakai eksponen yang berbeda. Itulah arti titik pecahannya “mengambang”: posisi titik pada nilai yang sudah dikalikan skalanya bisa bergeser. [1][3]

Keuntungannya adalah rentang yang luas. Konsekuensinya, jarak antar nilai representabel umumnya makin besar pada magnitudo yang makin besar. **Magnitudo** adalah besar nilai tanpa memperhatikan tanda.

## 36. Binary Fractions

Di kanan titik biner, bobot posisi berturut-turut `2^-1`, `2^-2`, `2^-3`, dan seterusnya. Jadi `101.101₂ = 4 + 1 + 1/2 + 1/8 = 5,625₁₀`. Titik dalam tulisan biner menandai pemisah bagian bulat dan bagian pecahan.

Untuk mengonversi bagian pecahan desimal, kalikan berulang dengan `2`, catat bagian bulat dari tiap hasil, lalu ulangi pada bagian yang tersisa. Contoh `0,625`: `0,625 × 2 = 1,25` → `1`; `0,25 × 2 = 0,50` → `0`; `0,50 × 2 = 1,00` → `1`. Baca digit sesuai urutan: `0.101₂`.

Pecahan berakhir dalam biner jika penyebutnya setelah disederhanakan adalah pangkat dua. `1/8` memenuhi syarat, tetapi `1/10` tidak karena `10` memiliki faktor `5`. Karena itu, digit biner untuk `0,1₁₀` berulang: `0.000110011…₂`. [3][4]

## 37. Scientific Notation

Notasi ilmiah memisahkan digit penting dari skala. Desimal `560` dapat ditulis `5,6 × 10^2`. Dalam biner, `101.101₂ = 1.01101₂ × 2^2`. Titik digeser dua posisi ke kiri, lalu faktor `2^2` mengembalikan nilai semula.

Untuk bilangan biner normal bukan nol, bentuk yang dinormalisasi memiliki **satu digit `1` sebelum titik**. Bentuk ini dipakai oleh format biner IEEE 754 untuk menyimpan satu digit presisi tambahan tanpa menulis `1` tersebut secara eksplisit. [2]

## 38. IEEE 754 Standard

**IEEE 754-2019** adalah standar aritmetika floating-point. Standar ini mendefinisikan format biner dan desimal, operasi, pembulatan, nilai khusus, dan kondisi pengecualian aritmetika. Dua format biner yang dibahas di sini adalah `binary32` dan `binary64`. Standar format angka tidak berarti semua bahasa harus menampilkan hasil atau menangani pembagian dengan nol dengan cara yang sama. [1][2][4]

## 39. Sign, Exponent & Significand

Untuk nilai **normal**, tiga field menentukan hasilnya: **sign** (`s`), **biased exponent** (`E`), dan **fraction** (`f`). Rumusnya `(-1)^s × (1 + f) × 2^(E − bias)`. `s = 0` berarti positif, `s = 1` negatif. `f` adalah nilai biner dari digit setelah titik. **Significand** adalah seluruh `1 + f`, bukan hanya field fraction. [2]

Contoh berikut memecah `5,625 = 1.01101₂ × 2^2` menjadi field `binary32`. Eksponen sebenarnya `2`, sehingga `E = 2 + 127 = 129`. Fraction menyimpan digit `01101` yang diikuti nol.

```text
Sign   Exponent   Fraction
   0   10000001   01101000000000000000000
```

## 40. Single Precision (Binary32)

**Binary32** menyimpan `1` bit sign, `8` bit exponent, dan `23` bit fraction. Biasnya `127`. Untuk bilangan normal, eksponen sebenarnya berkisar `−126` hingga `127`, dengan presisi `24` bit karena digit `1` di depan titik bersifat implisit. Di Java, `float` memakai nilai `binary32`. [2]

## 41. Double Precision (Binary64)

**Binary64** menyimpan `1` bit sign, `11` bit exponent, dan `52` bit fraction. Biasnya `1023`. Untuk bilangan normal, eksponen sebenarnya berkisar `−1022` hingga `1023`, dengan presisi `53` bit. Di Java, `double` memakai nilai `binary64`. Dibanding `binary32`, format ini punya jangkauan lebih luas dan jarak lebih rapat antar nilai di sekitar `1`, dengan ukuran penyimpanan dua kali lipat. [2]

## 42. Normalized & Subnormal Numbers

Tabel ini menunjukkan cara memilih rumus berdasarkan pola exponent dan fraction. `E` berarti angka yang tersimpan di field exponent, sebelum bias dikurangkan. [2]

| Field exponent                 | Field fraction | Kategori          |
| ------------------------------ | -------------- | ----------------- |
| Semua `0`                      | Semua `0`      | Nol bertanda      |
| Semua `0`                      | Ada bit `1`    | Subnormal         |
| Bukan semua `0` atau semua `1` | Apa pun        | Normal            |
| Semua `1`                      | Semua `0`      | Infinity bertanda |
| Semua `1`                      | Ada bit `1`    | NaN               |

**Subnormal** memakai significand `0 + f`, bukan `1 + f`. Eksponennya tetap sebesar eksponen normal minimum, yaitu `1 − bias`, sehingga nilainya `(-1)^s × f × 2^(1 − bias)`.

Di `binary32`, normal positif terkecil adalah `2^-126`. Subnormal positif terkecil adalah `2^-149`, karena bit fraction terakhir bernilai `2^-23` dan skalanya `2^-126`. Nilai subnormal menjembatani jarak menuju nol dengan langkah tetap. Makin dekat ke nol, makin sedikit digit signifikan yang tersedia. [2][3]

## 43. Floating-Point Precision & Accuracy

**Precision** di sini adalah jumlah digit signifikan yang tersedia. **Accuracy** adalah seberapa dekat hasil dengan nilai yang diinginkan. Menambah presisi membantu memperkecil galat representasi, tetapi tidak memperbaiki data pengukuran yang salah atau menjamin algoritme selalu akurat. [3][4]

Tepat di atas `1`, selisih ke nilai berikutnya adalah `2^-23` pada `binary32` dan `2^-52` pada `binary64`. Pada magnitudo lebih besar jaraknya dapat membesar: `binary32` bisa menyimpan setiap integer dari `0` sampai `2^24`, tetapi tidak bisa menyimpan `2^24 + 1` secara persis. Ukur galat terhadap kebutuhan kasusnya, bukan dari jumlah digit yang tampil. [2][3]

## 44. Rounding & Rounding Errors

Jika hasil persis berada di antara dua nilai representabel, **rounding** memilih nilai yang disimpan. Salah satu aturan umum pada format biner adalah **round to nearest, ties to even**: pilih nilai terdekat; bila jaraknya sama, pilih nilai yang bit terakhir significand-nya `0`. Aturan lain mengarahkan pembulatan ke nol, ke `+∞`, atau ke `−∞`. [1][2][3]

Contoh: di `binary32`, `1 + 2^-24` berada tepat di tengah antara `1` dan `1 + 2^-23`. Dengan aturan ties to even, hasilnya `1`. Selisih antara `1` dan nilai matematis adalah **rounding error**. Galat juga bisa muncul saat masukan pertama kali dikonversi, misalnya dari desimal `0,1` ke biner. [2][4]

## 45. Floating-Point Overflow & Underflow

- **Overflow** terjadi jika hasil yang dibulatkan ke presisi tujuan, seandainya eksponennya tidak dibatasi, terlalu besar untuk format tersebut. Dalam pembulatan ke terdekat, overflow menghasilkan infinity dengan tanda yang sesuai. Mode tertentu dapat menghasilkan nilai finite bermagnitudo terbesar dengan tanda yang sesuai. [1][2]
- **Underflow** berkaitan dengan hasil bermagnitudo sangat kecil. Nilai di bawah batas normal bisa disimpan sebagai subnormal atau membulat ke nol. Rentang subnormal memberi transisi bertahap (**gradual underflow**). Pada penanganan default IEEE 754, flag underflow menandai hasil yang sangat kecil dan tidak persis; hasil subnormal yang persis tidak memicu flag tersebut. [1][2][3]

Contoh `binary32`: `2^-126 ÷ 2 = 2^-127` masih bisa disimpan persis sebagai subnormal. Sebaliknya, `2^-149 ÷ 2` tepat di tengah antara nol dan subnormal positif terkecil, sehingga membulat ke `+0` dengan ties to even.

## 46. NaN, Infinity & Signed Zero

- **NaN** (_Not a Number_) menandai hasil seperti `0.0 / 0.0` dalam operasi IEEE yang mengembalikan nilai khusus. NaN tidak sama dengan nilai apa pun dalam perbandingan biasa, termasuk dirinya. Gunakan fungsi seperti `math.isnan` di Python untuk memeriksanya. [2][6]
- **Infinity** (`+∞` atau `−∞`) dapat muncul, misalnya setelah overflow atau pembagian nilai finite bukan nol dengan nol pada operasi IEEE yang mengembalikan nilai khusus. Operator `/` Python pada `float` dengan penyebut nol justru melempar `ZeroDivisionError`. [2][4][6]
- **Signed zero** memberi dua representasi, `+0` dan `−0`. Keduanya sama saat dibandingkan dengan `==`, tetapi tanda dapat terlihat, misalnya melalui `math.copysign(1.0, -0.0)`, yang menghasilkan `-1.0`. [2][6]

## 47. Floating-Point Arithmetic

Secara konseptual, operasi IEEE seperti penjumlahan menghitung hasil matematis lalu membulatkannya ke format tujuan. Untuk penjumlahan, samakan eksponen agar bobot masing-masing digit sejajar. Jumlahkan significand, normalisasikan bila perlu, lalu bulatkan. Untuk perkalian, kalikan significand dan jumlahkan eksponen sebenarnya; untuk pembagian, bagi significand dan kurangkan eksponennya. [1][3]

Contoh penjumlahan: `1.01₂ × 2^2 + 1.1₂ × 2^-1`. Suku kedua dapat ditulis `0.0011₂ × 2^2`, sehingga hasilnya `1.0111₂ × 2^2 = 5,75₁₀`. Jika jarak kedua eksponen jauh, penambahan suku kecil dapat hilang saat hasil dibulatkan. Karena tiap operasi dapat membulatkan hasil, mengubah urutan operasi bisa mengubah hasil akhir. Mengurangi dua nilai yang hampir sama juga dapat membuat galat masukan mendominasi selisihnya. [3][4]

## 48. Fixed-Point vs. Floating-Point vs. Decimal Arithmetic

**Fixed-point** menjelaskan skala yang tetap; **floating-point** menjelaskan skala yang berubah. **Decimal** menjelaskan basis `10`. Jadi, decimal arithmetic bisa memakai skala tetap atau memakai format floating-point desimal. Tabel membandingkan tiga pilihan yang umum dijumpai. [1][3][5]

| Pilihan                             | Kelebihan                                                        | Hal yang perlu diperhatikan                                                                  |
| ----------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Fixed-point dengan integer berskala | Langkah nilai tetap; mudah memastikan kelipatan unit tertentu.   | Rentang bergantung pada lebar dan skala; perkalian bisa perlu penskalaan ulang.              |
| Binary floating-point               | Rentang luas dan sering didukung langsung oleh perangkat keras.  | Nilai seperti `0,1` tidak persis; perhitungan dan perbandingan perlu mempertimbangkan galat. |
| Decimal arithmetic                  | Pecahan desimal seperti `0,1` dapat disimpan persis selama muat. | Operasi seperti `1 ÷ 3` tetap perlu pembulatan pada presisi terbatas.                        |

### Contoh Praktis: Membandingkan Hasil di Python

Untuk hasil pengukuran yang boleh berbeda sedikit, pilih toleransi berdasarkan satuan dan ketelitian yang dibutuhkan. Jika aturan bisnis menentukan angka desimal yang tepat, buat `Decimal` dari teks agar tidak membawa galat representasi `float` yang sudah terjadi. [4][5][6]

```python
from decimal import Decimal
from math import isclose

binary_sum = 0.1 + 0.2
print(binary_sum)  # 0.30000000000000004 pada binary64
assert isclose(binary_sum, 0.3, rel_tol=0.0, abs_tol=1e-12)

decimal_sum = Decimal("0.1") + Decimal("0.2")
assert decimal_sum == Decimal("0.3")
```

`abs_tol=1e-12` pada contoh ini berarti selisih absolut yang diizinkan adalah `10^-12`. Nilai tersebut hanya contoh; kebutuhan aplikasi menentukan toleransi yang masuk akal.

## Kesalahan Umum

- **Membaca exponent sebagai angka tanpa bias.** Kurangi bias untuk nilai normal; cek dahulu apakah field exponent menandai kategori khusus.
- **Mengira subnormal memakai digit awal `1`.** Subnormal memakai digit awal `0` dan eksponen normal minimum.
- **Menganggap mencetak lebih banyak digit meningkatkan accuracy.** Format tampilan tidak mengubah nilai yang sudah tersimpan.
- **Menganggap desimal selalu bebas galat pembulatan.** Periksa presisi, skala, serta aturan pembulatan operasi.

## Inti Materi

- Fixed-point menetapkan skala di awal; floating-point memakai eksponen agar skala bisa berubah.
- Field exponent dan fraction menentukan apakah pola berarti normal, subnormal, nol, infinity, atau NaN.
- Angka berlebar tetap punya jarak antar nilai representabel. Pembulatan diperlukan bila hasil persis jatuh di antara keduanya.
- Pilih representasi dan cara membandingkan nilai berdasarkan rentang, satuan, dan aturan pembulatan aplikasi.

## Latihan Mandiri

1. Tulis `0,375₁₀` sebagai pecahan biner. Mengapa nilainya berakhir, sedangkan `0,1₁₀` tidak?
2. `Binary32` berisi sign `1`, exponent `10000000`, dan fraction `01000000000000000000000`. Kategori dan nilai apa yang diwakili?
3. Mengapa `2^-127` masih bisa disimpan pada `binary32`, padahal nilai normal positif terkecil adalah `2^-126`?
4. Di `binary32`, nilai setelah `1` adalah `1 + 2^-23`. Dengan ties to even, ke mana `1 + 2^-24` dibulatkan? Jelaskan.
5. Pilih representasi untuk dua kasus: total transaksi harus mengikuti skala dua angka desimal, sedangkan simulasi sensor perlu mengolah nilai dari `10^-12` sampai `10^12`. Apa pertimbanganmu?

<details>
<summary>Kunci jawaban</summary>

1. `0.011₂ = 1/4 + 1/8 = 3/8`. Penyebut `8` adalah pangkat dua; `1/10` masih memiliki faktor `5`.
2. Normal. Exponent tersimpan `128`, sehingga eksponen sebenarnya `1`. Fraction `0.01₂` bernilai `0,25`. Hasilnya `−1,25 × 2 = −2,5`.
3. Nilainya subnormal: `0.1₂ × 2^-126 = 2^-127`. Digit sebelum titik pada significand adalah `0`, sementara eksponennya tetap `−126`.
4. Ke `1`. Jarak ke kedua tetangga sama, dan `1` memiliki bit terakhir significand `0`.
5. Untuk transaksi, fixed-point dengan satuan terkecil atau `Decimal` dengan skala eksplisit dapat mengikuti aturan desimal; tentukan juga aturan pembulatan. Untuk simulasi, binary floating-point memberi rentang yang dibutuhkan; pilih `binary32` atau `binary64` setelah memeriksa toleransi galat, bukan hanya rentangnya.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]] — nilai posisi dan aritmetika biner.
- [[01. Foundations/Computer Science/05. Data Representations/Integer Representation|Integer Representation]] — lebar bit, bilangan bertanda, dan overflow pada integer.

## Referensi

1. IEEE, [IEEE Std 754-2019: IEEE Standard for Floating-Point Arithmetic](https://standards.ieee.org/ieee/754/6210/) (2019), cakupan format, operasi, pembulatan, dan exception. DOI: [10.1109/IEEESTD.2019.8766229](https://doi.org/10.1109/IEEESTD.2019.8766229).
2. Oracle, [Numerical Computation Guide: IEEE Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_math.html), bagian _Single Format_, _Double Format_, dan _Underflow_; serta _Java Language Specification_, Java SE 21, [§4.2.3: Floating-Point Types, Formats, and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.3) dan [§4.2.4: Floating-Point Operations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.4).
3. David Goldberg, [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html), _ACM Computing Surveys_, 23(1), Maret 1991, hlm. 5–48; bagian _Rounding Error_, _Cancellation_, dan _Denormalized Numbers_.
4. Python Software Foundation, Python 3.13 — [Floating-Point Arithmetic: Issues and Limitations](https://docs.python.org/3.13/tutorial/floatingpoint.html), termasuk _Representation Error_.
5. Python Software Foundation, Python 3.13 — [`decimal`: Decimal fixed-point and floating-point arithmetic](https://docs.python.org/3.13/library/decimal.html), pengantar, _Quick-start Tutorial_, dan contoh fixed-point dengan `quantize`.
6. Python Software Foundation, Python 3.13 — [Math Functions](https://docs.python.org/3.13/library/math.html), bagian `isclose`, `isnan`, dan `copysign`; serta [Binary Arithmetic Operations](https://docs.python.org/3.13/reference/expressions.html#binary-arithmetic-operations), untuk pembagian dengan nol.

Daftar rujukan umum: [[References & Research Sources]].
