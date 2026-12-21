# UAS-Forensik-Digital-Opsi-C
Dokumentasi UAS Forensik Digital – Investigasi Email Phishing dan Steganografi
# UAS FORENSIK DIGITAL – OPSI C

## Investigasi Forensik Digital terhadap Serangan Email Phishing dan Penyembunyian Bukti Digital

### Identitas Mahasiswa
- **Nama:** Aryan Dandi Saputra
- **NPM:** 6724600012
- **Program Studi:** Sistem Informasi
- **Universitas:** Universitas Pancasakti Tegal

## 1. Deskripsi Proyek
Proyek ini merupakan dokumentasi Ujian Akhir Semester mata kuliah Forensik Digital dengan tema investigasi simulasi email phishing dan steganografi.

Pemeriksaan dilakukan terhadap artefak digital berupa file email simulasi dan gambar yang mengandung pesan tersembunyi.

## 2. Tujuan
- Mengidentifikasi indikasi email phishing.
- Memeriksa informasi header dan autentikasi email.
- Melakukan pemeriksaan metadata gambar.
- Mengidentifikasi pesan tersembunyi melalui proses decoding steganografi.
- Memeriksa integritas file menggunakan nilai hash.
- Mendokumentasikan hasil pemeriksaan secara sistematis.

## 3. Perangkat dan Metode
Perangkat yang digunakan:
- Windows PowerShell
- ExifTool
- Browser Google Chrome
- Notepad
- CyberTools Steganography Decoder

Metode pemeriksaan:
1. Pemeriksaan isi dan header email.
2. Pemeriksaan metadata gambar.
3. Analisis pesan tersembunyi pada gambar.
4. Pemeriksaan riwayat browser.
5. Perhitungan hash MD5 dan SHA-256.
6. Pemeriksaan timestamp file.

## 4. Hasil Analisis

### A. Email Phishing
Ditemukan email simulasi yang memiliki indikasi phishing, antara lain:
- Subjek meminta verifikasi akun.
- Terdapat tautan menuju halaman login simulasi.
- Informasi autentikasi email menunjukkan SPF, DKIM, dan DMARC berstatus fail pada header simulasi.

### B. Steganografi
Proses decoding gambar menghasilkan pesan:

`BUKTI SIMULASI UAS FORENSIK DIGITAL`

`Kode: PHISHING-2026`

`Instruksi: Verifikasi akun melalui halaman palsu.`

### C. Integritas File
Pemeriksaan integritas dilakukan menggunakan algoritma MD5 dan SHA-256. Nilai hash dicatat dalam file `Catatan_Hash_Integrity.txt`.

### D. Metadata dan Timestamp
Pemeriksaan metadata dilakukan menggunakan ExifTool, sedangkan informasi waktu file diperiksa melalui Windows PowerShell.

## 5. Struktur Repository
- `Laporan_UAS_Forensik_Digital_Aryan_Dandi_Saputra.docx` – laporan hasil investigasi.
- `Catatan_Hash_Integrity.txt` – catatan nilai hash.
- `Bukti_Email_Phishing_Simulasi.eml` – artefak email simulasi.
- `Gambar_Steganografi.png` – gambar yang dianalisis.
- Screenshot – dokumentasi setiap tahapan pemeriksaan.

## 6. Kesimpulan
Berdasarkan pemeriksaan yang dilakukan, proyek ini berhasil mendokumentasikan indikasi phishing pada email simulasi dan menemukan pesan tersembunyi melalui analisis steganografi. Pemeriksaan metadata, timestamp, riwayat browser, dan hash digunakan sebagai pendukung analisis.

## 7. Catatan
Seluruh artefak dalam proyek ini digunakan untuk keperluan simulasi dan pembelajaran akademik, bukan untuk menyerang sistem atau akun nyata.
