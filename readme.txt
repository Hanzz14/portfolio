PORTFOLIO ALI HAFIDZ - PANDUAN REPO

STRUKTUR
  index.html
  readme.txt
  assets/
    feasgroup/
      video1.mp4
      video1-cover.webp   (sampul video)
    nama-proyek/
      image1.webp
      image2.webp

ATURAN NAMA
- Huruf kecil, tanpa spasi (pakai -). GitHub Pages membedakan huruf besar dan kecil.
- Folder proyek: feasgroup, pgn-lng, homedec-2026, cleancayman, gohash, nubred,
  transgianyar, maintain-minder, werkbron, milos-padel, home-access, aimosa, vidio
- File: video1.mp4, video2.mp4, image1.webp, image2.webp (jpg/png juga bisa)
- Sampul video: nama video + "-cover.webp"
- Video: MP4 H.264, lebar sekitar 1600 px, usahakan di bawah 5 MB
  (upload lewat web GitHub maksimal 25 MB per file).

MENAMBAH CASE STUDY (di index.html, cari "CASE STUDY")
1. Di dalam CASE, salin blok FEASGROUP. Ganti namanya dengan judul proyek
   persis seperti di galeri, pakai kutip jika ada spasi: 'PGN LNG':`...`
   Pisahkan antar blok dengan koma.
2. Ganti teksnya.
3. Sisipkan media di dalam <section>:
   ${csVideo('pgn-lng/video1.mp4')}
   ${csImage('pgn-lng/image1.webp','keterangan gambar')}
4. Tambahkan 3 proyek terkait di MORE.

TES LOKAL
Buka index.html di Chrome. Folder assets harus berada di sebelahnya.

UPLOAD KE GITHUB
Add file > Upload files, lalu seret index.html, readme.txt, dan folder assets sekaligus.
Settings > Pages > Deploy from a branch > main, / (root).

CATATAN
Thumbnail galeri tetap tersimpan di dalam index.html.
