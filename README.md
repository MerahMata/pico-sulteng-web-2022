# pico-sulteng-web-2022
PICO SulTeng WEB adalah situs web untuk Pusat Informasi COVID-19 Sulawesi Tengah

PICO SulTeng WEB adalah situs web untuk Pusat Informasi COVID-19 Sulawesi Tengah. Situs web ini dibangun menggunakan Laravel, Vue.js, Tailwind CSS, dan Inertia Js. Situs web ini dibuat untuk memudahkan masyarakat Sulawesi Tengah dalam memperoleh informasi tentang situasi terkini COVID-19 di Sulawesi Tengah. Situs web PICO SulTeng saat ini telah berhenti beroperasi di tahun 2022. Situs web PICO SulTeng telah disimpan di situs web https://banuacoders.com/corona. Repository ini bersumber dari ryanaidilp/PICO_SULTENG_WEB.

## Konfigurasi

Untuk menjalankan situs web ini di komputer lokal, berikut adalah petunjuknya.
1. Petunjuk deploy
   a. Kloning repositori ini ke komputer.
   b. Buka terminal/CMD, lalu navigasi ke direktori root hasil kloning.  
   c. Jalankan perintah 'cp .env.example .env'.
   d. Jalankan perintah 'composer install' atau 'composer update' & 'npm install' untuk menginstal semua dependensi yang diperlukan.
   e. Jalankan 'php artisan migrate' untuk membuat database dan tabel baru dengan data kosong.

2. Petunjuk deploy menggunakan perintah artisan dengan cara menjalankan 'php artisan serve' dari terminal.

3. Petunjuk deploy di XAMPP
   a. Buat direktori baru di htdocs.
   b. Salin semua fail dan direktori di folder public ke direktori root di direktori yang baru saja dibuat.
   c. Buat direktori baru di direktori yang dibuat, lalu salin semua fail yang dikloning, kecuali folder public ke direktori tersebut.
   d. Modifikasi fail index.php sebagai berikut.
'''php
        require __DIR__.'/../<new-dir-you-just-created>/vendor/autoload.php';
        /*
|--------------------------------------------------------------------------
        | Run The Application        |--------------------------------------------------------------------------
        |
        | Once we have the application, we can handle the incoming request using
        | the application's HTTP kernel. Then, we will send the response back
        | to this client's browser, allowing them to enjoy our application.
        |
        */
        $app = require_once __DIR__.'/../<new-dir-you-just-created>/bootstrap/app.php';
'''
