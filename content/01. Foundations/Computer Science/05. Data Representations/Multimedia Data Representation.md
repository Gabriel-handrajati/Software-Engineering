---
title: Multimedia Data Representation
tags:
  - computer-science
  - data-representation
  - multimedia
---

## Gambaran Umum

Gambar raster menyimpan nilai pada kisi piksel, audio digital menyimpan sampel amplitudo, dan video mengaitkan gambar dengan waktu tampil. Struktur dasarnya menentukan ukuran data mentah. Setelah data dikompresi dan dikemas dalam file, ukuran akhirnya juga bergantung pada codec, pengaturan kompresi, dan isi media. [1][3][7][8]

Perbedaan ini penting saat memilih format aset, memperkirakan ukuran unggahan, atau memeriksa mengapa suatu file video tidak bisa diputar.

## Tujuan Belajar

- Menjelaskan piksel, resolusi, RGB/RGBA, dan perbedaan raster dengan vektor.
- Membedakan sample rate, bit depth, channel, dan bitrate audio.
- Menghitung ukuran gambar mentah, laju PCM, serta perkiraan ukuran video terkompresi.
- Membedakan format file, codec, dan container saat memilih atau memeriksa media.

## Prasyarat

Pahami bit, byte, satuan ukuran, dan digitasi analog dari [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]]. Notasi warna seperti `#FF8000` memakai heksadesimal yang dijelaskan di [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]].

## 75. Digital Image Representation

Gambar digital dapat direpresentasikan sebagai **raster**, yaitu kisi nilai piksel, atau sebagai **vektor**, yaitu deskripsi bentuk yang digambar saat ditampilkan. Untuk membaca gambar raster, program perlu mengetahui dimensi kisi dan cara menafsirkan nilai tiap piksel, misalnya sebagai warna RGB atau indeks ke palet warna. PNG, misalnya, menyimpan informasi itu dalam header gambar. [1][2]

## 76. Pixels & Resolution

**Pixel** adalah satu posisi pada kisi gambar raster. **Resolusi** di sini berarti lebar × tinggi dalam piksel. Gambar `1920 × 1080` berisi `2.073.600` piksel; angka ini tidak menyatakan lebar fisik gambar dalam cm. [1]

Jika setiap piksel disimpan sebagai RGB 8-bit per kanal, diperlukan 3 byte per piksel. Maka ukuran **data piksel mentah** adalah `1920 × 1080 × 3 = 6.220.800 B` (sekitar `6,22 MB`). Hitungan ini mengasumsikan piksel tersusun rapat dan tidak memasukkan padding baris, header, metadata, atau kompresi.

## 77. RGB & RGBA Color Models

**RGB** merepresentasikan warna dengan tiga kanal, yaitu red, green, dan blue. Dalam RGB 8-bit per kanal, tiap nilai berada di rentang `0–255`. Contoh `(255, 128, 0)` bisa ditulis `#FF8000`: `FF` untuk red, `80` untuk green, dan `00` untuk blue. Cara angka RGB diterjemahkan menjadi warna tampilan juga bergantung pada ruang warna, misalnya sRGB. [1]

**RGBA** menambahkan kanal alpha. Piksel `(255, 128, 0, 0)` dan `(255, 128, 0, 255)` memiliki komponen RGB yang sama; yang pertama transparan dan yang kedua opak dalam representasi alpha 8-bit seperti PNG. [1]

## 78. Color Depth & Alpha Channel

Periksa satuan saat membaca **color depth**: `8-bit per kanal` tidak sama dengan `8-bit per piksel`. Pada RGB 8-bit per kanal ada `24` bit per piksel; pada RGBA dengan alpha 8-bit ada `32` bit per piksel, tetapi hanya `24` bit di antaranya menyimpan warna RGB. Pada gambar yang memakai palet, `8` bit per piksel dapat menyimpan indeks ke paling banyak `256` entri warna. [1]

**Alpha** menyatakan tingkat keopakan saat piksel digabung dengan latar. Pada skala 8-bit, alpha `0` berarti transparan penuh, `255` opak penuh, dan `128` kira-kira separuh opak. Alpha bukan kanal warna keempat. [1]

## 79. Raster vs. Vector Graphics

Tabel ini membandingkan data yang disimpan serta akibatnya saat gambar diperbesar. [1][2]

| Aspek             | Raster                                            | Vektor                                           |
| ----------------- | ------------------------------------------------- | ------------------------------------------------ |
| Yang disimpan     | Kisi piksel, misalnya nilai RGB                   | Bentuk, koordinat, garis, dan aturan tampilan    |
| Saat diperbesar   | Piksel baru harus diperkirakan dari piksel sumber | Bentuk dapat digambar ulang pada resolusi target |
| Contoh penggunaan | Foto dan tangkapan layar                          | Logo, ikon, dan diagram                          |

Format bisa menggabungkan keduanya: SVG mendukung gambar raster yang disisipkan. Bagian raster itu tetap memiliki resolusi sumber yang terbatas. [2]

## 80. Image Formats (BMP, PNG, JPEG, SVG)

**Lossless** berarti nilai data yang dikompresi dapat direkonstruksi persis. **Lossy** mengurangi data yang dipertahankan untuk membuat representasi lebih ringkas; hasil decoding bisa berbeda dari sumber. Perbandingan berikut membahas penggunaan umum tiap format. [1][2][4]

| Format | Representasi umum                                                          | Cocok untuk dan batasannya                                                         |
| ------ | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| BMP    | Raster; sering tidak dikompresi, tetapi beberapa varian mendukung kompresi | Pertukaran bitmap di lingkungan yang membutuhkannya; file mentah bisa besar.       |
| PNG    | Raster dengan kompresi lossless; mendukung alpha                           | Tangkapan layar, grafis dengan tepian tajam, dan aset transparan.                  |
| JPEG   | Raster; JPEG yang umum dipakai untuk foto memakai kompresi lossy           | Foto; menyimpan ulang setelah editing dengan kompresi lossy bisa menambah artefak. |
| SVG    | Deskripsi grafis vektor berbasis XML, dapat berisi aset raster             | Ikon dan diagram yang perlu ditampilkan pada berbagai resolusi.                    |

## 81. Digital Audio Representation

Audio digital dapat menyimpan deretan nilai amplitudo sinyal. **PCM** (_pulse-code modulation_) menyimpan hasil kuantisasi setiap sampel secara langsung. Untuk stereo, pada setiap waktu sampling ada satu nilai untuk kanal kiri dan satu nilai untuk kanal kanan. Data PCM dapat disimpan tanpa kompresi atau dikodekan lagi dengan codec lossless atau lossy. [3][5][6]

## 82. Sampling & Quantization

Diagram berikut memisahkan pemilihan **waktu pengukuran** dari pemilihan **nilai yang bisa disimpan**. [3]

```text
Sinyal analog → sampling → nilai pada waktu tertentu
               → quantization → nilai pada tingkat yang tersedia
               → encoding PCM → pola bit untuk setiap sampel
```

**Sampling** mengambil nilai sinyal pada interval tertentu. **Quantization** membulatkan nilai itu ke salah satu tingkat amplitudo. Misalnya, jika tingkat berjarak `0,1 V`, sampel `0,74 V` dibulatkan menjadi `0,7 V` dengan aturan tingkat terdekat. Selisihnya adalah galat kuantisasi.

## 83. Sampling Rate

**Sample rate** adalah jumlah sampel per detik **per kanal**, diukur dalam hertz (`Hz`). Laju `48 kHz` berarti `48.000` sampel per detik per kanal, atau satu waktu pengukuran sekitar setiap `20,83 µs`. [3][5]

Untuk sinyal yang dibatasi frekuensinya, teorema sampling menjelaskan bahwa laju sampling harus lebih besar dari dua kali frekuensi tertinggi yang ingin direkonstruksi. Pada `48 kHz`, batas Nyquist-nya `24 kHz`. Komponen di atas batas dapat terlihat sebagai frekuensi lain (_aliasing_), sehingga sistem biasanya menyaring sinyal analog sebelum sampling. [3]

## 84. Audio Bit Depth

**Bit depth** PCM adalah jumlah bit yang digunakan untuk mewakili satu sampel pada satu kanal. PCM integer 16-bit mempunyai `2^16 = 65.536` kode yang mungkin. Dengan rentang amplitudo yang sama dan kuantisasi seragam, lebih banyak bit membuat jarak antar tingkat lebih kecil sehingga galat kuantisasi bisa berkurang. Ini berbeda dari sample rate, yang mengatur jarak antar waktu pengukuran. [3][5]

## 85. Audio Channels & Bitrate

**Channel** adalah jalur audio tersendiri, misalnya mono memiliki satu kanal dan stereo dua. **Bitrate** adalah jumlah bit data per detik. Untuk PCM yang disimpan rapat tanpa padding tambahan, gunakan: [5]

```text
Bitrate PCM (bit/s) = sample rate × bit per sampel per kanal × jumlah kanal
```

PCM stereo `48 kHz`, `16-bit` menghasilkan `48.000 × 16 × 2 = 1.536.000 bit/s` (`1,536 Mbit/s`). Selama satu menit, data audionya berukuran `1.536.000 × 60 ÷ 8 = 11.520.000 B` (`11,52 MB`), belum termasuk header. Rumus ini tidak menentukan bitrate file MP3 atau FLAC setelah kompresi. [5][6]

## 86. Audio Formats (WAV, MP3, FLAC)

| Format   | Apa yang disimpan                                               | Pertimbangan                                                                       |
| -------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| WAV/WAVE | Container audio berbasis RIFF, sering berisi PCM tanpa kompresi | Cocok untuk pertukaran audio PCM; ekstensi `.wav` tidak menjamin isinya PCM.       |
| MP3      | Codec MPEG Audio Layer III dengan kompresi lossy                | File umumnya lebih kecil daripada PCM; sampel sumber tidak bisa dipulihkan persis. |
| FLAC     | Codec lossless, juga punya format aliran native                 | Sampel PCM dapat dipulihkan persis; ukuran hasil bergantung pada isi audio.        |

**Codec** menetapkan cara data di-encode dan di-decode. **Container** menetapkan cara data hasil encoding beserta informasi pendukung dikemas. WAV berisi PCM bisa mempertahankan sampel tanpa kompresi, sedangkan FLAC mempertahankannya dengan kompresi lossless. [5][6]

## 87. Digital Video Representation

Video digital mengaitkan gambar dengan waktu. Setelah decoding, pemutar dapat menampilkan urutan **frame** (gambar pada suatu waktu) sesuai timing, sekaligus menyinkronkannya dengan audio jika tersedia. Di file terkompresi, frame tidak harus disimpan sebagai gambar lengkap yang berdiri sendiri. Codec dapat menyimpan informasi perubahan atau prediksi dengan memanfaatkan frame lain. [7][8]

## 88. Frames & Frame Rate (FPS)

**Frame rate** menyatakan jumlah frame per detik (**FPS**, _frames per second_). Pada **constant frame rate**, interval tiap frame tetap; misalnya `30 fps` berarti sekitar `33,33 ms` per frame. Pada **variable frame rate**, interval dapat berubah; pemutar mengikuti informasi waktu, dan FPS rata-rata tidak menjelaskan setiap interval. [7]

FPS berbeda dari resolusi. Video `1920 × 1080` pada `30 fps` dan `60 fps` punya jumlah piksel per frame yang sama, tetapi contoh kedua menampilkan dua kali lebih banyak frame per detik.

## 89. Video Resolution & Bitrate

Untuk memperkirakan **data mentah** dari frame RGB yang rapat, kalikan lebar × tinggi × bit per piksel × FPS. Misalnya, `1920 × 1080 × 24 × 30 = 1.492.992.000 bit/s`, sekitar `1,49 Gbit/s`. Ini model RGB tanpa kompresi atau audio, bukan bitrate yang secara otomatis dipakai file video. [1][7][8]

Untuk memperkirakan ukuran **file terkompresi**, gunakan bitrate rata-rata semua jalurnya. Misalnya, video `5 Mbit/s` dan audio `128 kbit/s` selama `60 s` menghasilkan:

```text
(5.000.000 + 128.000) bit/s × 60 s ÷ 8 = 38.460.000 B ≈ 38,46 MB
```

Ukuran file sebenarnya bisa berbeda karena overhead container dan metadata. Pada bitrate variabel, laju berubah sepanjang video; gunakan rata-ratanya untuk perhitungan. Resolusi dan FPS saja tidak menentukan bitrate, dan bitrate yang sama tidak menjamin kualitas yang sama pada codec atau konten berbeda. [7][8]

## 90. Video Codecs vs. Container Formats

| Lapisan   | Tugas                                                                     | Contoh         |
| --------- | ------------------------------------------------------------------------- | -------------- |
| Codec     | Menetapkan representasi terkompresi dan cara mendekodenya                 | H.264/AVC, AV1 |
| Container | Mengemas jalur video, audio, subtitle jika ada, serta timing dan metadata | MP4, WebM      |

Satu file `.mp4` bisa berisi video H.264 dan audio AAC; nama MP4 saja tidak membuktikan codec apa yang dipakai. Agar bisa memutar file, aplikasi perlu mendukung container **dan** codec di dalamnya. Mengemas ulang stream ke container lain tanpa mengodekannya ulang disebut **remuxing**; bisa dilakukan jika container tujuan mendukung stream tersebut. [7][8][9]

### Contoh Praktis: Periksa Isi File Video

Jika FFmpeg sudah tersedia, `ffprobe` bisa membaca metadata tanpa mengubah file. Ganti `video.mp4` dengan file yang ingin diperiksa. [9]

```bash
ffprobe -v error -show_entries "stream=codec_type,codec_name,width,height,avg_frame_rate,bit_rate:format=format_name,duration,size,bit_rate" -of json video.mp4
```

Baca `format_name` untuk format container yang terdeteksi dan `streams[].codec_name` untuk codec masing-masing jalur. `avg_frame_rate` adalah laju rata-rata dalam pecahan; `30000/1001` sekitar `29,97 fps`. Jika bitrate per jalur tidak dilaporkan, `size × 8 ÷ duration` memberi bitrate rata-rata **seluruh file**, bukan bitrate video saja. [9]

## Kesalahan Umum

- **Menganggap 32-bit RGBA memiliki 32 bit warna.** Dalam RGBA 8-bit per kanal, delapan bit dipakai untuk alpha.
- **Menyamakan sample rate dan bit depth.** Sample rate mengatur kapan sampel diambil; bit depth mengatur pilihan nilainya.
- **Menghitung ukuran file terkompresi dari piksel atau sampel mentah.** Gunakan bitrate rata-rata untuk estimasi media terkompresi jika tersedia.
- **Menebak codec dari ekstensi.** Periksa stream di dalam container.

## Inti Materi

- Gambar raster menyimpan piksel; vektor menyimpan bentuk. Jumlah piksel, bit per piksel, dan kompresi adalah hal yang berbeda.
- Sample rate, bit depth, dan jumlah kanal bersama-sama menentukan bitrate PCM mentah.
- Resolusi dan FPS mengukur isi video, sedangkan bitrate mengukur laju datanya.
- Codec menentukan cara membaca stream; container menentukan cara jalur media dan timing dikemas.

## Latihan Mandiri

1. Berapa byte data piksel mentah pada gambar `800 × 600` dengan RGBA 8-bit per kanal yang tersusun rapat? Berapa byte jika alpha tidak disimpan?
2. Kamu akan menyimpan logo transparan yang perlu diperbesar untuk berbagai ukuran. Kapan SVG lebih cocok, dan kapan PNG bisa menjadi pilihan?
3. Hitung bitrate dan ukuran 10 detik PCM mono `44,1 kHz`, `16-bit`, tanpa header.
4. Video berdurasi 2 menit mempunyai bitrate video rata-rata `3 Mbit/s` dan audio `192 kbit/s`. Berapa perkiraan ukuran datanya dalam MB sebelum overhead container?
5. Pemutar mengenali satu file `.mp4`, tetapi tidak dapat menampilkan videonya. Mengapa mengetahui ekstensi file belum cukup untuk mendiagnosis masalah?

<details>
<summary>Kunci jawaban</summary>

1. RGBA: `800 × 600 × 4 = 1.920.000 B`. RGB: `800 × 600 × 3 = 1.440.000 B`.
2. SVG cocok jika logo dibangun dari bentuk vektor yang dapat digambar ulang. PNG cocok jika perlu mengirim versi raster transparan pada resolusi tertentu.
3. `44.100 × 16 × 1 = 705.600 bit/s`. Dalam `10 s` ukurannya `705.600 × 10 ÷ 8 = 882.000 B`.
4. `(3.000.000 + 192.000) × 120 ÷ 8 = 47.880.000 B`, yaitu `47,88 MB`.
5. MP4 hanya memberi petunjuk tentang container. Periksa codec dan profil stream video, lalu periksa apakah pemutar mendukungnya.

</details>

## Topik Terkait

- [[01. Foundations/Computer Science/05. Data Representations/index|Data Representations]] — daftar materi dalam bab ini.
- [[01. Foundations/Computer Science/05. Data Representations/Data and Information Fundamentals|Data & Information Fundamentals]] — satuan ukuran, analog vs. digital, dan dasar sampling.
- [[01. Foundations/Computer Science/05. Data Representations/Number Systems|Number Systems]] — notasi heksadesimal untuk membaca nilai warna dan byte.

## Referensi

1. W3C, [Portable Network Graphics (PNG) Specification, Third Edition](https://www.w3.org/TR/png-3/) (Recommendation, 2025), bagian _Concepts_ dan _IHDR_: dimensi, bit depth, tipe warna, alpha, serta kompresi lossless.
2. W3C, [Scalable Vector Graphics (SVG) 2](https://www.w3.org/TR/SVG2/) (Candidate Recommendation Snapshot, 2026), abstrak dan bagian _Embedded Content_: grafis vektor serta gambar raster yang disisipkan.
3. MIT OpenCourseWare, 6.003 _Signals and Systems_ (Fall 2011) — [Lecture 22: Sampling and Quantization](https://ocw.mit.edu/courses/6-003-signals-and-systems-fall-2011/resources/mit6_003f11_lec22/), untuk sampling, aliasing, dan kuantisasi amplitudo.
4. Microsoft Learn, Win32 — [Bitmap Storage](https://learn.microsoft.com/en-us/windows/win32/gdi/bitmap-storage); ITU-T [Recommendation T.81: Digital Compression and Coding of Continuous-Tone Still Images](https://www.itu.int/rec/T-REC-T.81/en) (1992).
5. Microsoft Learn, Win32 — [WAVEFORMATEX structure](https://learn.microsoft.com/en-us/windows/win32/api/mmreg/ns-mmreg-waveformatex), `nSamplesPerSec`, `nChannels`, `wBitsPerSample`, dan `nAvgBytesPerSec`; Library of Congress — [WAVE Audio File Format](https://www.loc.gov/preservation/digital/formats/fdd/fdd000001.shtml).
6. Library of Congress — [MP3 (MPEG Layer III Audio Encoding)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000012.shtml); IETF [RFC 9639: Free Lossless Audio Codec (FLAC)](https://www.rfc-editor.org/rfc/rfc9639.html) (2024).
7. W3C, [WebCodecs](https://www.w3.org/TR/webcodecs/) (Working Draft), bagian _VideoFrame_; ISO/IEC [14496-14:2020 — MP4 file format](https://www.iso.org/standard/79110.html); The WebM Project — [WebM Container Guidelines](https://www.webmproject.org/docs/container/).
8. ITU-T [Recommendation H.264: Advanced Video Coding for Generic Audiovisual Services](https://www.itu.int/rec/T-REC-H.264/en); Alliance for Open Media — [AV1 Bitstream & Decoding Process Specification](https://aomediacodec.github.io/av1-spec/).
9. FFmpeg Project — [ffprobe Documentation](https://ffmpeg.org/ffprobe.html), bagian _Main options_ dan _JSON_; [FFmpeg Documentation: Streamcopy](https://ffmpeg.org/ffmpeg.html#Streamcopy), untuk pengemasan ulang tanpa encoding ulang.

Daftar rujukan umum: [[References & Research Sources]].
