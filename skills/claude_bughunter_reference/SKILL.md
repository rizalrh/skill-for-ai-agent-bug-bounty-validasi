# Claude-BugHunter Reference (elementalsouls, 23 Des 2026 — methodology only)

Sumber: github.com/elementalsouls/Claude-BugHunter commit 5c820cf (22 Des 2026),
88 skills. Kode MIT (© Sachin Sharma), konten skill CC BY 4.0 — atribusi ini
memenuhi syarat lisensinya. Diambil hanya metodologinya, ditulis ulang ringkas.
Dipakai BERSAMA bounty_eligibility_cost_gate (pertama) lalu bug_bounty_hunt;
bila konflik, dua skill inti itu dan aturan Rizal menang.

Nilai tambah yang belum ada di skill kita:

1. Konfirmasi mode engagement di baris pertama catatan hunt. Bug bounty hanya
   membayar bug berimpact terevidence; hygiene (CSP longgar, stack trace, software
   EoL, info disclosure tanpa impact) adalah konteks, bukan finding. Salah mode
   = report N/A.
2. 7-question validation gate sebelum menulis report; satu jawaban salah = reject
   finding tersebut, lanjut kelas tes berikutnya (bukan berhenti hunt). Inti: bisakah
   attacker memakainya SEKARANG langkah demi langkah (request persisnya harus
   bisa ditulis), impactnya ada di daftar impact diterima program, root cause
   di aset in-scope, bukan duplicate/known/by-design, minimum evidence terpenuhi,
   severity jujur, report bisa direproduksi triager.
3. Impact-first report writing: judul [kelas bug] di [endpoint/fitur persis]
   memungkinkan [attacker role] [impact] [victim scope]. Dilarang bahasa
   teoretis ("could potentially", "may allow") — terevidence atau tidak dilaporkan.
4. Evidence hygiene: screenshot/HAR/request mentah wajib redaksi cookie sesi,
   token, dan PII pengguna lain (nama/email/telepon/wajah) sebelum dilampirkan,
   termasuk ke platform privat; metadata berguna triager (trace ID, timestamp,
   UID akun tes sendiri) biarkan terlihat. Evidence screenshot tetap diambil
   segera saat bug ditemukan, redaksi sebelum kirim.
5. Triase keowneran aset recon: nama brand kata umum membuat hasil recon
   penuh aset perusahaan lain bernama sama. Aset dianggap milik target hanya
   bila ada sinyal keowneran konkret (org resmi, domain/infra dirujuk,
   publisher resmi) — bukan karena keyword scanner cocok. Mencegah menguji
   pihak ketiga tak bersalah.
6. Baseline soft-404 per host sebelum probing path: catat status + panjang
   body + hash dua path ngawur sebagai kontrol. Path tidak "ditemukan" sampai
   responsnya beda dari kontrol (SPA/CDN sering balas 200 shell untuk semua).
7. Regression hunting saat re-test target lama: tanya "apa yang berubah sejak
   terakhir" (aset/endpoint baru, drift teknologi, flip status 403→200, secret
   baru) — attack-surface delta adalah component belum teruji. Snapshot manifest
   recon sendiri cukup; engine mereka tidak dipasang.

TIDAK dipasang/dipakai dari repo asal: payload library dan tabel bypass
(hunt-captcha-bypass, hunt-mfa-bypass, hunt-auth-bypass, brute-force, dsb.),
skill red-team/post-exploitation/attack (apk/ios-redteam, enterprise-vpn-attack,
m365/okta/vmware/sharepoint-attack, offensive-osint, exploit-*), slash commands
autopilot, engine/CLI cbh, script install, MCP config. Repo dikarantina di
~/workspace/quarantine/Claude-BugHunter, tidak ada kode yang dijalankan.
