# Tracker Shortlist Bug Bounty

Tracker hunting buat program bug bounty self-hosted Web2 yang masih exploitable, cukup sepi, dan peluang duplikatnya kecil. Bukan sepi karena nggak kredibel, tapi sepi biar temuan High pun kecil peluang duplikatnya.

Hasil scrape 14 Desember 2026 dari bugbounty.fyi: 8.547 program self-hosted disaring jadi 220 yang Low-nya dibayar cash, lalu dicek dalam 40 program (policy resmi dibuka satu-satu). Hasil akhir 117 program di tracker ini: 9 shortlist awal + 108 program per tier.

## Tier-nya

- **Tier S (8)** — paling bagus: kredibel, terbukti bayar, exploitable, sepi secukupnya. Foxy, UXCam, Empire Flippers, Fintual, Aghanim, Loox, Forex Factory, Spectro Cloud.
- **Tier A (12)** — bagus, lolos hampir semua kriteria. betterteam, Octopus, DRIVUNO, Dashverse, Absorb, HealthAtom, Hivenet, Billie, Tribepad, CleanShot, DoiT, Five Digital Solutions.
- **Tier B (45)** — layak dipertimbangkan. Sebagian sudah dicek dalam, sisanya data katalog.
- **Tier C (43)** — cadangan, data katalog.
- **Shortlist awal (9)** — TapsIM, Care GP, beyondmemory, A8 Core, Orca Scan, Miter, Kernel, Jumpseller, eSimka.

Detail lengkap tiap program (tabel reward, metode bayar, bukti bayar, exploitable surface, KYC) ada di `bug-bounty-tier-list-2026-12-14.md`.

Catatan jujur: bukti aktif membayar itu penghalang terbesar. Dari 40 program yang dicek dalam, cuma 4 yang bukti bayarnya kuat. Tier B katalog dan Tier C belum dicek metode bayar/bukti bayarnya, ditandai apa adanya di tiap kartu. Konfirmasi jalur bayar (PayPal, wire transfer, crypto, Wise) sebelum hunting serius. KYC gpp.

Koreksi dari policy resmi: Jumpseller Low $0 dan bayarnya PayPal only. Kernel private/invite-only via HackerOne, A8 Core submit diarahkan ke HackerOne.

## Cara pakai

Buka `index.html` di browser, atau deploy ke Vercel. Filter per tier dan per status ada di atas, plus kolom pencarian. Tiap program bisa diganti statusnya (Belum di-hunt, Lagi hunting, Ada temuan, Submitted, Paid, Duplikat, Skip) dan dikasih catatan.

Status dan catatan kesimpan di browser (localStorage), jadi data lo nggak ke mana-mana. Buat backup atau pindah browser, pakai tombol Export data (JSON) dan Import data di bawah.

## Deploy ke Vercel

1. Push folder ini ke repo GitHub.
2. Di Vercel, Add New Project, import repo-nya.
3. Framework Preset biarin Other, build command kosongin, output directory kosongin.
4. Deploy. Beres, nggak ada yang perlu di-build.

## Catatan

Hunting yang bener: baca aturan programnya sampai habis, tes cuma akun dan data sendiri, buktiin dampaknya end-to-end, dan jangan overclaim severity.
