---
title: Data Formats & Serialization
tags:
  - computer-science
  - data-representation
  - serialization
  - file-formats
---

## Gambaran Umum

Program bisa menyimpan objek `{ id: 7, name: "Ana" }` di memori dengan tata letak yang hanya dipahami oleh implementasinya. Agar objek dapat ditulis ke file atau dibaca program lain, ubah datanya menjadi representasi yang memiliki aturan bersama. Proses itu disebut **serialization**. JSON, CSV, dan Protocol Buffers memberi cara berbeda untuk mewakili contoh yang sama. [4][6][9]

Memahami format membantu saat bertukar data, memeriksa file yang tidak bisa dibuka, dan mengubah skema tanpa memutus kompatibilitas pembaca lama.

## Tujuan Belajar

- Membedakan file teks dan biner, format, header, signature, serta metadata.
- Menjelaskan hubungan serialization, deserialization, dan validasi isi.
- Memilih antara JSON, XML, CSV, YAML, atau format biner sesuai struktur data dan kebutuhan pembaca.
- Membedakan Base16/32/64, enkripsi, hashing, dan kompresi berdasarkan tujuannya.

## Prasyarat

Pahami byte dan heksadesimal dari [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]], UTF-8 dari [[01. Foundations/Computer Science/05. Data Representations/Character and Text Encoding|Character & Text Encoding]], serta layout objek dari [[01. Foundations/Computer Science/05. Data Representations/Data Representation in Memory|Data Representation in Memory]].

## 103. Text Files vs. Binary Files

Semua file disimpan sebagai byte. Pada **text file**, byte dimaksudkan untuk di-decode menjadi karakter menurut suatu character encoding, misalnya UTF-8. Pada **binary file**, pembaca menafsirkan kelompok byte langsung sebagai field sesuai spesifikasi format. File biner masih bisa memuat bagian yang berupa teks. [1][4][8]

| Aspek        | File teks                                                  | File biner                                                                  |
| ------------ | ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| Cara membaca | Decode byte menjadi teks, lalu tafsirkan sintaks jika ada. | Baca field byte sesuai aturan format.                                       |
| Contoh       | JSON, XML, CSV, YAML                                       | PNG, CBOR, pesan Protocol Buffers                                           |
| Pertimbangan | Mudah diperiksa dengan editor teks jika encoding sesuai.   | Cocok untuk data seperti piksel atau angka yang perlu format byte tertentu. |

Format biner tidak otomatis lebih kecil. Bandingkan ukuran setelah memperhitungkan tipe data, struktur format, dan pilihan kompresi.

## 104. File Formats

**File format** menetapkan aturan bagaimana data diatur dan ditafsirkan. Aturannya bisa mencakup urutan field, encoding, ukuran tiap bagian, dan cara menentukan batas data. Misalnya, PNG menetapkan urutan blok data yang disebut **chunk**, sedangkan JSON menetapkan sintaks nilai seperti object dan array. [1][4]

Bedakan **ekstensi** dari **format**: `.png` adalah petunjuk pada nama file. Mengubah nama `data.txt` menjadi `data.png` tidak mengubah byte isinya menjadi PNG.

## 105. File Headers & Magic Numbers

**File header** adalah bagian awal yang dapat menyimpan informasi untuk mulai membaca file, misalnya versi, dimensi, atau pilihan encoding. **Magic number** atau **file signature** adalah pola byte yang menjadi penanda suatu format. Signature hanya salah satu petunjuk; tidak setiap format memilikinya dan letaknya mengikuti spesifikasi. [1][4]

Pada PNG, delapan byte pertama harus `89 50 4E 47 0D 0A 1A 0A`. Setelah itu, chunk `IHDR` menyimpan informasi seperti lebar dan tinggi gambar. Signature yang cocok belum membuktikan seluruh file valid: file masih bisa terpotong atau memiliki chunk yang tidak sesuai. [1]

## 106. File Metadata

**Metadata** adalah data yang menerangkan file atau isinya. Ada dua sumber yang sering perlu dibedakan: [1][2]

- **Metadata filesystem:** misalnya ukuran file dalam byte, waktu perubahan, dan izin akses. Informasi ini dapat diperoleh melalui fasilitas sistem operasi seperti `stat`.
- **Metadata di dalam format:** misalnya catatan teks pada chunk `tEXt` PNG. Metadata ini ikut menjadi bagian dari byte file.

Timestamp pada filesystem tidak otomatis sama dengan waktu pembuatan isi file. Misalnya, gambar yang diekspor ulang dapat memiliki waktu perubahan file baru walaupun gambar asal dibuat lebih awal.

## 107. Structured, Semi-Structured & Unstructured Data

Klasifikasi bergantung pada bagaimana isi data diatur dan dimaksudkan untuk dibaca, bukan sekadar apakah file tersimpan sebagai teks atau biner. [3]

| Kategori        | Ciri praktis                                                              | Contoh                                                  |
| --------------- | ------------------------------------------------------------------------- | ------------------------------------------------------- |
| Structured      | Field mengikuti skema yang ditentukan.                                    | Tabel pesanan dengan kolom ID, tanggal, dan total.      |
| Semi-structured | Ada penanda yang memberi struktur, tetapi record dapat berbeda bentuknya. | Objek JSON yang memiliki field opsional dan bertingkat. |
| Unstructured    | Isi utama tidak disusun sebagai record dengan field yang seragam.         | Paragraf bebas, foto, atau rekaman suara.               |

Foto bisa memiliki format file yang terstruktur sekaligus disebut data tidak terstruktur ketika yang dianalisis adalah objek atau peristiwa dalam fotonya. Sebaliknya, JSON dapat dipakai untuk data yang mengikuti skema ketat.

## 108. What Is Serialization?

**Serialization** mengubah nilai atau struktur data menjadi representasi yang bisa disimpan atau ditransmisikan. Yang dibawa adalah data sesuai aturan format, bukan alamat objek atau padding dari memori. Sebuah record dapat diserialisasi sebagai teks JSON atau langsung sebagai byte Protocol Buffers. [4][8][9]

Diagram ini menunjukkan dua langkah terpisah pada format teks: serialization menghasilkan teks berformat, lalu UTF-8 menentukan byte untuk teks tersebut.

```text
Record { id: 7, name: "Ana" }
  → serialize sebagai JSON → teks {"id":7,"name":"Ana"}
  → encode sebagai UTF-8   → byte yang disimpan atau dikirim
```

## 109. Serialization vs. Deserialization

**Deserialization** membaca representasi sesuai format dan membentuk nilai yang dapat digunakan program. Untuk file JSON, pembaca mengubah byte menjadi teks sesuai encoding, lalu melakukan **parsing**, yaitu membaca struktur sintaksnya menjadi nilai. Setelah parsing, **validasi** memeriksa aturan aplikasi: apakah `id` wajib berupa integer positif, dan apakah `name` wajib ada? JSON yang sah secara sintaks belum tentu memenuhi skema aplikasi. [4][12]

**Round-trip**, yaitu serialize lalu deserialize kembali, tidak selalu mempertahankan tipe asli. Misalnya, `JSON.stringify` pada JavaScript menulis objek `Date` yang valid sebagai string. `JSON.parse` membaca string itu kembali sebagai string; aplikasi perlu menentukan tipe yang diinginkan. [12]

## 110. JSON

**JSON** (_JavaScript Object Notation_) memiliki object, array, string, number, Boolean, dan `null`. Nama anggota object dan string memakai tanda kutip ganda. JSON yang dipertukarkan di luar ekosistem tertutup harus memakai UTF-8 menurut RFC 8259. JSON tidak memiliki tipe tanggal bawaan. [4]

```json
{
  "id": 7,
  "name": "Ana"
}
```

JSON cocok untuk data bertingkat yang ingin diperiksa dengan mudah. Hindari nama field duplikat: RFC 8259 menyarankan nama yang unik karena pembaca bisa menangani duplikat secara berbeda. [4]

## 111. XML

**XML** (_Extensible Markup Language_) menyusun data atau dokumen dengan **element** bertag, **attribute**, dan teks. Dokumen yang _well-formed_ memiliki satu element akar. Setiap element punya tag pembuka dan penutup yang cocok, atau tag kosong seperti `<name/>`. Jika element bersarang, element di dalam harus ditutup lebih dulu. Skema adalah aturan tambahan yang dapat menentukan bentuk atau tipe isi dokumen. [5]

```xml
<user id="7">
  <name>Ana</name>
</user>
```

XML umum dipakai ketika struktur dokumen atau kontrak integrasi membutuhkan element dan attribute. Karakter khusus harus ditulis sesuai sintaks; untuk menyimpan `&` sebagai bagian dari teks, gunakan `&amp;`. [5]

## 112. CSV

**CSV** (_comma-separated values_) menyimpan data tabular sebagai record berisi field yang dipisah koma. RFC 4180 mendokumentasikan format umum, termasuk header opsional. Pembaca dan pengirim tetap perlu menyepakati variasi aturan yang dipakai, misalnya karakter pemisah, encoding, dan apakah baris pertama merupakan header. CSV tidak membawa tipe kolom secara otomatis. [6]

```csv
id,name
7,Ana
8,"Sari, Putri"
```

Nama `Sari, Putri` adalah satu field karena diapit tanda kutip ganda. Tanda kutip di dalam field bertanda kutip ditulis dua kali (`""`). Field juga bisa memuat baris baru jika dikutip, sehingga `split(",")` atau membaca setiap baris sebagai record mandiri tidak cukup untuk parser CSV yang benar. [6]

## 113. YAML

**YAML** adalah bahasa serialisasi yang menggunakan bentuk seperti mapping (pasangan kunci–nilai), sequence (daftar), dan scalar (nilai tunggal). Pada sintaks blok, tingkat indentasi menandai bagian yang berada di dalam bagian lain. YAML lazim dipakai untuk konfigurasi yang dibaca dan diedit manusia. [7]

```yaml
id: 7
name: Ana
```

Kutip nilai yang harus tetap berupa teks jika bentuknya menyerupai angka atau Boolean, misalnya `code: "007"`. Aturan penafsiran scalar bergantung pada versi dan skema parser. [7]

## 114. Binary Serialization

**Binary serialization** menyusun data menjadi byte yang dapat dibaca tanpa lebih dulu mengubah seluruh payload menjadi teks. Aturan format bisa memakai kode tipe, panjang field, atau bilangan dengan panjang variabel. **CBOR**, misalnya, memakai bit pada byte awal untuk menyatakan kategori nilai dan informasi tambahan. [8]

Bedakan serialisasi biner dari menyalin `struct` mentah. Format pertukaran perlu menetapkan aturan yang bisa diikuti pembaca di platform lain, seperti urutan byte atau cara menentukan panjang. Ukurannya bisa ringkas, tetapi inspeksi manual biasanya memerlukan alat atau spesifikasi.

## 115. Protocol Buffers

**Protocol Buffers** atau **Protobuf** adalah format serialisasi biner dengan pesan yang didefinisikan dalam skema `.proto`. Field memiliki nama, tipe, dan **nomor field**. Nama membantu di kode; pada representasi biner, tag membawa nomor field serta **wire type**, yaitu petunjuk tentang bentuk nilai berikutnya. [9]

```protobuf
syntax = "proto3";

message User {
  uint32 id = 1;
  string name = 2;
}
```

Salah satu encoding valid untuk `id = 7` dan `name = "Ana"` adalah `08 07 12 03 41 6E 61`: [9]

| Byte       | Makna                                                    |
| ---------- | -------------------------------------------------------- |
| `08`       | Tag field `1` dengan wire type `0` (_varint_).           |
| `07`       | Bilangan `7`, yang muat dalam satu byte varint.          |
| `12`       | Tag field `2` dengan wire type `2` (_length-delimited_). |
| `03`       | Panjang string adalah `3` byte.                          |
| `41 6E 61` | Byte UTF-8 untuk `Ana`.                                  |

Tag dihitung sebagai `(nomor field << 3) OR wire type`. **Varint** memakai jumlah byte yang berubah mengikuti nilai yang disimpan. Jika skema berubah, pertahankan nomor field yang sudah diterbitkan dan tandai nomor field yang dihapus sebagai `reserved` agar tidak terpakai ulang. [9]

## 116. Base16, Base32 & Base64 Encoding

Encoding ini mengubah **byte arbitrer** menjadi karakter yang bisa dikirim lewat format yang mengharuskan teks. Tabel memakai alfabet standar RFC 4648 untuk byte ASCII `foo` (`66 6F 6F`), dengan padding standar bila diperlukan. [10]

| Encoding              | Bit per simbol data | Hasil untuk `foo` |
| --------------------- | ------------------- | ----------------- |
| Base16 (heksadesimal) | 4                   | `666F6F`          |
| Base32                | 5                   | `MZXW6===`        |
| Base64                | 6                   | `Zm9v`            |

Pada Base64, tiga byte penuh menjadi empat karakter, sehingga representasinya tumbuh sekitar sepertiga untuk input besar. `=` dapat menandai grup terakhir yang tidak penuh. Periksa aturan protokol: **Base64url** memiliki alfabet berbeda pada dua posisi, dan protokol juga dapat menetapkan kebijakan padding yang berbeda. Base64 tidak menyembunyikan isi; siapa pun yang tahu skemanya bisa men-decode. [10]

## 117. Encoding vs. Encryption vs. Hashing vs. Compression

Tentukan dulu tujuan transformasinya. Teknik ini bisa dipakai bersama karena masing-masing menyelesaikan masalah berbeda. [10][11]

| Teknik                | Tujuan                                                                | Cara mendapatkan kembali input                                       |
| --------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Encoding              | Mengubah representasi agar sesuai format atau media, misalnya Base64. | Decode sesuai aturan; tidak perlu kunci rahasia.                     |
| Encryption            | Menjaga kerahasiaan dengan mengubah plaintext menjadi ciphertext.     | Dekripsi dengan kunci yang sesuai.                                   |
| Cryptographic hashing | Membuat ringkasan berpanjang tetap, misalnya digest SHA-256.          | Tidak ada operasi decode untuk memulihkan input.                     |
| Compression           | Mengurangi ukuran representasi, misalnya gzip.                        | Dekompresi lossless mengembalikan data persis; kompresi lossy tidak. |

Sebagai contoh, aplikasi bisa menulis record sebagai JSON UTF-8, mengompres byte itu dengan gzip, lalu memakai Base64 jika kanal hanya menerima teks. Pembaca melakukan urutan sebaliknya: decode Base64, dekompresi, lalu baca JSON. Untuk memeriksa integritas lewat hash, bandingkan digest dengan nilai yang diperoleh dari sumber tepercaya. [4][10][11]

### Contoh Praktis: Round-Trip JSON dalam Base64

Contoh Node.js berikut membedakan struktur data, teks JSON, byte UTF-8, dan teks Base64. [4][10][12]

```javascript
const data = { id: 7, name: "Ana" }
const json = JSON.stringify(data)
const payload = Buffer.from(json, "utf8").toString("base64")

const decodedJson = Buffer.from(payload, "base64").toString("utf8")
const restored = JSON.parse(decodedJson)

console.log(restored.id, restored.name) // 7 Ana
```

## Kesalahan Umum

- **Mempercayai ekstensi atau signature sebagai bukti file valid.** Gunakan parser yang sesuai dan periksa isinya.
- **Menganggap parsing sama dengan validasi.** Sintaks valid belum menjamin nilai memenuhi skema aplikasi.
- **Memecah CSV dengan `split(",")`.** Koma di dalam field berkutip bukan pemisah kolom.
- **Menganggap Base64 melindungi rahasia atau mengecilkan data.** Base64 mengubah representasi dan biasanya menambah ukuran teks.

## Inti Materi

- Format menetapkan bagaimana byte dibaca; nama file hanya memberi petunjuk.
- Serialization mengubah struktur menjadi representasi yang bisa dipertukarkan. Deserialization membaca representasinya; validasi memeriksa aturan aplikasi.
- Pilih format menurut struktur data, kebutuhan pembaca, dan cara skema berubah.
- Encoding, enkripsi, hashing, dan kompresi dapat digabung karena tujuannya berbeda.

## Latihan Mandiri

1. Sebuah file berekstensi `.png` memiliki signature PNG yang cocok, tetapi datanya berhenti sebelum chunk `IHDR` lengkap. Apa yang dapat dan tidak dapat disimpulkan?
2. Dalam CSV `8,"Sari, Putri"`, ada berapa field? Apa masalahnya jika dibaca dengan `split(",")`?
3. JSON `{"id":"7","name":"Ana"}` berhasil di-parse. Apakah itu memenuhi skema yang mewajibkan `id` berupa integer? Jelaskan.
4. Pada pesan Protobuf di subbab 115, apa arti `03` setelah tag `12`? Mengapa nomor field yang sudah dihapus tidak boleh dipakai ulang?
5. Kamu perlu mengirim byte melalui kanal yang menerima teks saja, dan penerima juga perlu menjaga kerahasiaan isinya. Apakah Base64 cukup? Sebutkan tujuan dua teknik yang dibutuhkan.

<details>
<summary>Kunci jawaban</summary>

1. Awalnya cocok dengan signature PNG, tetapi file tidak lengkap menurut format tersebut. Ekstensi dan signature tidak membuktikan keseluruhan file valid.
2. Ada dua field: `8` dan `Sari, Putri`. `split(",")` salah memperlakukan koma dalam kutipan sebagai pemisah.
3. Tidak. JSON-nya sah, tetapi `id` adalah string karena `7` berada di dalam kutipan.
4. `03` menyatakan ada tiga byte setelahnya untuk field string. Pembaca lama bisa memberi arti lama pada nomor field yang dipakai ulang, sehingga data baru dapat disalahartikan.
5. Tidak cukup. Enkripsi menjaga kerahasiaan dengan kunci; Base64 mengubah hasilnya menjadi teks yang dapat dibawa kanal.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Character and Text Encoding|Character & Text Encoding]] — aturan penafsiran byte sebagai teks.
- [[01. Foundations/Computer Science/05. Data Representations/Data Representation in Memory|Data Representation in Memory]] — alasan layout objek di memori tidak otomatis menjadi format pertukaran.
- [[01. Foundations/Computer Science/05. Data Representations/Multimedia Data Representation|Multimedia Data Representation]] — format, codec, dan container pada media.

## Referensi

1. W3C, [Portable Network Graphics (PNG) Specification, Third Edition](https://www.w3.org/TR/png-3/) (Recommendation, 2025) — [PNG File Signature](https://www.w3.org/TR/png-3/#5PNG-file-signature), `IHDR`, dan [chunk `tEXt`](https://www.w3.org/TR/png-3/#11tEXt).
2. The Open Group, _POSIX.1-2024_, [Base Definitions: `<sys/stat.h>`](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/sys_stat.h.html), untuk ukuran, mode, dan timestamp filesystem.
3. Amazon Web Services, [What’s the Difference Between Structured and Unstructured Data?](https://aws.amazon.com/compare/the-difference-between-structured-data-and-unstructured-data/), bagian struktur, schema, dan data semi-structured.
4. Tim Bray, IETF [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259.html) (2017), §1–8: sintaks, tipe nilai, interoperabilitas, dan UTF-8.
5. W3C, [Extensible Markup Language (XML) 1.0, Fifth Edition](https://www.w3.org/TR/2008/REC-xml-20081126/) (Recommendation, 2008), §2–3: dokumen, well-formedness, element, dan attribute.
6. Y. Shafranovich, IETF [RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files](https://www.rfc-editor.org/rfc/rfc4180.html) (Informational, 2005), §2: header, delimiter, dan aturan kutipan.
7. YAML Language Development Team, [YAML 1.2.2](https://yaml.org/spec/1.2.2/) (2021), bab _Introduction_, _Indentation Spaces_, dan _Recommended Schemas_.
8. C. Bormann dan P. Hoffman, IETF [RFC 8949: Concise Binary Object Representation (CBOR)](https://www.rfc-editor.org/rfc/rfc8949.html) (2020), §3: struktur byte dan major type.
9. Protocol Buffers Documentation — [Encoding](https://protobuf.dev/programming-guides/encoding/) dan [Language Guide (proto 3)](https://protobuf.dev/programming-guides/proto3/), bagian _Field Numbers_, _Base 128 Varints_, dan _Deleting Fields_.
10. Simon Josefsson, IETF [RFC 4648: The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648.html) (2006), §4–6, §8, dan §10: alfabet, padding, dan test vector.
11. NIST CSRC Glossary — [Encryption](https://csrc.nist.gov/glossary/term/encryption) dan [Cryptographic Hash Function](https://csrc.nist.gov/glossary/term/cryptographic_hash_function); P. Deutsch, IETF [RFC 1952: GZIP File Format Specification Version 4.3](https://www.rfc-editor.org/rfc/rfc1952.html) (1996), untuk kompresi lossless.
12. Ecma International, _ECMA-262_, edisi ke-16 (2025) — [The JSON Object](https://262.ecma-international.org/16.0/index.html#sec-json-object) dan [`Date.prototype.toJSON`](https://262.ecma-international.org/16.0/index.html#sec-date.prototype.tojson); Node.js — [Buffer: Buffers and Character Encodings](https://nodejs.org/api/buffer.html#buffers-and-character-encodings).

Daftar rujukan umum: [[References & Research Sources]].
