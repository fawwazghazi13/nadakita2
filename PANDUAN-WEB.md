# NadaKita Web — panduan menjalankan dan memasang

Kode di ZIP ini adalah versi web lengkap NadaKita, termasuk **akun lokal tanpa Google dan tanpa database online**, rekomendasi personal dari riwayat pencarian, serta tampilan Library satu kolom dan animasi tema. Perubahan ini **khusus web**; APK dan aplikasi laptop tidak ikut diubah.

## Isi folder

- `index.html` — tampilan aplikasi, pemutar, dan formulir akun lokal.
- `style.css` — dasar tema, glassmorphism, serta tampilan HP dan desktop.
- `ui-refresh.css` — penyegaran tampilan Library dan animasi tema, dimuat setelah `style.css`.
- `app.js` — YouTube, Audius, rekomendasi personal, playlist, offline, Media Session, dan akun lokal.
- `manifest.json` — konfigurasi PWA.
- `service-worker.js` — cache aplikasi agar shell web tetap bisa dibuka offline.
- `icons/` — logo, ikon, dan artwork.
- `SEMUA-KODE.md` — seluruh kode utama per file.

## Menjalankan di komputer

1. Ekstrak ZIP.
2. Buka terminal/Command Prompt di folder yang berisi `index.html`.
3. Jalankan:

   ```bash
   python -m http.server 8080
   ```

4. Buka **http://localhost:8080** di Chrome atau Edge.

Gunakan `localhost`, bukan alamat IP seperti `127.0.0.1`, saat mencoba YouTube secara lokal. Jangan hanya membuka `index.html` dengan klik dua kali karena service worker dan sebagian fitur browser membutuhkan server HTTP.

## Memasang ke Vercel

1. Buat repository GitHub dan unggah **isi folder ini langsung di root repository**:
   `index.html`, `style.css`, `ui-refresh.css`, `app.js`, `manifest.json`, `service-worker.js`, dan `icons/`.
2. Di Vercel, pilih **Add New → Project**, lalu impor repository tersebut.
3. Gunakan pengaturan:
   - **Framework Preset:** `Other`
   - **Build Command:** kosong
   - **Output Directory:** kosong
   - **Root Directory:** kosong jika file berada di root repository.
4. Klik **Deploy**.
5. Buka domain HTTPS yang diberikan Vercel.

Jika seluruh folder `nadakita` ikut terunggah sebagai subfolder, isi **Root Directory** dengan `nadakita`, atau pindahkan isinya ke root repository. Website yang sudah online **tidak berubah otomatis** sampai isi ZIP terbaru di-deploy ulang.

## Penyegaran Library dan tema

- Buka **Library**: lagu favorit, playlist, musik offline, dan riwayat putar tampil **satu lagu per baris** pada HP maupun laptop; judul lebih lega dan tombol hati/tambah playlist tetap tersedia.
- Gunakan tombol **matahari/bulan** di kanan atas untuk berpindah mode gelap–terang. Peralihan tema dianimasikan jika browser mendukungnya, mengikuti pengaturan *kurangi animasi* di perangkat, dan pilihan tema tersimpan di browser.
- Tombol **Favorit / Playlist / Offline / Riwayat** di bagian atas Library membawa kamu langsung ke bagian yang dipilih.
- Mengubah tema atau tampilan Library tidak menghapus akun, playlist, favorit, maupun musik offline.
- Jika font dari internet tidak tersedia, aplikasi tetap memakai font bawaan perangkat.

## Rekomendasi dari riwayat pencarian

1. Buka **Search**, lalu cari judul lagu atau nama artis.
2. Setelah pencarian berhasil, kata kuncinya disimpan di browser sebagai **Pencarian terakhir**.
3. Buka **Home**. Rekomendasi memakai maksimal dua kata kunci terbaru dan diberi label **“Berdasarkan pencarianmu”**.
4. Pada mode Audius maupun YouTube, rekomendasi mengikuti kata kunci tersebut. Jika hasil dari kata kunci kurang, aplikasi menambah rekomendasi umum agar daftar tidak terlalu pendek.
5. Tombol rekomendasi personal berada di halaman **Search**:
   - Hidup: rekomendasi Home mengikuti riwayat pencarian.
   - Mati: Home kembali ke rekomendasi umum.
   - **Hapus**: hanya menghapus riwayat kata pencarian, bukan akun, playlist, lagu favorit, riwayat putar, atau musik offline.

Riwayat pencarian disimpan lokal di browser, maksimal 12 kata kunci. Data ini tidak dikirim ke database aplikasi dan tidak tersinkron ke perangkat atau browser lain. Menghapus data situs/browser juga menghapusnya.

## Syarat akun lokal di web

- Gunakan **HTTPS** atau `localhost`. Password hashing memakai Web Crypto, yang tidak tersedia pada semua origin HTTP biasa.
- Akun dibuat dan disimpan per-browser/perangkat. Tidak ada sinkronisasi dengan APK, aplikasi laptop, atau browser lain.
- Menghapus data situs/browser juga menghapus akun lokal.
- Jika lupa password, pilih **Lupa password?**, hapus akun lokal, lalu daftar ulang. Playlist dan musik offline tetap ada.
- Jangan menjalankan dua versi aplikasi dari origin berbeda jika ingin memakai data lokal yang sama; penyimpanan browser mengikuti domain dan port.

## Catatan API key

`app.js` memuat konfigurasi API key YouTube yang dipakai aplikasi ini. Jangan membagikan source secara publik tanpa memeriksa dan membatasi key tersebut di Google Cloud, misalnya dengan HTTP referrer untuk domain hostingmu. Jangan menempelkan key di chat atau dokumentasi publik.

## Pemutar dan offline

- YouTube memakai IFrame Player resmi dan player tetap terlihat. Audio tidak diekstrak.
- Audius/Musik Bebas memakai elemen audio dan Media Session.
- Playlist offline harus diunduh terlebih dahulu saat online. Setelah itu, shell PWA dan lagu yang tersimpan dapat dipakai tanpa jaringan sesuai izin unduh dari penyedia lagu.
