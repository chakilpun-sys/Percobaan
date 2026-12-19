# Kantor AI 3D di Studio Agen

Folder ini adalah hasil build (`dist/`) dari **kantor-ai-template** milik Maliki. Salinan ini dibagikan dengan Lisensi Nonkomersial Template Maliki (lihat `LICENSE`, termasuk pemberitahuan MIT three.js & React),
github.com/malikisaputra-source/kantor-ai-template, commit `448b339` ("Skill: perbaiki URL clone").

Perubahan untuk Studio Agen (tidak mengubah repo aslinya):
1. `src/config.ts`: semua isi kantor (`KANTOR`, `GAYA`, `RUANGAN`, `AGEN`, `JADWAL`, `JAM_KANTOR`, `LAPORAN`, `BABAK`,
   `TAMPIL_PEMILIH_GAYA`) bisa ditimpa saat halaman dibuka lewat `window.__KANTOR__`. Kalau tidak ada, isinya tetap contoh bawaan.
2. `index.html`: memuat `./tim.js` (dibuat Studio Agen per kantor) sebelum aplikasi.
3. `vite.config.ts`: `base: './'` supaya bisa dilayani di `/kantor/<id>/`.
4. `gaya.json`: daftar 17 gaya dari `src/gaya/daftar.ts` (id, nama, jenis, keterangan, latar) untuk pemilih di Studio Agen.
5. **Kantor dua lantai** (opsional, maks 10 agen), diporting dari `kantor-umkm` commit `9c728cd` ("Roti Senja: kantor 2 lantai
   dengan 10 agent") ke OfficeScene 17 gaya. Seluruh perubahan ada di `patch-4-lantai2.diff` (berlaku di atas perubahan 1–3):
   - `window.__KANTOR__.lantai = [{ no: 1, label: "…" }, { no: 2, label: "…" }]`; item `ruangan` dan `agen` boleh berisi
     `lantai: 1 | 2` (kosong = 1). Tanpa lantai no 2 semuanya persis seperti satu lantai (scene, kamera, label tidak berubah).
   - Lantai 2 dibangun dengan bangunan yang sama (bahan & bentuk dari gaya aktif) di grup tersendiri, naik 3,2 m dan mundur
     6,5 m (tepat di atas dinding belakang lantai 1): pelat, pagar kaca depan & kanan, pintu di dinding kiri, tangga di luar
     dinding kiri, badan gedung di bawahnya, Mission Board/rak/bar kopi/sofa sendiri. Batas ruangan di dua lantai berupa garis
     kayu di lantai (bukan sekat). Meja, aktor, label, gelembung, tanda "!" dan shot dekat sutradara memakai posisi lantainya.
   - Kamera mundur (×1,7, atau secukupnya untuk gaya ber-`lebar`) dan menyorot kedua lantai; papan nama "Lantai N · label"
     (HTML) di pojok kiri depan tiap lantai; layar pendek (tinggi ≤ 640 px) menampilkan nama agen saja.
   - Dunia gaya paduan: benda yang seluruhnya di belakang dinding belakang dimundurkan 6,5 m; hiasan di atas dinding belakang
     (papan nama toko, spanduk pecel lele) ikut naik ke atas lantai 2. Penyesuaian khusus: `gedung30` (lantai 2 = lantai 14
     gedung, tepat di atas kantor, dibuka depan), `menara` (badan gedung lantai 2 sampai tanah kisi), `pulau` & `taman`
     (tanah diperbesar ke belakang; pergola taman diganti lantai 2), `pecellele` (tiang tenda belakang dipanjangkan),
     `hologram` (partikel data juga dari layar lantai 2). Gaya bisa mengatur lantai 2 lewat `Dunia.lantai2` dan `KonteksDunia.lantai`.
6. `index.html`: font Google dimuat tanpa memblokir (`media="print" onload="this.media='all'"`); `./tim.js` tetap dimuat
   sebelum aplikasi (skrip modul berjalan setelah skrip biasa).

Build ulang: `git clone` kantor-ai-template, `git checkout 448b339`, terapkan perubahan 1–3 dan `git apply patch-4-lantai2.diff`
(perubahan 5–6), lalu `npm install && npm run build`. Salin `dist/index.html` dan `dist/assets/*` ke sini (hapus berkas
`assets/` lama yang tidak dirujuk lagi); `gaya.json`, `pratinjau/`, `LICENSE`, dan berkas ini tetap. Uji: `npm test`, lalu buka
`index.html?gaya=<id>&jam=16.00&rekam=1` (rekam=1: frame tetap, shot lebar) dengan `tim.js` contoh.
Gaya dipilih lewat `?gaya=<id>` (menang atas pilihan terakhir yang diingat browser); jam tetap lewat `?jam=HH.MM`.
