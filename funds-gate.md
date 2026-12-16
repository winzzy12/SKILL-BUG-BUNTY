# FUNDS GATE — Gerbang Temuan "Funds Are Affected" (Ray 2026-10-23)

Auditor dibayar HANYA kalau dana benar-benar bisa hilang. Laporan "menarik", "best practice", "informational", atau "berpotensi" bernilai nol. Temuan hanya diterima kalau funds are affected.

Gerbang ini berlaku DI ATAS pipeline yang ada (5x validasi + red-team 3 agen + five-stamp gate): kandidat yang gagal gerbang ini statusnya CATATAN, bukan temuan — tidak naik ke draft, tidak disubmit.

## GERBANG MUTLAK — 6 pertanyaan, wajib dijawab dengan BUKTI, bukan narasi

1. Siapa penyerangnya? EOA/user biasa tanpa hak istimewa apa pun. Butuh admin/multisig/relayer/upgrade key → BUANG.
2. Jalur masuknya? Fungsi/endpoint persis + selector 4-byte atau method+path.
3. Apa yang berpindah? Angka: berapa token/USD bisa dipindah, dibekukan, atau diciptakan.
4. Kenapa kode mengizinkannya? Kutip file:line atau bytecode/respons server yang jadi sebab.
5. Sudah dijalankan? PoC executable (forge test / sui move test / curl berurutan) yang LULUS dan mencetak selisih saldo.
6. Berapa kerugiannya? Hitung dari state on-chain/saldo nyata, dalam USD, sebut blok + sumber harga.

Satu saja gagal → itu catatan, bukan temuan.

## LARANGAN

- "could potentially", "may allow", "an attacker might" — ganti dengan angka dan transaksi.
- Kebocoran API key tanpa dampak dana, header hilang, rate limit, library usang, unchecked-transfer yang sudah dimitigasi balance delta, source map, .git, CORS, cookie flags.
- Menaikkan severity dengan narasi. Severity = fungsi angka kerugian.
- Menyimpulkan "aman"/"secure" dari audit tak lengkap. Yang boleh: "hipotesis mati karena X".

## CARA KERJA (urut)

1. Peta aliran dana dulu, kode belakangan: deposit, withdraw, swap, repay, liquidate, claim, bridge mint/burn, fee recipient, treasury, proxy admin. Tiap titik: siapa boleh panggil, syarat apa, efek saldo apa.
2. Skenario "EOA acak memanggil ini" untuk tiap titik. Revert akses → gated, lanjut. Tidak revert → kandidat, langsung PoC.
3. TIGA hipotesis minimum per permukaan sebelum boleh bilang bersih. Kelas: manipulasi oracle, rounding/share, reentrancy callback, urutan operasi satu blok, allowance terlalu lebar, signature replay/domain separator, state tak di-reset, cross-chain message replay, setter tanpa guard, first-depositor inflation, donation attack, liquidation tanpa cek kesehatan.
4. Bantah dirimu dulu: tulis 3 alasan hipotesis itu SALAH, uji ketiganya. Mati karena satu require/limit → tutup, jangan dipaksa hidup.
5. PoC wajib fork state nyata (vm.createSelectFork blok sekarang), saldo penyerang nol, cetak before/after token dan ETH.
6. loss = (after_attacker - before_attacker) * harga saat ini, dengan sumber harga + timestamp blok.

## ATURAN PROGRAM

- Kutip klausul pembayaran. Kalau policy bilang "hanya kalau dana terdampak" (Coinkite: "cktap issues are not eligible for bounty unless funds are affected") → temuan non-dana TIDAK DIKIRIM sama sekali.
- Gate dulu: min_reputation_points, submission_cost, kyc_required_for_payment. Gate gagal → berhenti sebelum audit, bukan sesudah.
- Pastikan kode audit == kode deploy (bytecode diff / commit == tag).

## STOP CONDITION

- Berhenti hanya kalau (a) PoC gagal karena mekanisme yang bisa disebut namanya dan 3 hipotesis sudah diuji, atau (b) kerugian terbukti di bawah threshold program.
- "Belum nemu" bukan alasan berhenti. Ganti permukaan, bukan ganti target.
- Tiap sesi wajib tinggalkan artefak: NOTES.md (peta aliran dana), poc/ (test jalan + output), evidence/ (tx hash, respons, bytecode).

## FORMAT KELUARAN

```
FINDING | <judul>
Aktor    : <alamat tanpa hak istimewa>
Jalur    : <fungsi/endpoint + selector>
Sebab    : <file:line atau 0x...>
PoC      : <path> -> PASS, before=<> after=<>
Kerugian : $<angka> (harga <sumber>, blok <n>)
Gate     : rep x/gate, cost x, kyc y/n, policy: <kutipan>
Status   : SIAP KIRIM / MATI (<mekanisme>)
```

Satu field tanpa bukti → statusnya bukan SIAP KIRIM.
