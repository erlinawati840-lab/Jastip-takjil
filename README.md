# Jastip-takjil
jastip takjil

## Setup admin Firebase (gratis untuk mulai)

Admin berada di halaman yang sama dengan customer. Buka URL aplikasi dengan akhiran
`#admin` untuk menampilkan form login. Panel dan data pesanan tidak dapat dibuka hanya
dengan mengubah URL: Firebase Authentication memeriksa akun, dan Firestore Rules
membatasi pembacaan/pembaruan pesanan ke UID admin.

1. Buat project Firebase, aktifkan **Authentication > Email/Password** dan buat akun
   admin di Firebase Console. Jangan menambahkan fitur pendaftaran akun ke halaman ini.
2. Konfigurasi aplikasi web Firebase project `jastip-takjil` sudah dimasukkan ke
   konstanta `FIREBASE_CONFIG` di `index.html`.
3. UID akun admin saat ini sudah diisi di `index.html` dan `firestore.rules`. Jika
   membuat akun admin berbeda, ganti UID di kedua file dengan UID baru yang sama.
4. Buat database Cloud Firestore, lalu pasang isi `firestore.rules` lewat tab
   **Rules** di Firebase Console dan publikasikan rules tersebut.
5. App Check saat ini opsional dan belum diwajibkan. Jika kelak mengaktifkannya,
   siapkan provider web yang didukung App Check, isi site key di `index.html`,
   uji token terlebih dahulu, lalu aktifkan enforcement untuk Firestore.
6. Hosting aplikasi harus menggunakan HTTPS. Setelah menyiapkan aplikasi, uji dengan
   akun lain: akun tersebut tidak boleh bisa membaca daftar pesanan atau mengubah
   status.

Menu katalog dapat ditambah, diedit, dan dihapus dari halaman `#admin` setelah login.
Data menu tersimpan di koleksi Firestore `menuItems` dan dapat dibaca pelanggan.
Pratinjau panel admin dengan data contoh tersedia di `?demo=admin` (atau `#admin-demo`)
dan tidak mengubah data Firebase. Untuk mengaktifkan tombol kirim rekap supplier, isi nomor WhatsApp
supplier pada konstanta `SUPPLIER_WA` di `index.html` dengan format `62...`.
Nomor juga dapat disimpan melalui **Kelola Produk** pada halaman admin dengan mengisi
kolom **WhatsApp Supplier**; perubahan akan dipakai oleh rekap order supplier.
App Check saat ini opsional dan belum diwajibkan; sebelum menerima order nyata,
publikasikan serta uji Firestore Rules. Tanpa App Check, aturan bentuk item dan
perhitungan total tetap berlaku, tetapi tidak ada perlindungan rate-limit anti-bot.
Harga item tetap berasal dari browser; untuk mencegah manipulasi harga secara kuat,
pindahkan pembuatan order ke backend tepercaya sebelum menerima pembayaran nyata.

SDK Firebase dimuat dari CDN versi yang dipatok di `index.html`. Konfigurasi web
Firebase bukan rahasia; **jangan pernah menaruh service-account key atau kata sandi
admin di HTML**. Rules Firestore adalah batas keamanan yang sebenarnya. Kode pesanan
dibuat acak sepanjang 8 karakter agar mudah disalin dan dibagikan. Pesanan lama dengan
kode 32 karakter tetap dapat dilacak; jangan membagikan kode pesanan ke pihak yang tidak
perlu. Data lama di `localStorage` tidak otomatis dipindahkan ke Firestore.

Sebelum menerima pesanan nyata, aktifkan Firebase App Check untuk membantu mengurangi
spam. Paket gratis Firebase memiliki batas pemakaian; pantau pemakaian di Firebase
Console. Order baru memerlukan konfigurasi Firebase dan akan gagal secara terbuka
jika penyimpanan cloud tidak tersedia, bukan mengaku berhasil tersimpan.
