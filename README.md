# Tracker Shortlist Bug Bounty

Tracker hunting buat 9 program bug bounty yang sepi dari hunter tapi web-nya aktif, biar chance dapet temuan no duplikat gede.

Hasil riset 13 Desember 2026 dari bugbounty.fyi. Kriteria yang dipakai: self-hosted (bukan HackerOne/Bugcrowd/Intigriti), first response maksimal 3 hari, nggak ada verifikasi identitas buat dibayar yang dinyatakan, Web2, scope jelas, tabel reward jelas, dan Low dibayar. Yang paling penting: sepi hunter tapi web aktif.

## Programnya

| # | Program | Top reward | Low | First response |
|---|---------|-----------|-----|----------------|
| 1 | [TapsIM](https://bugbounty.fyi/programs/taps-im) | $50.000 | $250–$1.000 | 2 hari |
| 2 | [Care GP](https://bugbounty.fyi/programs/care-gp) | AUD 2.000 | AUD 100 | 2 hari |
| 3 | [beyondmemory](https://bugbounty.fyi/programs/beyondmemory) | $5.000 | $250 | 2 hari kerja |
| 4 | [A8 Core](https://bugbounty.fyi/programs/a8-coretm) | $15.000 | $100–$300 | 2 hari kerja |
| 5 | [Orca Scan](https://bugbounty.fyi/programs/orca-scan) | $2.000 | $100–$200 | 3 hari |
| 6 | [Miter](https://bugbounty.fyi/programs/miter) | $10.000 | $100–$500 | 2 hari kerja |
| 7 | [Kernel](https://bugbounty.fyi/programs/kernel) | $2.500 | $50 | 3 hari |
| 8 | [Jumpseller](https://bugbounty.fyi/programs/jumpseller) | $2.500 | $25–$50 | 3 hari kerja |
| 9 | [eSimka](https://bugbounty.fyi/programs/esimka) | $3.500 | $35–$100 | 3 hari |

Urutan rankingnya sepi-tapi-aktif. TapsIM reward-nya paling gede, Care GP sama beyondmemory paling sepi buat ngejar no duplikat, A8 Core di tengah. eSimka udah di-hunt, status awalnya Submitted.

## Cara pakai

Buka `index.html` di browser, atau deploy ke Vercel. Tiap program bisa diganti statusnya (Belum di-hunt, Lagi hunting, Ada temuan, Submitted, Paid, Duplikat, Skip) dan dikasih catatan. Di atas ada ringkasan jumlah per status yang sekalian jadi filter.

Status dan catatan kesimpan di browser (localStorage), jadi data lo nggak ke mana-mana. Buat backup atau pindah browser, pakai tombol Export data (JSON) dan Import data di bawah.

## Deploy ke Vercel

1. Push folder ini ke repo GitHub.
2. Di Vercel, Add New Project, import repo-nya.
3. Framework Preset biarin Other, build command kosongin, output directory kosongin.
4. Deploy. Beres, nggak ada yang perlu di-build.

## Catatan

No KYC di sini artinya nggak ada verifikasi identitas buat dibayar yang dinyatakan di halaman programnya, bukan jaminan. Konfirmasi jalur bayar (Wise/SWIFT) ke programnya sebelum hunting serius.

Hunting yang bener: baca aturan programnya sampai habis, tes cuma akun dan data sendiri, buktiin dampaknya end-to-end, dan jangan overclaim severity.
