============================================================
Tugas Dasar Back-End Development
============================================================

Nama       : Surya Ningshi
NIM        : 23690101032
Mata Kuliah: Pembelajaran Web

------------------------------------------------------------
I. PERBEDAAN FRONT-END DAN BACK-END
------------------------------------------------------------
Analogi Toko:
- Front-End adalah bagian depan toko (etalase dan pelayan). 
  Tanggung jawabnya adalah memastikan tampilan menarik dan 
  pengguna bisa berinteraksi dengan mudah.
- Back-End adalah bagian gudang dan administrasi yang tidak 
  terlihat oleh pelanggan. Tanggung jawabnya adalah mengolah 
  data, memproses pesanan, dan menjaga keamanan sistem.

------------------------------------------------------------
II. METHOD GET VS POST
------------------------------------------------------------
- GET: Mengirim data melalui URL (terlihat secara terbuka). 
  Cocok untuk pencarian atau pengambilan data ringan.
- POST: Mengirim data di dalam body request (tersembunyi). 
  Data tidak muncul di URL.
- Kapan menggunakan POST? Digunakan saat mengirimkan data 
  sensitif (seperti login) atau data yang panjang (seperti 
  form kontak/pesan) agar lebih aman dan rapi.

------------------------------------------------------------
III. VALIDASI SISI SERVER (BACK-END)
------------------------------------------------------------
Validasi input harus tetap dilakukan di Back-End meskipun 
sudah ada validasi di Front-End karena:
1. Keamanan: Validasi di browser (Front-End) sangat mudah 
   diakali atau dimatikan oleh pengguna.
2. Integritas Data: Validasi Back-End adalah pertahanan 
   terakhir untuk memastikan data yang masuk ke sistem 
   benar-benar valid dan aman bagi database.

============================================================