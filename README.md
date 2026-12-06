# Serayu AI Network (SAIN)

Situs statis proposal pendirian dan brand guide SAIN. Tanpa build step: cukup HTML, CSS, dan JavaScript.

## Struktur
| Berkas | Fungsi |
|---|---|
| `index.html` | Halaman utama (proposal, brand guide, splash, pengesahan) |
| `404.html` | Halaman galat, dipakai otomatis oleh Cloudflare Pages |
| `favicon.svg` | Ikon situs (logo SAIN) |
| `og-image.png` | Gambar pratinjau 1200×630 untuk WhatsApp, Telegram, dan media sosial |
| `_headers` | Header keamanan dan cache Cloudflare Pages |
| `robots.txt`, `sitemap.xml` | SEO dasar |

## Deploy ke Cloudflare Pages via GitHub
1. Buat repositori GitHub, lalu dorong isi folder ini:
   ```bash
   git init && git add . && git commit -m "SAIN: initial site"
   git branch -M main
   git remote add origin https://github.com/<akun>/<repo>.git
   git push -u origin main
   ```
2. Di dasbor Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**, pilih repositori.
3. Pengaturan build:
   - Framework preset: **None**
   - Build command: *(kosongkan)*
   - Build output directory: `/`
4. Klik **Save and Deploy**. Setiap `git push` ke `main` akan memicu deploy otomatis.
5. Opsional: tambahkan domain sendiri di **Custom domains**.

## Wajib diganti setelah domain final
Alamat `https://sain.pages.dev` dipakai sebagai placeholder di `index.html`, `robots.txt`, dan `sitemap.xml`. Ganti sesuai domain sebenarnya agar pratinjau tautan (Open Graph) benar:
```bash
grep -rl "https://sain.pages.dev" . | xargs sed -i 's#https://sain.pages.dev#https://domain-anda.id#g'
```
(Pengguna macOS: pakai `sed -i ''`.)

## Catatan teknis
- Tailwind CSS, ikon Lucide, dan font dimuat dari CDN dengan versi dikunci, sehingga situs butuh internet saat dibuka. Untuk produksi jangka panjang, Anda dapat mengompilasi Tailwind sendiri.
- Daftar dukungan anggota tersimpan di `localStorage` peramban masing-masing. Situs tidak punya basis data. Gunakan tombol **Salin Berita Acara** untuk mengumpulkan dukungan di grup.
- Cache pratinjau: bila `og-image.png` diganti, WhatsApp dan Facebook kadang menyimpan gambar lama. Uji ulang lewat Facebook Sharing Debugger.
