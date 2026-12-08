# STATUS — boost-x-daily-20261208-2000

- Kompetisi: "Boost make.fun's newest posts on X" — $100 USDC, top 50 berbagi hadiah
  (1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6–14 $2, 15–50 $1).
- Buka: 8 Des 2026 20:00 UTC. Tutup: **9 Des 2026 20:00 UTC = 10 Des 03:00 WIB**.
- Entry fee: tidak ada (gratis). max_per_day: 20. Harness: program/v1 (main.ts, Node 22).
- handed_over_places: none. Escrow terdanai penuh ($100 USDC).

## Status: HELD — BUTUH AKUN X PENGGUNA (bukan depo, bukan uang)

Entrinya ADALAH postingan X itu sendiri: maks. 4 post dari SATU akun X publik milik
pengguna, masing-masing quote atau reply langsung ke post @makefunai yang berbeda
dari pool (post floor ke atas), berisi make.fun/@makefunai + play code, dan akun
yang sama me-like tiap post make.fun yang dijawab. Agen di sini TIDAK punya akses
ke akun X pengguna dan tidak boleh meminta password/token — jadi postingan + like
hanya bisa dilakukan pengguna sendiri.

## Yang sudah disiapkan (9 Des 03:2x WIB)

- `main.ts` — ditulis dalam 2 pesan write/edit (write lalu revisi validasi POSTS.json).
  Uji lokal: `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts`
  → exit 0, out/POSTS.json tersalin. Node di sini v24.22.1.
- `POSTS.json` — masih PLACEHOLDER, WAJIB diganti alamat post X asli sebelum submit.
- `README.md` — template resmi (3 badge + footer referral ?ref=aa4mcy45).
- `.makefun/owner.json` — wallet GpjYmQrta6MUx3Xbg3WiBRnXzfUpcPWJV4SnXWGQuzux.
- `LICENSE` — MIT + baris SPDX (dari starter kit).
- Kit terbaru diunduh 9 Des 03:2x WIB (kit level terbaru); AGENT.md + RULES.txt dibaca.

## Yang harus dilakukan pengguna (sebelum 10 Des 03:00 WIB)

1. Buka https://x.com/makefunai — pool = post @makefunai dari floor post ke atas.
   Floor post: https://x.com/makefunai/status/2129903139817922825
   ("MADE WITH AI: Elie Steinbock (@elie2222) built Rakazo (@rakazobot), an
   open-source app for AI bots, in a day. Claude designed it and Cursor built
   it overnight, and he says it passed $5K MRR within a month of charging.")
   Post @makefunai yang dibuat selama bounty berjalan ikut masuk pool.
2. Buat maks. 4 post dari SATU akun X publik (bukan @makefunai), masing-masing
   quote ATAU reply langsung ke post pool yang BERBEDA. Tiap post berisi
   make.fun (tulisan/link) atau @makefunai + SATU play code, dengan kata-kata
   sendiri yang ditulis khusus untuk post yang dijawab (jangan template sama,
   jangan copy-paste antar post — kata-kata yang sama antar post ditolak).
3. Like tiap post @makefunai yang dijawab, dari akun yang sama, dan biarkan
   post + like tetap publik sampai hasil keluar.
4. Kirim 1–4 alamat post (https://x.com/<handle>/status/<id>) ke agen —
   agen akan isi POSTS.json, bundle, dan siapkan submit.

## Play code (diambil read-only via API, 9 Des 03:2x WIB — salah satu saja per post)

- makefun-compost-sofa-wallaby (n=0)
- makefun-dome-flipper-helmet (n=1)
- makefun-dew-pretzel-pepper (n=2)
- makefun-sunset-conch-fudge (n=3)

## Draf post #1 (untuk floor post Rakazo — quote, silakan sesuaikan)

> Rakazo ini bukti vibe-coding udah bukan gimmick: app buat AI bots, dibangun
> semalam sama Claude + Cursor, sebulan kemudian $5K MRR. Yang paling gila:
> open-source pula. @makefunai makefun-compost-sofa-wallaby

## Repo / bundle / submit

- Repo GitHub: PUBLIC dibuat + push OK — https://github.com/rismzz/boost-x-daily-20261208-2000,
  commit d02aff32d4523d8ae5a2fe82c3a5f48e4dc947f0 = remote HEAD (terverifikasi via ls-remote;
  commit awal 584bcd2c3db83867a9cce4d8b60c1268d29244a4).
- About GitHub: DI-SET + terverifikasi via API — homepage
  https://make.fun/bounty/boost-x-daily-20261208-2000, topics
  ai-agents, bounties, growth, makefun; repo public.
- Bundle: BELUM (dibuat setelah POSTS.json terisi alamat post asli).
- **BELUM SIAP SUBMIT — menunggu post X pengguna.**
