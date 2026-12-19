# GRADA CYBER — Web OSINT & Auto Exploit (Termux)

**Developer:** ZEKAI  
**Org:** GRADA SIBER NUSANTARA  
**Version:** 0.78-beta  
**Status:** 🟡 Development (78% selesai)

---

## ⚠️ Status Pengembangan: 78%

Tool ini masih dalam tahap pengembangan. Beberapa modul **belum sepenuhnya valid** dan bisa menghasilkan **false positive**:

| Modul | Status | Catatan |
|---|---|---|
| Passive OSINT (URL, email, param, form, JS) | ✅ Stable | Valid |
| Sensitive file detection (signature) | ✅ Stable | Valid |
| WAF detection & bypass | ✅ Stable | Valid |
| DB dump verification (score ≥ 5) | ✅ Stable | Valid |
| Admin dashboard verification | ✅ Stable | Wajib 2 marker + no login form |
| Backdoor verification (exec-proof) | ✅ Stable | Wajib token `ZEKAI_PROOF` di respons |
| Credential brute (validated redirect) | ✅ Stable | Wajib redirect bukan ke login |
| XSS validation (raw reflection) | ✅ Stable | Cek `<script>`/atribut |
| SQLi validation (error + boolean diff) | ✅ Stable | Cek selisih respons |
| Shell upload verify (token) | ✅ Stable | Token `ZEKAI_VERIFY_<rand>` |
| NoSQLi / LDAPi / RCE / SSRF / XXE | 🟡 Partial | Masih perlu tuning payload |
| External tools (sqlmap/ffuf/nikto/whatweb) | 🟡 Partial | Di Termux limited |
| GitHub developer discovery | ✅ Stable | API tanpa token (rate limit 60/jam) |
| Adaptive delay & thread-safe session | ✅ Stable | Sudah diperbaiki |

**Semua temuan yang tidak lolos verifikasi masuk ke `webosint_out/unverified.txt`** — tidak dicampur ke laporan `grada_cyber`.

---

## Fitur

- Thread-safe (thread-local session, no header race)
- Adaptive delay (auto backoff saat 429/503)
- Verifikasi anti-false-positive ketat
- Live output (setiap temuan langsung tampil di terminal)
- Laporan terpadu: `./grada_cyber` + `./webosint_out/grada_cyber.txt`
- 100+ path sensitif, 20 kredensial default, 9 WAF bypass header
- Advanced injection: NoSQLi, LDAPi, RCE, SSRF, XXE
- Developer discovery via GitHub API + `.git` leak + package metadata

---

## Cara Pakai (Termux)

### 1. Install dependencies
```bash
pkg update && pkg upgrade -y
pkg install -y bash curl python git openssl jq
