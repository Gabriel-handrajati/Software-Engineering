---
title: Scope & Lifetime
tags:
  - programming-fundamentals
  - variables
  - scope
---

## Gambaran Umum

**Scope** menjawab “dari bagian kode mana nama ini dapat dirujuk?”. **Lifetime** menjawab “sampai kapan binding atau objek yang terkait masih ada?”. Closure memperlihatkan bedanya: kode di luar fungsi tidak dapat menyebut nama lokal langsung, meski closure masih dapat mengaksesnya setelah pemanggilan fungsi berakhir. [1][2]

## Tujuan Belajar

- Menelusuri resolusi nama melalui scope bertingkat.
- Membedakan scope, shadowing, dan masa hidup binding atau objek.
- Menjelaskan perbedaan hoisting dan temporal dead zone pada JavaScript.

## Prasyarat

Pahami binding dari [[01. Foundations/Programming Fundamentals/01. Variables/Values and Data Types|Values & Data Types]].

## 19. Variable Scope

**Scope** adalah bagian program tempat suatu binding dapat dirujuk menurut aturan bahasa. Dua nama yang ejaannya sama dapat mengacu pada binding berbeda karena berada dalam scope berbeda. [1][2]

## 20. Local & Global Variables

Nama lokal berada dalam scope yang lebih sempit, misalnya parameter fungsi. Nama global berada pada lingkup global yang berlaku dalam lingkungan eksekusi. Pada Python, “global” suatu fungsi adalah namespace module tempat fungsi didefinisikan, bukan nama yang otomatis tersedia pada semua module. [2]

## 21. Block, Function & Module Scope

Di JavaScript, `let` dan `const` mengikuti **block scope**, misalnya blok `if`, sedangkan `var` di dalam fungsi tidak membentuk binding baru hanya karena ditempatkan di blok tersebut. Deklarasi tingkat atas dalam ES module berada pada **module scope** dan tidak otomatis menjadi properti `globalThis`. Jangan menerapkan aturan blok JavaScript ke bahasa lain tanpa memeriksa modelnya. [1][3]

## 22. Lexical Scope & Name Resolution

**Lexical scope** mengikuti letak definisi pada kode sumber. JavaScript mencari nama dari scope terdekat ke scope pembungkus sampai menemukan binding. Ini adalah **scope chain**. Memanggil fungsi dari tempat lain tidak mengganti rantai lexical-nya. [1]

### Contoh Praktis: Telusuri Scope Chain

Contoh ini memakai scope terluar sebuah module. `kedua()` menemukan `c` di scope sendiri, `b` di `pertama()`, dan `a` di module.

```javascript
const a = "Halo"

function pertama() {
  const b = "dari"
  function kedua() {
    const c = "scope"
    return `${a} ${b} ${c}`
  }
  return kedua()
}

console.log(pertama()) // Halo dari scope
```

```mermaid
flowchart LR
  A["kedua: cari nama di scope c"] --> B["pertama: scope b"]
  B --> C["Module: scope a"]
```

## 23. Variable Shadowing

**Shadowing** terjadi ketika nama lokal menutupi nama yang sama pada scope lebih luar. Pada `const n = 1; { const n = 2; }`, `n` di dalam blok merujuk binding lokal bernilai `2` setelah inisialisasi. Binding luar tetap bernilai `1`. [1][3]

## 24. Variable Lifetime

**Lifetime** membahas berapa lama binding atau objek masih ada, bukan apakah namanya dapat ditulis dari lokasi tertentu. Jika fungsi mengembalikan closure yang membaca binding lokal `b`, closure dapat tetap membaca `b` setelah fungsi pembungkus selesai. Jika objek dikembalikan dan disimpan pemanggil, objek itu juga dapat bertahan tanpa nama lokal asalnya. Tidak ada janji bahwa memori direklamasi tepat ketika nama keluar dari scope. [1][2][4]

## 25. Hoisting & Temporal Dead Zone

**Hoisting** adalah istilah untuk perilaku deklarasi yang terlihat sebelum barisnya dijalankan; kode tidak dipindah secara literal. Pada contoh `var` lokal, binding sudah dapat dibaca sebagai `undefined` sebelum assignment. Binding `let` atau `const` sudah memengaruhi resolusi nama dari awal blok, tetapi belum dapat dibaca hingga diinisialisasi. Bagian ini disebut **temporal dead zone (TDZ)**; membaca binding saat itu memunculkan `ReferenceError`, bukan mengambil binding luar dengan nama sama. [1][3]

## Inti Materi

- Resolusi nama mengikuti struktur lexical, bukan urutan pemanggil.
- Shadowing membuat binding lain, bukan mengubah nilai binding luar.
- Scope membatasi akses nama; closure atau reference dapat mempertahankan state.

## Latihan Mandiri

1. Dari mana `kedua()` memperoleh nilai `b`?
2. Jika closure dikembalikan lalu menyebut `b`, apakah pemanggil bisa menyebut `b` langsung di scope-nya sendiri?
3. Jika ada `n` dari luar blok, apa yang terjadi saat membaca `n` sebelum `let n = 2` di dalam blok?

<details>
<summary>Kunci jawaban</summary>

1. Scope lexical fungsi `pertama()`.
2. Tidak. Closure bisa mengaksesnya melalui scope pembungkus; kode pemanggil memiliki scope sendiri.
3. Terjadi `ReferenceError` karena binding lokal sudah menutupi binding luar, tetapi belum diinisialisasi.

</details>

## Topik Terkait

- [[01. Foundations/Programming Fundamentals/01. Variables/index|Variables]]
- [[01. Foundations/Programming Fundamentals/02. Functions/Function Scope and Execution|Function Scope & Execution]]
- [[01. Foundations/Programming Fundamentals/04. Functional Programming/Functional Functions|Functional Functions]] — closure.

## Referensi

1. TC39, _ECMAScript Language Specification_, [Statements and Declarations](https://tc39.es/ecma262/multipage/ecmascript-language-statements-and-declarations.html) dan [Executable Code and Execution Contexts](https://tc39.es/ecma262/multipage/executable-code-and-execution-contexts.html).
2. Python Software Foundation, [Execution model](https://docs.python.org/3/reference/executionmodel.html) dan [Data model](https://docs.python.org/3/reference/datamodel.html).
3. MDN Web Docs, [`let`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let) dan [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules).
4. MDN Web Docs, [Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures) dan [Memory management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Memory_management).
