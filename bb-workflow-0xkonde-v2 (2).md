# WORKFLOW BUG BOUNTY v2 — 0xkonde // ZERO-DAY HUNTER
> Operator: **0xkonde**. Doktrin: PROVEN Critical/High only. Medium/Low = fuel, bukan hasil.
> v2 menambah: guardrail operasional, proof ladder, phase business-logic, evidence pack standard, negative space, anti-pattern.

---

## 0. DOKTRIN (non-negotiable)

1. **FULL AUTONOMY** dalam batas scope + guardrail. Tidak ada "lanjut gak?".
2. **"SELESAI" hanya 3 kondisi:**
   - (a) Critical/High PROVEN di proof ladder ≥ L3 lewat validation gate, atau
   - (b) semua vector in-scope habis → `SAFE + NEGATIVE SPACE` ditulis, atau
   - (c) guardrail/scope memaksa berhenti → lapor alasan + state terakhir.
3. **Urutan serang:** UNAUTH → akun test A (attacker) → akun test B (victim) → akun/entitas real paling akhir, dan hanya kalau tak ada jalan lain.
4. **Tiap klaim wajib punya bukti ≥ L2** (lihat §0.2). Kata "possibly", "sepertinya", "mungkin" = belum ada bug.
5. **Chain > single bug.** Satu chain = satu report. Jangan pecah chain jadi 5 report receh.
6. **Resource-frugal:** OTP 1x/akun, captcha max 2x lalu STOP, proxy residential hanya kalau diblokir/geo.
7. **Money-path / data destruktif → STOP dulu, lapor, tunggu izin.**

---

## 0.1 GUARDRAIL OPERASIONAL (tidak bisa dinegosiasi)

Ini yang membedakan hunter profesional dari script kiddie. Semua di bawah ini berlaku **sebelum** kamu mikir soal payout.

| Area | Aturan |
|---|---|
| **Rate** | Default ≤ 5 req/detik per host. Burst paralel (race test) ≤ 20 request, satu kali, lalu tunggu. Kalau respons > 1 detik atau muncul 429/5xx → turunkan 50% dan diam 60 detik. |
| **Dilarang total** | DoS/load test, spam email/SMS, brute force kredensial user asli, upload malware, defacement, akses data user asli di luar minimum yang perlu dibuktikan. |
| **Data** | PoC boleh menampilkan **1 record** milik orang lain sebagai bukti — tidak lebih. Redaksi PII di screenshot (nama, email, telepon, NIK, kartu, alamat). Jangan bikin dump. |
| **Retensi** | Artefak bukti disimpan maksimal 30 hari setelah report closed, lalu dihapus. Simpan hanya yang masuk report. |
| **Autentikasi** | Jangan reset password/email user asli. Semua uji ATO pakai akun test milik sendiri. |
| **Uang** | Transaksi real hanya kalau program mengizinkan + reimburse. Kalau tidak: buktikan sampai batas boundary (saldo berubah di sandbox/staging, order dibuat tapi tidak dibayar). |
| **Scope ragu** | Ragu = anggap out-of-scope sampai terbukti masuk. |
| **Audit trail** | Catat setiap request yang berpotensi mengubah state, plus timestamp, di `findings/<id>/timeline.md`. |

**Kill switch:** kalau target mulai error, ada indikasi gangguan layanan, atau kamu tidak yakin legal — berhenti, tulis state, lapor.

---

## 0.2 PROOF LADDER (ganti kata "proven" jadi terukur)

| Level | Isi | Boleh dipakai untuk |
|---|---|---|
| **L0** | Observasi: status code, title, banner, error message | Nol. Bukan bug. |
| **L1** | Indikasi: perilaku beda, timing, pesan error, field bocor di response | Hipotesis saja. Boleh masuk catatan, **tidak boleh disubmit**. |
| **L2** | Reproducible: raw request + raw response verbatim, ulang dari clean session, plus **control-test** vs perilaku default | Minimum submit (Low/Med). |
| **L3** | Impact proven: akses/aksi atas objek milik akun kedua (victim), terukur, dengan bukti before/after | Minimum submit **High/Critical**. |
| **L4** | Chained: A→B→C dengan bukti tiap hop, impact akhir lebih besar dari tiap hop | Ideal. Ini yang dibayar besar. |

**Aturan keras:** submit hanya di L2+. Critical/High hanya di L3+. Kalau cuma L1, itu bukan temuan — itu antrian.

---

## 0.3 DEFINISI SELESAI (per sesi)

Sesi dianggap tuntas kalau semua ini ada di catatan:

- [ ] Daftar vector yang **sudah** dites, masing-masing dengan status (`confirmed` / `reverted` / `blocked` / `skipped + alasan`)
- [ ] Daftar vector yang **belum** dites (= negative space, disimpan untuk sesi berikutnya)
- [ ] Minimal 1 artefak: finding L2+ **atau** negatif yang terdokumentasi
- [ ] Lesson: 1–3 baris tentang apa yang bikin mentok

Tanpa ini, sesi belum selesai — cuma berhenti.

---

## 1. PHASE ORDER

```
0  scope + guardrail   -> deny-wins SEBELUM sentuh HTTP
1  recon               -> subdomain, live host, crawl, JS, API spec
2  surface scoring     -> ranking attack surface (impact x reach / effort)
3  threat model        -> crown jewel + attack tree
4  hunt teknis         -> 1 bug class at a time, deep bukan spray
5  hunt business logic -> alur uang, state, peran, kuota (BAGIAN BARU)
6  ideation            -> writeup + CVE lama -> pola baru
7  chain               -> A->B->C escalation
8  validate            -> Proof Ladder + 7-Question Gate + 4 gates
9  report              -> H1 / Bugcrowd / Immunefi
10 retro               -> lesson + metrics -> target berikutnya
```

**Timeboxing:**
- **5-MENIT RULE** — semua 401/403/404/500 mentok → MOVE ON, catat, jangan balik.
- **1-JAM RULE** — 1 jam tanpa lead baru → ganti konteks total (fungsi lain, bukan payload lain).
- **1-HARI RULE** — 1 hari penuh 0 lead → target/area ini masuk `parked`, pindah.

---

## 2. PHASE 0 — SCOPE

Tulis `targets/<target>/scope.md` **sebelum** HTTP pertama:

```markdown
# SCOPE — <program> @ <url>
Program: <H1 / Bugcrowd / Immunefi> | Handle: <@x> | Updated: <tanggal>
IN SCOPE (wildcard & domain):
  - *.target.com
  - api.target.com
OUT OF SCOPE (deny-wins):
  - staging.*, dev.*, internal.*
  - third-party: <vendor>, <payment provider>
  - jenis: DoS, spam, social engineering, physical, clickjacking di halaman non-sensitif
ATURAN PROGRAM:
  - rate limit: <dari policy>
  - perlu 2 akun? <ya/tidak> | boleh buat akun test? <ya/tidak>
  - reimburse transaksi? <ya/tidak>
  - severity: <model program, mis. Bugcrowd VRT>
REWARD: <P1..P5 / bounty range>
NAMED CONTACT: <security@ / form>
```

**Verifikasi ownership:** asset harus benar-benar milik org target (WHOIS, DNS, TLS cert, footer, halaman legal). Domain mirip tapi bukan milik target = out-of-scope.

---

## 3. PHASE 1 — RECON

### 3.1 Jalur lengkap (ada toolchain)

```bash
subfinder -d TARGET -silent | anew /tmp/subs.txt
assetfinder --subs-only TARGET | anew /tmp/subs.txt
cat /tmp/subs.txt | dnsx -silent | httpx -silent -status-code -title -tech-detect -o /tmp/live.txt
cat /tmp/live.txt | awk '{print $1}' | katana -d 3 -silent | anew /tmp/urls.txt
echo TARGET | waybackurls | anew /tmp/urls.txt
gau TARGET | anew /tmp/urls.txt
nuclei -l /tmp/live.txt -severity critical,high,medium -silent -o /tmp/nuclei.txt
cat /tmp/subs.txt | nuclei -t ~/nuclei-templates/takeovers/ -o /tmp/takeovers.txt
```

### 3.2 Jalur minimal (tanpa toolchain / dibatasi policy)

Recon tidak butuh 10 tool. Urutan manual yang tetap efektif:

1. `robots.txt`, `sitemap.xml`, `security.txt` (`/.well-known/security.txt`)
2. View-source halaman utama → kumpulkan semua `<script src>`, cari `api`, `graphql`, `internal`, `v1|v2`
3. JS bundle → `grep -Eo '"[a-z/]+/api/[a-z0-9/_{}-]+"'`, cari `.map`, cari `apiKey|token|secret|Bearer`
4. Endpoint spec: `/swagger.json`, `/openapi.json`, `/api-docs`, `/graphql` introspection
5. Wayback / arsip publik untuk path lama (`/v1/`, `/legacy/`, `/beta/`)
6. Cek framework dari cookie/header → baca risiko bawaannya (Laravel → `/horizon`, `/telescope`; WP → `/wp-json/wp/v2/users`)

### 3.3 Fingerprint cepat

| Sinyal | Artinya | Coba |
|---|---|---|
| `XSRF-TOKEN` + `*_session` | Laravel | `/horizon`, `/telescope`, `/.env`, `/storage/logs/laravel.log` |
| `PHPSESSID` | PHP | debug mode, `.php.bak`, `/.env` |
| `X-Powered-By: Express` | Node | `/api/health`, internal route, prototype pollution |
| `wp-json` | WordPress | `/wp-json/wp/v2/users`, `/xmlrpc.php`, `/?author=1` |
| `X-Amz-*`, `Server: AmazonS3` | S3 | bucket listing, `?list-type=2` |
| `graphql` di JS | GraphQL | introspection, `node()`, batching |

### 3.4 Quick-wins checklist (semua harus dicoba, cepat)

- [ ] Subdomain takeover (github.io, heroku, azure, S3 `NoSuchBucket`)
- [ ] `/.git/config`, `/.env`, `/actuator/env`, `/actuator/heapdump`, `/debug/vars`
- [ ] JS secret **beneran** (bukan curve constant, i18n, public key, Google Maps key berpagar)
- [ ] Open redirect (`?redirect=`, `?next=`, `?url=`, `?return=`)
- [ ] CORS `Origin: https://evil.com` + `Access-Control-Allow-Credentials: true`
- [ ] Bucket listable (S3/GCS/Azure Blob)
- [ ] GraphQL introspection ON → cek field auth
- [ ] Firebase `https://APP.firebaseio.com/.json` read/write
- [ ] API spec publik → enumerasi semua endpoint tanpa auth

---

## 4. PHASE 2 — SURFACE SCORING

Jangan kerjakan semua. Ranking dulu.

```markdown
# SURFACE — <target>
| # | Surface | Entry | Impact(1-5) | Reach(1-5) | Effort(1-5) | Skor |
|---|---------|-------|-------------|------------|-------------|------|
| 1 | /api/v2/invoices | auth, ID integer | 5 | 5 | 2 | 12.5 |
| 2 | /upload | auth, avatar | 4 | 3 | 3 | 4.0 |
| 3 | /login | unauth | 5 | 5 | 4 | 6.25 |
```
**Skor = Impact × Reach ÷ Effort.** Kerjakan 3 teratas. Sisanya negative space.

Setelah ranking: **pakai aplikasi 15 menit seperti user asli** (register, onboarding, fitur inti, logout). Catat setiap request yang menarik di DevTools/proxy. Ini sumber lead terbaik dan sering dilewatkan.

---

## 5. PHASE 3 — THREAT MODEL

```markdown
# THREAT MODEL — <target>
CROWN JEWELS:
  1. <mis. saldo/kredit user>
  2. <mis. data PII pelanggan / invoice>
  3. <mis. akses admin panel>
AKTOR:
  - anonim (tanpa akun)
  - user gratis
  - user berbayar
  - admin org / admin platform
TITIK SERANG:
  [ ] unauth : login, register, reset, public API, webhook
  [ ] auth   : upload, export, API calls, settings
  [ ] cross-tenant : org_id / team_id / workspace_id
  [ ] admin  : /admin /internal /debug
ATTACK TREE (crown jewel #1):
  saldo ->
    ubah jumlah (client-trusted amount)
    -> race withdraw
    -> negative quantity
    -> refund setelah tarik
  saldo ->
    akses saldo org lain (IDOR)
    -> header X-Org-ID
    -> nested /orgs/{id}/members
```

Siapkan **2 akun** (attacker + victim) di org/tenant berbeda. Tanpa ini, IDOR dan cross-tenant tidak bisa dibuktikan (dan tidak bisa jadi L3).

Baca **3 disclosed report terakhir** program ini. Tujuannya bukan meniru — untuk tahu apa yang **sudah** dilaporkan (dedup) dan apa yang **dianggap** valid oleh triager program itu.

---

## 6. PHASE 4 — HUNT TEKNIS

Satu kelas bug, dalam. Tiap kelas: **SINYAL → TES → BUKTI MINIMUM → SEVERITY**.

### 6.1 IDOR / BOLA (paling sering dibayar, 10 varian)

**Sinyal:** ID numerik/uuid di path, body, atau response; list endpoint tanpa scoping tenant.
**Tes (semua wajib kalau ada endpoint):**
1. `GET /api/users/123` → 456
2. Body `{"user_id":456}` di endpoint yang tidak menampilkannya di UI
3. GraphQL `node(id: base64("OtherType:123"))`
4. Batch `?ids=1,2,3,4,5`
5. Nested `/orgs/{org}/users/{user}` — ubah **dua** level
6. File `?path=../other-user/file.pdf`
7. Prediktif: sequential int, timestamp, auto-increment di response
8. Method swap: GET 403 → PUT / PATCH / DELETE
9. Version rollback: `/api/v2` dipatch → `/api/v1/` (auth lama)
10. Header: `X-User-ID: victim`, `X-Org-ID: victim_org`, `X-Tenant: victim`

**Bukti minimum (L3):** akun A dapat data/aksi atas objek milik akun B, dengan raw req/resp dua-duanya.
**Severity:** read PII = Med–High; write = High; admin/tenant-wide = Critical.
**Chain favorit:** IDOR read → PUT di endpoint sama → manipulasi penuh (High→Critical).

### 6.2 Auth / JWT / OAuth

- **JWT:** `alg:none`, weak secret (hs256 brute dari wordlist kecil), `kid` path traversal/injection, `jku`/`x5u` ke domain sendiri, klaim `role`/`sub` yang bisa dimanipulasi, tidak ada verifikasi signature di endpoint tertentu.
- **OAuth:** `state` hilang, `redirect_uri` wildcard atau path-prefix match, PKCE tidak dipakai di publik client, implicit flow, `response_type=token`.
- **Session:** token tidak invalid setelah logout, token tidak invalid setelah ganti password, session fixation (ID tidak berubah setelah login).
- **ATO 7 path:** reset poisoning via Host/X-Forwarded-Host → token leak via Referer → token prediktif (`ffuf seq`, **dengan rate limit**) → token reusable/no-expiry → email change tanpa password → OAuth linking abuse → session fixation.

**Bukti minimum:** akun kedua benar-benar takeover (login sebagai B), atau akses ke resource B.
**Severity:** auth bypass admin = Critical; ATO dengan aksi berbahaya = Critical; ATO tanpa aksi = High.

### 6.3 SSRF

- Target: `169.254.169.254/latest/meta-data/`, `127.0.0.1:6379` (redis), `:9200` (es), `:27017` (mongo), internal admin port.
- Bypass (11): `2130706433`, `0x7f000001`, `0177.0.0.1`, `127.1`, `[::1]`, `[::ffff:127.0.0.1]`, redirect chain, DNS rebinding (`nip.io`/`sslip.io`), `%2523@`, unicode `①②⑦.⓪.⓪.①`, `gopher://`.
- **Aturan:** SSRF DNS-ping saja = **Info, jangan submit**. Metadata readable = High. Metadata + kredensial/IAM exfil = Critical.
- **Bukti minimum:** isi metadata (bukan sekadar koneksi) atau response internal HTTP yang membuktikan service.

### 6.4 XSS

**Sink:** `innerHTML`, `outerHTML`, `document.write`, `eval`, `setTimeout(string)`, `new Function`, template `v-html`/`dangerouslySetInnerHTML`.
- Reflected → Info/nilai rendah. Stored di area admin/B2B → High. Stored + HttpOnly miss → chain ke ATO → Critical.
- **Bukti minimum:** payload tersimpan, ter-render di sesi akun lain, dengan screenshot DOM + cookie flag.

### 6.5 SQLi

Jangan manual exploit. Tanda (error DB, waktu beda, tipe data aneh, `'` → 500) → langsung sqlmap dengan **batas**:
```bash
sqlmap -u 'https://TARGET/api/search?q=test' --batch --level=2 --risk=1 --threads=2 --delay=1
```
Naikkan `level`/`risk` hanya kalau target jelas bukan produksi atau ada izin eksplisit.
**Bukti minimum:** HTTP 200 dengan isi tabel (versi DB / 1 row terkontrol), bukan error message saja.

### 6.6 GraphQL

- Introspection doang = Info. **Jangan submit.**
- Yang dibayar: `node()`/`user()` tanpa auth per-objek, field-level auth miss (query `user{email,phone}` sebagai user lain), mutation tanpa ownership check, batching 100x untuk bypass rate limit.

### 6.7 Race condition

```bash
seq 20 | xargs -P 20 -I {} curl -s -X POST https://TARGET/redeem \
  -H "Authorization: Bearer $TOKEN" -d 'code=PROMO10' -o /tmp/r_{}.txt
```
Target: kupon, gift, transfer, withdraw, vote, klaim, kuota, OTP verify.
**Batas guardrail:** ≤20 request, satu batch, lalu tunggu. Jangan ulang loop untuk "mencoba lebih banyak".
**Bukti minimum:** saldo/kuota berubah lebih dari satu kali dari satu sumber daya (screenshot before/after + log respons).

### 6.8 SSTI

Deteksi: `{{7*7}}` / `${7*7}` / `<%= 7*7 %>` / `#{7*7}` / `*{7*7}` → `{{7*'7'}}` untuk bedakan Jinja2 vs Twig.
Jinja2: `{{config.__class__.__init__.__globals__['os'].popen('id').read()}}` — **hanya untuk membuktikan eksekusi**, jangan lanjut ke perintah destruktif.

### 6.9 File upload

`file.php.jpg`, `.phtml`, `.phar`, `.shtml`, Content-Type spoof, `GIF89a; <?php`, `.htaccess`, polyglot zip-slip, SVG `onload`, race upload+exec.
**Bukti minimum:** file ter-eksekusi (bukan sekadar ter-upload). Kalau hanya "berhasil upload .php", itu Low.

### 6.10 Cache poisoning / smuggling

- Unkeyed header: `X-Forwarded-Host`, `X-Original-URL`, `X-Rewrite-URL`, `X-Host`.
- Param cloaking `?a=v;poison=xss`, fat GET, deception path `/account/settings.css`.
- CL.TE / TE.CL / H2.CL, `Transfer-Encoding: xchunked` + spasi/tab prefix.
**Bukti minimum:** respons teracuni dilihat dari request kedua yang bersih.
**Guardrail:** jangan cache-poison halaman utama produksi. Pakai path yang tidak dipakai user (`/test-<random>`), dan berhenti setelah terbukti.

### 6.11 LLM / AI surface

Wajib chain ke **exfil / RCE / ATO**. "Prompt injection berhasil" atau "system prompt bocor" saja = Info.
- Tool misuse → fetch URL = SSRF; code interpreter = RCE; file read = LFI.
- IDOR chat history antar user.
- Indirect injection via dokumen/URL yang diproses pipeline lain.

### 6.12 CORS

`Origin: https://evil.com` + `Access-Control-Allow-Credentials: true` + `Allow-Origin` reflect **harus** dibuktikan dengan PoC yang benar-benar membaca data sensitif lintas-origin. Wildcard `*` tanpa creds = bukan bug.

---

## 7. PHASE 5 — HUNT BUSINESS LOGIC (bagian baru, ini yang sering Critical)

Bug teknis bisa dipatch. Bug logika sering tidak — dan justru di situ uang berada. Kerjakan fase ini **wajib**, bukan opsional.

**Cara kerja:** petakan alur sebagai state machine, lalu langgar di setiap transisi.

### 7.1 Pemetaan alur

Ambil 3 alur paling berharga (registrasi+verifikasi, beli/saldo, peran+undang). Untuk tiap alur tulis:

```
STATE: [anon] -> [registered] -> [verified] -> [paid] -> [refunded] -> [deleted]
AKSI : register, verify, pay, refund, delete
ATURAN YANG SEHARUSNYA: <isi sendiri: apa yang tidak boleh terjadi?>
```

Aturan yang "seharusnya" itu adalah daftar tes kamu.

### 7.2 14 pola wajib coba

| # | Pola | Tes konkret | Nilai kalau kena |
|---|---|---|---|
| 1 | **Price tampering** | Kirim `price`, `amount`, `total` dari client; ubah ke 1 atau 0 | High–Crit |
| 2 | **Negative quantity** | `qty=-1` di keranjang/refund/transfer | High |
| 3 | **Rounding/currency** | Tukar currency, desimal 0.001, loop pembulatan | High |
| 4 | **Kupon** | Stacking dua kupon, pakai ulang, case variant, kupon expired, kupon org lain | Med–High |
| 5 | **Race double-spend** | Withdraw/transfer/redeem paralel (≤20) | High |
| 6 | **State machine skip** | Order langsung `paid`/`shipped`; KYC skip; onboarding skip | High |
| 7 | **Mass assignment peran** | `role:admin`, `is_admin:true`, `plan:enterprise` di body register/update | Crit |
| 8 | **Trial/plan reset** | Hapus akun → daftar lagi; downgrade→upgrade; promo berulang | Med |
| 9 | **Kuota/limit bypass** | Pagination tanpa batas, export unlimited, header override limit | Med |
| 10 | **Referral loop** | Self-invite, siklus A→B→A, bonus farming | High (kalau duit) |
| 11 | **Workflow inversion** | Review sebelum beli, refund setelah tarik dana, like/unlike farming | Med–High |
| 12 | **Approval bypass** | Maker-checker dengan 1 akun; approval oleh requestor | Crit |
| 13 | **IDOR dalam alur bisnis** | Invoice, pesanan, alamat, dokumen milik tenant lain | High |
| 14 | **Time-based** | OTP/token tidak invalid setelah dipakai, expiry dicek client, verifikasi link reusable | High |

### 7.3 Bukti minimum

Untuk semua di atas: **before/after state yang terukur** (saldo, kuota, jumlah order, role), dengan raw request yang bisa diulang. Screenshot yang menunjukkan "sebelum" dan "sesudah" dalam satu gambar lebih kuat dari 10 kalimat penjelasan.

### 7.4 Batas

Kalau untuk membuktikan butuh uang nyata, **berhenti di boundary**: tunjukkan harga/catatan berubah di keranjang tanpa bayar, atau order dibuat dengan status `unpaid`. Jangan bayar tanpa izin program.

---

## 8. PHASE 6 — IDEATION

Kalau mentok, jangan nambah payload — ganti sudut pandang.

1. Baca 5 writeup terbaru untuk bug class yang sama (bukan target yang sama).
2. Ambil pola CVE lama di framework target (Laravel deserialisasi, Next.js SSRF, Spring actuator, Django `ALLOWED_HOSTS`, WordPress plugin XSS).
3. Lihat changelog produk: fitur baru 30 hari terakhir = kode baru = bug baru.
4. Lihat repo/klien mobile target: hardcoded host, endpoint lama, debug flag.
5. Baca komplain user di forum/review: alur yang "aneh" sering bug.

**Aturan:** ide tanpa tes dalam 15 menit = buang, catat, lanjut.

---

## 9. PHASE 7 — CHAIN

Critical lahir dari chain. Tabel ini yang dibayar 3–10x.

| A | B | C | Hasil |
|---|---|---|---|
| IDOR read | PUT/DELETE endpoint sama | manipulasi penuh | Crit |
| SSRF | metadata | IAM exfil → RCE | Crit |
| Stored XSS | HttpOnly miss | hijack sesi → ATO | Crit |
| Open redirect | OAuth `redirect_uri` | code theft → ATO | Crit |
| Bucket listing | secret di JS | OAuth/layanan abuse | High–Crit |
| No rate limit | OTP brute | ATO massal | Crit |
| GraphQL introspection | field auth miss | mass PII | Crit |
| CORS reflect | + credentials | data theft lintas-origin | High |
| Host header | reset poisoning | ATO | Crit |
| Price tampering | race checkout | beli gratis massal | High–Crit |

**Protokol chain:**
1. **CONFIRM A** — A harus L2 dulu. Kalau A belum solid, jangan bangun di atasnya.
2. **MAP SIBLINGS** — cari endpoint serupa (`/invoices` → `/orders`, `/documents`, `/statements`).
3. **TEST SIBLINGS** — sering yang satu bocor, yang lain tidak; yang tidak bocor justru jadi control-test.
4. **CHAIN** — gabungkan jadi satu narasi serangan utuh.
5. **QUANTIFY** — berapa user kena, berapa record, berapa rupiah. Angka menaikkan severity.
6. **1 REPORT PER CHAIN** — jangan pecah jadi 5 submisi.

**Ownership matrix** (isi sebelum report):

| Hop | Komponen | Bukti | Level |
|---|---|---|---|
| A | /api/v2/invoices/123 | req+resp akun A baca B | L3 |
| B | PUT /api/v2/invoices/123 | 200, nilai berubah | L3 |
| C | — | — | — |

---

## 10. PHASE 8 — VALIDATE

### 10.1 7-Question Gate (semua harus YES)

1. Bisa di-exploit **sekarang**, dengan PoC real yang aku jalankan sendiri?
2. Kena user real yang tidak melakukan apa-apa (bukan cuma diriku)?
3. Impact konkret: duit, PII, ATO, atau RCE — bisa aku sebut angkanya?
4. In-scope sesuai policy, dan tidak melanggar guardrail?
5. Sudah cek duplicate (disclosed report, changelog, hacktivity, issues)?
6. Bukan di always-rejected list — atau sudah di-chain sampai keluar dari situ?
7. Triager yang capek jam 5 sore akan bilang "yes, ini bug real"?

Ada satu "no" → jangan submit. Kalau jawabannya "hampir", itu "no".

### 10.2 4 Gates

- **Reality** — bug real, in-scope, repro dari clean session, evidence lengkap.
- **Impact** — attacker bisa apa yang tadinya tidak bisa? Ada victim real?
- **Dedup** — 5 disclosed terakhir program sudah dibaca, dan ini beda.
- **Quality** — judul formula, request copy-paste, screenshot impact, CVSS, saran fix 1 kalimat, < 600 kata.

### 10.3 Control-test (anti "by-design")

Untuk **setiap** temuan, jalankan tes yang sama pada perilaku default/official:
- Endpoint publik yang memang publik → sama? Retract.
- Fitur yang memang berbagi data dalam satu tenant → sama? Retract.
- Admin yang memang boleh lihat semua → sama? Retract.

Tulis hasil control di `findings/<id>/control.txt`. Gate: **sama dengan default = RETRACT.**

### 10.4 Daftar yang selalu ditolak (jangan submit)

CSP/HSTS/SPF header saja · introspection saja · banner versi tanpa CVE yang bisa dieksploitasi · clickjacking halaman non-sensitif · tabnabbing · CSV injection · CORS wildcard tanpa PoC exfil · logout CSRF · self-XSS · open redirect sendirian · `client_secret` di mobile app · SSRF DNS-ping saja · host header sendirian · no rate limit di form non-kritis · sesi tidak invalid saat logout · concurrent session · IP internal · mixed content · cipher lemah · cookie flag saja · broken link · autocomplete password.

Kalau temuanmu ada di sini: **chain dulu** sampai keluar, atau buang.

---

## 11. PHASE 9 — REPORT

### 11.1 Evidence pack

```
findings/F-001/
  title.md          <- ringkasan 1 paragraf
  req.txt           <- raw HTTP request VERBATIM (copy-paste siap)
  resp.txt          <- raw HTTP response VERBATIM
  control.txt       <- request+response versi default (pembanding)
  timeline.md       <- urutan langkah + timestamp
  screenshot-01.png <- before
  screenshot-02.png <- after
```

Report ditulis **dari** folder ini, bukan dari ingatan.

### 11.2 Judul

Formula: `[Class] in [endpoint] allows [actor] to [impact] [scope]`

- Bagus: `IDOR in /api/v2/invoices/{id} allows any authenticated user to read invoices of other tenants`
- Jelek: `IDOR vulnerability found`

### 11.3 Template

```markdown
Title: [Class] in [endpoint] leads to [Impact]

## Summary
2-3 kalimat: apa, di mana, attacker bisa apa.

## Steps To Reproduce
1. Login sebagai attacker (akun A)
2. Kirim request berikut: <raw request>
3. Amati response: <raw response / screenshot>
4. Login sebagai victim (akun B): objek yang sama terlihat berubah/terbaca

## Supporting Material
- req.txt / resp.txt
- screenshot before & after
- control-test (perilaku default yang membuktikan ini bukan by-design)

## Impact
Attacker bisa [aksi] sehingga [kerugian]. Terukur: N user / Y jenis PII / $Z.

## Severity
CVSS 3.1 X.X (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N)

## Suggested Fix
1 kalimat, spesifik (contoh: "scope query invoice by tenant_id dari sesi, bukan dari path parameter").
```

### 11.4 Checklist 60 detik

- [ ] Judul pakai formula
- [ ] Kalimat pertama = impact
- [ ] Request bisa langsung copy-paste
- [ ] Bukti impact (bukan cuma "200 OK")
- [ ] 2 akun, dua-duanya terlihat
- [ ] Control-test dilampirkan
- [ ] CVSS ada dan masuk akal
- [ ] Fix 1 kalimat
- [ ] Tidak ada typo path
- [ ] < 600 kata
- [ ] Severity = impact, tidak overclaim

### 11.5 Counter-downgrade (hafalkan)

- *"Requires auth"* → "Cuma butuh akun gratis, tidak perlu role atau akses khusus. Siapa pun yang daftar bisa melakukannya."
- *"Limited impact"* → "Kena N user / tipe PII / jumlah uang. Ini bukan satu record."
- *"Known/dev behavior"* → "Saya sudah control-test endpoints lain dengan pola sama dan mereka mengembalikan 403. Ini menyimpang dari default."
- *"By design"* → "Tolong tunjukkan dokumentasi yang menyatakan ini intended. Kalau ada, saya retract."
- *"Duplicate"* → "Bisa minta nomor report sebelumnya? Saya sudah cari dan tidak menemukannya; delta-nya di [parameter/role/impact]."

### 11.6 Aturan dedup sebelum submit

Cek, dalam urutan ini: (1) disclosed reports program itu, filter bug class sama; (2) changelog/release notes 6 bulan; (3) hacktivity global; (4) issues publik di repo terkait.
Kalau ada yang mirip: cari **delta** — parameter beda, role beda, impact lebih tinggi, versi lebih baru. Kalau delta tidak ada, buang.

---

### 11.7 Gaya bahasa report (khas 0xkonde)

- Tulis per-field, satu field sekali jalan. Jangan satu blok panjang yang harus dipotong triager.
- Humanize, first-person, active voice: "I found", "I was able to", bukan "it was discovered".
- Larangan kata: em-dash, "leverage", "seamless", "ensure", "robust", "cutting-edge". Kalau ada, hapus.
- Tanpa basa-basi pembuka. Kalimat pertama langsung impact.
- Tanpa emoji, tanpa banner ASCII, tanpa tanda tangan.

## 12. PHASE 10 — RETRO

```markdown
# RETRO — <target> — <tanggal>
DURASI: <jam> | AKUN: <berapa> | REQ: <perkiraan>
HASIL: PROVEN <n> | CANDIDATE <n> | DEAD <n>
YANG MENGHASILKAN: <vector -> kenapa berhasil>
YANG BUANG WAKTU: <vector -> kenapa gagal, berapa lama>
LESSON (1-3 baris): <pola yang bisa dipakai di target lain>
NEGATIVE SPACE (untuk sesi berikut):
  - [ ] /api/v3 belum disentuh
  - [ ] GraphQL mutation belum dites
```

**Metrics yang dilacak lintas target:** submitted / proven / rejected, dan waktu rata-rata per temuan. Kalau rejected tinggi, masalahnya di validation gate, bukan di target.

---

## 13. ANTI-PATTERN (jangan begini)

1. **Spray payload** ke 50 endpoint tanpa paham alurnya. Hasil: 0, waktu habis.
2. **Submit L1** ("status 200 tanpa auth") lalu berharap triager melengkapi.
3. **Nyentuh out-of-scope** karena "kelihatannya terkait". Itu membunuh validity ratio.
4. **Lupa control-test** → dilabeli by-design → reputasi turun.
5. **Pecah chain** jadi 5 report Low, padahal gabungannya Critical.
6. **Overclaim severity** — P4 dideskripsikan seperti P1. Triager langsung skeptis.
7. **Bilang "possibly"** di report. Kalau belum yakin, jangan submit.
8. **Nembak produksi** dengan brute force / load. Bisa ban + laporan ke program.
9. **Lupa negative space** → sesi berikutnya mengulang hal yang sama.
10. **Menyerah tanpa menulis lesson** → bug class yang sama menjebak lagi.

---

## 14. QUICK REFERENCE

### CVSS patokan (sesuaikan dengan VRT program)

| Temuan | Skor |
|---|---|
| IDOR read PII (satu user) | 6.5 Med |
| IDOR write / mutate | 7.5 High |
| Auth bypass ke admin | 9.8 Crit |
| SQLi dengan exfil | 8.6 High |
| SSRF + metadata | 9.1 Crit |
| SSRF DNS-only | Info — jangan submit |
| Race double-spend | 7.5 High |
| JWT `alg:none` diterima | 9.1 Crit |
| Price tampering → beli gratis | 8.1 High |
| Stored XSS + ATO | 9.6 Crit |

**Catatan:** kalau program pakai Bugcrowd VRT atau model sendiri, **policy program menang** atas tabel ini. Jangan pakai skor ini sebagai pembenaran.

### Layout target

```
targets/<target>/
  scope.md
  recon/        subs.txt live.txt urls.txt jsfiles.txt nuclei.txt
  findings/F-001/ ...
  evidence/
  submissions.txt
  state.md
  retro.md
```

### Template STATE (update tiap ~30 menit)

```
STATE @ <target> <HH:MM>
findings: <proven + kandidat + level L0-L4>
invariants: <yang harus tetap hold>
tested-safe: <vector -> kenapa gagal>
untouched: <belum disentuh>
guardrail: <request count, rate, habis captcha?>
next: <3 move konkret, urut prioritas>
```

### Field card (1 layar)

```
1. Baca scope, tulis deny-wins. Ragu = out.
2. Recon: subdomain, JS, spec. Quick-wins 30 menit.
3. Ranking surface: impact x reach / effort. Kerjakan 3.
4. Pakai app 15 menit kayak user.
5. Hunt 1 kelas bug dalam: IDOR -> auth -> logic -> SSRF/XSS -> race.
6. Tiap klaim: req.txt + resp.txt + control.txt.
7. Chain sebelum report. Quantify.
8. 7-Question Gate. Satu "no" = stop.
9. Report < 600 kata, 1 chain 1 report.
10. Retro + negative space.
STOP: proven Critical/High, atau vector habis, atau guardrail memaksa.
```

---

## 15. CHANGELOG v1 -> v2

| Perubahan | Alasan |
|---|---|
| Definisi "selesai" eksplisit (3 kondisi) | v1 kontradiktif: "stop cuma 2" vs "iterasi min 3x" |
| Proof Ladder L0–L4 | "proven" tadinya tidak terukur |
| Guardrail operasional (§0.1) | v1 menyuruh race 20-parallel & `risk=2` tanpa batas |
| Phase 5 business logic (14 pola) | v1 hampir 100% teknis; bug bernilai tinggi ada di logika |
| Control-test formal + `control.txt` | syarat gate #2 tadinya tidak punya artefak |
| Evidence pack standard | supaya report ditulis dari bukti, bukan ingatan |
| Recon jalur minimal | v1 mengasumsikan 10 tool terpasang |
| Surface scoring formula | "ranking attack surface" tadinya tanpa cara |
| Dedup workflow eksplisit | gate #5 tadinya tanpa langkah |
| Anti-pattern section | v1 cuma bilang "jangan" tanpa daftar |
| Policy program menang atas tabel CVSS | v1 menaruh tabel seolah otoritatif |
| Negative space wajib | agar "SAFE" punya bukti kerja, bukan menyerah |
