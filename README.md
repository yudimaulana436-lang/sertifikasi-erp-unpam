# CBT Ujian Online – versi HTML (tanpa server)

File: `index.html` (portal Dosen `#dosen` + portal Mahasiswa `#mahasiswa`).

## Alur
1. **Dosen** buka `index.html#dosen` → buat akun (email + password).
2. **Ujian & Soal**: buat ujian, isi *Mata Kuliah*, nilai minimal (default 75%), nama instansi, dan centang **Ujian pelatihan ERP** bila perlu. Soal bisa diketik atau **diunggah dari Excel/CSV** (tombol *Template Excel* menyediakan format; tipe: pg / teori / problem / kasus).
3. **Peserta Terdaftar**: unggah Excel/CSV (kolom `NIM, Nama, Mata Kuliah, Kelas, Email`) atau tambah manual. Kelas yang diterima: **Reguler A, Reguler B, Reguler C, CS, CK** (penulisan "A" atau "Reguler A" sama-sama diterima). **Hanya NIM + nama + mata kuliah + kelas yang cocok yang dapat masuk ujian.**
4. **Publikasi**: unduh `ujian-data.js`; taruh bersama `index.html` dalam satu folder di hosting statis (mis. app.netlify.com/drop). Bagikan `…/index.html#mahasiswa`.
5. Aktivasi email sekali (FormSubmit akan mengirim email konfirmasi ke email dosen saat hasil pertama masuk).
6. **Hasil & Sertifikat**: tempel "kode_hasil" dari email → PG dinilai otomatis, esai dinilai manual → **Unduh Excel** (satu ujian / semua mata kuliah) → **Cetak sertifikat** (A4, simpan sebagai PDF).

## Login mahasiswa
Mahasiswa memilih **Mata Kuliah** dan **Kelas**, lalu mengisi NIM, nama, dan email (wajib). Sistem memeriksa kecocokan dengan daftar peserta; kelas dan mata kuliah dicantumkan di hasil, Excel, dan sertifikat.

## Aturan pelanggaran
Dihitung 1 pelanggaran: pindah tab/aplikasi, Home/kunci layar, keluar layar penuh, kehilangan fokus, memuat ulang halaman, **membuka ujian di tab/jendela lain**, **layar dibagi (split-screen/jendela mengecil)**.
Toleransi 3x → **pelanggaran ke-4 = ujian dianggap selesai**, jawaban otomatis dikirim.

## Aturan nilai & sertifikat
| Nilai (dari total poin) | Ujian ERP | Mata kuliah lain |
|---|---|---|
| ≥ nilai minimal (75%) | Sertifikat Kompetensi Dasar | Sertifikat Kompetensi Dasar |
| < nilai minimal | Sertifikat Peserta Pelatihan | Hanya pengumpulan nilai (tanpa sertifikat) |

Sertifikat menunggu sampai semua esai dinilai.

## Batasan (tanpa server)
- Tidak ada pemantauan langsung; pelanggaran terlihat setelah hasil masuk.
- Data dosen tersimpan di browser dosen → unduh **Cadangan** berkala.
- Larangan ujian ulang hanya per perangkat/browser. Untuk ujian ketat gunakan versi server.
- Daftar peserta di `ujian-data.js` berbentuk hash (nama tidak terbaca langsung), tetapi bukan pengamanan kuat.

## Hosting gratis lewat GitHub Pages
1. Repositori → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / folder `/ (root)` → **Save**.
2. Tunggu 1–2 menit. Alamat: `https://<username>.github.io/<nama-repo>/`
3. Unggah file `ujian-data.js` (hasil unduhan dari portal dosen) ke root repositori ini (Add file → Upload files). Mahasiswa membuka `…/#mahasiswa`.
> Pages untuk repositori **private** butuh paket GitHub berbayar; untuk repositori public gratis. File `ujian-data.js` tidak memuat kunci jawaban.

## Folder `versi-server/`
Versi dengan server Node.js (pemantauan langsung, database). Lihat `versi-server/README.md`.
