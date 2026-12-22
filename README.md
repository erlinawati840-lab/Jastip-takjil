# Jastip-takjil
jastip takjil

## Setup admin Firebase (gratis untuk mulai)

Admin berada di halaman yang sama dengan customer. Buka URL aplikasi dengan akhiran
`#admin` untuk menampilkan form login. Panel dan data pesanan tidak dapat dibuka hanya
dengan mengubah URL: Firebase Authentication memeriksa akun, dan Firestore Rules
membatasi pembacaan/pembaruan pesanan ke UID admin.

1. Buat project Firebase, aktifkan **Authentication > Email/Password** dan buat akun
   admin di Firebase Console. Jangan menambahkan fitur pendaftaran akun ke halaman ini.
2. Salin konfigurasi aplikasi web Firebase dari **Project settings > Your apps** ke
   konstanta `FIREBASE_CONFIG` di `index.html`.
3. Salin UID akun admin dari **Authentication > Users**. Ganti `ISI_UID_ADMIN` di
   `index.html` dan `firestore.rules` dengan UID yang sama. UID bukan kata sandi,
   tetapi hanya akun yang UID-nya cocok yang boleh membaca dan mengubah pesanan.
4. Buat database Cloud Firestore, lalu pasang isi `firestore.rules` lewat tab
   **Rules** di Firebase Console dan publikasikan rules tersebut.
5. Untuk mengurangi pesanan otomatis, daftarkan aplikasi di **App Check** memakai
   reCAPTCHA v3, isi `APP_CHECK_SITE_KEY` di `index.html`, lalu aktifkan enforcement
   untuk Firestore setelah token berhasil diverifikasi.
6. Hosting aplikasi harus menggunakan HTTPS. Setelah menyiapkan aplikasi, uji dengan
   akun lain: akun tersebut tidak boleh bisa membaca daftar pesanan atau mengubah
   status.

SDK Firebase dimuat dari CDN versi yang dipatok di `index.html`. Konfigurasi web
Firebase bukan rahasia; **jangan pernah menaruh service-account key atau kata sandi
admin di HTML**. Rules Firestore adalah batas keamanan yang sebenarnya. Kode pesanan
dibuat acak agar akses pelacakan customer berfungsi sebagai tautan/kode rahasia;
jangan membagikan kode tersebut ke orang lain. Data lama di `localStorage` tidak
otomatis dipindahkan ke Firestore.

Sebelum menerima pesanan nyata, aktifkan Firebase App Check untuk membantu mengurangi
spam. Paket gratis Firebase memiliki batas pemakaian; pantau pemakaian di Firebase
Console. Order baru memerlukan konfigurasi Firebase dan akan gagal secara terbuka
jika penyimpanan cloud tidak tersedia, bukan mengaku berhasil tersimpan.
