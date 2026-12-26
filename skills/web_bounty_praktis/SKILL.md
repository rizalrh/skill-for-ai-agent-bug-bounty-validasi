# Web Bug Bounty — Practical Methodology (Burp/mitmproxy, IDOR/XSS/Auth Bypass)

Practical web bug-bounty methodology untuk program fee $0. Companion skill, bukan pengganti:
selalu jalankan `bounty_eligibility_cost_gate` dulu, lalu `bug_bounty_hunt`.
Aturan Rizal menang atas konflik: program resmi + scope jelas, fee submit $0,
verify policy & duplicate, proven PoC sebelum submission, evidence screenshot segera,
submit sekali, no follow-up, no fake account, no out-of-scope testing.

## 1. Tools: Burp Suite / mitmproxy

Keduanya proxy intersepsi: browser → proxy → server. Semua request/response
bisa dilihat, diulang, dan diubah sebelum diteruskan. Itu inti hunt web.

- **Burp Suite Community (gratis)**: Proxy (tangkap/ubah), Repeater (ulang request
  dengan ubahan, alat utama), Intruder (fuzzing terbatas di versi gratis),
  Decoder, Comparer, Logger/HTTP history, Target sitemap. Cukup untuk IDOR/XSS/auth.
- **mitmproxy (gratis, open source)**: `mitmproxy` (TUI), `mitmweb` (web UI),
  `mitmdump` (CLI/script Python). Ringan, enak di terminal/VM, bisa script addon
  untuk ubah request otomatis. Di VM ini lebih praktis daripada Burp GUI.
- Setup dasar: arahkan browser ke proxy 127.0.0.1:8080 (Burp) / :8080 (mitmproxy),
  pasang CA cert proxy di browser agar HTTPS terbaca. Hanya untuk target in-scope
  dan test account sendiri.
- Alur kerja harian: jelajahi aplikasi normal dulu (petakan fitur & role) →
  tandai request menarik di history → kirim ke Repeater → ubah satu variabel
  sekali jalan → bandingkan response (status, panjang, isi).
- Hormati rate limit program; scanner agresif hanya bila program mengizinkan.
  Manual + Repeater dulu, otomasi belakangan.

## 2. Core vulnerability classes

### IDOR (Insecure Direct Object Reference)
- Pola: `/api/users/123`, `?id=`, `invoice_id`, UUID di URL/body/header.
- Uji: buat 2 test account sendiri (A dan B). Ambil ID objek milik B, minta dengan
  sesi A. Kalau data B terbaca/terubah → IDOR. Ganti juga ID di body JSON,
  bukan cuma URL. Cek metode lain (GET aman, PUT/DELETE mungkin tidak).
- Evidence: request+response A mengakses data B, screenshot segera, ID disamarkan
  secukupnya. Jangan akses data real user; cukup test account sendiri.
- Sering lolos karena cek otorisasi hanya di UI, bukan di API.

### XSS (Cross-Site Scripting)
- Jenis: reflected (payload di URL langsung balik), stored (tersimpan, kena
  pengguna lain — lebih berat), DOM (di JavaScript sisi klien).
- Uji aman: marker unik dulu (mis. `xss12345`), lihat di konteks apa ia muncul
  (HTML, atribut, JS, URL), baru payload sesuai konteks. PoC standar
  `alert(document.domain)` di akun/lingkungan uji.
- Perhatikan encoding/escaping, CSP, dan sanitizer. XSS yang butuh interaksi
  korban + CSP ketat sering diturunkan severity-nya; stored di panel admin naik.
- Self-XSS (hanya kena diri sendiri) umumnya tidak dibayar.

### Auth bypass
- Area: login, reset password, OTP, sesi/token, role/privilege, OAuth/SSO.
- Uji: akses endpoint admin dengan sesi user biasa; ubah role/claim di token
  bila tidak terverifikasi; reset token bisa dipakai ulang / tidak kedaluwarsa /
  bisa ditebak; OTP tanpa rate-limit; parameter `user_id`/`role` di body yang
  dipercaya server; endpoint lupa cek sesi sama sekali.
- Evidence: dari test account level rendah mencapai data/fungsi level tinggi.
  Jangan brute-force akun orang; uji hanya akun sendiri, pelan-pelan.

## 3. Training labs: PortSwigger Academy

- Web Security Academy (portswigger.net/web-security): gratis, lab interaktif
  per topik, materi resmi pembuat Burp. Urutan belajar yang masuk akal:
  1. Access control & IDOR
  2. Authentication
  3. XSS (reflected → stored → DOM)
  4. SQL injection dasar, SSRF, business logic
- Kerjakan lab sampai paham pola, bukan hafal payload. Catat pola tiap lab:
  di mana cek hilang, request apa yang diubah, response apa yang memevidencekan.
- Lab adalah tempat latihan sah; pola yang sama baru dipakai di program resmi.

## 4. Target selection: program fee $0

- Gate dulu (`bounty_eligibility_cost_gate`): fee submit/deposit/gas/tools
  harus terverifikasi $0 di halaman/form resmi program, bukan dari agregator.
- Baca scope persis: aset in-scope, out-of-scope, severity yang dibayar,
  scanner/rate policy, AI-report policy, KYC phase apa, reputasi minimum,
  rute submit masih hidup. Wildcard bukan izin blanket.
- Prioritas attack surface yang sering terlewat bila in-scope: dev/staging/admin/
  backup/debug, API lama (v1), endpoint mobile.
- Recon hanya in-scope: subdomain, fingerprint, endpoint discovery, JS analysis,
  dorking — sesuai aturan program, bukan default tool.
- Fresh-program heuristic (dari riset bounty-web2-60hari, 22 Des 2026): program
  self-hosted kecil berumur <60 hari cenderung belum padat duplicate. Sumber
  discovery: tracker publik (bugbounty.fyi, keiko-radar), halaman program resmi,
  Wayback Machine, RDAP. Nilai bukti umur bergradasi: tanggal efektif/publish
  resmi = bukti kuat; first archive capture dan security.txt Expires−1 tahun =
  petunjuk lemah, bukan bukti. Daftar target hasil riset bersifat snapshot
  bertanggal — re-verify gate, reward cash vs credit/voucher, dan status program
  (program bisa tutup, mis. Hookdeck tutup 18 Des 2026) sebelum claim project
  layak; tracker publik berarti duplicate risk belum terukur.

## 5. Policy & duplicate verification

- Sebelum hunt: known issues, disclosed reports, changelog/advisory, PR publik
  yang memperbaiki bug sama. PR fix publik membunuh novelty.
- Sebelum submit: ulangi cek duplicate (draft yang menunggu bisa keduluan).
- Satu bug, satu report, satu severity, dari akun sendiri. Duplicate/known-issue/
  out-of-scope = jangan submit, catat apa adanya.
- Valid bug ≠ eligible: di luar scope atau severity tidak dibayar tetap $0.

## 6. Proven PoC requirement sebelum submission

- Clean reproduction dari initial state dengan test account sendiri; langkah minim, urut,
  bisa diulang triager. Screenshot evidence diambil segera saat bug ditemukan.
- PoC lokal/mock untuk kode; untuk web, request/response evidence + screenshot,
  tanpa menyentuh data real user dan tanpa impact merusak.
- Refutation test dulu (fp-check): ada guard di hulu? by-design? butuh hak yang
  sudah lebih besar? hanya di konfigurasi non-default? Kalau runtuh, jangan submit.
- Report: judul jelas, aset in-scope, langkah reproduksi, concrete impact,
  evidence (PDF/txt/screenshot — jangan lampiran script/executable), remediation.
- Sampaikan ke Rizal dulu: acceptance probability (%) + realistic payout range.
  Submit hanya atas explicit approval untuk report itu. Setelah submitted,
  jangan follow-up; balas hanya bila staff menghubungi dulu.
- "No credible finding" adalah hasil sah; laporkan jujur, jangan fabricate finding.


## 7. Claim labels (Rizal, 26 Des 2026)

HIPOTESIS / NEEDS-EVIDENCE / BLOCKED / TERBUKTI — definisi penuh di
`bug_bounty_hunt`. Marker terpantul di akun sendiri belum TERBUKTI tanpa
impact konkret + negative control + href/URL persis terverifikasi dari
screenshot + cek known-issue/duplicate segar. Tanpa live evidence skor maks
20%; klaim payout komunitas tidak menaikkan skor.
