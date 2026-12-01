# PC8 Monitor Panel — HTVL
Prototipe web Ruffle; belum diuji secara interaktif.

1. Ekstrak ZIP. Upload isi folder ke hosting statis HTTPS (misalnya GitHub Pages), jangan hanya simulator.swf.
2. Aktifkan Pages dari branch dan folder root. Buka URL yang diberikan hosting.
3. Uji menu operator, service, monitoring, XML, buzzer, navigasi, reset dan layar penuh pada komputer dan ponsel. Bila aset gagal, cek Network/Console dan kapitalisasi nama file serta base URL.
4. Di HTVL tambahkan tautan atau iframe menggunakan URL aktual hosting: <iframe src="URL_HOSTING" title="PC8 Monitor Panel" allow="fullscreen; autoplay" allowfullscreen style="width:100%;aspect-ratio:4/3;border:0"></iframe>.

Uji lokal: python -m http.server 8000 lalu buka http://localhost:8000. Internet diperlukan untuk CDN Ruffle. Untuk produksi gunakan distribusi self-hosted Ruffle versi yang telah diuji.
Launcher EXE tidak disertakan. Semua aset lainnya dipertahankan. Pastikan izin distribusi dari pemilik materi sebelum publikasi. Login HTVL tidak otomatis melindungi URL hosting publik; tidak ada sinkronisasi nilai atau data siswa pada prototipe ini.
