# MAS-UMAM-CRM — CRM Personal Sales Honda

Frontend single-file (`index.html` di GitHub Pages) + backend Google Apps Script (`Code.gs`) + database Google Sheets + penyimpanan dokumen di Google Drive.

## Pasang
1. Buat atau buka spreadsheet **CRM_PERSONAL_SALES_HONDA**. Buka **Extensions > Apps Script**, tempel kode `Code.gs` (dan `appsscript.json` bila file manifest ditampilkan).
2. Jalankan fungsi `setup()` sekali dan berikan izin akses. Proses ini otomatis membuat 15 sheet beserta header, menyimpan `SSID` spreadsheet, serta membuat folder Google Drive privat (`CRM_DOKUMEN_PRIVAT`).
3. Klik **Deploy > New deployment > Web app**: atur **Execute as** ke *Me* dan **Who has access** ke *Anyone*, lalu salin URL `/exec`.
4. Pastikan URL `/exec` tersebut sudah terpasang pada bagian `window.CFG = { API: "..." }` di dalam file `index.html`.
5. Unggah `index.html` (dan `README.md`) ke repository GitHub, lalu buka **Settings > Pages > Deploy from branch** (`main`, `/ (root)`).

Jika `window.CFG.API` dikosongkan (`""`), aplikasi akan berjalan dalam **mode demo** (data tersimpan di penyimpanan lokal browser saja).

## Keamanan & Pemeliharaan
- Aplikasi berjalan **tanpa layar login PIN** agar akses harian lebih cepat; jaga kerahasiaan URL Web App `/exec` dan jangan bagikan ke publik agar tidak diakses pihak luar.
- File spreadsheet dan folder dokumen di Google Drive tetap bersifat privat (tidak dibagikan publik).
- Setiap kali mengubah kode di `Code.gs`, buat deployment baru (**Deploy > Manage deployments > Edit > Version: New version**) agar URL `/exec` menjalankan versi kode terbaru.
- Cadangan data: gunakan menu **Pengaturan > Unduh cadangan JSON**, atau buat salinan file Google Spreadsheet secara berkala.

## Aturan Otomatis
- Penawaran baru otomatis membuat 5 jadwal follow-up (H+1, H+3, H+7, H+14, dan H+30).
- Mengubah status menjadi **Deal** otomatis membatalkan jadwal follow-up yang tersisa, membuat entri pemantauan STNK (pengingat H+10), serta menyiapkan agenda after sales (H+1 & H+14).
- Kontak dengan status `DO_NOT_CONTACT` dan `LOST` otomatis disembunyikan dari tombol WhatsApp dan daftar penerima broadcast.
- Pengiriman pesan WhatsApp dilakukan secara manual satu per satu (*Click to Chat*); hasil komunikasi dicatat sendiri oleh pengguna.
