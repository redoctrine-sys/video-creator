# Lane A — Resep operasional dokumenter/edutainment 16:9

Detail pelaksanaan Lane A di `video-creator`. Sumber resep: saduran `references/K9-edutainment.md` di `clipper-ultimate` (disebut "dokumen K9" di bawah) + log dua produksi nyata Juliane. Bila dokumen K9 dan berkas ini berbeda, dokumen K9 adalah rujukan mesinnya — berkas ini adalah generalisasinya; konflik dicatat dan dilaporkan, tidak dipilih diam-diam.

Tanda: **[D]** terbukti di produksi nyata kami · **[T]** butuh tes · **[A]** asumsi/pedoman luar.

## 1. Folder produksi

Satu folder per produksi (di luar folder skill), isinya mengikuti pola K9:

```
naskah-<slug>.md            (salinan naskah TERKUNCI; sha256 dicatat di log)
conv/                       naskah.txt · naskah_index.json · script_cards.json ·
                            shot_plan.json · konversi_laporan.json · cards.json
vo/                         <unit>.wav per unit suara + vo_ukur.json + tts_texts.txt
aset/                       paket footage-finder + grafis buatan sendiri + bed/sfx
aset_ledger.json            ledger gabungan (entri footage-finder + entri produksi)
project.json · production.json
qc_frames/                  frame cek mata dari berkas final
final.mp4 · <slug>.srt · <slug>.vtt · chapters.txt
deskripsi-draf.md · review-sheet.md · production-log.md
```

Render panjang dijalankan **terlepas dari sesi** (pola clipper: `setsid nohup … &` di Linux) dan **diserialkan** — satu render berat pada satu waktu; TMPDIR diarahkan ke disk kerja, bukan tmpfs kecil. Teks `reason`/keputusan di `project.json` **tidak diubah sesudah render** (mengubahnya membuat berkas ≠ yang dirender).

## 2. Konversi naskah → rencana (A1 + A4)

Alat: `naskah_to_clipper.py` (clipper). Urutan yang benar, jangan dibalik:

1. **Konversi estimasi** (tanpa `--vo-dir`): menghasilkan unit suara, kerangka `shot_plan.json` dari kolom **Niat visual**, chapter dari peta beat. Peringatan konverter (bagian "Naskah bersih untuk TTS" ≠ kolom Narasi; kolom Kata ≠ hitungan) dicatat — **tabel naskah adalah kanon**.
2. VO dibuat (§3).
3. **Konversi ulang dengan `--vo-dir vo`**: durasi **terukur**; offset kartu, batas shot, dan chapter dihitung ulang dari VO nyata. Semua keluaran tahap 1 yang menyangkut waktu **dibuang**.

Aturan penguraian niat visual (dari dokumen K9 §7): `;` memisahkan shot; frasa "bila tidak, …" adalah **fallback** shot sebelumnya, bukan shot baru; kata gerak ("zoom pelan", "pan", "tanpa wajah") adalah catatan gerak, bukan shot. **Pelajaran produksi [D]:** adaptor dapat menghasilkan fragmen semu dari catatan gerak (kasus Juliane v2: potongan "gerak: zoom masuk perlahan." sempat terbaca sebagai shot) — produser **membaca ulang shot_plan baris per baris** dan menggabungkan fragmen ke shot induknya sebelum gerbang berikutnya; unit > 8 dtk yang memang panjang tetap dipecah menjadi shot-shot **bervisual berbeda**.

## 3. VO (A3)

- Satu berkas per unit: `vo/<unit>.wav`, dibuat `tts_batch.py` (clipper). Perintah TTS dapat diatur (CLI → env `CLIPPER_TTS_CMD(_JSON)` → `project.json` `vo.tts_cmd` → bawaan Helio bila binernya ada).
- **Suara kanonik narasi: Helio** (`avocado_v2:MAI_03`, bahasa id) — keputusan user di clipper (lock #45). **Suara lain = override tercatat:** alasan + tanggal di `production.json`, pace **diukur ulang** untuk suara itu (angka Helio tidak diimpor), status [T] sampai G-HUMAN.
- **Pace:** diukur dari `vo_ukur.json`; sah sebagai angka kerja bila ≥ 20 unit [D: Juliane v2 2,543 kata/dtk dari 56 unit; Juliane-Fern 2,03 dari 66 unit]. Angka pace adalah sifat naskah+suara — durasi final mengikuti pace terukur, dan selisihnya terhadap taksiran naskah **dicatat sebagai deviasi**, bukan diperbaiki dengan mengubah teks.
- **Pelafalan:** daftar pelafalan dari naskah (nama, tempat, tanggal, angka) diterapkan ke **teks yang dikirim ke TTS** (`vo/tts_texts.txt`: ejaan fonetik, angka/tanggal dieja penuh). Naskah kanon tidak berubah; kartu/SRT memakai ejaan kanon.
- **Jebakan teknis [D]:** WAV keluaran Helio membawa header ID3v2 yang ditolak ffprobe ("invalid start code ID3 in RIFF header") — wrapper produksi men-strip header itu (ukuran synchsafe) sebelum berkas dipakai. Periksa keluaran TTS dengan ffprobe **sebelum** konversi terukur; kegagalan strip = kegagalan senyap di hilir.
- **Suara dialog:** mengikuti lembar casting proyek. Satu tokoh = satu suara/tool yang konsisten. **Fallback tercatat [D]:** pada Juliane-Fern, tool casting yang direncanakan (Fish Audio, Cartesia) tidak punya akses API/konektor di lingkungan produksi → dialog dialihkan ke keluarga suara narator yang berbeda (Maria: varian berbeda; Ayah: varian + speed/pitch disesuaikan). Yang membuat ini sah: (a) dicoba dulu jalurnya dan kegagalannya dibuktikan, (b) dicatat sebagai deviasi bernomor di log + `production.json`, (c) diajukan ke user sebagai butir nilai di G-HUMAN. Fallback tanpa tiga hal itu = pelanggaran.
- Take TTS bersifat nondeterministik: ukur tiap take, pilih yang masuk anggaran; jangan mengasumsikan take pertama.

## 4. Rencana shot terisi (A2)

Per shot di `shot_plan.json`, produser mengisi:

| Kolom | Aturan |
|---|---|
| `aset` | id entri di `aset_ledger.json` — berkasnya datang dari paket footage-finder (atau grafis buatan sendiri §5) |
| `narasi_menambah` | **Wajib ≥ 3 kata** dan bukan pengulangan niat visual: informasi yang ditambah narasi atas gambar (angka, sebab, atribusi, konteks, keraguan). Cek mekanis `k9_tools coverage`; penilaian sungguhan di G-HUMAN |
| `gerak` | `ken_burns` (pola bergantian: zoom masuk · pan kiri→kanan · zoom keluar · pan kanan→kiri) atau `diam` beralasan |
| `label_layar` | wajib bila aset AI realistis (mis. `REKONSTRUKSI AI` / `ILUSTRASI AI`, terbaca ≥ 2 dtk) |
| `src_in` | untuk shot klip video: titik masuk di berkas sumber |

Batas bentuk (dokumen K9 §5, heuristik kami): **durasi shot maks 8 dtk**; **visual tanpa narasi beruntun maks 8 dtk**; deret satu jenis shot > 5 beruntun = WARN; satu aset > 2× pemakaian = WARN — WARN diterima hanya dengan alasan tertulis di `production.json` (kasus sah [D]: model/grafis yang memang dikunjungi ulang sebagai jangkar visual, seperti diagram jatuh dan foto pesawat pada Juliane-Fern, masing-masing 3×).

Hook & premis (waktu saja, isi milik script-forge): produser menetapkan `hook_akhir_id` + `premis_akhir_id`; cek `coverage`: **hook selesai ≤ 15 dtk, premis ≤ 30 dtk** pada rencana **terukur**. Gagal = naskah kembali ke script-forge, bukan timing digeser. Penetapan ID penutup yang tidak jujur (menunjuk unit awal padahal taruhan baru tuntas belakangan) harus disertai catatan transparan di shot_plan — kasus Juliane-Fern dicatat persis begitu.

### Fungsi shot & routing sumber visual (saduran metode OpenVideo, 2026-12-02)

Setiap shot di `shot_plan.json` diberi **satu label fungsi** — pekerjaan editorialnya terhadap kalimat yang sedang diucapkan:

| Fungsi | Pekerjaan shot |
|---|---|
| `bukti` | "Ini nyata" — membuktikan kalimat (dokumen, foto sumber, tangkapan layar, angka) |
| `mekanisme` | "Begini cara kerjanya" — menunjukkan proses/sebab-akibat |
| `akibat` | "Ini mengapa penting" — menunjukkan konsekuensi/dampak |
| `aksi` | "Ini yang dilakukan" — menunjukkan tindakan/langkah |
| `transisi` | "Kita pindah gagasan" — jembatan antar-beat |

Shot yang tidak bisa diberi satu fungsi = pengisi; **potong atau ganti**, jangan dipertahankan karena "gambarnya bagus". Dua shot berurutan berlabel sama dari sumber yang sama hanya sah bila shot kedua membuktikan detail yang berbeda.

**Routing: footage nyata lebih dulu daripada generate, per fungsi beat.** Urutan memilih sumber visual untuk satu beat: (1) aset nyata dari paket footage-finder (arsip/stok/dokumen asli) → (2) grafis/diagram buatan sendiri yang menjelaskan beat → (3) generate AI sebagai **jalan terakhir**, dengan seluruh pagar AI K9 (label layar + pengungkapan + keputusan `ai.realistis` manusia). Khusus fungsi `bukti`: **tidak pernah** diganti render/generate — bukti yang digambar bukan bukti; bila aset nyatanya tidak ada, beat-nya kembali ke footage-finder/script-forge, bukan diisi gambar buatan. Setiap aset dalam satu video memegang **satu tugas editorial unik**: aset yang sama tampil lagi harus menjawab pertanyaan yang berbeda dari penampilan sebelumnya (selaras aturan pakai-ulang §5).

**Beat lebih panjang daripada klipnya:** dilarang me-loop klip di dalam beat (snap loop lebih mengganggu daripada hampir semua alternatif). Pilih: (a) bagi beat menjadi dua visual pendamping, (b) tahan frame akhir klip ≤ ±2 dtk (`tpad` clone) untuk luapan kecil, atau (c) potong silang ke still Ken Burns. Dan perubahan visual jatuh pada **jeda kalimat** narasi, bukan di tengah frasa — setiap beat terbaca sebagai satu pasangan "gambar + pikiran".

## 5. Aset produksi sendiri & ledger

Yang boleh dibuat produksi sendiri (bukan wilayah footage-finder): **grafis/kartu/diagram/peta buatan sendiri** dan komposit sederhana dari aset berlisensi — semuanya masuk ledger sebagai `buatan-sendiri` dengan berkas pembuatnya (skrip grafis) disimpan di folder produksi. Pelajaran string [D]: nilai `lisensi` harus **persis** string daftar putih (`buatan-sendiri`, bukan "Buatan sendiri (PIL)") — ketidakpersisan ejaan menggagalkan G-LISENSI Juliane-Fern pada putaran pertama.

Ledger gabungan diperiksa alat proyek (`k9_tools ledger` untuk konsumen K9): 0 FAIL, sha256 cocok dengan berkas, atribusi diekspor ke berkas atribusi untuk deskripsi. Aturan daftar putih/hitam, blok `ai.*`, dan pengungkapan: dokumen K9 §4/§6/§8 berlaku utuh dan **tidak diterbitkan ulang di sini**. Keputusan `ai.realistis` selalu manusia; ragu = anggap realistis.

**Pakai-ulang antar-produksi [D]:** aset dari produksi sebelumnya boleh dipakai ulang **byte-identik** (sha256 sama → entri ledger disalin, bukan dibuat ulang) — pola Juliane-Fern memakai ulang 27 berkas v2. Pakai-ulang tetap dicatat di log produksi baru, dan variasi antar-video dijaga (ledger produksi lalu dibandingkan; > 25% aset sama = WARN, dokumen K9 §5.4).

## 6. Audio: bed, SFX, loudness (A6)

- **Paket suara** datang dari `pencipta-bgm-sfx`: dokumen keputusan + berkas + blok `musik`/`sfx`. Skill ini menempatkan: bed diputar di bawah **seluruh** video (mencegah hening digital pada jeda naskah), ducking sidechain terhadap VO, SFX pada waktu cue tercatat (item SFX dapat ditambahkan manual ke `project.json`: `role: sfx`, `at`, `gain_db` — pola [D] Juliane: petir di awal unit badai, −6 dB).
- **Bed bawaan jalur dokumenter:** room tone tier 1 sintetis (resep doktrin musik clipper: brown noise → lowpass → volume rendah) bila paket suara tidak menyediakan trek — statusnya dicatat; trek musik penuh dari pustaka mengikuti gerbang pencipta-bgm-sfx (termasuk uji dengar user), bukan dipilih di sini.
- **Loudness:** angka proyek dari G-SCRIPT-IN ditulis ke `project.json` (`loudness`) dan diteruskan ke render (`k9_tools project --lufs … --tp …`) + QC (`qc_all --target-lufs … --tp-max …`). Dua produksi Juliane memakai **−16 LUFS / TP −1,5** (keputusan proyek, alasan di dokumen K9 §9). Catatan terukur [D]: TP akhir dapat bergeser sesudah encode AAC (−1,37 dan −1,10 pada dua produksi terhadap target −1,5) — laporkan angka **terukur**, nilai terhadap kriteria QC proyek, jangan menulis target sebagai hasil.
- Tanpa hening digital: `qc_all` menggagalkan ≥ 0,3 dtk digital silence; jeda naskah `[HENING]` ditutup bed, bukan kekosongan.

## 7. Subtitle & teks layar (A5)

- **Bawaan jalur dokumenter: berkas SRT + VTT** (bukan burned-in) — dapat diaktifkan/diterjemahkan penonton dan tidak menutup visual. Alur: `vo_track` dari offset script_cards → `pause_anchor --mode span-prop` → kartu → `k9_tools srt --max-chars 42` (dijalankan terpisah untuk SRT dan VTT).
- Aturan kartu (hukum skill §2.2): ≤ 42 karakter/baris; teks = naskah kanon; dialog: penanda penutur (`MARIA: `, `AYAH: `) ditempel ke kartu pertama grup dialog dan **terhitung** dalam batas; belahan otomatis alat diperiksa batas frasanya (kasus [D]: kartu 8 kata lolos alat tetapi ditandai untuk dibaca user di G-HUMAN — alat meloloskan bukan berarti frasa benar).
- **Burned-in = lintasan terpisah sesudah master** bila produksi memintanya (kasus Juliane-Fern [D]): master dirender tanpa subtitle, lalu lintasan ASS (SRT → ASS, font terbaca di 1080p, bawah-tengah) dibakar dengan audio copy. Master tanpa subtitle **disimpan** — ia adalah berkas yang QC-nya dilaporkan; final terbakar diverifikasi ulang (durasi + sha256 berubah dan dicatat).
- Bahasa ganda: satu SRT per bahasa dari naskah kanon masing-masing (naskah EN dibuat di script-forge — terjemahan mesin atas SRT tanpa baca ulang dilarang).

## 8. Render (A6)

- `k9_tools project` membangun `project.json`: 1920×1080, 30 fps, segmen per shot, bed + ducking, loudness proyek. Lalu `render.py --config project.json` (**argumen `--config` wajib** — tanpanya render gagal argumen; kegagalan sepele seperti ini tetap dicatat di log [D]).
- **`still_fast`**: still diskala sekali lalu di-loop (frame setara jalur lama, ±2× lebih cepat per still pada uji clipper).
- **`chunk_segments: 8`** untuk video panjang: render per kelompok segmen lalu concat stream-copy; di batas kelompok, xfade diganti **potong keras** — frame batas kelompok wajib termasuk cek mata G-AUTO/G-HUMAN. Satu perintah ffmpeg raksasa untuk puluhan segmen terbukti mati OOM pada uji clipper (±52 dtk/51 shot di VM 7 GB) — jangan kembali ke render tunggal untuk video panjang.
- **Preflight:** semua berkas masukan (segmen, audio, font) harus ada sebelum render; berkas hilang = berhenti dengan daftar, bukan error ffmpeg di tengah.
- Pra-potong still ke 16:9 bila rasio sangat berbeda; teks kunci/wajah diperiksa marginnya pada frame **awal dan akhir** gerakan Ken Burns (gerbang crop ringkas).

## 9. Chapter, deskripsi, thumbnail (A8)

- **Chapter** dari shot_plan **terukur** (`k9_tools chapters`): baris pertama `0:00`, ≥ 3 chapter, tiap chapter ≥ 10 dtk [A — syarat platform, verifikasi ulang berkala]. Judul chapter tidak membocorkan twist/akhir. Timestamp dari estimasi **tidak sah** untuk keluaran.
- **Deskripsi draf:** ringkasan jujur + chapter + teks atribusi dari ledger + sumber fakta (lembar fakta script-forge) + catatan ilustrasi AI bila ada. Kredit yang hanya di dalam video tidak cukup untuk lisensi yang menuntut kredit di deskripsi.
- **Thumbnail:** daftar periksa dokumen K9 §12 berlaku (1280×720, satu fokus, teks ≤ 4 kata, hanya menjanjikan isi video, asetnya masuk ledger, tanpa wajah orang nyata dari AI realistis). Thumbnail **di luar keluaran tahap produksi** kecuali diminta — dua produksi Juliane berhenti tanpanya dan menyatakannya terbuka di review sheet; menirulah kejujuran itu, bukan kelalaiannya: tulis statusnya, jangan biarkan hilang.

## 10. Pelajaran insiden (dari log nyata — jangan diulangi)

1. **Skrip pembangun rencana dijalankan dua kali = timeline bergeser ganda** [D Juliane-Fern]: sisipan kartu label + geseran offset terjadi dua kali; terdeteksi karena waktu kartu tidak cocok. Obatnya: bangun ulang dari konversi bersih, jalankan skrip **satu kali**, verifikasi ujung-ke-ujung (jumlah shot, posisi sisipan, akhir VO unit terakhir = durasi total) **sebelum** keluaran hilir dibangun. Skrip pembangun rencana harus idempoten atau dijalankan dari keadaan bersih — nyatakan yang mana di log.
2. **QC tanpa konteks proyek memberi vonis format yang salah** [D Juliane-Fern]: `qc_all` tanpa `--project` mengasumsikan potret dan menggagalkan video 16:9 yang benar. QC jalur ini selalu dijalankan **dengan** `--project project.json`; vonis alat dibaca terhadap konteksnya, dan kebenaran format dibuktikan ffprobe.
3. **Aset gugur lisensi ditemukan di tengah produksi** adalah kegagalan tahap, bukan nasib: itulah alasan G-FOOTAGE berdiri di depan (lihat `footage-finder` §12 untuk daftar kasus Juliane v2). Bila terulang, catat sebagai pelanggaran gerbang, bukan sebagai "penyesuaian produser".
