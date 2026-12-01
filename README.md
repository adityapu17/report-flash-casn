# Report Flash CASN

Tool satu halaman (`index.html`) untuk membuat **Report Flash Helpdesk CASN** dari file Dbase tiket dan Dbase Voice. Semua data diproses di browser, tidak ada yang dikirim ke server.

## Cara pakai

1. Buka `index.html` di browser (atau lewat GitHub Pages).
2. Upload file **Dbase (tiket)** (`.xlsx` / `.xls` / `.csv`). Kalau workbook punya sheet `Dbase Voice`, otomatis ikut terbaca.
3. Upload **Dbase Voice** secara terpisah kalau belum ada di workbook yang sama.
4. Isi input manual: Lead On Duty, Total Agent On Duty, antrian Email dan WhatsApp, tanggal laporan, interval, dan acuan waktu SLA (kosong = sekarang).
5. Salin hasil report dari kotak hijau, lalu tempel ke WhatsApp atau tempat lain.

## Isi laporan

- Interaksi masuk dan ditangani (FCR vs eskalasi / N-FCR)
- Rincian channel (Voice, Email, WhatsApp)
- Top 5 case interaksi CASN
- Summary interaksi dan tiket (hari yang sama vs selama event)
- Status tiket: pending, warning 65-70% SLA, breach, solved
- Detail tiket pending / warning / breach
- Panel anomali: `detailSubCategory` CASN tapi customer category bukan CASN, plus agent terbanyak salah input

## Target SLA per prioritas

| Priority | Jam |
|----------|-----|
| Low | 48 |
| Medium | 24 |
| High | 12 |
| Critical | 8 |

## Deploy ke GitHub Pages

1. Push repo ini ke GitHub.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Simpan. Situs akan tersedia di `https://<username>.github.io/<nama-repo>/`.

## Dependensi

- [SheetJS (xlsx 0.18.5)](https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js) via CDN
- Font IBM Plex via Google Fonts

Butuh koneksi internet saat pertama kali membuka halaman agar library dan font termuat.

© Vibecoded - Gabel 2026
