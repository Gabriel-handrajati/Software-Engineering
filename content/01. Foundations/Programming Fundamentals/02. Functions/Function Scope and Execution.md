---
title: Function Scope & Execution
tags:
  - programming-fundamentals
  - functions
  - scope
---

## Gambaran Umum

Dua pemanggilan fungsi bisa memakai nama lokal yang sama tanpa berbagi binding. Namun keduanya masih bisa menerima objek yang sama dan melihat perubahan pada objek itu. Untuk memahami perbedaannya, pisahkan **scope** nama, masa hidup objek, dan cara argumen diteruskan. [1][2][3]

## Tujuan Belajar

- Menentukan binding yang terlihat pada suatu bagian program.
- Membedakan masa hidup nama dari masa hidup objek.
- Memprediksi dampak assignment dan mutasi, serta membaca signature.

## Prasyarat

Pahami argumen dan efek samping dari [[01. Foundations/Programming Fundamentals/02. Functions/Function Inputs and Outputs|Function Inputs & Outputs]].

## 17. Variable Scope

**Scope** menentukan dari bagian kode mana sebuah nama dapat diakses. Dalam fungsi Python, pencarian nama umumnya dapat melihat scope lokal, fungsi pembungkus, module global, lalu built-in. Susunan scope mengikuti struktur kode, bukan lokasi yang kebetulan memanggil fungsi. [1]

## 18. Local & Global Scope

Parameter merupakan nama lokal. Assignment ke nama dalam body fungsi biasanya membuatnya lokal untuk fungsi tersebut, kecuali dideklarasikan `global` atau `nonlocal`. `global` merujuk binding di module, bukan satu variabel universal bagi semua module. `nonlocal` merujuk binding yang sudah ada pada scope fungsi pembungkus. [1]

## 19. Variable Lifetime

**Lifetime** membahas kapan nama, penyimpanan, atau objek masih ada. Scope membahas dari mana nama bisa dirujuk. Misalnya, sebuah fungsi dapat membuat list dengan nama lokal, lalu mengembalikan list itu. Pemanggil tidak memperoleh nama lokal tersebut, tetapi tetap dapat mengakses objek melalui binding baru. Closure juga dapat mempertahankan binding dari fungsi pembungkus sesudah fungsi itu selesai. [1][2]

## 20. Parameter Passing Mechanisms

Dalam **pass by value**, parameter menerima salinan nilai; dalam C, argumen pointer juga diteruskan sebagai nilai, tetapi salinan pointer dapat menunjuk objek yang sama. Dalam **pass by reference** yang sesungguhnya, parameter bertindak sebagai alias terhadap variabel pemanggil. Python mengikat parameter ke objek argumen: mengganti binding parameter tidak mengganti binding pemanggil, tetapi mutasi objek bersama dapat terlihat dari keduanya. [2][3]

### Contoh Praktis: Mutasi vs Rebinding

```python
def ubah(items):
    items.append("B")
    items = ["C"]
    return items


awal = ["A"]
baru = ubah(awal)
```

Setelah pemanggilan, `awal` adalah `["A", "B"]`, sedangkan `baru` adalah `["C"]`. Diagram merangkum keadaan setelah assignment lokal: efek `append` tetap ada pada list pertama, sementara `items` menunjuk list kedua sebelum nilai itu dikembalikan. [2]

```mermaid
flowchart LR
  A["Binding pemanggil: awal"] --> L["List pertama: A, B"]
  I["Binding lokal: items"] --> N["List baru: C"]
  I -->|return nilai| B["Pemanggil mengikat baru ke list baru"]
  B --> N
```

## 21. Function Signature & Type System

**Signature** menggambarkan antarmuka pemanggilan; detail yang termasuk dalam istilah ini berbeda menurut bahasa. Di Python, `inspect.signature()` dapat menampilkan jenis parameter, default, dan anotasi, termasuk anotasi hasil bila ada. Pada `def diskon(harga: int, persen: int = 10) -> int:`, anotasi memberi informasi untuk pembaca dan type checker; runtime Python umumnya tidak menegakkannya secara otomatis. Di C, tipe fungsi ditentukan oleh tipe hasil dan informasi parameter, bukan oleh nama parameternya. [3][4]

## Inti Materi

- Scope menentukan keterlihatan nama; objek dapat hidup setelah suatu nama lokal tidak tersedia.
- Mutasi objek bersama dapat terlihat di luar fungsi; rebinding parameter Python tidak mengganti nama pemanggil.
- Signature membantu menyatakan bentuk pemanggilan, sedangkan kontrak juga menjelaskan perilakunya.

## Latihan Mandiri

1. Apakah `global` dalam Python membuat nama tersedia otomatis di semua module?
2. Mengapa list dari `return` masih dapat dibaca setelah fungsi selesai?
3. Pada contoh `ubah`, baris mana yang mengubah objek awal?
4. Apakah `harga: int` otomatis menolak string saat fungsi dipanggil?

<details>
<summary>Kunci jawaban</summary>

1. Tidak. Deklarasi itu merujuk scope global module tempat fungsi didefinisikan.
2. Pemanggil dapat memegang referensi baru ke list yang sama.
3. `items.append("B")`. Assignment `items = ["C"]` hanya mengganti binding lokal.
4. Tidak. Anotasi dapat dipakai oleh type checker, tetapi bukan validasi masukan otomatis.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/02. Functions/index|Functions]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Design and Recursion|Function Design & Recursion]]
- [[01. Foundations/Computer Science/03. Memory/Process Memory Layout|Process Memory Layout]]

## Referensi

1. Python Software Foundation, [Execution model](https://docs.python.org/3/reference/executionmodel.html), terutama aturan binding dan resolusi nama.
2. Python Software Foundation, [Programming FAQ: How do I write a function with output parameters?](https://docs.python.org/3/faq/programming.html#how-do-i-write-a-function-with-output-parameters-call-by-reference).
3. ISO/IEC JTC 1/SC 22/WG14, [_Programming Languages — C_](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf), draft N1570 (2011), §6.5.2.2 dan §6.7.6.3.
4. Python Software Foundation, [`inspect`](https://docs.python.org/3/library/inspect.html#inspect.signature) dan [`typing`](https://docs.python.org/3/library/typing.html), Python 3.
