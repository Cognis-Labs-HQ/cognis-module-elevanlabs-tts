# Penggunaan

Hasilkan audio ucapan dengan akun ElevenLabs yang dikonfigurasi untuk fitur Cognis yang diizinkan.

## Prasyarat

Administrator memerlukan kunci API ElevenLabs, suara yang tersedia, dan akses jaringan ke penyedia. Pratinjau pengaturan tidak menyimpannya.

## Contoh

1. Buka pengaturan ElevenLabs di Administration → Modules. Konfigurasi tetap tersedia saat modul nonaktif.
2. Masukkan kunci API ElevenLabs. Cari suara dan pilih suara bawaan, atau masukkan ID suara yang diketahui jika pencarian tidak tersedia.
3. Masukkan frasa uji singkat dan buat audio. Putar pratinjau untuk memeriksa pelafalan dan suara. Pencarian serta pratinjau memakai nilai formulir saat ini tanpa menyimpannya.
4. Simpan kunci dan suara bawaan, lalu aktifkan modul. Frasa uji tidak disimpan sebagai konfigurasi.
5. Minta pelafalan dari fitur Cognis yang mendukungnya. Suara bawaan tersimpan membuat sintesis siap; fitur tersebut tetap menentukan konten yang boleh memakai ucapan buatan.

Daftar suara dapat dibaca dengan pengaturan administrator yang tersimpan:

```sh
cognisctl modules:elevenlabs-tts:voices
```

Perintah yang berhasil mengembalikan pilihan suara penyedia tanpa mengubah suara bawaan. Untuk mengganti kunci, ubah nilainya di pengaturan lalu simpan; kunci tersembunyi yang tidak diubah tetap dipertahankan.

## Hasil yang Diharapkan

Pratinjau yang valid menghasilkan audio yang dapat diputar. Sintesis umum siap hanya setelah kunci dan suara bawaan disimpan; penyedia yang tidak ada atau dinonaktifkan tidak menggantikan rekaman unggahan.

## Pemecahan Masalah

Jika penemuan suara gagal, periksa akses penyedia serta kredensial atau masukkan ID suara yang diketahui secara manual. Bahasa tak didukung, teks terlalu panjang, dan kesalahan penyedia menolak pembuatan alih-alih menghasilkan audio rekaan.
