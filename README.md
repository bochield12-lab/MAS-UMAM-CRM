# MAS-UMAM-CRM# CRM Personal Sales Honda

Frontend (GitHub Pages) + backend Google Apps Script + database Google Sheets + dokumen di Google Drive.

## Pasang
1. Buat spreadsheet **CRM_PERSONAL_SALES_HONDA**. Buka Extensions > Apps Script, tempel `apps-script/Code.gs` (dan `appsscript.json` bila manifest ditampilkan).
2. Jalankan fungsi `setup()` sekali dan beri izin. Ini membuat 15 sheet beserta header dan folder Drive privat.
3. Project Settings > Script Properties: ubah `PIN` menjadi PIN panjang milik Anda.
4. Deploy > New deployment > Web app: Execute as *Me*, Who has access *Anyone*. Salin URL `/exec`.
5. Isi URL itu ke `js/config.js` (`API`).
6. Unggah isi folder ini ke repository GitHub, lalu Settings > Pages > Deploy from branch (`main`, root).

Tanpa langkah 1 sampai 5 aplikasi berjalan dalam **mode demo** (data di browser saja).

## Keamanan
- Setiap permintaan diperiksa PIN di Apps Script; sheet dan folder Drive tidak dibagikan publik. Jangan menaruh PIN di kode frontend.
- PIN dikirim lewat HTTPS. Untuk pengamanan lebih kuat, ganti dengan verifikasi Google ID token di `doPost`.
- Bila mengubah kode Apps Script, buat versi deployment baru agar URL `/exec` memakai kode terbaru.
- Cadangan: menu Pengaturan > Unduh cadangan JSON, atau salin spreadsheet secara berkala.

## Aturan otomatis
- Penawaran baru membuat follow-up H+1, 3, 7, 14, 30. Jadikan deal membatalkan follow-up tersisa, membuat STNK (pengingat H+10) dan agenda after sales.
- Kontak `DO_NOT_CONTACT` dan `LOST` tidak muncul di tombol WhatsApp dan broadcast.
- Pengiriman WhatsApp selalu manual (Click to Chat); hasilnya Anda catat sendiri.
