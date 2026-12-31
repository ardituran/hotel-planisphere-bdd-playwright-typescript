# Cara kerja repo ini (bahasa Indonesia casual)

Repo ini isinya test otomasi buat situs demo Hotel Planisphere di `https://hotel-example-site.takeyaqa.dev/en-US/`. Alatnya Playwright, TypeScript, dan Gherkin lewat `playwright-bdd`.

## Pasang di laptop

Syaratnya:

- Node.js 18 atau lebih baru. Cek pakai `node -v`.
- npm, sudah ikut Node. Cek pakai `npm -v`.
- Git. Cek pakai `git --version`.
- Dua akun tes dari situs demo: satu Premium dan satu Normal. Daftarnya ada di bagian bawah situs, di tabel "Preset users".

Langkahnya:

```bash
git clone https://github.com/ardituran/hotel-planisphere-bdd-playwright-typescript.git
cd hotel-planisphere-bdd-playwright-typescript
npm install
npx playwright install
cp .env.template .env
```

Lalu buka `.env` dan isi empat nilai: `PRESET_PREMIUM_EMAIL`, `PRESET_PREMIUM_PASSWORD`, `PRESET_NORMAL_EMAIL`, `PRESET_NORMAL_PASSWORD`.

Jalankan:

```bash
npm test
```

Cara tahu berhasil: semua skenario hijau dan folder `allure-results/` terisi. Kalau mau lihat laporannya, jalankan `npm run report`.

## Kenapa `npm test`, bukan `npx playwright test`

Skenarionya ditulis di `features/` pakai Gherkin, sedangkan kodenya di `steps/`. Perintah `npm test` menjalankan `bddgen` dulu untuk menggabungkan keduanya jadi test yang bisa dieksekusi. Kalau langsung `npx playwright test`, tidak ada test yang ditemukan.

Aturan gampangnya: setiap kali mengubah file `.feature`, jalankan `npm test` dari awal.

## Alur satu kali run

1. `bddgen` membaca `features/*.feature` dan `steps/*.ts`, lalu membuat file test.
2. Playwright menjalankan test itu di Chromium.
3. Setiap langkah memanggil method di page object, `pages/AccountPage.ts` atau `pages/HotelReservePage.ts`.
4. `utils/DataHelper.ts` menyiapkan data: tamu acak, akun acak, dan aturan paket (maksimal malam, maksimal tamu).
5. Email dan password akun preset dibaca dari `.env`. File itu tidak masuk git.
6. Hasilnya masuk `playwright-report/` dan `allure-results/`. Screenshot, video, dan trace cuma disimpan saat test gagal.

## Yang diuji

- **Akun**: daftar Premium dan Normal, login, logout, hapus akun.
- **Reservasi**: tamu tanpa akun, member Premium, member Normal, member baru.
- **Kasus negatif**: password salah, konfirmasi password tidak sama, nomor telepon tidak valid. Totalnya 5 kasus.

## Folder penting

- `features/`: skenario Gherkin, ditulis lebih dulu sebelum kode.
- `steps/`: kode di balik tiap langkah Gherkin.
- `pages/`: page object.
- `utils/DataHelper.ts`: data tes dan aturan paket.
- `docs/`: panduan pasang, catatan belajar, test case manual, aturan git, dan panduan di folder ini.
- `tools/check-no-secrets.sh`: menolak commit yang membawa kredensial.

## Waktu test merah

- **Tidak ada test ditemukan**: kamu menjalankan `npx playwright test`. Pakai `npm test`.
- **Login gagal**: cek empat nilai di `.env`, dan pastikan namanya `.env`, bukan `.env.txt`.
- **Browser belum ada**: jalankan `npx playwright install`.
- **Situs demo berubah**: buka halamannya, cek apakah aturan atau tombolnya berubah, baru perbaiki page object.

## Batas dan catatan jujur

- Baru satu browser: Chromium.
- Beberapa method masih pakai `any`, dan URL dasar ditulis langsung di beberapa file.
- Data antar langkah dibagikan lewat variabel global.
- Kasus negatif masih sedikit: 5.
- Batas nilai untuk aturan reservasi belum diuji lengkap.

Kalau mau menambah skenario, baca [maintain-with-ai.md](maintain-with-ai.md) sebelum meminta bantuan AI.
