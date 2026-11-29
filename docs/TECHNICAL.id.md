# Referensi Teknis

ElevenLabs Speech menyediakan konfigurasi administrator dan kemampuan sintesis server yang dapat dibatalkan. Audio dibuat oleh ElevenLabs; otorisasi konten tetap menjadi tanggung jawab pemanggil.

## Antarmuka

Modul aktif menyediakan `elevenlabs-tts:synthesis` melalui ctx. `synthesize({text, language?, voiceId?, phonemes?}, signal?)` menghasilkan `{mediaType, data}`; `configured` memerlukan kunci dan suara bawaan tersimpan, sedangkan `revision` berubah saat konfigurasi disimpan. Ketiadaan sintesis opsional tidak boleh menghalangi rekaman.

Seluruh aksi HTTP konfigurasi di `/api/v1/modules/elevenlabs-tts/config` hanya untuk administrator:

- `GET` membaca pengaturan dengan rahasia tersembunyi; `PUT` menyimpan nilai gabungan; `DELETE` menghapusnya.
- `POST /voices` mencari suara memakai kunci kiriman atau tersimpan, termasuk paginasi.
- `POST /test` menerima nilai formulir saat ini dan mengembalikan audio dengan header no-store.

Masukan tidak valid menghasilkan `400`, JSON terlalu besar `413`, dan kegagalan penyedia/konfigurasi `502` dengan galat aman. Titik masuk saat nonaktif hanya membuka konfigurasi, bukan kemampuan sintesis.

### Sintaks perintah terpasang

```text
cognisctl modules:elevenlabs-tts:voices
```

## Konfigurasi

`apiKey` adalah sandi tersembunyi dan `voiceId` adalah suara bawaan wajib. Keduanya harus tersedia setelah nilai rahasia yang tidak berubah digabungkan. ID suara menerima 1–128 huruf, angka, garis bawah, atau tanda hubung. `testText` opsional hanya untuk pratinjau: tidak disimpan dan pembacaan mengembalikan frasa kosong.

`module_elevenlabs_tts_config` menyimpan kunci operasional, suara, dan revisi melalui `db:executor`. Nonaktif dan mulai ulang mempertahankannya; pencopotan dengan `deleteContent` menghapusnya. Badan konfigurasi dibatasi 16 KiB. Pencarian dan pratinjau tidak menyimpan formulir.

## Perilaku

Masukan memerlukan teks tidak kosong dengan maksimal 5.000 karakter Unicode. Tanpa `voiceId`, suara bawaan tersimpan dipakai. Kode bahasa yang didukung memilih `eleven_flash_v2_5`; tanpa bahasa memakai `eleven_multilingual_v2`. `phonemes` bahasa Inggris menerima maksimal 1.000 karakter IPA dan memilih `eleven_turbo_v2` dengan SSML yang di-escape. Bahasa tidak didukung ditolak sebelum dikirim.

Permintaan memakai origin HTTPS ElevenLabs tetap, menolak pengalihan, dan memiliki tenggat 60 detik. MP3 dibatasi 64 MiB. AbortController sesuai umur penyedia membatalkan operasi saat penghentian. Setiap aksi menjalankan alur validasi/eksekusi milik modul; konfigurasi nonaktif tidak mendaftarkan sintesis.

Panduan administrator mencakup kunci, pemilihan suara, pencarian, pembuatan uji, dan pemutaran opsional. Nilai formulir dipakai tanpa penyimpanan otomatis.

## Keamanan

Menyembunyikan saat membaca bukan enkripsi penyimpanan: kunci API tetap berada di basis data konfigurasi. Lindungi akses basis data dan cadangannya. Pemanggil mengotorisasi konten sebelum sintesis; kemampuan ini tidak menentukan kebijakan visibilitas Study. Log tidak memuat kunci, teks, atau audio. Modul tidak mempertahankan teks pengguna atau frasa pratinjau.

## Referensi

- [manifest.json](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/manifest.json)
- [bootstrap.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/bootstrap.js)
- [Cognis](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/modules/external/TECHNICAL.en.md)

- [api/service.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/service.js)
- [api/config.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/config.js)
- [api/transport.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/transport.js)
- [api/routes/config/index.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/routes/config/index.js)

- [Standar modul dan dokumentasi host](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/standard/TECHNICAL.id.md)
