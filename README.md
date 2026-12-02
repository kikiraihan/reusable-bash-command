# Reusable Bash Command

Kumpulan script Bash yang dapat digunakan ulang untuk kebutuhan scripting dan otomasi proyek, seperti analisis struktur direktori, pengelolaan file, logging, dan lainnya.

Dibuat oleh [@kikiraihan](https://github.com/kikiraihan)

---

## generate_project_structure.sh

Script untuk menghasilkan:

- Struktur direktori proyek (mirip `tree`, tapi tanpa dependensi eksternal)
- Berguna untuk memberikan konteks kepada AI LLM ketika ingin memberi perintah
- Daftar semua file dalam format JSON
- Mendukung pengecualian folder yang tidak ingin disertakan

### Cara Pakai

```bash
./generate_project_structure.sh [folder_yang_ingin_diabaikan...]
````

Contoh:

```bash
./generate_project_structure.sh .git node_modules target build
```

### Output

* `struktur_folder_project.txt`
  Struktur direktori dengan indentasi seperti:

  ```
  ├── config/
      ├── SecurityConfig.java
  ├── controller/
      ├── ProductController.java
  ```

* `list_file_project.json`
  JSON array dari semua path file:

  ```json
  [
    "config/SecurityConfig.java",
    "controller/ProductController.java"
  ]
  ```

---

## my-commits.sh

Laporan commit milik sendiri dari banyak project sekaligus: pilih rentang tanggal, project, dan branch
(bisa wildcard seperti `*kiki*`). Report bisa tampil di terminal, disimpan ke file, atau dirangkum AI
jadi daily standup / weekly report. Detail lengkap ada di [`my-commit-readme.txt`](my-commit-readme.txt).

```bash
./my-commits.sh --show
```

![Contoh my-commits.sh --show](screenshots/my-commits.png)

---

## git-featuring-branch (gfb)

Kumpulan fungsi zsh untuk alur kerja feature branch. Pasang dengan `source` dari `~/.zshrc`:

```bash
source /path/to/reusable-bash-command/git-featuring-branch
```

Ketik `gfbmain` untuk daftar semua perintah, atau `gfbmain help <cmd>` / `<cmd> -h` untuk bantuan detail.

### Contoh penggunaan

**`gfbmain`** — ringkasan semua perintah

![gfbmain](screenshots/gfbmain.png)

**`gfbstatus`** — git status versi lengkap: upstream, posisi terhadap base, staged/changes/untracked, commit belum di-push, dan langkah berikut

![gfbstatus](screenshots/gfbstatus.png)

**`gfbls`** — daftar branch, urut terakhir dipakai, dengan status sinkron ke origin

![gfbls](screenshots/gfbls.png)

**`gfblog main`** — commit di branch aktif yang belum ada di base

![gfblog](screenshots/gfblog.png)

**`gfbcommits`** — daftar N commit terakhir sebuah branch, ditandai asalnya: `●` dibuat di branch ini, `◆` merge commit, `○ ← <branch>` dari branch lain (di-merge masuk / branch induk tempat branch ini dibuat), `·` sudah ada di base

```bash
gfbcommits                    # 30 commit terakhir branch aktif, base master/main
gfbcommits 50                 # 50 commit ke belakang
gfbcommits -b develop 20      # base develop
gfbcommits -o                 # hanya commit milik branch ini
gfbcommits -m kiki/feat/SP-900  # branch lain, tanpa merge commit
```

**`gfbshow`** — bedah satu / beberapa commit: info & branch yang memuatnya, ringkasan AI (apa yang berubah + yang perlu diperhatikan), daftar file berubah (+/-), lalu di akhir ditanya apakah mau lihat potongan baris yang berubah per file (lengkap dengan nomor baris)

```bash
gfbshow                       # commit terakhir (HEAD), di akhir ditanya: tampilkan baris berubah? (Enter = tidak)
gfbshow 56c97cde              # commit tertentu
gfbshow 56c97cde -d           # langsung tampilkan semuanya, tanpa ditanya
gfbshow 011ed31-7d8eff1       # range inklusif (juga 011ed31..7d8eff1), diff gabungan
gfbshow 011ed31, 735998e      # pilih beberapa commit, baris berubah per commit
gfbshow HEAD~1 -x             # tanpa ringkasan AI
gfbshow 56c97cde -f Services -a   # file Services saja, semua baris
gfbshow 56c97cde -p gemini    # ringkasan via Gemini
```

**`gfbcompare main feature/payment-webhook`** — bandingkan dua branch: common ancestor, commit yang hanya ada di masing-masing, dan file yang berbeda. Kalau daftar commit terpotong, di akhir ditawarkan untuk tampilkan semua

```bash
gfbcompare . master -s a        # fokus: commit branch aktif yang belum ada di master
gfbcompare . master -s b -m     # fokus: commit master yang belum masuk, tanpa merge commit
gfbcompare develop @ -n 0       # tampilkan semua commit (default maks 20 per sisi)
gfbcompare develop @ -f src/services   # commit & file dibatasi ke path itu
```

![gfbcompare](screenshots/gfbcompare.png)

**`gfbrenew`** — perbarui branch aktif dengan master terbaru, tanpa risiko kehilangan kerjaan

```bash
gfbrenew              # split-payment → backup split-payment-old-20261111, buat ulang dari origin/master, merge backup
gfbrenew -b develop   # pakai develop sebagai base
gfbrenew kiki/feat/SP-829   # branch lain, tanpa checkout (merge di memori; dibatalkan kalau akan conflict)
gfbrenew -dp          # hapus backup di akhir tanpa tanya + push (fast-forward, tanpa force)
gfbrenew -k           # simpan backup tanpa tanya
gfbrenew -n           # dry-run, lihat rencana saja
```

- Nama backup `<branch>-old-YYYYMMDD`; kalau tanggal sama sudah ada → `-2`, `-3`, dst. Backup hanya lokal.
- Backup dihapus paling akhir: tanpa `-d`/`-k` ditanya dulu (default: tidak dihapus).
- Tanpa argumen / `@` / `.` = branch aktif. Branch lain diperbarui tanpa checkout, jadi uncommitted changes di branch aktif aman; branch yang terbuka di worktree lain harus dijalankan dari worktree itu.
- Base diambil dari `origin/<base>` tanpa checkout, jadi aman dipakai di worktree. Upstream branch dipertahankan.
- Kalau conflict: proses berhenti, backup tetap aman, dan ditampilkan perintah untuk batal & kembali seperti semula.

**`gfbpropen`** — buat Pull Request (via `gh`) dari branch aktif ke base **sandbox** (`develop`, `dev_sprint_N`, …) atau **master**, dengan judul & deskripsi dari AI (seperti `gfbpr`)

```bash
gfbpropen                     # pilih tujuan: 1 sandbox / 2 master / 3 lainnya (Enter = rekomendasi)
gfbpropen -dev                # ke base sandbox terakhir repo ini (juga -sandbox, -s, --stage)
gfbpropen --master -w         # ke master, lalu buka PR di browser (juga --prod, -M)
gfbpropen dev_sprint_9a       # base eksplisit; jenis ditebak dari nama, lalu diingat
gfbpropen -dev -d -r budi     # draft + reviewer
gfbpropen -dev -- --label ppob   # opsi tambahan diteruskan ke gh pr create
gfbpropen -dev -f             # tanpa konfirmasi sama sekali
gfbpropen -dev -n             # dry-run, lihat rencana saja
gfbpropen --remember          # base sandbox & master yang diingat repo ini
gfbpropen --set-sandbox dev_sprint_9a   # set ingatan manual (juga --set-master, --forget)
```

- **Rekomendasi tujuan**: sandbox kalau commit branch belum ada di base sandbox, master kalau semua commit sudah masuk sandbox. Kalau ada `dev_sprint_*` yang lebih baru (urutan nama) dari base yang diingat, ditawarkan untuk dipakai.
- **Ingatan per repo**: base terakhir per jenis disimpan di git config lokal (`gfb.prsandbox` / `gfb.prmaster`), jadi beda tiap repo dan ikut terbaca di semua worktree repo itu. Diperbarui setiap PR berhasil dibuat.
- **Alur**: fetch → pilih base → cek PR yang sudah terbuka (ditampilkan, tidak dibuat dobel) → daftar commit → **pull base** → **cek conflict dengan base** → push kalau head belum ada / belum terbaru di origin (tanpa force push) → generate judul & deskripsi → preview `[y]a / [e]dit ($EDITOR) / [r]egenerate / [n]batal` → `gh pr create`.
- **Pull base**: sebelum cek conflict, `origin/<base>` di-fetch lalu branch lokal `<base>` di-fast-forward (kalau ter-checkout di worktree lain, di-`merge --ff-only` di worktree itu). Gagal → proses dibatalkan: fetch gagal, base lokal diverged (punya commit yang tidak ada di origin), atau worktree base ada perubahan belum di-commit. Kalau tidak ada branch lokal `<base>`, dibandingkan dengan `origin/<base>` yang baru di-fetch. Saat dry-run hanya fetch, branch lokal tidak diubah.
- **Cek conflict**: sebelum push & buat PR, branch disimulasikan merge ke base yang sudah di-pull via `git merge-tree --write-tree` (tidak menyentuh working tree / index). Kalau ada conflict, proses **dibatalkan** (juga dengan `-f`), daftar file conflict ditampilkan beserta saran penyelesaian (`git merge origin/<base>` atau `gfb -pm <base> <branch-fix-conflict>/@`). Ikut berjalan saat dry-run (`-n`). Butuh git ≥ 2.38.
- Semua langkah dikonfirmasi, kecuali `-f`. Kalau AI gagal, judul & deskripsi diambil dari daftar commit (`--no-ai` untuk langsung begitu).
- Butuh `gh auth login` dan `GROQ_API_KEY` / `GEMINI_API_KEY` (lihat `gfbpr -h`).
- **Ticket Meegle**: setelah PR ke **master** dibuat (atau ternyata sudah terbuka), ditawarkan komentar update ke ticket via `gfblarkcomment`. `--comment` = langsung jalan (juga untuk sandbox), `--no-comment` = tidak ditawarkan. Dengan `-f` tidak ditanya, hanya ditampilkan perintah `gfblarkcomment`-nya. Kalau `meegle` CLI tidak ada, langkah ini dilewati.

**`gfblarkbranch`** — kebalikan `gfblarklink`: dari link/ID ticket Lark → branch terkait

```bash
gfblarkbranch https://project.larksuite.com/spd/issue/detail/24947357
gfblarkbranch 24805879       # ID saja
gfblarkbranch -c 24805879    # + branch yang memuat commit ber-ID ini (mis. develop / sprint)
gfblarkbranch -r 24805879    # repo ini saja, walau di dalam workspace
gfblarkbranch -x 24805879    # tanpa fetch origin
```

- Menampilkan branch yang namanya memuat ID (dicocokkan utuh), lokal/origin, kapan terakhir commit,
  status merged ke base, dan worktree kalau sedang terbuka. Bisa copy nama branch ke clipboard.
- Di dalam workspace multi-repo (`.gfbwt-ws`), semua repo dicari sekaligus (fetch paralel).

**`gfblarkcomment`** — kirim komentar update (commit + PR) ke ticket Meegle/Lark via `meegle` CLI

```bash
gfblarkcomment                      # ticket dari ID di nama branch aktif (mis. ...-24368313)
gfblarkcomment https://project.larksuite.com/spd/issue/detail/25126312
gfblarkcomment 25117377 25126312    # beberapa ticket sekaligus (branch general)
gfblarkcomment --ai                 # isi komentar per ticket dibuat AI (commit yang relevan saja)
gfblarkcomment -t fixed             # topik langsung: fixed / added-feature / finished / in-progress / update
gfblarkcomment -b dev_sprint_9a     # commit dibanding sprint, bukan master
gfblarkcomment --pr https://github.com/org/repo/pull/12   # link PR tertentu
gfblarkcomment -n                   # preview saja, tidak dikirim
```

- **Ticket**: argumen (link / ID) → ID di nama branch (angka ≥ 7 digit) → kalau tidak ada, ditanya link/ID-nya (bisa lebih dari satu, pisahkan spasi). Link di-decode dengan `meegle url decode`; ID tanpa link memakai space `spd` (ubah per repo: `git config gfb.larkspace <simple_name>`, atau `-s`).
- **Isi komentar**: daftar commit `origin/<base>..<head>` (base default = base master yang diingat `gfbpropen`), branch & repo, dan PR terbuka dari head (`gh pr list`) atau `--pr`. Dengan `--ai`, AI menulis status + root cause/fix dari commit yang relevan dengan judul & deskripsi ticket; link PR tetap ditambahkan apa adanya.
- **Topik** (baris pertama komentar, mis. **Fixed**): `-t fixed | added-feature | finished | in-progress | update` atau teks bebas (`-t "Ready for QA"`). Tanpa `-t` selalu ditanya (1–5 / ketik sendiri); Enter = tebakan dari nama branch (`fix` → fixed, `feat` → added-feature, selain itu update). Dengan `-f` tanpa `-t` langsung pakai tebakan itu. Mode `--ai` juga memakai topik ini.
- Setelah komentar terkirim, link ticket Lark-nya ditampilkan (`https://<host>/<space>/<issue|story>/detail/<id>`).
- Tiap ticket di-preview: `[y]a / [e]dit ($EDITOR) / [s]kip / [n]batal`; `-f` kirim tanpa konfirmasi.
- **Wajib `meegle` CLI** yang sudah login (`meegle auth login`); kalau tidak ada / belum login → error.

**`gfbrel`** — cari branch "kembaran" di project lain, untuk deliver/deploy fitur lintas repo

```bash
gfbrel                       # pakai nama branch aktif
gfbrel 24095231              # ID ticket / keyword / nama branch
gfbrel -f                    # fetch origin semua repo dulu (paralel)
gfbrel -i pg,mono            # repo tertentu saja (alias .gfbwt-ws / nama folder)
gfbrel -a                    # semua kandidat lemah (default maks 3 per repo)
```

- Repo yang dicari: semua repo di `.gfbwt-ws` kalau ada, selain itu semua repo git yang bersebelahan
  dengan repo utama. Repo ini sendiri dilewati. Tidak bergantung pada worktree: yang dibaca ref
  lokal + `origin`, worktree hanya info tambahan.
- **✓ kuat**: nama sama persis, ID ticket sama (`24095231` / `SP-900`), atau nama sama dengan prefix beda.
  **~ lemah**: hanya kata yang mirip, atau semua commit sudah ada di base dan commit terakhir > 14 hari
  (kemungkinan branch lama yang kebetulan namanya sama).
- Tiap kandidat menampilkan bukti: lokal/origin, worktree / aktif di repo utama, `+N commit vs base`
  (atau sudah ada di base), commit terakhir, dan author kalau bukan kamu. Ringkasan di akhir menyebut
  repo mana yang tidak punya branch terkait.

**`gfbwt`** — kelola git worktree: 1 branch = 1 folder, kerjakan beberapa branch sekaligus tanpa stash/checkout

```bash
gfbwt                                 # daftar worktree: status file, sinkron origin, commit terakhir
gfbwt add kiki/feat/SP-900 develop    # worktree branch baru dari origin/develop, lalu cd ke sana
gfbwt add kiki/feat/SP-829            # branch yang sudah ada (lokal/origin)
gfbwt go 829                          # cd ke worktree yang cocok
gfbwt main                            # kembali ke repo utama
gfbwt rm -b @                         # hapus worktree ini + branch-nya (lokal + origin)
gfbwt clean develop -b                # prune worktree hilang + hapus yang sudah merged
gfb -pw develop kiki/feat/SP-901      # gfb versi worktree: repo utama tidak di-checkout
```

- Lokasi: `../<repo>.wt/<branch-slug>` (ubah dengan `GFB_WT_DIR`).
  Kalau folder induk repo punya `.gfbwt-ws`, lokasinya jadi `<induk>/.wt/<branch-slug>/<repo>` (lihat workspace multi-repo di bawah).
- Setelah `add`: `.env*` yang di-gitignore di-copy dari repo utama, `vendor/` & `node_modules/`
  di-clone dengan APFS copy-on-write (`-i` untuk `composer install`/`npm ci`, `-x` tanpa deps),
  lalu `.gfbwt-setup` dijalankan kalau ada.
- `vendor/` sengaja tidak di-symlink: `__DIR__` PHP mengikuti symlink, sehingga autoload Composer
  akan memuat kode dari repo utama, bukan dari worktree.
- Terintegrasi: `gfbls` menandai branch di worktree lain dengan `⎇`, `gfbdel`/`gfbclean` tidak
  mencoba menghapus branch yang masih terbuka di worktree.

**`gfbwt ws`** — workspace multi-repo: 1 branch = 1 folder berisi beberapa repo yang sejajar.
Cocok kalau satu fitur menyentuh beberapa repo (mis. backend + admin panel) dalam satu folder induk.

```
projects/                     ← folder induk, berisi .gfbwt-ws
├── api-gateway/              ← repo utama (tetap)
├── web-dashboard/            ← repo utama (tetap)
└── .wt/
    └── kiki-feat-SP-900/     ← 1 workspace = 1 branch
        ├── api-gateway/      ← worktree
        └── web-dashboard/    ← worktree, branch sama, sejajar
```

```bash
# projects/.gfbwt-ws — per baris: <alias> <folder-repo> [base-default]
api   api-gateway     develop
web   web-dashboard   develop
```

```bash
gfbwt ws                                   # daftar workspace + status tiap repo + worktree di lokasi lama
gfbwt ws add kiki/feat/SP-900 api web      # worktree kedua repo sekaligus (semua dicek dulu)
gfbwt ws add @ web                         # lagi kerja di api, tambah web di sebelahnya (branch sama)
gfbwt ws add kiki/feat/SP-900 web:master   # base khusus untuk repo itu
gfbwt ws go web                            # dari dalam workspace → pindah ke repo web
gfbwt ws rm -b @                           # hapus workspace ini + branch-nya di semua repo
gfbwt ws migrate                           # pindahkan worktree lama <repo>.wt/... ke .wt/<branch>/<repo>
```

- Dengan `.gfbwt-ws`, `gfbwt add` / `gfb -w` biasa juga menaruh worktree di `.wt/<branch>/<repo>`,
  jadi hanya ada satu aturan lokasi dan repo lain dengan branch yang sama selalu ada di folder sebelah.
- Tanpa symlink: `../web-dashboard` dari dalam worktree tetap mengarah ke pasangannya, grep/IDE aman.
- Branch yang sudah punya worktree di lokasi lama → `ws add` menawarkan pindah (`git worktree move`,
  perubahan yang belum di-commit ikut pindah).

> Screenshot diambil dari repo demo (`api-gateway`, `web-dashboard`, `mobile-app`) dengan data commit contoh.

**`gfbwt ws serve`** — repo utama ikut branch workspace, untuk testing di server lokal (Valet, nginx, Herd, dll.)
yang menunjuk ke folder repo utama. Domain dan konfigurasi server tidak perlu diubah.

```bash
gfbwt ws serve                    # status: tiap repo utama sedang di branch apa + cek .env
                                  #   (di dalam workspace → langsung ditawari pindah)
gfbwt ws serve @                  # semua repo utama yang ada di workspace ini ← branch ini
gfbwt ws serve @ api              # hanya repo api
gfbwt ws serve web                # dari dalam workspace: sama dengan "@ web"
gfbwt ws serve SP-900             # dari mana saja di workspace: pilih workspace dengan keyword
gfbwt ws serve -n @               # dry-run, tampilkan rencana saja
gfbwt ws serve -y @               # tanpa konfirmasi (stash, composer install, salin .env otomatis)
gfbwt ws serve reset              # repo utama kembali ke branch asal sebelum serve
gfbwt ws serve reset -b           # kembali ke base (.gfbwt-ws / origin/HEAD), bukan branch asal
gfbwt ws serve reset all -bp      # semua repo utama ke base + git pull --ff-only
```

Contoh alur (workspace `kiki-feat-SP-900` berisi `api-gateway` (alias `api`) + `web-dashboard` (alias `web`),
`api.test` dan `admin.test` di-`valet link` ke repo utama):

```bash
cd .wt/kiki-feat-SP-900/web-dashboard  # bebas dari repo mana pun di workspace
gfbwt ws serve
#   Repo utama
#     api    ⎇ develop
#     web    ⎇ master   ✎ 2 file
#   Workspace ini
#     api    kiki/feat/SP-900 @a1b2c3d
#            ▲ 1 key ada di .env worktree, belum di .env utama: PAYMENT_SPLIT_URL
#            ≠ 1 key beda nilai dengan worktree: DB_DATABASE
#     web    kiki/feat/SP-900 @9f8e7d6
#            ▲ 3 file belum di-commit di worktree — tidak ikut (commit, lalu serve lagi)
#            ✓ .env sinkron
#   ? Pindahkan repo utama (api, web) ke branch ini? [y/N] y
#   ✔ api develop → kiki/feat/SP-900 @a1b2c3d
#   ℹ api: 2 migration baru  → cd ~/…/api-gateway && php artisan migrate
#   ? Salin 1 key dari .env worktree ke .env utama api? [Y/n]
#   › web: 2 file di-stash (gfbwt-serve: master)
#   ✔ web  master → kiki/feat/SP-900 @9f8e7d6

# test di https://api.test & https://admin.test …
# commit baru di worktree? status menampilkan "↻ N commit baru", jalankan lagi:
gfbwt ws serve -y @

# selesai: rollback migration fitur dulu (diingatkan otomatis), lalu kembalikan
gfbwt ws serve reset              # api → develop, web → master + stash dikembalikan
```

- Git melarang satu branch terbuka di dua worktree, jadi repo utama di-checkout **detached** ke commit
  branch itu. Hanya yang sudah di-commit yang ikut; commit baru → jalankan `serve` lagi.
- Repo utama kotor → di-stash dulu, lalu dikembalikan (`stash pop`) saat `reset`.
- Cek `.env`: key yang ada di `.env` worktree tapi belum di `.env` utama (ditawari salin),
  key `.env.example` (versi branch) yang belum di-set di mana pun, key yang nilainya beda.
- `composer.lock` / `package-lock.json` berubah → ditawari `composer install` / `npm ci`.
  Migration baru → diingatkan `migrate`; saat `reset` diingatkan `migrate:rollback --step=N` dulu.
- Laravel: `php artisan optimize:clear` otomatis setelah pindah.
- `gfbwt ws rm` workspace yang sedang di-serve → repo utama otomatis di-reset dulu.
- `gfbwt ws` menandai workspace yang sedang dipakai repo utama dengan `◉ serve: api, web`.
- State tersimpan di `<induk>/.wt/.gfbwt-serve`.

**`gfbwt ws config`** — rawat `.gfbwt-ws`: file ini hanya dibaca oleh perintah lain, jadi lama-lama bisa usang

```bash
gfbwt ws config        # cek base usang/kosong + repo yang punya worktree di .wt tapi belum terdaftar
gfbwt ws config -n     # dry-run
gfbwt ws config -a     # + tawarkan semua repo git di folder induk
gfbwt ws config -y     # terapkan tanpa tanya (alias pakai usulan)
gfbwt ws check         # cek saja: masih ada repo git di folder induk yang belum terbaca .gfbwt-ws?
                       #   exit 1 kalau ada temuan → bisa dipakai di script / hook
```

```
    alias    repo            base      aktif     status
    api      api-gateway     develop   master    ▲ usang (develop terakhir 203 hari lalu, master 20 jam lalu)
    web      web-dashboard   develop   develop   ✓
    biller?  biller-service  -         master    ＋ belum terdaftar, punya 1 worktree
  ? Terapkan 2 perubahan ke .gfbwt-ws? [Y/n]
```

- **Base aktif** = `master`/`main`/`develop` yang commit terakhirnya paling baru (origin, lalu lokal).
  `origin/HEAD` sengaja tidak dipakai karena sering tertinggal (masih `develop` padahal tim sudah pindah ke `master`).
- **Usang** = base tertulis tertinggal lebih dari 30 hari dari base aktif (ubah dengan `GFBWT_STALE_DAYS`).
- Komentar dan urutan baris di `.gfbwt-ws` dipertahankan.
- `gfbwt add` / `gfb -w` untuk repo yang belum terdaftar (tapi folder induknya workspace) langsung menawarkan
  pendaftaran: `? Daftarkan sebagai alias? (Enter = biller, base master; - = tidak)`.
- `gfbwt ws` menampilkan `config ▲ …  → gfbwt ws config` kalau ada yang perlu dirawat.

**`gfbrepos`** — dari folder induk, lihat branch aktif semua repo di bawahnya sekaligus

```bash
cd ~/projects        # folder induk berisi banyak repo
gfbrepos             # semua repo (anak langsung): branch, status file, sinkron origin, commit terakhir
gfbrepos payment     # filter nama folder / branch
gfbrepos -w          # + semua worktree (.wt/<branch>/<repo>, <repo>.wt/<branch>)
gfbrepos -d 2        # cari sampai 2 level folder
```

```
  ◆ gfbrepos  5 repo di ~/projects

    api-gateway     ◉ kiki/feat/SP-900   ✓ bersih   -          2 hours ago    ⎇2
    web-dashboard   ◉ kiki/feat/SP-900   ✓ bersih   -          3 hours ago    ⎇1
    mobile-app      develop              ✓ bersih   sinkron    6 months ago
    docs-site       kiki/feat/SP-1257    ✎ 3 file   sinkron    7 months ago
    legacy-service  master               ✓ bersih   ↓50        6 months ago
```

- Hijau = branch utama (`master/main/develop/...`), `◉` = repo utama sedang `gfbwt ws serve`,
  `⎇N` = punya N worktree.

---

## Others

Script lain akan ditambahkan di sini bila tersedia.
