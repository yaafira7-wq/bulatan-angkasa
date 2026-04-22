# Bulatan Angkasa

Projek ini ialah game pembelajaran interaktif bertema bulatan dan angkasa.

## Fail utama

- `index.html`
- `styles.css`
- `script.js`

## Deploy GitHub Pages

1. Push semua fail ke repo GitHub anda.
2. Pergi ke `Settings > Pages`.
3. Di bahagian `Build and deployment`, pilih `Source: GitHub Actions`.
4. Pergi ke tab `Actions` dan jalankan workflow `Deploy Website to GitHub Pages`, atau push commit baru ke branch `main`.
5. Tunggu workflow siap dan buka URL Pages yang GitHub paparkan.

Jika keluar ralat `Get Pages site failed ... Not Found`, itu bermaksud GitHub Pages belum diaktifkan lagi pada repo tersebut. Buka semula `Settings > Pages`, pilih `GitHub Actions`, kemudian jalankan semula workflow.

## Auto push GitHub dan deploy Vercel dari CMD

Skrip berikut sudah disediakan:

- `auto-deploy.cmd`
- `auto-deploy.ps1`

### Setup sekali sahaja untuk Vercel

1. Pastikan `Node.js` sudah dipasang.
2. Pasang Vercel CLI:
   `npm install -g vercel`
3. Login ke Vercel:
   `vercel login`
4. Link projek ini ke Vercel:
   `vercel link`

Selepas langkah di atas, folder `.vercel/` akan diwujudkan secara automatik oleh Vercel CLI.

### Cara guna dari CMD

Buka `cmd`, masuk ke folder projek ini, kemudian jalankan:

```bat
auto-deploy.cmd -Message "kemas kini laman utama"
```

Jika anda tidak letak `-Message`, skrip akan guna mesej automatik berdasarkan tarikh dan masa semasa.

### Pilihan tambahan

- GitHub push sahaja tanpa deploy Vercel:
  `auto-deploy.cmd -Message "update" -SkipVercel`
- Jalan tanpa prompt pengesahan:
  `auto-deploy.cmd -Message "update" -Force`
- Push ke branch lain:
  `auto-deploy.cmd -Message "update" -Branch dev`

### Nota penting

- Skrip akan paparkan `git status` dahulu.
- Secara lalai, skrip akan stage semua perubahan semasa menggunakan `git add -A`.
- Jika ada fail yang anda tidak mahu push, tekan `N`, semak fail tersebut, kemudian jalankan semula skrip.
