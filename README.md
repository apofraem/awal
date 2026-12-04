# PORTAL 35

Portfolio kelas futuristik dengan tema Black Hole 3D. Dibangun menggunakan HTML, CSS, dan JavaScript tanpa dependency build.

## Menjalankan

Buka `index.html` langsung di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8000
```

Lalu akses http://localhost:8000.

## Fitur

- Visual lubang hitam CSS 3D dengan cincin cahaya ungu-biru, orbit, jet, dan animasi melayang.
- Latar galaksi dengan bintang berkelip/bergerak.
- Tepat 35 kartu profil siswa, pencarian, serta filter minat.
- Edit profil dari ikon pada kartu; data disimpan di `localStorage` browser.
- Galeri neon siap diisi foto kelas.
- Responsive untuk ponsel, desktop, dan preferensi `reduced-motion`.

Profil bawaan memakai nama contoh “Siswa 01–35” supaya dapat diganti dengan nama dan minat kelas sebenarnya melalui tombol edit. Form edit menyimpan perubahan pada browser/perangkat yang digunakan, bukan ke server bersama. Untuk sinkronisasi seluruh kelas, perlu ditambahkan backend atau database.
