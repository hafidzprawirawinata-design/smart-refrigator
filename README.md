# Smart Refrigerator

Website simulasi kulkas pintar menggunakan HTML, CSS, dan JavaScript.

## Menjalankan secara lokal
1. Unduh atau clone repository.
2. Buka `index.html` di browser.

Tidak memerlukan Python, Java, Node.js, atau proses build.

## Deploy ke GitHub dan Vercel
1. Buat repository baru di GitHub.
2. Upload `index.html`, `vercel.json`, dan `README.md` ke direktori utama repository (root).
3. Buka Vercel, pilih **Add New → Project**, lalu impor repository GitHub.
4. Pada pengaturan proyek:
   - Framework Preset: **Other**
   - Root Directory: `./`
   - Build Command: kosongkan / **Override** nonaktif
   - Output Directory: `./` atau kosongkan sesuai deteksi Vercel
   - Install Command: kosongkan / **Override** nonaktif
5. Klik **Deploy**.

## Catatan
- File utama harus bernama tepat `index.html` (huruf kecil).
- Jangan meletakkan `index.html` di dalam folder lain jika Root Directory Vercel diarahkan ke root repository.
- Proyek ini adalah website statis. JavaScript diperlukan untuk interaksi di browser; Java bukan pengganti langsung JavaScript pada halaman HTML.
- Tailwind CSS, Font Awesome, dan Google Fonts dimuat melalui CDN sehingga koneksi internet diperlukan untuk memuat styling/font/icon eksternal.
