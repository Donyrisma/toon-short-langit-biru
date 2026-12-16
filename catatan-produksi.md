# Catatan Produksi - Tes Pertama Skill `toon-shorts-pack`

Video: **"Kenapa Langit Biru?"** - kartun vertikal 9:16, 15 detik, dibuat dari kode
(Remotion + Three.js + Canvas2D), bukan hasil generator video AI.

Tanggal: 2026-12-16. Skill: `community/toon-shorts-pack` (tes pertama, engine default `engine/`).

---

## 1. Apakah pipeline jalan dari nol?

**Jalan sampai MP4.** Tidak ada langkah yang benar-benar memblokir, tapi ada 4 tempat
yang harus di-akali. Semua tercatat di bawah karena ini tes skill.

| langkah | hasil |
|---|---|
| `bash 00-setup/setup.sh` | OK. npm install 8 detik (205 paket), 21 SFX hasil sintesis, still pertama berhasil |
| pilih backend GL | OK, deteksi otomatis: Linux tanpa GPU pakai `--gl=swangle` (dipilih lewat percobaan, bukan asumsi) |
| `tools/bench_render.sh` | OK. **4,7 detik/frame rata-rata (part berat s.d. 8 s/frame)** untuk final 1080x1920. Estimasi video 3 menit: 463 menit (concurrency 1) |
| VO id-ID (`edge-tts`) | OK. `id-ID-ArdiNeural`, rate +10%, 42 event WordBoundary |
| `tools/prep_voice.py` (aligner) | **MACET** - lihat catatan A |
| `tools/mix_sfx.py` | **MACET** - lihat catatan B |
| pass still `--scale=0.4` | OK, dan justru di sini 3 bug ketahuan (lihat catatan C) |
| render final 4 part | OK, tanpa frame gagal |
| `tools/flicker.py` | OK, 0 spike (cek per part) |
| `tools/contact_sheets.py` | OK |
| `tools/analyze_pacing.py`, `tools/find_gaps.py`, `tools/motion_stats.py` | OK |
| upload GitHub contents API | OK, semua link `curl -I` = 200 |

### Catatan A - aligner cuma bisa bahasa Inggris
`tools/prep_voice.py` berhenti dengan `ALIGN FAILED: UNKNOWN WORDS` (29 kata) karena model
pocketsphinx yang dibundel adalah `en-us`. Fallback yang dipakai: timing kata diambil dari
event `WordBoundary` edge-tts, lalu dipetakan ulang ke posisi hasil potong `trim.py`
(supaya tidak ada kata yang kehilangan porsi karena dipotong).
Hasil: 42 kata, durasi 15,05 s, jeda antar kata terbesar 0,178 s (tidak ada yang di atas 0,30 s).
Ditulis manual di `02-videos/langit-biru/build_words.py`.
**Saran skill:** siapkan model `id` atau buatkan jalur fallback WordBoundary resmi,
dan tulis di `01-VOICE.md` bahwa bahasa non-Inggris tidak didukung aligner.

### Catatan B - `mix_sfx.py` gagal di sandbox
`OSError: [Errno 18] Invalid cross-device link` karena tool ini memindahkan file temp dari
`/tmp` ke `/home` dengan hardlink/`os.replace`. Akal: `export TMPDIR=/home/user/toon-work/tmp`
sebelum memanggil. **Saran skill:** pakai `shutil.move()` atau tempdir di filesystem yang sama.

### Catatan C - 3 bug yang ketahuan di pass still (before the long render)
Ini bagian yang paling membuktikan aturan "stills dulu, jangan render panjang buat lihat":
1. **Langit sore error warna** - helper `mixHex()` mengembalikan string `rgb(...)`, tapi parser
   warna cuma membaca `#rrggbb`, jadi saat di-nest keluar `rgb(NaN,NaN,231)` dan 3 still gagal
   (`addColorStop` DOMException).
2. **Caption naik dua baris & nyentuh tepi frame** - `Captions` bawaan memaksa 88px; grup 2 kata
   melebar sampai x=5..635 dari 720 (marjin aman 30px). Diganti komponen sendiri: diukur
   `measureText` dulu, diturunkan sampai muat satu baris di dalam kotak aman (maks 612px),
   tetap di 66% tinggi frame + efek pop 0,8 -> 1,0.
3. **Frame kosong tanpa karakter** - kamera portrait 9:16 itu sempit banget (setengah FOV
   horizontal cuma sekitar 11 derajat di fov 66), jadi "karakter di kiri + matahari di kanan"
   secara matematis tidak muat. Solusinya: matahari ditengahkan (turun di balik bukit di
   kejauhan), karakter tetap di sepertiga kiri, atau diterima sebagai insert pendek.
   Dicek pakai deteksi warna baju + bbox, bukan pakai mata.

### Catatan D - dokumentasi skill lebih maju daripada kode
- `Surface` punya `kind` = brick/wood/plain/plank/tile/carpet/marble - **tidak ada `grass`**.
  Starter `engine/src/Main.tsx` sendiri menulis `kind="grass"` dan tetap jalan, karena esbuild
  tidak memeriksa tipe. Jadi starter skill tidak lolos `tsc --noEmit`.
- `Terrain`/`TerrainNode` disebut di `ASSET-LIBRARY.md` tapi **tidak ada export-nya** di engine ini.
  Tanah/bukit dibuat sendiri: `Ground` (CanvasPlane rumput) + `Mound` (bola dipipiskan), supaya
  permukaan tidak rata dan matahari bisa tenggelam di belakang bukit.
- `CanvasPlane` tidak punya prop `t`; `draw()` dipanggil ulang tiap frame, jadi `t` diambil dari
  closure parent.
- `Person` menerima `V3` (bukan `[number,number,number]` literal) - hal kecil, jangan bikin panik.

---

## 2. Spesisfikasi akhir

| | |
|---|---|
| durasi | 15.243000 s (1080,1920,449,) |
| resolusi / fps | 1080,1920,449, / 30 fps |
| ukuran file | 5.4M (5617214 byte -> 5,62 MB) (target < 10 MB: PASS) |
| audio | -14,0 LUFS integrated, -1,5 dBTP true peak (AAC 160k) |
| codec | H.264 high/yuv420p, CRF 24, faststart |
| frame | 454 (hasil concat; ffprobe melaporkan 1080,1920,449,) 4 part: 0-113, 114-227, 228-340, 341-453) |
| waktu render | 35,5 menit (04:49:03-05:24:33 UTC), 4 part + concat/mux (CPU software WebGL, tanpa GPU, concurrency 3) |
| desain internal | 720x1280 lalu `--scale=1.5` |

QA yang dijalankan: `flicker.py` per part dan utuh (0 spike, tidak ada pola stride),
`contact_sheets.py` (6fps), `analyze_pacing.py`, `motion_stats.py` (static_ratio 0),
`find_gaps.py` (0 jeda > 0,30 s), cek LUFS, cek `curl -I` semua file.

---

## 3. Yang dipakai dari skill

- `engine/` default (bukan `engine-hifi/`) - alesannya: mesin tanpa GPU, dan `engine-hifi`
  tambah biaya shader/fresnel yang justru bikin render CPU makin mahal.
- aset: `toon.tsx` (Box/Ball/Cyl/Extrude/CanvasPlane/Surface), `extra.tsx`
  (Cam/camAt/Arrow3D/Ball), `puppet.ts` (Person/mood/arms/squash), `lib.ts`, `Dust`.
- `00-setup/setup.sh`, `tools/mix_sfx.py`, `tools/synth_sfx.py`, `tools/prep_voice.py` (dicoba),
  `tools/flicker.py`, `tools/contact_sheets.py`, `tools/analyze_pacing.py`, `tools/motion_stats.py`,
  `tools/voice/trim.py`, `tools/voice/find_gaps.py`, `tools/bench_render.sh`.
- dibuat sendiri (karena engine tidak menyediakannya): `library/worlds/skylab/World.tsx`
  (Sky gradient, Ground rumput, Mound, SunRig + rays, Beam, Prism, Molecules, Sparks parabola,
  Cloud, Tree, Flower, Fence, StonePath, BubbleSign), `library/cast/dony.ts`,
  `src/videos/langitbiru.tsx`, `02-videos/langit-biru/build_words.py`.

---

## 4. Ledger kreatif (3 ide per scene, mana yang dipilih)

| beat | 3 ide | dipilih | alesan |
|---|---|---|---|
| 1. hook (0-1,56) | (a) dia nanya ke kamera; (b) dari belakang, kamera naik ke langit; (c) close-up wajah + sky besar | **(b)** | punggung + kepala ngangkat bikin penonton ikut nengok ke atas; langit langsung jadi subjek, bukan latar |
| 2. penjelasan (1,56-8,53) | (a) papan tulis + kapur; (b) **rig cahaya**: matahari di tiang -> berkas putih -> prisma -> molekul udara muncrat biru; (c) zoom ke mata yang memantul langit | **(b)** | paling nggak terduga dan paling fisik: cahaya jadi benda yang bisa dipotong prisma; "biru nyebar" jadi muncrat yang keliatan, bukan tulisan |
| 3. pembalikan (8,53-12,54) | (a) dia nunjuk sunset; (b) **jalur cahaya berundak** dari matahari rendah yang lewat depan bukit, biru "kebuang" ke luar frame, lampu jalan nyala pas kata "jingga"; (c) langit di-pecah jadi strip warna kaya barcode | **(b)** | nutup logika "kenapa sore jadi merah" dengan mekanisme yang sama (perjalanan lebih jauh = biru habis), dan ngasih payoff warna |
| 4. CTA (12,54-15,13) | (a) teks komentar doang; (b) layar dibelah dua panel (siang vs sore) + dia nunjuk kiri-kanan; (c) dia lompat keluar frame | **(b)** (ditambah lompat kecil) | pemirsa disuruh milih, jadi dua pilihan harus keliatan bareng; lompat + papan "KOMEN!" ngejaga beat terakhir nggak diem |

Transisi: 1->2 ghost dissolve (kamera nyodor ke berkas), 2->3 flash + whip warna (langit nyala lalu jadi jingga), 3->4 zoom out ke kartu dua panel. Tidak ada dua scene bersebelahan yang ngulang layout/kamera/transisi/aksi.

Akting yang disengaja: anticipation sebelum nunjuk (tension 0,45, 0,16 s), susut-spread pas mendarat
di "nabrak", mata ngikutin objek (`lookX`) bukan natap kamera, tangan kaku "hold" di 0,09 s
sebelum lemes (follow-through), dan kaki tetap di tanah + shadow blob di semua beat.

---

## 5. Lisensi Stick3D - masih abu-abu (baca sebelum pakai komersial)

`licenses/` di dalam pack cuma ngasih **Inkbeat** (font, MIT + third-party notices).
**Aset 3D "Stick3D" dibundel tanpa file lisensi, tanpa README izin, tanpa attribution URL.**
Artinya:
- kita nggak bisa nyebut aset itu bebas pakai; statusnya "tidak diketahui", bukan "bebas";
- di video ini **aset Stick3D tidak dipakai** (semua objek digambar sendiri di `World.tsx` dan
  karakter digambar di canvas 2D), jadi rilis ini aman dari sisi itu;
- buat pemakaian berikutnya: konfirmasikan izin Stick3D dulu sebelum dipakai di konten klien,
  atau ganti dengan asset yang jelas lisensinya.

---

## 6. Penilaian visual vs ekspektasi "reel low-poly"

Jujur, dengan catatan aku nggak bisa lihat gambarnya langsung (model tanpa visi di task ini;
QA dilakukan lewat angka: bbox warna karakter, persentase pixel putih caption, histogram, flicker,
pacing, LUFS). Yang bisa dikatakan:

- **Yang menang dari reel low-poly biasa:** garis toon tebal + warna solid + shadow blob bikin
  frame kebaca di HP; karakter punya muka, baju, dan ekspresi (6 mood) yang konsisten lintas
  scene; objek 3D beneran (prisma, tiang matahari, bukit, gedung) jadi kamera bisa dorong/geser
  tanpa menyontek; caption tebel dan aman dari teks AI yang hancur.
- **Yang masih kalah:** ini tetap "stik manekin di dunia 3D", bukan low-poly 3D yang punya
  material/lighting. Bayangan masih blob, bukan shadow map; rumput/tanah masih gambar canvas;
  dan tanpa GPU semuanya dibayar pakai waktu (5,14 s/frame). Buat reel 15 detik masih masuk akal,
  buat 40 detik di mesin ini udah nggak enak.
- **Rasa gerak:** kamera selalu geser + objek selalu gerak (static_ratio 0,0), tapi aksinya
  memang dibatesin sama engine: tangan "kaku" (engkol di siku), bukan rig IK halus.
- **Kesimpulan:** pipeline-nya layak dipakai beneran. Yang perlu dibenerin bukan idenya, tapi
  detail teknis: dokumentasi vs kode (`grass`/`Terrain`), caption yang kepanjangan, aligner
  bahasa, dan bug `TMPDIR`. Di mesin ber-GPU ongkos render akan turun drastis dan hasilnya
  harusnya identik (render deterministik per frame).
