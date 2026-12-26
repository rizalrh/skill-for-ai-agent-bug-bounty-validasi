# Skill for AI Agent — Bug Bounty Validasi

Skill bug bounty berbahasa Indonesia dengan terminologi pemrograman/keamanan baku, dibuat untuk AI agent dan hunter pemula. Fokusnya: validasi ketat, jangan asal claim finding atau project.

## Isi

- `skills/bounty_eligibility_cost_gate` — gate biaya/kelayakan sebelum hunt: submission fee, KYC per tahap, reputasi, severity berbayar per asset, aturan AI report, odds dan payout realistis.
- `skills/bug_bounty_hunt` — playbook hunt utama: coverage ledger, anti premature-termination (gali kedua sebelum menyimpulkan no-finding), kelas vulnerability web/kontrak/DeFi, triage gate, report writing.
- `skills/bug_bounty_prompts_reference` — workflow fase, kerja paralel sub-agent, ledger tunggal, dedup, handoff.
- `skills/web_bounty_praktis` — lane web praktis: IDOR/BOLA, XSS, auth, Burp/mitmproxy, PortSwigger Academy.
- `skills/claude_bughunter_reference` — referensi metodologi ringkas.

## Aturan inti

- Label wajib: HIPOTESIS / NEEDS-EVIDENCE / BLOCKED / TERBUKTI. Hanya TERBUKTI boleh disebut finding.
- TERBUKTI wajib reproduksi sendiri dengan test account sendiri, screenshot segera, href/URL persis terverifikasi, impact konkret, negative control, cek duplicate/known-issue segar.
- Skor tanpa live evidence maks 20%. Klaim payout komunitas tidak menaikkan skor.
- Satu bug, satu report. Submit hanya dalam scope program resmi dan dengan izin pemilik akun.
- Tanpa payload library, bypass WAF/CAPTCHA, fake account, atau pengujian data orang lain.

## Cara pakai

Baca berurutan: gate → hunt → satu pendamping sesuai target. Salin folder skill ke direktori skill agent kamu, atau pakai file SKILL.md sebagai instruksi sistem/prompt.

## Sumber

- gate-validasi
- PROMPT-AGENT-OFENSIF-UCELX v3
- SISTEM
- bounty-web2-60hari
- mdpsec
- Claude-BugHunter
- Anjeli/Rizal RH

## Atribusi

Metodologi digabung dan ditulis ulang dari beberapa sumber publik dan pengalaman hunt sendiri, termasuk gate-validasi, PROMPT-AGENT-OFENSIF-UCELX v3, SISTEM, bounty-web2-60hari, mdpsec/bug-bounty-hunting-prompts (MIT), dan Claude-BugHunter (CC BY 4.0). Lisensi repo ini MIT, lihat LICENSE.

Dibuat oleh Rizal RH (@rizalrh) bersama Anjeli.
