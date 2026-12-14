# Tracker Bug Bounty Gua

Ini tracker hunting gua. Isinya program bug bounty self-hosted yang masih bisa ditembus, cukup sepi, peluang duplikat kecil. Sepi bukan karena programnya abal-abal, tapi biar nemu High pun nggak nabrak punya orang.

Total 123 program. Awalnya 9 shortlist, terus gua scrape bugbounty.fyi tanggal 14 Des 2026 (8.547 program self-hosted, yang Low-nya dibayar cash cuma 220), gua cek policy resminya satu-satu, jadilah tier list ini. Terakhir nambah 6 dari hasil dork sweep gua sendiri.

## Kriteria gua

- Self-hosted, bukan platform rame
- Scope banyak, reward jelas, Low minimal $50
- Bayar PayPal, wire, crypto, Wise — Web3 juga gpp
- KYC gpp
- Ada bukti dev-nya beneran bayar, bukan cuma tabel reward doang
- Yang beton gua hindari. UXCam contohnya, susah banget itu. Di tracker udah gua tandai merah
- VDP kecil yang hardening-nya udah rapi juga skip, buang waktu

## Tier

- **S (8)** — yang paling masuk akal buat di-hunt duluan. Foxy, Empire Flippers, Fintual, Aghanim, Loox, Forex Factory, Spectro Cloud. UXCam masuk sini juga tapi beton, jangan.
- **A (12)** — bagus, kurang dikit doang dari S.
- **B (48)** — layak. Sebagian udah gua cek dalam, sisanya masih data katalog.
- **C (46)** — cadangan. Data katalog, belum gua verifikasi metode bayar sama bukti bayarnya.
- **Shortlist awal (9)** — TapsIM, Care GP, beyondmemory, A8 Core, Orca Scan, Miter, Kernel, Jumpseller, eSimka.

Detail tiap program ada di `bug-bounty-tier-list-2026-12-14.md`.

Yang perlu diingat: bukti aktif membayar itu yang paling susah dicari. Dari 40 program yang gua cek dalam, cuma 4 yang bukti bayarnya kuat. Jadi sebelum hunting serius, konfirmasi dulu jalur bayarnya. Jangan udah capek-capek nemu bug, ternyata bayarnya nggak jelas.

Oh iya, Jumpseller Low-nya $0, bayar PayPal only. Kernel itu private invite-only lewat HackerOne, A8 Core juga submit-nya diarahkan ke HackerOne. Udah gua catat di kartunya masing-masing.

## Terakhir

Baca aturan programnya sampai habis sebelum mulai. Tes pakai akun sendiri. Buktiin dampaknya beneran jalan, jangan cuma teori. Severity jangan dilebih-lebihin, triager juga bisa ngitung.
