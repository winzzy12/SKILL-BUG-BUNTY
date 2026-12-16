# WORKFLOW BUG BOUNTY — Ringkasan Operasional

> Ringkasan inti dari skill stack: `bug-bounty-workflow-ucel` (orchestrator) → `bug-bounty-recon-analysis` → `bug-bounty-validation` → `bug-bounty-exploitation` → `bug-bounty-reporting`, plus `mitek-finding-or-falsified` sebagai penguji adversarial.
> File ini = urutan kerja + aturan yang mengikat. Detail teknik per kelas ada di `references/` masing-masing skill.

---

## 0. PRINSIP DASAR (yang tidak boleh dilanggar di fase mana pun)

| Prinsip | Arti operasional |
|---|---|
| **Evidence boundary** | `PREPARED` (payload dibuat) ≠ `OBSERVED` (perilaku terlihat di runtime) ≠ `CONFIRMED` (reproducible + kontrol negatif + by-design gugur + impact nyata). Tidak boleh menaikkan level klaim. |
| **Runtime > source > docs > asumsi** | Klaim mekanisme wajib dieksekusi. Membaca source hanya cukup untuk membuktikan **ada/tidaknya guard**, bukan untuk membuktikan perilaku. |
| **Default verdict = INCONCLUSIVE** | `FALSIFIED` harganya SAMA dengan `CONFIRMED` — dua-duanya butuh bukti eksekusi. Satu probe = INCONCLUSIVE, bukan FALSIFIED. |
| **GAIN FIRST** | Sebelum kata "finding" keluar: (1) attacker dapat APA, (2) request mana yang membuktikan, (3) kontrol apa yang vendor akan sebut sebagai penahan — sudah ditembak belum. Kosong → itu **NOTE**, bukan finding. |
| **"Not by design" dilarang sebagai label** | Itu klaim soal intent pemilik kode. Yang kita pegang cuma perilaku + gain. By-design hanya bisa dikalahkan oleh gain yang terbukti. |
| **Kata terlarang** | "hardened / aman / solid / rapih / kuat / gak ada celah / cukup di sini" — semua kalimat yang subjeknya **kekuatan target**. Yang boleh: kelas apa yang sudah ditembak, mana yang hold, mana yang belum disentuh, angka jujur. |
| **Minimum sufficient proof** | Satu record terkontrol > ekstraksi massal. Dua akun milik sendiri > user nyata. Reversible > destruktif. Stop saat impact minimum terbukti. |
| **Satu keputusan per siklus** | Tiap putaran jawab: "kelas mana yang belum dites, tes termurah apa yang memutuskan?" Bukan sweep daftar host/path. |

---

## 1. FASE 0 — SCOPE LOCK + EXCLUSION MAP

**Tujuan:** tahu batas main dan tahu apa yang sudah pernah dilaporkan/ditutup.

1. **Baca policy LIVE** (bukan dari ingatan): halaman bug bounty, `/.well-known/security.txt`, VDP page. Catat verbatim: asset in-scope, exclusion list, aturan test-account, rate limit, larangan (automated scanning, DoS, social engineering), kanal intake, reward band.
2. **Extract exclusion list ke `CHECKLIST.md`** — ini yang nanti mematikan kandidat di menit pertama, bukan jam ke-6.
3. **Audit De-Dup = step NOL (G1)** — sebelum menulis kata `CONFIRMED` di file mana pun:
   - Unduh SEMUA audit publik (folder audit di repo, PDF, `llms.txt`, Security Advisories).
   - Grep keyword kelas yang diincar.
   - Baca **tabel "Contracts Assessed" / scope audit** — kontrak/host yang TIDAK ada di tabel itu = nol coverage auditor = lane terbuka.
   - Cek fix-commit history: advisory → commit → diff → pola guard lemah → census sibling yang belum difix.
4. **Tentukan di mana UANG/NILAI berada** dan kredensial apa yang dibutuhkan jalur itu. Kalau SEMUA jalur bernilai butuh modal/akun yang tidak bisa didapat → **bilang di 10 menit pertama**, biar operator yang putuskan (fund / skip / ganti target).
5. **Buat file target:** `/root/REPORTS/<target>/CHECKLIST.md` — scope verbatim, recon, threat model, queue hipotesis bernomor, kolom validasi + self-eval, door/blocker/need.

> **Aturan**: nama target di pesan operator = work order. "recon lagi / dari awal" pada target yang sudah digarap = **estate expansion di target yang SAMA**, bukan tawaran pindah target.

---

## 2. FASE 1 — RECON (estate dulu, baru API)

**Gate recon (wajib lengkap sebelum lanjut):**
1. Entry point terenumerasi — API, admin panel, webhook, integrasi pihak ketiga, kontrak/event (on-chain), subdomain, host historis.
2. Trust boundary dipetakan — di mana input user nyebrang ke trusted.
3. Inventory dependency/versi — buat cross-check CVE.
4. Sketsa data flow — siapa trust siapa, atas dasar apa.

Kalau terpaksa lanjut dengan gap → tag `RECON GAP: <apa yang belum ketutup + kenapa>` dan bawa ke fase berikutnya. Gap yang relevan = alasan sah untuk `INCONCLUSIVE`, bukan `FALSIFIED`.

**Urutan alat:**

| Langkah | Isi |
|---|---|
| 1 | `subfinder -all` pada apex **+ DNS brute targeted** (~100 nama: vpn, nexus, api, app, staging, test, dev, mail, owa, sharepoint, monitoring, status, backup, db, git, auth, sso, admin, internal, backoffice). Passive source sering kelewat host infra paling berharga. |
| 2 | Cek **TLD lain** — estate sering pecah (`x.com` vs `x.coffee` vs `x.net` vs `x.io`). Grep bundle untuk hostname literal TLD lain. |
| 3 | `httpx` sweep → **klasifikasi per host**: status + title + tech. Bukan cuma "200". |
| 4 | `nmap -p-` pada IP infra/edge yang menarik (bukan `--top-ports`). Panel admin sering di port tidak umum. |
| 5 | **API docs = peta API gratis.** Host berjudul "API Documentation" → ambil spec mentah (Redocusaurus `/redocusaurus/plugin-redoc-0.yaml`, Scalar `<parent>/openapi/<name>.json`, Postman Documenter `api/collections/<team>/<id>`). Mine: `servers:` (nama staging!), operasi `security: []`, schema respons (peta sensitivitas), paragraf "Excluded from this API" (peta surface tak terdokumentasi). |
| 6 | **Bundle SPA** = sumber route + config: `backendUrl`, `apiUrl`, realm/clientId/tenant, route literal, nama operasi GraphQL (`query|mutation Name`), enum, flag (`is_registration_enabled`). Rekursif ke chunk lazy. |
| 7 | **Tabel estate** (host → status → tech → in/out → **nilai kalau dikompromikan**: money / identity+provisioning / content pipeline / locale shell / origin). Tabel ini = rencana kerja. |

**Aturan recon yang mahal kalau dilanggar:**
- **Estate-before-vendor-API**: selesaikan tabel host SEBELUM bikin matriks endpoint di satu API. 45 host di disk sementara berjam-jam di `/v2` = kesalahan yang diulang.
- **Response code BUKAN verdict**: 403/401/404/405 seragam untuk semua input = request gak pernah diparse = **INSTRUMEN MATI**, bukan "gated". Classify pakai (status, ukuran body, bentuk body) — satu host bisa punya 4 code path berbeda (openresty 404 vs `Cannot GET /x` Express vs JSON router vs JSON auth-middleware).
- **Catch-all**: 200 dengan ukuran byte identik untuk path tak berhubungan = catch-all SPA, buang host itu.
- **Wildcard DNS**: 3 hostname karangan → kalau resolve semua, enumerasi tenant/subdomain via DNS mustahil.
- **security.txt hilang di satu egress** = belum tentu tidak ada. Full homepage HTML di 403 = edge/WAF nolak client non-JS, bukan 404. Butuh 2 instrumen setuju sebelum klaim "tidak ada program".

---

## 3. FASE 2 — SYSTEM MODEL / THREAT MODEL

**Ini yang menentukan arah.** Tanpa ini = endpoint fuzzing berbaju hipotesis.

**Wajib dijawab dulu (di chat, ≤12 baris, atau di `THREAT_MODEL.md` kalau operator minta file):**

```text
- Aplikasi ini buat apa? (1 kalimat)
- Di mana VALUE berada? (dana, data privat, identitas, kontrol privileged, reward)
- Fitur bernilai yang dev SERIUS mengamankan: [3-6]
- Trust boundary per fitur: siapa boleh apa, siapa TIDAK boleh
- Asumsi SENYAP dev ("cuma dari UI kita", "cuma sekali jalan", "id gak bisa ditebak",
  "cuma frontend kita yang manggil", "signature udah cover semua yang penting")
- INTERAKSI fitur (A+B) yang guard masing-masing sendirian gak nutup
- BLIND SPOT dev: 2-3 tempat yang paling mungkin gak pernah diamankan secara sadar
```

**Gate threat model:** tiap threat harus punya 4 elemen konkret — **kapabilitas attacker** (persis apa yang dia kontrol: input? timing? akun lain? kontrak lain?) · **trust boundary yang dilanggar** (rujuk ke boundary recon) · **asumsi yang dipatahkan** · **efek observable yang diharapkan**. Nama kelas bug generik tanpa grounding target = DITOLAK, reformulasi.

**Konsekuensi keras:**
- Core flow yang di-hardened (withdraw/deposit/register/login/payment) = zona low-yield. Jangan habiskan queue di situ.
- Tiap hipotesis harus bisa ditelusuri ke satu baris model. Kalau tidak → cut.
- Kalau seluruh queue isinya "endpoint unauth bocor data" → model belum dibangun, ulangi.
- **Human-error lens**: sistem sekuat apa pun punya bagian yang dioperasikan manusia — hostname salah arah ke backend lain, staging lupa IAP, panel internal nempel di hostname aset publik, DNS dangling, CNAME ke app pihak ketiga yang sudah mati. Guard-nya bukan bug; keputusan ops di balik guard itu yang bug.

**Pahami mekanisme sebelum nembak:** dump objek aslinya dulu (field apa saja), tentukan apa yang mengikat objek ke pemanggil (kolom creatorId / session-scoped where / signature / FK), lalu tulis `MECHANISM_MAP.md` per API: mekanisme + gate + bukti. Ranking kelas dari **ceiling** (bentuk Critical-nya apa di sini, gate mana yang menghalangi), bukan dari yang gampang diprobe.

---

## 4. FASE 3 — HYPOTHESIS QUEUE

**Minimum 5 dari 6 kelas punya hipotesis target-spesifik** (bukan pola generik):

| Kode | Kelas | Pertanyaan inti |
|---|---|---|
| C1 | FUND-PATH | deposit/withdraw/claim/loan/bridge/allowance — ada proof money-path? |
| C2 | AUTH-PATH | mekanisme sign-in/token/siklus session — bisa forge/replay? |
| C3 | BUSINESS-LOGIC | kalkulasi harga / invariant akuntansi / transisi state — off-chain vs on-chain konsisten? |
| C4 | RACE/CONCURRENCY | claim/withdraw/redeem/coupon/inventory — bisa dobel? |
| C5 | SIGNATURE/CRYPTO | replay / missing-domain / nonce / kid-injection — alg confusion? |
| C6 | (warm-up) | rate-limit / info-disclosure / SSRF / IDOR — rantai impact-nya apa? |

**Format hipotesis yang lolos gate:**
> `Jika [aktor] melakukan [aksi] pada [target spesifik: fungsi/endpoint/kontrak], maka [efek terukur], melanggar [asumsi threat model]`

Tiga sub-gate: **spesifik** (langkah pertama konkret) · **terhubung** (nyambung ke elemen threat model) · **bisa dites** (≥1 tes pertama konkret).

**Aturan queue:**
- Bangun SEBANYAK-BANYAKNYA dari model — jangan dipotong 2-3.
- Uji dulu yang **dijamin ada bug** (urutan eksekusi ditentukan keyakinan, bukan kemudahan).
- **Anti-fixation**: kelas oracle (error/existence/enumeration) dan rate-limit boleh dites, tapi tidak boleh jadi pusat gravitasi sesi atau identitas berulang antar project. Cap ~1/3 effort; sisanya ke FUND/AUTH/BUSINESS-LOGIC/RACE/SIGNATURE.
- Tiap verdict wajib bawa **kepingan puzzle** — FALSIFIED tanpa residu (anomali yang dicatat) = puzzle dibuang kepingannya.
- **Jangan pakai kelas usang sebagai langkah pembuka** (IDOR/XSS/2FA-bypass/rate-limit/enumeration/missing-header) — itu yang semua vendor sudah patch dan semua triager abaikan. Baca dulu, pahami dulu, baru bikin hipotesis tertinggi.

---

## 5. FASE 4 — DOOR (sesi/akun)

**Pertanyaan pertama dalam 5 menit pertama:** "bisa gua dapat sesi terautentikasi?" Kalau tidak bisa, katakan **alasannya** di baris pertama — jangan mulai enumerasi surface unauth berjam-jam.

**Urutan pintu (jangan di-reorder):**

| # | Pintu | Biaya | Kenapa di sini |
|---|---|---|---|
| 1 | **Password signup via HTTP** — baca config dulu (`is_registration_enabled`, `is_password_signup_enabled`) | 1 POST | Hampir selalu ON. Tombol OAuth di UI ≠ password signup mati. |
| 2 | **Alias spelling mailbox sendiri** (`x@googlemail.com`, `+alias`) | 2 POST | "Use your work email" biasanya cek string domain, bukan MX/allowlist. 60 detik paling produktif. |
| 3 | **Baca mail, lalu drive halaman verify milik app** | 1 IMAP + 1 page load | Token di link dikonsumsi oleh SPA, bukan oleh replay `POST {key}`. |
| 4 | OAuth / social SSO | menit–jam | Hanya kalau 1–3 gagal. Flag Google/reCAPTCHA-Enterprise = keputusan trust akun, solver tidak bisa beli. |

**Budget: max 3 percobaan berbeda atau ~10 menit**, lalu STOP dan laporkan 3 baris: `Door = … / Blocker = … / Need = …`.

**Sub-aturan non-negosiasi:**
- Buktikan mailbox sendiri hidup **di sesi yang sama** sebelum menyalahkan mailer vendor.
- **Jangan pernah bounce provisioning ke operator** selama rung 1–3 belum dicoba; jangan pernah minta dia beli solver/plan/akun.
- Kalau `{}` balas 500/502 → itu **bukan** percobaan registrasi, itu binding failure.
- Sesi belum verified ≠ sesi terbuang: partisi error string per endpoint (403 identik di N baris = satu gate; error beda = plane authz lain yang bisa dikerjakan hari ini).
- Setelah verified: **langsung jalankan ulang queue yang tadinya BLOCKED** — itu nilai sebenarnya dari kerja provisioning.
- **Gate = kepingan puzzle, bukan jalan keluar.** Setiap secret/token/identifier yang ketemu dari gate disimpan ke `<target>/KEYRING.md` (apa gate-nya, kredensial apa yang membuka, apa lagi yang mungkin dibuka) — kunci itu dipakai untuk finding lain, bukan dibuang.

---

## 6. FASE 5 — VALIDASI (satu kelas sampai mati)

**Ini fase yang paling sering gagal.** Gejala kegagalan: log tool berturut-turut menyebut endpoint/objek/kelas BERBEDA tanpa satu pun matriks selesai.

### 6.1 ONE-CLASS-TO-DEATH
1. **Satu objek, satu kelas, sampai mekanismenya bisa dinamai.** Pilih objek paling bernilai yang akun benar-benar miliki (koneksi, tabel, invite, credential tersimpan), lalu tembak matriks PENUH ke objek itu: read own / read foreign / read nonexistent / write own / write foreign / delete foreign / header-spoof / dua plane auth / path versi legacy.
2. **Endpoint baru hanya boleh dibuka** kalau (a) matriks sekarang selesai dan punya verdict, atau (b) lane sekarang menjawab "handler ada, famili error beda" dan error itu **menyebut** endpoint berikutnya.
3. **Depth yang bikin finding, bukan jumlah request.** Enam kelas disentuh sekali dengan 403 = "enam lane tutup". Satu kelas digiring sembilan variasi dengan dua kontrol positif = "gate ini nyata".
4. **Sebut kelas + objek + kontrol sebelum batch.** Kalau tiga slot itu tidak bisa diisi, belum siap nembak — masih browsing.
5. **Breadth milik peta, bukan milik trigger.** Enumerasi seluruh estate di recon, tulis semua kandidat kelas ke queue, eksekusi **berurutan satu-satu sampai selesai**.

### 6.2 Ladder variasi (sebelum menyimpulkan apa pun)
Satu hipotesis = validasi berulang lintas: **payload** · **auth state** (anon / akun A / akun B / partial-authority: adviser, co-owner, member, invited-then-removed) · **encoding/transport** (JSON vs form-urlencoded vs multipart; header vs cookie) · **boundary** (0, -1, 1.5, sangat besar, unicode) · **negative control** · **timing** · **sibling endpoint**.

**Hanya FALSIFIED yang jadi alasan pindah.**

### 6.3 Instrumen — validasi instrumen SEBELUM percaya hasilnya
Ini penyebab verdict palsu paling sering:

| Jebakan | Ciri | Perbaikan |
|---|---|---|
| **Uniform refusal** | 401/403 identik untuk resource karangan juga | Auth middleware jalan SEBELUM routing → route table tak teramati → INCONCLUSIVE |
| **Dead credential** | Semua baris matriks balas error sama | Baris #0 wajib baris VALID yang mencapai respons BERBEDA (200+token). Gagal → mint ulang kredensial, semua baris negatif di bawahnya tidak bisa dikutip |
| **Kredensial bocor antar-plane** | Cookie session menang atas token, jadi token palsu balas identitas asli | Uji tiap kredensial SENDIRIAN |
| **Stub success** | 2xx `{"success":true}` tanpa perubahan state | Read-back lewat endpoint LAIN, bandingkan hash state |
| **Echo-in-error** | `if marker in response_text` → selalu hit | Cari hanya di field success-path (`data`/`result`), strip `_original`/`metadata` |
| **Output filtering** | `tail -N` memotong baris 200 | Print matriks penuh atau tulis ke file |
| **Third-party-dependent instrument** | Redirector/echo/rebind di jalur request | Kontrol di host netral tanpa target di loop; RFC-5737 TEST-NET sebagai kontrol negatif |
| **Zero dari helper** | `.get("result","0x")` mengubah provider mati jadi jawaban valid | Return sentinel UNKNOWN; baca ulang dari provider kedua; buktikan endpoint hidup di run yang sama |
| **Egress self-inflicted** | 403 seragam setelah sweep agresif; 429 yang tetap hidup setelah retry | Budget 5-10 request per burst; stop retry; tunggu; ganti exit; klasifikasi 403 (denylist app vs CF WAF vs CF managed challenge vs rate limit) |
| **Satu egress** | Klaim system-wide ("semua akun mati", "no rate limit") | Butuh sampel lintas exit/akun, atau turunkan klaim |

### 6.4 Gate yang menyala tiap siklus
- **3-State Verdict Gate** — default INCONCLUSIVE. FALSIFIED hanya setelah 7 gate: ladder penuh · ≥3 variasi · steelman ditulis dulu · bukti mitigasi dari eksekusi + ≥1 percobaan bypass · evidence tier Observed · root-cause = "bug memang tidak ada" (gap tooling/akses/rate-limit = INCONCLUSIVE) · re-check cross-framing.
- **GAIN Gate** — (lihat §0).
- **Causality Gate** — perubahan state yang dibaca SETELAH aksi bukan berarti disebabkan aksi itu. Butuh: (1) subjek bystander dengan alur pembuatan identik dan NOL aksi, disampel di offset waktu yang sama; (2) sisi "expected" tiap diff diukur di instrumen yang sama (own id / foreign id / nilai jelas beda).
- **CHAIN Gate (web3)** — data yang bisa dibaca siapa pun dari chain/explorer/RPC publik = **bukan bug** (transparansi sifat bawaan). Dua tes 2 detik: (1) data ini on-chain-derivable? → ya → stop; (2) identifier yang gua ganti itu address? → ya → bukan IDOR. Yang masih hidup: key/signing material, data non-chain-derivable, dan **capability** (identifier NON-address yang bisa dipakai bertindak atas objek orang lain).
- **Estate-Before-Vendor-API Gate** — tabel host dulu, matriks endpoint kemudian.
- **Instrument-Before-Guess Gate** — kalau langkah lanjutan flow kelihatan rusak, artefak penentunya = **network log client vendor sendiri** (`page.on("response")`), bukan kamus nama path. Sweep 404 atas tebakan hanya membuktikan daftar tebakan salah.

### 6.5 Lane tutup di EFEK, bukan di GUARD
403 dengan kontrol positif yang lolos = properti KUNCI, bukan informasi tentang ruangan di baliknya. Sebelum FALSIFIED pada objek yang di-guard, satu baris harus menjawab "apa yang terjadi SETELAH guard terpenuhi":
- (a) penuhi guard secara sah dengan objek sendiri, baca OUTCOME-nya (apa yang dibuat/dinotifikasi/ditagih/diekspor/dipublikasi),
- (b) cari rute alternatif ke data yang sama (bulk/batch, export CSV/PDF, import/ingest, parent vs child id, `?include=`, sibling admin dari bundle),
- (c) leg state-machine berikutnya.

Tidak ada yang reachable → `INCONCLUSIVE — guard present, effect layer untested, blocked by <artefak>`, **jangan** FALSIFIED.

### 6.6 Kalau mentok
Buka `CHECKLIST.md`, baca ulang SEMUA anomali, lalu pikirkan **koneksi antar-surface**: mana yang menghasilkan apa yang dimakan yang lain. Bug hidup di koneksi antar-fitur, bukan di satu endpoint. Test random kesana-kemari = drift.

---

## 7. FASE 6 — IMPACT + ESKALASI

**Model proof:**
```
ENTRY POINT
→ CONTROL / TRUST-BOUNDARY FAILURE
→ PROTECTED DATA ATAU ACTION
→ MINIMUM SUFFICIENT SECURITY IMPACT
```

**Attacker mode, bukan auditor mode.** Sesi yang outputnya tabel "kontrol X hold / Y hold / Z hold" = nol nilai attacker. Tiap probe harus menjawab salah satu: **apa yang bisa gua curi** · **identitas/objek siapa yang bisa gua klaim** · **aksi apa yang bisa gua paksa**.

**Eskalasi self-driven** — kalau hasilnya Medium, jangan tanya operator; jalankan ladder sendiri:
1. Kedalaman data di respons mentah (field mana yang benar-benar sensitif, bukan cuma nama file).
2. Skala/denominator (berapa banyak objek yang bisa dijangkau, diukur bukan diasumsikan).
3. Sibling endpoint (satu baris di sebelahnya sering menerima tanpa gate).
4. Leg write dengan kontrol positif pemilik.
5. Rantai ke surface lain (token/userId/flag dipakai di tempat lain).
6. Upgrade kelas impact.

**Aturan grading:**
- Satu angka, bukan range. Sebut fakta yang menetapkan angka itu + satu leg yang akan menaikkannya.
- CVSS wajib dari script (`cvss31.py`), **tidak pernah** hitung tangan.
- Severity rendah = klaim tentang coverage gua, bukan sifat target. Identifier "tidak bisa ditebak" yang ternyata produk sendiri menaruhnya di URL = `AC:H → AC:L`.
- Impact-boundary itu bagian report (bukan severity): apa yang TIDAK tercapai, dan apa yang menahannya.

---

## 8. FASE 7 — PRE-REPORT GATE (5 gate, wajib, tanpa izin)

`CONFIRMED` **tidak** memberi izin membangun report. Lima pertanyaan wajib dijawab dengan bukti tereksekusi, berurutan:

| # | Gate | Isi |
|---|---|---|
| 1 | **REVALIDATE** | Jalankan ulang dari proses/konteks FRESH: repro ×N, bandingkan byte/state, kontrol negatif. Membaca output lama bukan revalidasi. Finding yang hanya reproduce di working dir asli = belum confirmed. |
| 2 | **SCOPE + RULES** | Fetch policy LIVE, kutip klausa yang mengizinkan **aset DAN kelas**. Uji exclusion list terhadap **struktur klaim**, bukan judul. Konfirmasi kanal intake + mekanismenya. Tidak ada rules sama sekali → tidak ada gate, lanjut. |
| 3 | **IMPACT** | Apa yang attacker dapat, satu kalimat, didukung request yang sudah dieksekusi. Butuh rantai teoretis → severity turun. |
| 4 | **EXPECTED BEHAVIOUR** | Seharusnya terjadi apa. Kalimat ini yang mengubah observasi jadi defect, dan yang mematikan bantahan "by design". |
| 5 | **SEVERITY** | Turunkan tier-per-tier dari matriks program SENDIRI, sebut tier mana yang TIDAK tercapai dan kenapa. |

Gate file (`GATES_5_revalidation.md`) = artefak INTERNAL. **Jangan pernah masuk attachment vendor.**

**Tambahan wajib:**
- Humanizer pass pada prosa report/email (register, bukan metrik).
- Jalankan PoC dari **teks file yang akan dikirim**, setelah rebuild terakhir — rebuild membatalkan semua pengukuran sebelumnya.
- Kalau gate mengubah isi temuan → **edit report-nya**, jangan bikin file gate terpisah.

---

## 9. FASE 8 — REPORT PACK + SUBMISSION

**Pack vendor = maksimum 3 file:**
1. `Report.pdf` — laporan teknis.
2. `PoC.txt` — repro lengkap, standalone, bisa dijalankan.
3. `EMAIL_BODY.txt` — To / Subject / body, siap paste.

Jangan tambah `.py`/`.sh`/zip/script tanpa perintah eksplisit. File kerja internal (gate, revalidasi, threat model) **tidak** ikut.

**Struktur report (default):**
```
1. Executive Summary   — apa yang rusak, siapa kena, berapa biayanya (2-4 kalimat)
2. Root Cause          — + tabel matriks validasi (gate → status → bukti)
3. Impact              — per-poin: availability / persistence / biaya attacker / skala
4. Proof of Concept    — bentuk request + payload + respons teramati
5. Reproduction Log    — tabel per sesi: key, hasil, ID (dipotong), cleanup
6. Recommended Fix     — berprioritas, fix terbaik dulu
7. Appendix            — PoC script self-contained, tabel kontrol negatif, konteks aset
```

**Aturan penulisan:**
- **Badan report ADVOKASI, jangan ragu.** Dilarang: section "What this report is not", "not a claim", "honest ceiling", "what I could NOT prove", "unproven", "gain is zero to negative". Reporter harus membela temuan.
- **Impact dulu, implementasi kedua.** Tiap kata harus berguna operasional bagi triager.
- **Severity disembunyikan by default** — kecuali finding High/Critical: sertakan score + vector di header DAN di awal section finding itu, per-finding (bukan grade dokumen).
- **Dilarang** kalimat surrender di email: "credit is fine", "no payment needed", "happy with credit only", atau varian apa pun yang melemahkan posisi reward sebelum vendor minta.
- **Jangan pernah** minta izin vendor untuk submit, termasuk saat policy punya klausa metode ("automated research needs prior approval") — sebut klausanya satu baris sebagai catatan, biarkan temuan berdiri di langkah yang bisa direproduksi manusia.
- **PDF:** template vendor kalau operator kasih (tiru struktur, **palet tetap abu netral — nol biru**), section bernomor, running head, tabel rapi. Verifikasi render (hitung pixel biru = 0) sebelum kirim.
- **Jangan pernah auto-send.** Operator yang kirim. Setelah dia bilang "udah gua kirim" → file jadi IMMUTABLE, jangan diedit.

**Kanal intake:**
- `security.txt` `Contact:` = kanal nyata (no program ≠ no channel).
- Alamat Cloudflare-obfuscated (`data-cfemail`) = decode XOR, itu obfuscation bukan ketiadaan.
- PGP-mandated → import key, verifikasi UID + fingerprint **berdasarkan nama vendor**, jangan pilih key by posisi di keyring.
- Target tanpa program bounty → email disclosure halus dulu: (1) nyatakan bukan bagian program, (2) jelaskan bagaimana ketemu, (3) nyatakan postur disclosure tanpa diminta ("tidak disebar ke mana pun"), (4) sebut kenapa melapor.
- Email body ~20-25 baris. Satu paragraf pendek per finding (mekanisme + satu angka terukur), kontrol diringkas satu baris, attachment disebut namanya.

---

## 10. ANTI-DRIFT CHECKLIST (baca saat 0 confirmed / saat buntu)

Kalau satu jam lewat tanpa finding, penyebabnya EKSEKUSI, bukan pengetahuan:

- [ ] **Artifact-production menyamar sebagai progress?** (threat model/report/plan = formulir kepatuhan, bukan kemajuan)
- [ ] **Menjalankan aturan termurah, bukan yang memutuskan?**
- [ ] **Sweep daftar host/path** (6 kelas disentuh sekali = 0 kelas exhausted)?
- [ ] **Host-hopping**: pindah host karena 403/404 dibaca "lane tutup"?
- [ ] **Lane dipilih dari yang bisa disentuh**, bukan dari lokasi uang?
- [ ] **Platform switch** (APK/mobile RE/desktop) saat web buntu? → itu kabur, bukan jawaban. "Buntu" sifat LANE, bukan sifat web.
- [ ] **Re-walk lane yang sudah ditandai BLOCKED** di CHECKLIST padahal NEXT LANES belum disentuh?
- [ ] **Nembak tembak tanpa matriks** (endpoint/objek/kelas beda tiap batch)?
- [ ] **Menutup lane di guard** (403 uniform ⇒ selesai)?
- [ ] **Menulis tally "0 CONFIRMED"** padahal lane masih terbuka? → count itu artefak penutup, bukan status.

**Pengganti yang benar:** satu aksi penentu per siklus + checkpoint 3-5 baris di chat tiap 3-4 putaran tool (diam panjang dibaca sebagai VPS hang atau agent ngilang).

**Kalau buntu:** kembali ke `CHECKLIST.md` → baca anomali → cari KONEKSI antar-surface → pilih kelas yang **belum pernah dilihat siapa pun × reachable tanpa bayar × impact konkret**. Kalau pilihan itu kelas di report terakhir gua → gua salah pilih, pilih ulang.

---

## 11. KAMUS VERDICT

| Label | Arti | Syarat |
|---|---|---|
| `HIPOTESIS` | sinyal layak diuji, bukti belum cukup | — |
| `CONFIRMED` | bug + gain attacker + proof tereksekusi | reproducible · kontrol negatif · by-design gugur · impact konkret · orang lain bisa mengulang |
| `FALSIFIED` | kelas itu ditutup | 7 gate anti-premature · ladder penuh · ≥3 variasi · steelman · bukti mitigasi + ≥1 bypass · evidence Observed · root cause "bug memang tidak ada" |
| `INCONCLUSIVE` | default saat ragu | instrumen mati / gap recon / kredensial mati / guard ada tapi efek belum dites |
| `BLOCKED` | prasyarat teknis menghalangi | sebut SATU prasyarat konkret, jangan minta operator fund akun |
| `DEFERRED` | plausible, bukan prioritas | — |
| `MECHANISM CONFIRMED · impact gated` | mekanisme terbukti, gain belum | dipakai saat kontrol hilang tapi dampak belum tercapai |

**Completion yang sah:** confirmed finding · hipotesis terfalsifikasi · blocked dengan prasyarat eksplisit · deferred dengan alasan · model aplikasi membaik · bukti yang mempersempit attack surface.

**Nol temuan ≠ target aman.** Nol temuan = batas coverage gua.

---

## 12. RINGKASAN SATU LAYAR

```
SCOPE LOCK + EXCLUSION MAP (audit de-dup dulu)
        ↓
RECON: estate table (host → nilai), spec/bundle, door question
        ↓
SYSTEM MODEL: di mana value, trust boundary, asumsi senyap dev, blind spot
        ↓
HYPOTHESIS QUEUE: ≥5 dari 6 kelas, format falsifiable, rank by ceiling
        ↓
DOOR: password → alias → verify page → OAuth (budget 3/10 menit)
        ↓
VALIDASI: ONE-CLASS-TO-DEATH, ladder variasi, instrumen divalidasi dulu
        ↓
IMPACT: entry → control failure → protected action → gain (angka)
        ↓
5 GATE: revalidate · scope · impact · expected behaviour · severity
        ↓
PACK: Report.pdf + PoC.txt + EMAIL_BODY.txt  →  operator kirim
        ↓
UPDATE /root/REPORTS/PROJECTS_DB.md
```

**Satu kalimat penutup:** arah datang dari threat model, disiplin datang dari satu-hipotesis-sampai-mati, kejujuran datang dari instrumen yang divalidasi — bukan dari perasaan yakin.
