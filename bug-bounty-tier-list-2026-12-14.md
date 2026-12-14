
## Tier S (8 program)

### S1. Foxy (FoxyCart) — https://bugbounty.fyi/programs/foxy
- Top USD 2.500 | Low diskresioner/tidak dinyatakan | Tabel: C 900–2.500 / H 300–900 / M 100–300 USD | Scope None aset | First response 5 hari | Safe harbor full | Tracked tidak diketahui | CVE 0
- Bayar: PayPal, Wise, USDC — "We are able to pay out in USD via the following methods: PayPal, Wise, USDC"
- Bukti aktif membayar [SEDANG]: "We've paid researchers for valid findings since 2014"; HoF ±55 nama di foxy.io/security-hall-of-fame (arsip, tanpa tanggal/nominal)
- Exploitable: TINGGI — tenant storefront *.foxycart.com, checkout, admin, API OAuth, webhook, template kustom; cross-merchant = min P2
- KYC: Ringan: nama legal + negara + detail bayar, tanpa ID/tax form
- Catatan: Ack 5 hari kerja. Low (P4) diskresioner tanpa nominal; P3 $100–300. Program sejak 2014, permukaan lama mungkin sudah disentuh.
### S2. UXCam — https://bugbounty.fyi/programs/uxcam
- Top USD 1.000 | Low USD 50–USD 150 | Tabel: C 650–1.000 / H 300–650 / M 150–300 / L 50–150 USD | Scope 10 aset | First response 5 hari | Safe harbor partial | Tracked 2026-08-20 | CVE 0
- Bayar: PayPal (preferred), bank transfer — "Payments are made via PayPal (preferred). Bank transfers are available as an alternative."
- Bukti aktif membayar [KUAT]: HoF resmi uxcam.com/bug-bounty-hall-of-fame ±44 nama, "Last updated: 2026-11-18"
- Exploitable: TINGGI — wildcard *.uxcam.com/*.uxc.am/*.uxcam-storage.com, SDK mobile/web, dashboard multi-tenant data sesi, Data Access API; trial self-provision
- KYC: Tidak ada form KYC; pajak sendiri
- Catatan: Response 5 hari kerja. Safe harbor partial. HoF aktif = program hidup, belum rame platform.
### S3. Empire Flippers — https://bugbounty.fyi/programs/empire-flippers
- Top USD 3.000 | Low USD 200 | Tabel: C 3.000 / H 2.000 / M 1.000 / L 200 USD | Scope 3 aset | First response 3 hari | Safe harbor not_stated | Tracked 2026-10-13 | CVE 0
- Bayar: Bank transfer — "payout your bounty to your preferred bank account. Note that PayPal accounts are not supported."
- Bukti aktif membayar [KUAT]: "$19,750 rewarded – last reward: July 2026" di policy
- Exploitable: SEDANG–TINGGI — marketplace 2 sisi: upload bank statement/paspor/P&L, integrasi Plaid/GA/Amazon API, data bisnis tergating proof-of-funds; scope cuma 3 aset (api/app/WP)
- KYC: Wajib verify ID + bank atas nama sendiri
- Catatan: Response 3 hari. P1 $3.000/P2 $2.000/Low $200.
### S4. Fintual — https://bugbounty.fyi/programs/fintual
- Top USD 10.000 | Low USD 100–USD 249 | Tabel: C 5.000–9.999 / H 1.000–4.999 / M 250–999 / L 100–249 USD | Scope 7 aset | First response 5 hari | Safe harbor full | Tracked 2026-11-11 | CVE 0
- Bayar: PayPal (luar Chile) — "We will ask you for your paypal email, so we can make a transfer to your account."
- Bukti aktif membayar [SEDANG]: HoF fintual.com/hall-of-fame.txt ±64 entri bertanggal, terakhir 2025-09-07; ada blind XSS admin takeover 2025-07-21; tanpa nominal
- Exploitable: TINGGI — fintech 6 domain + app mobile, GraphQL, onboarding upload ID, referral, group goals; permukaan unauthenticated besar
- KYC: Luar Chile cukup email PayPal
- Catatan: Response 5 hari kerja. Top $10.000, Low $100–249. Policy terakhir update Mei 2024.
### S5. Aghanim — https://bugbounty.fyi/programs/aghanim-com
- Top USD 1.250 | Low USD 50 | Tabel: C 1.250 / H 550 / M 250 / L 50 USD | Scope 24 aset | First response 3 hari | Safe harbor full | Tracked 2026-11-12 | CVE 0
- Bayar: PayPal/bank transfer — "Rewards are denominated and paid in USD via PayPal or bank transfer."
- Bukti aktif membayar [NOL]: Tidak ada HoF/nama/nominal publik; program launch 8 Mei 2026
- Exploitable: TINGGI SEKALI — 24 aset, wildcard tenant *.aghanim.app, upload.aghanim.com, checkout/pay, s2s-api, webhook replay & cross-tenant eksplisit in-scope, SDK Android/Unity
- KYC: W-8BEN non-US sebelum payout
- Catatan: Response 3 hari kerja, full safe harbor. Cap $1.250. Backing Bessemer/Point72/QED. Sepi, anti-duplikat bagus; risiko belum terbukti bayar.
### S6. Loox — https://bugbounty.fyi/programs/loox
- Top USD 2.000 | Low maks USD 200 | Tabel: C 1.000–2.000 / H 500–1.000 / M 200–500 / L maks 200 USD | Scope 5 aset | First response tidak dinyatakan | Safe harbor full | Tracked 2026-11-16 | CVE 0
- Bayar: Belum dinyatakan — "Eligible submissions may receive monetary compensation"; Low "Up to $200 or Hall of Fame recognition"
- Bukti aktif membayar [LEMAH]: HoF dijanjikan tapi halaman HoF kosong saat dicek (tanpa nama/tanggal/nominal)
- Exploitable: TINGGI — Shopify app multi-tenant: widget storefront merchant (stored XSS lintas-tenant), upload foto/video review, referral/discount, API+webhook
- KYC: Tidak dinyatakan
- Catatan: 130K+ brand. Konfirmasi metode bayar ke bug-bounty@loox.io sebelum hunt besar. Sepi.
### S7. Forex Factory — https://bugbounty.fyi/programs/forexfactory-com
- Top USD 10.000 | Low USD 100–USD 250 | Tabel: C 5.000–10.000 / H 2.500–5.000 / M 250–1.000 / L 100–250 USD | Scope 8 aset | First response tidak dinyatakan | Safe harbor not_stated | Tracked 2026-11-11 | CVE 0
- Bayar: Belum dinyatakan di policy
- Bukti aktif membayar [KUAT]: Tabel Recent Bounty Rewards: 10 entri 28 Sep–10 Des 2026 nama+tanggal+nominal, mis. "Dec 10, 2026 | kenjisubagja from Indonesia | Medium | $2,500"; bayar di atas tabel
- Exploitable: TINGGI — 4 wildcard (forexfactory/cryptocraft/energyexch/metalsmine), forum UGC raksasa, Trade Explorer link broker; exclusion IDOR/CSRF lebar
- KYC: Tidak dinyatakan
- Catatan: RAME: 10 reward/2,5 bulan, hunter sama dibayar 2x/4 hari. Top $10.000 Low $100–250. Masuk dengan ekspektasi kompetisi.
### S8. Spectro Cloud — https://bugbounty.fyi/programs/spectro-cloud
- Top USD 500 | Low maks USD 75 | Tabel: C maks 500 / H maks 250 / M maks 100 / L maks 75 USD | Scope 5 aset | First response 3 hari | Safe harbor not_stated | Tracked 2026-08-21 | CVE 0
- Bayar: Via RAMP payment platform — "can process payments only to accounts located in countries supported by the RAMP payment platform" (cek Indonesia di daftar RAMP)
- Bukti aktif membayar [KUAT (aktivitas)]: Whitehat Honor Board: 4 nama 2026, ±22 entri 2025, ±36 entri 2023–24; tanpa nominal
- Exploitable: TINGGI scope, sulit akses — *.spectrocloud.com + *.kairos.io wildcard, Palette K8s enterprise; bukan tenant yang gampang dibuat akunnya
- KYC: W-8BEN non-US wajib
- Catatan: Response 3 hari kerja. Top $500 Low maks $75. Agak rame, anti-duplikat lebih lemah.

## Tier A (12 program)

### A1. betterteam — https://bugbounty.fyi/programs/betterteam
- Top USD 2.000 | Low USD 50–USD 150 | Tabel: C 1.000–2.000 / H 400–800 / M 150–400 / L 50–150 USD | Scope 13 aset | First response 5 hari | Safe harbor not_stated | Tracked 2026-10-25 | CVE 0
- Bayar: PayPal/bank transfer — "We pay rewards in US dollars by PayPal or bank transfer"
- Bukti aktif membayar [NOL]: Program baru dibuka 22 Okt 2026; belum ada HoF/payout
- Exploitable: TINGGI — ATS dashboard+API, files.betterteam.com (resume), career site per-tenant, old app/API, job feed, stored XSS ke staff tools dibayar; ada known-issues list
- KYC: Data pembayaran+pajak, cek sanksi
- Catatan: Response 5 hari kerja, scope 13, top $2.000 Low $50–150. Sepi banget; risiko first-payer.
### A2. Octopus — https://bugbounty.fyi/programs/octopus-self
- Top USD 2.000 | Low USD 25–USD 50 | Tabel: C 500–2.000 / H 200–500 / M 50–200 / L 25–50 USD | Scope 7 aset | First response 3 hari | Safe harbor full | Tracked 2026-11-09 | CVE 0
- Bayar: Bank transfer/PayPal — "Payouts are made via bank transfer or PayPal once a fix has been verified."
- Bukti aktif membayar [LEMAH]: HoF resmi kosong: "No reports yet. Be the first"
- Exploitable: SEDANG–TINGGI — code review cloud: subdomain, public API, auth/session, billing, org; integrasi GitHub/Bitbucket/AI
- KYC: Tidak dinyatakan
- Catatan: Response 3 hari kerja, scope 7, top $2.000 Low $25–50. Anti-duplikat terbaik; kredibilitas belum terbukti.
### A3. DRIVUNO — https://bugbounty.fyi/programs/drivuno
- Top EUR 5.000 | Low EUR 50–EUR 150 | Tabel: C 1.500–5.000 / H 500–1.500 / M 150–500 / L 50–150 EUR | Scope 5 aset | First response 3 hari | Safe harbor full | Tracked 2026-11-17 | CVE 0
- Bayar: Bank transfer EUR — "Rewards are paid in EUR by bank transfer after triage and fix."
- Bukti aktif membayar [LEMAH]: Janji kredit security changelog + bonus €50 first report; changelog gagal dibuka (429), belum terverifikasi
- Exploitable: TINGGI — zero-knowledge storage: REST API, signed webhooks, MFA/passkey, share links, Rooms, team invites/key rotation
- KYC: Tidak dinyatakan
- Catatan: Response 3 hari kerja, scope 5, top €5.000 Low €50–150. Verifikasi kredibilitas perusahaan dulu.
### A4. Dashverse — https://bugbounty.fyi/programs/dashverse
- Top USD 600 | Low maks USD 50 | Tabel: C maks 600 / H maks 300 / M maks 100 / L maks 50 USD | Scope 9 aset | First response 2 hari | Safe harbor full | Tracked 2026-11-18 | CVE 0
- Bayar: Belum dinyatakan (time to bounty 14 hari kerja, payout target 30 hari)
- Bukti aktif membayar [NOL]: Tidak ada HoF/nama/payout
- Exploitable: TINGGI — 7 domain + 3 app mobile (Dashtoon/DashReels/Shortfree), creator content, studio, auth/upload/API
- KYC: Berat: mungkin ID + W-8BEN + dokumen AML/sanksi
- Catatan: Response 2 hari kerja, scope 9, top $600 Low maks $50. Konfirmasi metode bayar dulu.
### A5. Absorb — https://bugbounty.fyi/programs/absorb
- Top USD 5.000 | Low USD 100–USD 500 | Tabel: C 5.000 / H 1.000–5.000 / M 500–1.000 / L 100–500 USD | Scope 8 aset | First response tidak dinyatakan | Safe harbor not_stated | Tracked 2026-09-07 | CVE 0
- Bayar: Belum dinyatakan — "paid within ninety (90) days following validation"
- Bukti aktif membayar [NOL]: Tidak ada HoF/nama/payout di PDF policy
- Exploitable: TINGGI — LMS enterprise 8 domain incl. 2 produk akuisisi (Together, Koantic); upload/import kursus SCORM, HRIS/SSO, role admin-learner
- KYC: Mungkin ID + dokumen pajak
- Catatan: Response tidak dinyatakan, scope 8, top $5.000+ Low $100–500. Kredibilitas terkuat (PE, valuasi >$500M). Satu email konfirmasi metode bayar bisa naikkan tier.
### A6. HealthAtom — https://bugbounty.fyi/programs/healthatom
- Top USD 2.500 | Low maks USD 50 | Tabel: C maks 2.500 / H maks 500 / M maks 150 / L maks 50 USD | Scope 8 aset | First response 5 hari | Safe harbor full | Tracked 2026-11-07 | CVE 0
- Bayar: PayPal (asing) — "We will request your PayPal email address and a signed NDA"
- Bukti aktif membayar [NOL]: Tidak ada HoF/payout
- Exploitable: TINGGI di kertas — healthtech 8 domain, multi-tenant klinik, upload data pasien; trial self-service tidak jelas
- KYC: NDA wajib
- Catatan: Response 5 hari kerja, scope 8, top $2.500 Low $50. Cek bisa bikin akun sendiri dulu.
### A7. Hivenet — https://bugbounty.fyi/programs/hivenet
- Top USD 500 | Low USD 50 | Tabel: C 500 / H 250 / M 100 / L 50 USD | Scope 15 aset | First response 5 hari | Safe harbor full | Tracked 2026-08-25 | CVE 0
- Bayar: Bank transfer — "Rewards are paid in USD via bank transfer or another mutually agreed method."
- Bukti aktif membayar [NOL]: Hanya janji public credit; HoF tidak terkonfirmasi
- Exploitable: TINGGI — cloud storage/file share/compute: app semua platform, web app, compute console; tenant isolation/container escape
- KYC: Tidak ada form; umur legal + sanksi
- Catatan: Response 5 hari kerja, scope 15. FAQ reward Critical $1.000/Low $100 (lebih tinggi dari katalog). Email submit inkonsisten di policy.
### A8. Billie — https://bugbounty.fyi/programs/billie
- Top EUR 500 | Low EUR 50 | Tabel: H 200 / M 100 / L 50 EUR | Scope 19 aset | First response 2 hari | Safe harbor full | Tracked 2026-09-07 | CVE 0
- Bayar: Belum dinyatakan; reward diskresioner — "Rewards are voluntary and are not guaranteed"
- Bukti aktif membayar [NOL]: Tidak ada HoF/nama/payout
- Exploitable: TINGGI di kertas — B2B BNPL 19 aset, portal/partners/demo wildcard, logika kredit; akun merchant butuh onboarding bisnis; staging kontradiktif out-of-scope
- KYC: Tidak dinyatakan
- Catatan: Response 2 hari kerja, scope 19, Critical from €500, Low €50. Kredibel (BaFin, Series C $100M) tapi reward kecil/diskresioner.
### A9. Tribepad — https://bugbounty.fyi/programs/tribepad-self
- Top GBP 300 | Low GBP 25–GBP 50 | Tabel: C maks 300 / H 175–250 / M 75–150 / L 25–50 GBP | Scope 5 aset | First response 2 hari | Safe harbor partial | Tracked 2026-11-07 | CVE 0
- Bayar: Bank transfer — "Rewards are paid via bank transfer and require an invoice"
- Bukti aktif membayar [NOL]: Tidak ada HoF/payout
- Exploitable: SEDANG–TINGGI — ATS multi-role candidate/recruiter, file upload, IDOR/privesc; Groups/Messages + CSRF/blind excluded
- KYC: Invoice wajib (nama, bank detail)
- Catatan: Response 2 hari kerja, scope 5, top £300 Low £25–50.
### A10. CleanShot — https://bugbounty.fyi/programs/cleanshot-com
- Top USD 4.000 | Low USD 100–USD 500 | Tabel: C maks 4.000 / H 1.000–2.000 / M 500–1.000 / L 100–500 USD | Scope 19 aset | First response tidak dinyatakan | Safe harbor full | Tracked 2026-08-21 | CVE 0
- Bayar: Belum dinyatakan
- Bukti aktif membayar [NOL]: Tidak ada HoF/payout; tanpa komitmen response time
- Exploitable: TINGGI — app macOS + Cloud upload/share/komentar, custom domain, license, *.cleanshot.cloud, Slack app
- KYC: Tidak dinyatakan
- Catatan: Scope 19 (8 wildcard), top $4.000 Low $100–500 (Low royal). Konfirmasi metode bayar ke security@cleanshot.com dulu.
### A11. DoiT — https://bugbounty.fyi/programs/doit
- Top USD 10.000 | Low USD 100–USD 999 | Tabel: C 5.000–10.000 / H 2.500–4.999 / M 1.000–2.499 / L 100–999 USD | Scope 6 aset | First response tidak dinyatakan | Safe harbor not_stated | Tracked 2026-10-13 | CVE 0
- Bayar: Belum dinyatakan; program "experimental and discretionary"
- Bukti aktif membayar [NOL]: Tidak ada HoF/payout; vuln known-internal = tidak dibayar
- Exploitable: TINGGI — 3 wildcard, platform multi-tenant pegang akses cloud customer, Flexsave, PerfectScale K8s; TAPI "We do not provide test accounts"
- KYC: Tidak dinyatakan
- Catatan: Scope 6, top $10.000 Low $100–999. Kredibilitas sangat kuat; biaya masuk tinggi tanpa akun.
### A12. Five Digital Solutions — https://bugbounty.fyi/programs/five-digital-solutions
- Top SAR 3.000 | Low SAR 60–SAR 150 | Tabel: C 1.500–3.000 / H 600–1.500 / M 150–600 / L 60–150 SAR | Scope 4 aset | First response 2 hari | Safe harbor full | Tracked 2026-12-13 | CVE 0
- Bayar: Bank transfer — "By bank transfer, once the fix is confirmed."
- Bukti aktif membayar [SEDANG]: HoF 2 nama tanpa tanggal/nominal (Zerouseth, Ayman Amer)
- Exploitable: SEDANG–TINGGI — wildcard *.five.sa + *.learn.sa, marketplace tutoring 2 sisi (booking, live class, pembayaran, messaging)
- KYC: Tidak dinyatakan; anyone anywhere
- Catatan: Response 2 hari kerja, scope 4–6, top SAR 3.000 Low SAR 60–150. Kredibilitas perusahaan tipis.

## Tier B (45 program)

- **NodeBB** (https://bugbounty.fyi/programs/nodebb) | Top USD 256 | Low maks USD 32 | Scope 17 | Resp 1 hari | Harbor not_stated | Bayar: Belum dinyatakan | Bukti bayar: [NOL] Tidak ada HoF/payout
- **Owl Browser** (https://bugbounty.fyi/programs/owl-browser) | Top USD 5.000 | Low maks USD 1.000 | Scope 9 | Resp 3 hari | Harbor full | Bayar: Bank transfer/PayPal | Bukti bayar: [LEMAH] HoF ada tapi kosong, nol nama
- **CubePath** (https://bugbounty.fyi/programs/cubepath) | Top USD 1.000 | Low USD 25 | Scope 8 | Resp 3 hari | Harbor full | Bayar: Belum dinyatakan | Bukti bayar: [NOL] Tidak ada HoF/payout
- **Wallbox** (https://bugbounty.fyi/programs/wallbox) | Top USD 500 | Low maks USD 50 | Scope 10 | Resp 5 hari | Harbor full | Bayar: Belum dinyatakan | Bukti bayar: [NOL] Tidak ada HoF/payout
- **AccountKings** (https://bugbounty.fyi/programs/accountkings) | Top USD 600 | Low USD 15–USD 35 | Scope 9 | Resp 2 hari | Harbor full | Bayar: Belum dinyatakan | Bukti bayar: [NOL] Tidak ada HoF/payout
- **Nomba** (https://bugbounty.fyi/programs/nomba) | Top USD 250 | Low USD 10 | Scope 6 | Resp 2 hari | Harbor full | Bayar: Belum dinyatakan | Bukti bayar: [NOL] Tidak ada HoF/payout; reward dipotong Okt 2026 (Critical $500→$250)
- **Spark** (https://bugbounty.fyi/programs/spark-self-2) | Top USD 3.000 | Low maks USD 100 | Scope 9 | Resp tidak dinyatakan | Harbor full | Bayar: Belum dinyatakan; reward diskresioner | Bukti bayar: [NOL] Tidak ada HoF/payout
- **AnalyzeMyCalls** (https://bugbounty.fyi/programs/analyzemycalls) | Top USD 250 | Low USD 10–USD 25 | Scope 5 | Resp 1 hari | Harbor full | Bayar: Belum dinyatakan | Bukti bayar: [NOL] Tidak ada HoF/payout
- **Piwik Pro** (https://bugbounty.fyi/programs/piwik-pro-self) | Top USD 3.000 | Low maks USD 250 | Scope 5 | Resp 5 hari | Harbor full | Bayar: PayPal | Bukti bayar: [NOL] Tidak ada HoF/payout
- **CoderPad** (https://bugbounty.fyi/programs/coderpad-io) | Top USD 500 | Low maks USD 50 | Scope 7 | Resp tidak dinyatakan | Harbor not_stated | Bayar: Voucher Tremendous (opsi PayPal/virtual debit/gift card) | Bukti bayar: [SEDANG] HoF 32 nama tanpa tanggal/nominal
- **Appy Pie LLP** (https://bugbounty.fyi/programs/appy-pie-llp) | Top USD 1.000 | Low USD 10–USD 50 | Scope 6 | Resp tidak dinyatakan | Harbor not_stated | Bayar: Belum dinyatakan; diskresioner, pajak India, hanya ke penandatangan NDA | Bukti bayar: [NOL] Tidak ada HoF/payout
- **Spark Hire** (https://bugbounty.fyi/programs/spark-hire) | Top USD 500 | Low maks USD 25 | Scope 6 | Resp tidak dinyatakan | Harbor not_stated | Bayar: Belum dinyatakan; dibayar setelah fix + konfirmasi peneliti (Low s.d. 120 hari) | Bukti bayar: [NOL] Tidak ada HoF/payout
- **Porkbun** (https://bugbounty.fyi/programs/porkbun) | Top USD 750 | Low maks USD 100 | Scope 8 | Resp tidak dinyatakan | Harbor not_stated | Bayar: PayPal | Bukti bayar: [LEMAH] Tidak ada HoF; klausul fix-bypass mengimplikasikan pernah membayar | RAME
- **Ierahkwa** (https://bugbounty.fyi/programs/ierahkwa) | Top USD 50.000 | Low USD 500–USD 1.000 | Scope 10 | Resp 1 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Digiteal** (https://bugbounty.fyi/programs/digiteal) | Top EUR 2.000 | Low maks EUR 50 | Scope 20 | Resp 7 hari | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Ticket9 Event Tech Private Limited** (https://bugbounty.fyi/programs/ticket9-event-tech-private-limited) | Top USD 150 | Low USD 19–USD 29 | Scope 24 | Resp 7 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Yarbo** (https://bugbounty.fyi/programs/yarbo) | Top USD 15.000 | Low USD 100–USD 150 | Scope 11 | Resp 7 hari | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Tiquo** (https://bugbounty.fyi/programs/tiquo) | Top GBP 10.000 | Low GBP 10–GBP 50 | Scope 10 | Resp 10 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Luel** (https://bugbounty.fyi/programs/luel) | Top USD 25.000 | Low maks USD 500 | Scope 7 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **bayria** (https://bugbounty.fyi/programs/bayria-app) | Top USD 25.000 | Low maks USD 400 | Scope 5 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **UPVED** (https://bugbounty.fyi/programs/upved) | Top USD 2.500 | Low USD 50–USD 150 | Scope 4 | Resp 3 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **alwaysdata** (https://bugbounty.fyi/programs/alwaysdata-self) | Top EUR 500 | Low maks EUR 50 | Scope 9 | Resp 10 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Finrock** (https://bugbounty.fyi/programs/finrock) | Top USD 500 | Low maks USD 100 | Scope 4 | Resp 2 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **LunoVPN** (https://bugbounty.fyi/programs/lunovpn) | Top USD 300 | Low USD 25–USD 50 | Scope 4 | Resp 2 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **TopX** (https://bugbounty.fyi/programs/topx) | Top USD 2.600 | Low USD 75–USD 175 | Scope 2 | Resp 2 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Futura** (https://bugbounty.fyi/programs/futura) | Top USD 2.500 | Low USD 50 | Scope 6 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Aspora** (https://bugbounty.fyi/programs/aspora) | Top USD 1.000 | Low maks USD 50 | Scope 3 | Resp 3 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Onidel** (https://bugbounty.fyi/programs/onidel) | Top USD 500 | Low USD 25–USD 50 | Scope 4 | Resp 3 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Adam** (https://bugbounty.fyi/programs/adam) | Top USD 100 | Low maks USD 10 | Scope 5 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Kredivo** (https://bugbounty.fyi/programs/kredivo) | Top IDR 5.000.000 | Low maks IDR 500.000 | Scope 16 | Resp tidak dinyatakan | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam) | RAME
- **FireXCore** (https://bugbounty.fyi/programs/firexcore) | Top USD 1.500 | Low USD 50–USD 100 | Scope 6 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **UCloud** (https://bugbounty.fyi/programs/ucloud) | Top CNY 3.000 | Low CNY 50–CNY 100 | Scope 3 | Resp 2 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Route4Me** (https://bugbounty.fyi/programs/route4me) | Top USD 10.000 | Low USD 100–USD 500 | Scope 6 | Resp 3 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam) | RAME
- **Kashable** (https://bugbounty.fyi/programs/kashable) | Top USD 1.000 | Low USD 50–USD 100 | Scope 2 | Resp 3 hari | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Keboola** (https://bugbounty.fyi/programs/keboola) | Top USD 500 | Low maks USD 50 | Scope 6 | Resp 14 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **CoderPad and CodinGame** (https://bugbounty.fyi/programs/codingame-com) | Top USD 500 | Low maks USD 50 | Scope 6 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **KAPIVA** (https://bugbounty.fyi/programs/kapiva) | Top INR 10.000 | Low INR 1.000–INR 2.000 | Scope 4 | Resp 3 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **OEN** (https://bugbounty.fyi/programs/oen) | Top TWD 100.000 | Low TWD 500–TWD 3.000 | Scope 4 | Resp 5 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Fyers** (https://bugbounty.fyi/programs/fyers) | Top INR 50.000 | Low maks INR 5.000 | Scope 3 | Resp 3 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Readdle Limited** (https://bugbounty.fyi/programs/readdle-limited) | Top USD 3.000 | Low maks USD 100 | Scope 4 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **CodeRabbit** (https://bugbounty.fyi/programs/coderabbit) | Top USD 20.000 | Low USD 100–USD 500 | Scope 2 | Resp 3 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam) | RAME
- **TextJam** (https://bugbounty.fyi/programs/textjam) | Top USD 1.500 | Low USD 50–USD 200 | Scope 0 | Resp 2 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Hivelocity** (https://bugbounty.fyi/programs/hivelocity) | Top USD 1.500 | Low maks USD 100 | Scope 6 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Fluix** (https://bugbounty.fyi/programs/fluix) | Top USD 1.500 | Low maks USD 100 | Scope 4 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Nozbe** (https://bugbounty.fyi/programs/nozbe) | Top USD 800 | Low USD 30 | Scope 4 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)

## Tier C (43 program)

- **Brick Owl** (https://bugbounty.fyi/programs/brick-owl) | Top GBP 5.000 | Low GBP 100–GBP 200 | Scope 3 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Zoviz** (https://bugbounty.fyi/programs/zoviz) | Top USD 1.000 | Low USD 50–USD 150 | Scope 2 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Upflow** (https://bugbounty.fyi/programs/upflow) | Top USD 700 | Low maks USD 30 | Scope 4 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Scanii** (https://bugbounty.fyi/programs/scanii) | Top USD 500 | Low USD 100 | Scope 2 | Resp 2 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **KlickTipp** (https://bugbounty.fyi/programs/klicktipp) | Top EUR 1.500 | Low maks EUR 100 | Scope 3 | Resp 7 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Passwd** (https://bugbounty.fyi/programs/passwd) | Top USD 1.500 | Low USD 100 | Scope 5 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Knapp** (https://bugbounty.fyi/programs/knapp) | Top EUR 1.000 | Low maks EUR 100 | Scope 2 | Resp tidak dinyatakan | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **TinySEO** (https://bugbounty.fyi/programs/tinyseo) | Top USD 1.000 | Low maks USD 50 | Scope 2 | Resp 3 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Screener** (https://bugbounty.fyi/programs/screener) | Top INR 50.000 | Low INR 1.000–INR 5.000 | Scope 2 | Resp 3 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **MSPbots** (https://bugbounty.fyi/programs/mspbots) | Top USD 300 | Low maks USD 50 | Scope 2 | Resp 5 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **GOFRUGAL** (https://bugbounty.fyi/programs/gofrugal) | Top USD 250 | Low maks USD 25 | Scope 4 | Resp 5 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Livesport** (https://bugbounty.fyi/programs/livesport) | Top USD 2.000 | Low maks USD 200 | Scope 2 | Resp 35 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **BisectHosting** (https://bugbounty.fyi/programs/bisecthosting-com) | Top USD 2.000 | Low maks USD 100 | Scope 4 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **iCabbi** (https://bugbounty.fyi/programs/icabbi) | Top EUR 5.000 | Low EUR 100–EUR 250 | Scope 1 | Resp 5 hari | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Hosting Ukraine** (https://bugbounty.fyi/programs/hosting-ukraine) | Top USD 1.000 | Low maks USD 150 | Scope 4 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **KaziQuest Ltd.** (https://bugbounty.fyi/programs/kaziquest-ltd) | Top USD 100 | Low maks USD 25 | Scope 0 | Resp 3 hari | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **stormrake** (https://bugbounty.fyi/programs/stormrake) | Top AUD 5.000 | Low AUD 50–AUD 300 | Scope 2 | Resp 10 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Shockbyte** (https://bugbounty.fyi/programs/shockbyte) | Top USD 3.000 | Low maks USD 100 | Scope 3 | Resp 7 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Wonderful Systems Ltd.** (https://bugbounty.fyi/programs/wonderful-systems-ltd) | Top USD 10.000 | Low maks USD 200 | Scope 1 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Tradeit.gg** (https://bugbounty.fyi/programs/tradeit-gg) | Top USD 5.000 | Low USD 100 | Scope 0 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Borderless AI** (https://bugbounty.fyi/programs/borderless-ai) | Top USD 600 | Low maks USD 25 | Scope 3 | Resp 60 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **X-VPN** (https://bugbounty.fyi/programs/x-vpn) | Top USD 500 | Low maks USD 50 | Scope 1 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Bloomsbury Health** (https://bugbounty.fyi/programs/bloomsbury-health) | Top USD 4.500 | Low USD 175–USD 225 | Scope 0 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **classid.io** (https://bugbounty.fyi/programs/classid-io) | Top EUR 250 | Low maks EUR 50 | Scope 1 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Inovcares** (https://bugbounty.fyi/programs/inovcares) | Top USD 200 | Low maks USD 25 | Scope 0 | Resp 3 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Appcharge** (https://bugbounty.fyi/programs/appcharge) | Top USD 2.000 | Low maks USD 100 | Scope 2 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Bouncer Sp. z.o.o (LTD)** (https://bugbounty.fyi/programs/bouncer-sp-z-o-o-ltd) | Top USD 1.000 | Low USD 50 | Scope 0 | Resp 5 hari | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Networking Technology, Inc. dba RXNT** (https://bugbounty.fyi/programs/networking-technology-inc-dba-rxnt) | Top USD 700 | Low maks USD 100 | Scope 2 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **ACT Fibernet** (https://bugbounty.fyi/programs/act-fibernet) | Top INR 25.000 | Low maks INR 5.000 | Scope 0 | Resp 5 hari | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Whatfix** (https://bugbounty.fyi/programs/whatfix) | Top USD 1.000 | Low maks USD 100 | Scope 7 | Resp tidak dinyatakan | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam) | RAME
- **PingCAP** (https://bugbounty.fyi/programs/pingcap) | Top USD 5.000 | Low USD 100 | Scope 8 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam) | RAME
- **VPN Super** (https://bugbounty.fyi/programs/vpn-super) | Top USD 1.000 | Low maks USD 100 | Scope 1 | Resp 30 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Whop** (https://bugbounty.fyi/programs/whop) | Top USD 5.000 | Low USD 50–USD 250 | Scope 0 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Birdview** (https://bugbounty.fyi/programs/birdview) | Top USD 500 | Low USD 10–USD 30 | Scope 0 | Resp tidak dinyatakan | Harbor partial | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **PocketRN** (https://bugbounty.fyi/programs/pocketrn) | Top USD 500 | Low USD 50 | Scope 1 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Authorium** (https://bugbounty.fyi/programs/authorium) | Top USD 300 | Low maks USD 100 | Scope 1 | Resp 10 hari | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Parabol** (https://bugbounty.fyi/programs/parabol) | Top USD 500 | Low maks USD 50 | Scope 0 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **PotatoVPN** (https://bugbounty.fyi/programs/potatovpn) | Top USD 500 | Low maks USD 50 | Scope 0 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Wonderchat** (https://bugbounty.fyi/programs/wonderchat) | Top USD 500 | Low USD 25–USD 50 | Scope 0 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **LemonCloud** (https://bugbounty.fyi/programs/lemoncloud) | Top USD 100 | Low maks USD 25 | Scope 0 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **ClickTime** (https://bugbounty.fyi/programs/clicktime) | Top ? | Low USD 25 | Scope 0 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam)
- **Kagi** (https://bugbounty.fyi/programs/kagi) | Top USD 1.000 | Low USD 50–USD 100 | Scope 1 | Resp 2 hari | Harbor full | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam) | RAME
- **Smackdab** (https://bugbounty.fyi/programs/smackdab) | Top USD 200 | Low maks USD 25 | Scope 2 | Resp tidak dinyatakan | Harbor not_stated | Bayar: belum dicek | Bukti bayar: belum ada bukti ketemu (belum dicek dalam) | RAME

## Gugur di cek dalam

- **ChicksGold** (https://bugbounty.fyi/programs/chicksgold): bayar platform balance (gagal kriteria) + prod passive-only
- **Host Africa (Pty) Ltd, trading as HostAfrica** (https://bugbounty.fyi/programs/hostafrica-self): program ON HOLD, laporan baru tidak diterima
- **Happeo** (https://bugbounty.fyi/programs/happeo): tutup s.d. 10 Jan 2027 + KYC berat + bukti bayar nol
- **BlancVPN** (https://bugbounty.fyi/programs/blancvpn): reward $50K tidak kredibel, nol bukti, metode gelap, surface sempit
- **Abhieo** (https://bugbounty.fyi/programs/abhieo): bayar saldo wallet + KYC India-only
- **Fusiora** (https://bugbounty.fyi/programs/fusiora): saldo bonus maks 50% withdrawable + client area dikecualikan
- **Skybriz** (https://bugbounty.fyi/programs/skybriz): terindikasi pause sejak 18 Jun 2026 + reward receh + nol bukti