# SIM-TU SMP Negeri 1 Kragan — GitHub Pages

Aplikasi statis berbasis HTML, CSS, dan JavaScript. Tidak memerlukan PHP, MySQL, SQLite, atau server database.

## Menjalankan di GitHub Pages

1. Buat repository baru di GitHub.
2. Unggah `index.html` dan `data.json` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
6. Buka URL GitHub Pages yang ditampilkan GitHub setelah deployment selesai.

## Cara penyimpanan data (penting)

- Data operasional disimpan sebagai objek JSON di `localStorage` browser/perangkat yang digunakan.
- Tombol **Unduh Backup (.JSON)** mengekspor seluruh data ke file JSON.
- Tombol **Pulihkan Data dari JSON** mengimpor file backup ke browser.
- `data.json` di repository adalah contoh struktur/format data. GitHub Pages hanya melayani file statis; aplikasi di browser **tidak dapat menulis otomatis** ke `data.json` di repository.
- Data pada satu komputer/browser tidak otomatis tersinkron ke komputer lain. Lakukan backup rutin dan simpan salinan di lokasi aman.
- Jangan memasukkan token GitHub pribadi/API key ke dalam JavaScript frontend.

## Fitur

- Dashboard statistik agenda surat.
- Agenda surat masuk dan surat keluar.
- Pembuatan dan pencetakan SPPD.
- Arsip digital berbasis tautan lampiran/Google Drive.
- Buku agenda, laporan, dan ekspor CSV.
- Pengaturan identitas sekolah.
- Backup dan restore JSON.

## Catatan lampiran

Pemilihan file lampiran pada form saat ini hanya mencatat nama file. Agar dokumen dapat dibuka dari perangkat lain, unggah dokumen ke Google Drive/penyimpanan cloud sekolah lalu simpan tautan berbagi pada kolom lampiran.
