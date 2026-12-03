---
name: video-creator
description: Produksi video umum — padanan creator untuk video-analyzer. Jalur inti (Lane A): video dokumenter/edutainment YouTube 16:9 dari naskah script-forge TERKUNCI + paket aset footage-finder + VO + paket BGM/SFX dari pencipta-bgm-sfx, dirakit dengan gerbang berurutan G-SCRIPT-IN → G-FOOTAGE → G-SOUND → G-AUTO → G-HUMAN (render still_fast/chunk_segments, subtitle, chapters, QC mesin, paket review, berhenti di G-HUMAN). Lane B (ringkas): rakitan umum dari klip yang sudah jadi (generate AI/lokal) + VO + musik. Lane C: editing footage nyata mentah (talking head, wawancara, montase) lewat transkrip word-level → EDL → render per segmen + self-eval visual. Skill ini MENGKONSUMSI paket footage-finder dan TIDAK mencari footage sendiri; jalur spesialis (klip campaign TikTok, stickman, faceless shorts, render kode murni) tetap milik skill pemiliknya dan hanya dirujuk. Gunakan saat diminta memproduksi video dokumenter naratif 16:9 dari naskah terkunci, merakit video umum dari klip jadi + VO, atau mengedit footage nyata dari transkrip. Status: Lane A menyadur resep K9 clipper-ultimate yang mewarisi status [T] — dua produksi nyata (Juliane v2 dan Juliane-Fern) adalah bukti pertamanya, belum production grade; metode open-source diserap 2026-12-02 (§8) — serapan metode bukan validasi produksi.
---

# Video Creator

Skill ini **memproduksi video**: ia menerima naskah yang sudah terkunci, paket aset yang sudah terbukti, suara yang sudah diputuskan — dan merakitnya menjadi video yang lolos QC mesin dan siap dinilai manusia. Ia adalah padanan *creator* untuk `video-analyzer`: analyzer membedah video orang, skill ini membuat video kita. Ia tidak menulis naskah (itu `script-forge`), tidak mencari footage (itu `footage-finder`), tidak memilih musik/SFX (itu `pencipta-bgm-sfx`), dan tidak memutuskan suara tokoh (itu `casting_suara` / tahap VO produksi).

Basisnya adalah **saduran K9** dari `clipper-ultimate` (`references/K9-edutainment.md`) yang digeneralisasi menjadi jalur dokumenter umum, ditambah pelajaran dua produksi nyata yang menjalankannya. Yang disadur adalah sistemnya — gerbang, konverter, jalur render, QC, ledger, logging — bukan klaim validasinya: status K9 **[T]** ikut terbawa dengan jujur (§9).

Prinsip yang mengikat seluruh skill:

1. **Semua masukan datang dari gerbang pemiliknya.** Naskah dari script-forge (TERKUNCI), aset dari footage-finder (G-FOOTAGE lolos), suara dari pencipta-bgm-sfx (audit + uji dengar tercatat), VO dari keputusan casting yang tercatat. Skill ini tidak menggantikan satu pun keputusan itu di tengah jalan.
2. **Keputusan jadi data.** Rencana shot, project render, ledger, dan log adalah berkas — revisi berarti mengubah data lalu merender ulang, bukan mengutak-atik keluaran.
3. **Dua gerbang terakhir tidak bisa dilewati mesin:** QC otomatis (G-AUTO) membuktikan berkas sehat; manusia (G-HUMAN) membuktikan video layak. Tidak ada status "selesai" tanpa persetujuan eksplisit user.
4. **Klaim selesai hanya dari berkas terverifikasi.** Durasi, resolusi, loudness, dan sha256 dibaca dari berkas final dengan alat (ffprobe dan sejenisnya) — bukan dari laporan perantara, bukan dari niat.
5. **Tidak ada unggahan tanpa perintah.** Skill berhenti di paket review. Login, unggah, dan publikasi selalu tangan user.

## 1. Posisi & peta rute

**Skill ini dipakai untuk:**

- **Lane A (inti):** dokumenter/edutainment naratif YouTube **16:9** (bawaan 1920×1080, 30 fps, 3–20 menit), narasi-memimpin, dari naskah script-forge TERKUNCI. Resep lengkap: `references/lane-a-dokumenter.md`.
- **Lane B (ringkas):** rakitan umum dari **klip yang sudah jadi** (hasil generate AI, rekaman lokal, klip stok terpilih) + VO + musik: urutan, transisi sederhana, normalisasi, mux VO, subtitle, QC yang sama. Resep: `references/lane-b-rakitan-klip.md`.
- **Lane C:** editing **footage nyata mentah** (talking head, wawancara, tutorial terekam, montase multi-take) yang keputusan potongnya lahir dari ucapan/bunyi di footage itu sendiri: transkrip word-level → EDL → render per segmen → self-eval visual atas hasil render. Resep: `references/lane-c-footage-nyata.md`. Batas tegas: video bicara panjang **untuk campaign** tetap wilayah clipper (K3/K4); Lane C untuk footage nyata non-campaign.

**Bukan skill ini — rujuk ke pemiliknya, jangan duplikasi resepnya:**

| Kebutuhan | Pemilik |
|---|---|
| Klip vertikal TikTok campaign (trailer, footage brand/UGC, video panjang, materi statis, klip angka) | `clipper-ultimate` (K1–K8) |
| Video stickman (karakter + dunia stickman) | `stickman-by-richy` |
| Faceless shorts | `faceless-shorts` |
| Render kode murni / programatik (komposisi dari kode, tanpa jalur aset di atas) | `remotion-video` / `hyperframes` |
| Menulis / merevisi naskah | `script-forge` |
| Mencari / mengganti footage | `footage-finder` |
| Memilih bed musik & SFX | `pencipta-bgm-sfx` |
| Membedah video referensi | `video-analyzer` |

**Seri gaya — Video Creator Clip-On Style:** gaya kanal/format dipasang ke skill ini dari luar lewat clip-on (pak gaya per kanal yang menyuplai target struktur ke G-SCRIPT-IN, spesifikasi visual ke G-FOOTAGE, parameter ritme ke Lane A/C, target suara ke G-SOUND, dan aturan judul/thumbnail ke tahap kemasan) — mesin di skill ini tidak berubah oleh clip-on mana pun. Model, template, gerbang bukti, dan registry seri: `video-creator-clip-on-style`. Clip-on yang ada: `video-creator-clip-on-fern` (prototipe) · `video-creator-clip-on-johnny-harris` · `video-creator-clip-on-kurzgesagt` · `video-creator-clip-on-vox`. Satu produksi memakai paling banyak satu clip-on, dicatat di `production.json`.

Bila pekerjaan datang tanpa jalur yang cocok di tabel ini maupun Lane A/B, kerjakan tahap masuknya (terima + inventaris), lalu **berhenti dan laporkan** — jangan mengimprovisasi jalur baru di dalam produksi.

## 2. Hukum warisan (berlaku di semua lane)

Hukum-hukum ini disadur dari lock clipper/K9 dan pelajaran produksi nyata; melanggarnya adalah pelanggaran skill.

1. **VO dibuat terpisah, lalu di-mux.** Narasi tidak pernah direkam menempel pada gambar; ia berkas per unit suara yang diukur, lalu ditempatkan pada timeline. Durasi video mengikuti VO terukur, bukan estimasi naskah.
2. **Subtitle WAJIB.** Batas **42 karakter** per baris kartu; kartu **ditambatkan ke jeda ucapan nyata** (timing proporsional dari span ucapan untuk narasi; manual dari jeda yang didengar untuk dialog); **penanda penutur dihitung** ke dalam batas kartu; teks kartu = kata yang benar-benar diucapkan (naskah kanon), bukan transkripsi bebas ASR.
3. **Loudness adalah keputusan proyek yang dicatat** — skill ini **mengkonsumsi, tidak menetapkan**. Yang dirujuk: lock clipper K1–K8 **−18 LUFS / TP −3,5** (untuk pekerjaan clipper) dan keputusan per-proyek jalur dokumenter yang dicatat di gerbang masuk (pada dua produksi Juliane: **−16 LUFS / TP −1,5**, dengan alasan tertulis). Angka dari skill lain tidak diimpor diam-diam; konflik angka diputuskan di gerbang masuk dan dicatat di `production.json`.
4. **Ledger lisensi wajib: 0 baris tanpa sumber.** Setiap aset yang muncul di video atau thumbnail punya baris ledger (sumber, lisensi, atribusi, sha256). Daftar putih/hitam dan format ledger adalah milik proyek pemakai — untuk jalur dokumenter: daftar putih K9 (clipper `K9-edutainment.md` §4/§8), yang paketnya disiapkan `footage-finder`. Aset tanpa baris ledger = tidak boleh dipakai, titik.
5. **Setiap generate dan render dicatat** di production log proyek: alat, masukan, keluaran, angka terukur, kegagalan dan pengulangannya. Log yang hanya mencatat keberhasilan bukan log.
6. **Klaim selesai dari berkas terverifikasi:** ffprobe (format/durasi), checksum (sha256 final + ledger + project), dan QC yang dijalankan ulang pada berkas final — bukan pada draf, bukan dari ringkasan agen pelaksana.
7. **Tidak ada unggahan tanpa perintah** — dan login/OAuth/CAPTCHA selalu dikerjakan user sendiri.
8. **Tanpa kredensial/PII di berkas proyek mana pun;** kunci hanya lewat env var.

## 3. Gerbang berurutan

Produksi berjalan melewati gerbang ini **berurutan**; gerbang yang belum lolos menahan semua tahap sesudahnya.

| Gerbang | Milik / diperiksa oleh | Isi lolos |
|---|---|---|
| **G-SCRIPT-IN** | script-forge → skill ini menerima | Naskah berstatus **TERKUNCI**; bahasa video ditetapkan; suara VO + keputusan loudness proyek dicatat; hook dimiliki naskah (skill ini hanya memeriksa **waktu**: hook ≤ 15 dtk, premis ≤ 30 dtk pada rencana terukur) |
| **G-FOOTAGE** | `footage-finder` | Paket aset lolos gerbang footage-finder: setiap shot TERISI atau CELAH-TERPUTUSKAN tertulis; entri metadata siap-ledger diterima utuh (nama berkas + sha256 tidak diubah) |
| **G-SOUND** | `pencipta-bgm-sfx` + tahap VO | VO per unit selesai dan **pace terukur**; paket BGM/SFX: dokumen keputusan + blok `musik`/`sfx` di `production.json` lolos audit lisensi dan uji dengar tercatat |
| **G-BIAYA** (menyamping — berlaku di tahap mana pun) | User menyetujui; skill ini mencatat | **Gerbang teks + biaya sebelum panggilan berbayar pertama** (dan sebelum rencana biaya berubah material): teks final sudah terkunci (naskah Lane A / teks VO + daftar urutan Lane B / strategi terkonfirmasi Lane C — sesudah titik ini perubahan teks mengunci ulang seluruh timing), dan rencana biaya tertulis disetujui: penyedia, aset yang diunggah, jumlah unit/detik yang diminta, plafon retry, perkiraan biaya. Persetujuan berlaku untuk rencana persis itu, bukan cek kosong |
| **G-AUTO** | Mesin (QC skill ini) | 0 FAIL pada berkas final: format, durasi, loudness terhadap keputusan proyek, hening digital, frame hitam, cakupan shot/narasi, subtitle = naskah, **timing kartu subtitle monoton dan tanpa tumpang tindih** (`references/qc-dan-paket-review.md`) |
| **G-HUMAN** | **User** | Ditonton/dinilai user; pertanyaan dengar/lihat yang terbuka diajukan **sebelum** meminta persetujuan; persetujuan eksplisit tercatat. Sesudah 2 penolakan: berhenti + laporan iterasi (pola K8 clipper), jangan mengulang tanpa arah baru |

Pemetaan ke gerbang clipper: G-SCRIPT-IN ≈ G-BRIEF/G-SCRIPT-IN K9 · G-FOOTAGE berdiri **sebelum** G-SHOT/G-LISENSI K9 (isi ledger dibuktikan footage-finder; gerbang lisensi produksi tetap memeriksanya) · G-SOUND ≈ tahap audio K9 · G-AUTO = G-AUTO K9 · G-HUMAN = G-HUMAN clipper (lock #11: persetujuan tidak sah selama pertanyaan [T] terbuka).

**Cek timing kartu berlaku di semua lane (A/B/C).** Kartu subtitle yang tumpang tindih atau tidak monoton adalah **FAIL G-AUTO**, bukan catatan — teks kartu yang benar tidak menolong timing yang rusak (pelajaran validasi Lane B, review penutup 2026-12-03 temuan T2: 31/45 pasangan kartu tumpang tindih lolos QC yang hanya memeriksa teks). Mekanisme ceknya milik perangkat QC `clipper-ultimate` — `kartu_lint` untuk kartu dan pemeriksaan timing SRT/VTT pada `qc_all`/`sub_voice_check` — dan **dirujuk** dari gerbang ini, tidak diduplikasi di skill ini; QC yang dijalankan untuk G-AUTO wajib memuat cek itu dan menunjuk berkas hasilnya.

**Mesin job (berlaku lintas lane).** Produksi diperlakukan sebagai job berstatus, bukan rangkaian perintah lepas (metode digabung dari lanshu — §8 — dan pipeline bertahap OpenVideo — §8):

- **Status dihitung dari bukti, tidak dinaikkan dengan tangan.** Tahap job: `masuk → teks-terkunci → aset-siap → audio-terkunci → rencana-terkunci → ter-render → terverifikasi`. Status yang tercatat di `production.json`/log hanya boleh menyatakan tahap yang buktinya ada (berkas + angka terukurnya); pemeriksa status adalah berkas itu sendiri — klaim tahap tanpa bukti = status turun ke bukti terakhir.
- **Approval tercatat per gerbang.** Setiap gerbang yang lolos meninggalkan catatan (siapa menyetujui, kapan, atas bukti apa) di log/`production.json`. G-HUMAN tetap persetujuan user; gerbang mesin meninggalkan hasil alatnya.
- **Teks/narasi terkunci adalah master clock.** Sesudah teks terkunci dan VO terukur (Lane A/B) atau strategi + EDL dibekukan (Lane C), semua timing — batas shot, kartu, chapter, potong — **diturunkan dari audio/EDL terkunci itu**, tidak pernah dari taksiran. Mengubah teks sesudah kunci berarti mengunci ulang seluruh rantai timing, dan dicatat sebagai revisi gerbang, bukan suntingan kecil.
- **Syarat "selesai" terverifikasi mesin.** Sebuah job hanya boleh disebut selesai-bagian-mesin bila: berkas final **ter-decode penuh**, G-AUTO lolos pada berkas itu, dan paket review lengkap (§6). Di luar itu statusnya dinyatakan apa adanya (mis. "ter-render, belum terverifikasi").
- **Lanjutkan dari bukti, jangan mengulang yang sudah diterima.** Job yang terinterupsi dilanjutkan dari tahap terakhir yang buktinya ada; pekerjaan berbayar yang terinterupsi **dicek statusnya dulu** (poll/ambil hasil yang sudah jadi) sebelum diajukan ulang — mengajukan ulang buta berarti membayar dua kali.

### Efisiensi tanpa menurunkan mutu

Skill ini tunduk pada rencana efisiensi bersama (`workspace/rencana-efisiensi-redundansi.md`): efisiensi adalah membuang **redundansi sia-sia** dan mempertahankan **redundansi pengaman** — uji pembedanya: kalau pengulangan ini dihapus, adakah kesalahan yang kini bisa lolos tanpa ketahuan? Butir yang berlaku di skill ini:

- **Antarmuka antar-tahap adalah berkas terstruktur.** Tahap berikutnya bekerja dari berkas tahap sebelumnya (`production.json`, ledger, `shot_plan.json`, dokumen keputusan suara) — bukan mengulang pekerjaannya dan bukan membaca ulang seluruh riwayat produksi. Berkas terstruktur adalah tambahan di atas dokumen sumber, bukan penggantinya: aturan yang meragukan dibaca dari dokumen utuhnya.
- **QC visual disaring berlapis.** Penilaian visual awal boleh memakai lembar kontak/contact sheet sebagai saringan pertama; shot yang ditandai angka QC, berstatus WARN, atau berisiko (wajah/teks kunci, aset di bawah lantai, penyimpangan yang diterima sadar) **wajib diperiksa pada ukuran penuh** sebelum G-AUTO dinyatakan — montage yang bersih bukan bukti shot yang bersih.
- **Pemeriksaan mekanis berjalan sebagai skrip.** Pemeriksaan yang mistarnya sudah terkodifikasi dijalankan oleh perangkat QC deterministik (§3, G-AUTO) dan hasilnya dirujuk, bukan dinilai ulang manual di setiap produksi; penilaian manusia dicadangkan untuk hal yang belum terkodifikasi.
- **Temuan review dikumpulkan, diperbaiki satu putaran.** Temuan satu siklus review dikumpulkan menjadi satu daftar dan diperbaiki sekaligus, lalu diverifikasi dalam satu putaran — bukan tetesan perbaikan kecil yang membuka ulang render dan QC yang sama berkali-kali. Aturan berhenti sesudah 2 penolakan di G-HUMAN (§3) tidak berubah oleh butir ini.

## 4. Lane A — Dokumenter/edutainment 16:9 (inti)

Saduran K9 yang digeneralisasi; resep operasional lengkap di `references/lane-a-dokumenter.md`. Alurnya:

- **A0 · Terima & putuskan (G-SCRIPT-IN).** Terima naskah TERKUNCI; catat bahasa, suara VO (bawaan Helio — aturan override §hukum 3 dan reference), keputusan loudness, judul kerja. Konverter **menolak** naskah belum terkunci; naskah yang tidak lolos gerbang script-forge diperbaiki di script-forge, bukan di sini.
- **A1 · Konversi estimasi.** `naskah_to_clipper.py` (clipper) mengubah naskah menjadi unit suara + kerangka `shot_plan.json` dari kolom Niat visual + chapter dari peta beat. Durasi tahap ini **estimasi** — tidak boleh dipakai untuk render.
- **A2 · Terima paket aset (G-FOOTAGE).** Paket `footage-finder` masuk folder `aset/`; entri ledger disalin utuh. Produser mengisi kolom produksinya di `shot_plan.json`: `aset`, `narasi_menambah` (setiap shot ditutup narasi yang menambah informasi yang **tidak** terlihat di layar — kolom wajib, bukan formalitas), `gerak`, label layar AI bila ada. Celah yang belum terputuskan = kembali ke footage-finder, **bukan** dicari sendiri. Shot ber-rute create dari spesifikasi Lapis K video-analyzer (BUAT prosedural / GENERATE AI / ANIMATE kode) yang tidak terisi kandidat menerima **brief produksinya dari bidang `brief_create`** spesifikasi itu — palet target, kelas komposisi, kelas cahaya, objek wajib — yang dilampirkan footage-finder ke paketnya (§6); mengeksekusi brief dengan panggilan generate berbayar tetap melewati **G-BIAYA** (§3) sebelum panggilan pertama.
- **A3 · VO (menuju G-SOUND).** `tts_batch.py` membuat satu berkas per unit; teks TTS memakai **daftar pelafalan** naskah (ejaan fonetik) **tanpa** mengubah naskah kanon; pace diukur dari hasil nyata (sah sebagai angka kerja bila ≥ 20 unit). Suara dialog mengikuti casting; **bila tool casting tidak tersedia di lingkungan, fallback dicatat sebagai deviasi terbuka** (kasus Juliane-Fern: Fish/Cartesia tanpa akses API → fallback keluarga Helio, dinyatakan di log + production.json, dinilai user di G-HUMAN) — fallback diam-diam dilarang. Paket BGM/SFX dari `pencipta-bgm-sfx` diterima di gerbang yang sama.
- **A4 · Konversi terukur.** Konversi **diulang** dengan `--vo-dir`: offset, shot, dan chapter dihitung ulang dari durasi VO nyata. Chapter/SRT dari estimasi A1 dibuang.
- **A5 · Kartu & teks.** `pause_anchor` → kartu (jangkar jeda) → SRT + VTT (`k9_tools srt`, ≤ 42 karakter). Burned-in adalah **pilihan terpisah** (bawaan jalur dokumenter: berkas SRT/VTT; burn-in dikerjakan sebagai lintasan sesudah master, seperti produksi Fern — lihat reference).
- **A6 · Rakit & render.** `k9_tools project` → `project.json` (1920×1080, 30 fps, `still_fast`, `chunk_segments` untuk video panjang) → `render.py`. Gerak still = Ken Burns **terukur** (pola bergantian zoom/pan; teks kunci/wajah punya margin pada frame awal **dan** akhir). Bed di bawah seluruh video + ducking terhadap VO; SFX ditempatkan pada waktu cue dari paket suara.
- **A7 · QC (G-AUTO).** `qc_all` + `sub_voice_check` (termasuk lapis layout) + `k9_tools coverage` pada **berkas final**: format, loudness vs keputusan, hening digital, frame hitam, cakupan. Detail: `references/qc-dan-paket-review.md`.
- **A8 · Paket review → G-HUMAN.** Berhenti. Paket: final + SRT/VTT + chapters + deskripsi draf (chapter + atribusi dari ledger + pengungkapan AI bila ada) + review sheet + production log. Unggah adalah tahap manual user sesudah G-HUMAN (termasuk mencentang pengungkapan konten sintetis di YouTube Studio bila ada aset AI realistis — keputusan `ai.realistis` adalah keputusan manusia di ledger, bukan bawaan alat).

**Pagar isi yang ikut disadur dari K9** (heuristik kami, ditegakkan mekanis sebagian): visual tanpa narasi beruntun maks **8 dtk**; durasi shot maks **8 dtk** (shot tambahan = visual berbeda, bukan gambar sama diulang); deret jenis shot sama > 5 dan aset dipakai > 2× = WARN yang harus beralasan; aset AI realistis wajib label layar + pengungkapan platform; klip kreator lain dan film/TV berhak cipta **tidak pernah** menjadi sumber visual Lane A.

**Perangkat diagram berulang (Lane A).** Diagram rangkaian — timeline dan sejenisnya — yang dipakai untuk memperkenalkan struktur suatu rangkaian kejadian adalah **perangkat berulang, bukan sisipan sekali tampil**: ia wajib **muncul kembali dan diperbarui progresnya pada setiap beat event baru** dalam rangkaian itu (penanda posisi/progres maju mengikuti kejadian yang sedang dinarasikan), supaya penonton selalu tahu sedang berada di titik mana dari rangkaian. Diagram rangkaian yang tampil sekali lalu hilang melanggar aturan ini. Kemunculan ulangnya direncanakan sejak rencana shot (dicatat di `shot_plan.json` sebagai perangkat yang sama dengan status progres per beat), bukan ditambahkan belakangan. Pelajaran: vonis G-HUMAN St. Helens (2026-12-03) — timeline produksi itu tampil tidak konsisten dan tidak kembali pada event-event berikutnya.

**Bangun peta (Lane A).** Shot berkelas PETA dirender dari spec terstruktur dan data geografis asli mengikuti standar eksekusi PETA di mode dokumenter `story-and-shots`. Bila spec-nya menyebut perlakuan **PETA-GERAK** — *fly-to* untuk beat lokasi, *route animation* untuk beat perjalanan, *spotlight dimming* untuk fokus, *marker drop* untuk titik — geraknya dibangun dari spec dan geometri yang sama, bukan berkas terpisah: garis animasi menyusuri geometri asli jalurnya, kadar redup mengikuti spec, pin/label muncul berurutan mengikuti narasi, dan setiap gerakan berakhir pada frame diam yang terbaca sebelum shot berganti. Peta ukur presisi tidak dianimasikan melampaui push-in pelan, dan peta tampil di dalam area gambar pada tata letak pita subtitle. Standar lengkapnya: standar eksekusi PETA + sub-bab Perlakuan PETA-GERAK di mode dokumenter `story-and-shots`.

**Bangun skema (Lane A).** Shot berkelas SKEMA — diagram, garis waktu, kartu data — dibangun dari **sumber teks terstruktur** (Mermaid/DOT/DSL deklaratif), bukan digambar bebas: sumber teks itu satu-satunya kebenaran (di-review dan di-version sebagai teks), gambarnya adalah render deterministik darinya, dan perbaikan selalu lewat sumber teks lalu render ulang. Jenis diagram mengikuti maksud beat: rangkaian waktu → garis waktu; sebab-akibat/mekanisme → diagram alir berpanah; perbandingan angka → kartu data/chart. Angka pada kartu data/chart tinggal di **field nilai terstruktur** dengan atribusi di field keterangannya — angka dirender dari field itu, tidak pernah digambar bebas — dan tema visual skema (palet + font) dikunci satu film. Perangkat berulang (garis waktu progres di atas) dibangun dari **satu berkas sumber** dengan status penanda per kemunculan dinyatakan di sumber itu juga. Setiap skema wajib melewati **loop QC render → periksa visual → perbaiki** sebelum masuk A6. Standar lengkapnya: standar eksekusi SKEMA di mode dokumenter `story-and-shots` (saduran metode riset 2026-12-03, `riset-peta-diagram-data/riset-skill-diagram-data.md`).

**Gerakkan skema (Lane A).** Bila spec skema memuat blok `gerak`, shot SKEMA itu diperlakukan **SKEMA-GERAK**: elemennya bergerak dengan komponen bernama — *draw-on* untuk garis waktu dan konektor, *count-up* untuk angka kartu data, *bar grow*/*line reveal* untuk chart, *staggered cascade reveal* untuk kemunculan berjenjang, *highlight & grey-out* untuk menyorot satu seri — dibangun di **Remotion** dengan disiplin nilai-fungsi-frame (setiap nilai visual adalah fungsi murni nomor frame; tidak ada animasi bergantung jam dinding). Gerak diturunkan dari blok `gerak` dan daftar `kemunculan[]` di spec yang sama dengan skema diamnya, bukan berkas terpisah: count-up berhenti persis di nilai teratribusi, chart terbangun mengikuti urutan baca, perangkat berulang maju sesuai status progres kemunculannya, dan garis atribusi ikut tampil bersama datanya. Sebelum encode, skema gerak melewati loop QC still-dulu → inspeksi frame kunci → encode. Standar lengkapnya: sub-bab Perlakuan SKEMA-GERAK di mode dokumenter `story-and-shots` (saduran metode riset 2026-12-03, `riset-peta-diagram-data/riset-skill-motion-data.md`).

**Tata letak pita subtitle (Lane A).** Kanvas final tidak berubah (1920×1080, atau resolusi target lajur), tetapi bidangnya **dibagi tetap dua**: **area gambar = 7/8 tinggi teratas** dan **pita subtitle = 1/8 tinggi terbawah**. Semua konten visual — footage, foto, peta, skema, ilustrasi, kartu, artefak — dikomposisikan **di dalam area gambar**: diskalakan fit-width, dijangkarkan ke atas, kekurangan vertikalnya diisi warna tinta latar film, dan **tidak pernah diregangkan** demi mengisi bidang. Pita terbawah adalah bidang polos gelap yang **khusus subtitle narasi**: subtitle hanya tampil di pita ini (di tengah, maks 2 baris) dan **tidak pernah menimpa gambar**. Teks yang merupakan bagian dari konten — label peta dan kartu, angka, baris atribusi, label ILUSTRASI, strip perangkat berulang — tetap tinggal di area gambar; pita tidak dipakai untuk teks selain narasi. Alasan standar ini dicatat: keterbacaan subtitle menjadi konsisten di semua shot, dan tertutup kelas insiden **teks sumber tertutup subtitle** (kasus keterangan sumber seismogram Peraliya SH13, yang baris atribusinya sempat tertutup kartu subtitle sesaat). Standar ini berasal dari arahan user pada G-HUMAN Peraliya (2026-12-03; proporsi contohnya 35:5) dan berlaku sebagai tata letak bawaan lajur dokumenter Lane A; proporsinya hanya boleh diubah per produksi dengan keputusan tertulis. Butir area gambar pada Perlakuan PETA-GERAK dan SKEMA-GERAK di mode dokumenter `story-and-shots` mengacu ke standar ini.

## 5. Lane B & Lane C — jalur ringkas

### Lane B — Rakitan dari klip jadi

Untuk video umum yang bahannya **klip yang sudah jadi** (generate AI, rekaman lokal, stok terpilih berlisensi) + VO + musik — tanpa naskah script-forge dan tanpa rencana shot dari niat visual. Resep ringkas di `references/lane-b-rakitan-klip.md`. Intinya: inventaris + normalisasi klip (resolusi/fps/level diseragamkan), urutan dari daftar urutan tertulis, transisi sederhana (potong keras / dissolve pendek), VO terpisah di-mux, bed + ducking, subtitle wajib (§2 hukum 2), QC dan gerbang yang sama (G-SOUND → G-AUTO → G-HUMAN; G-SCRIPT-IN diganti daftar urutan + daftar klip yang dibekukan, G-FOOTAGE diganti pemeriksaan lisensi per klip ke ledger). Lane B **belum punya produksi pembuktian sendiri** — statusnya [T] dan tidak mewarisi bukti Lane A.

### Lane C — Editing footage nyata

Untuk **footage nyata mentah** (talking head, wawancara, tutorial terekam, montase multi-take) yang potongnya diputuskan dari ucapan dan bunyi di dalam footage itu sendiri. Resep lengkap di `references/lane-c-footage-nyata.md`. Intinya: transkrip **word-level verbatim** yang di-cache per sumber → pra-pindai selip verbal → **strategi dikonfirmasi user sebelum mengedit** → keputusan potong sebagai artefak **EDL** (tepi menempel batas kata, padding 30–200 ms, tidak pernah di tengah kata) → untuk footage aksi tanpa ucapan dominan, **deteksi momen transien audio** + **verifikasi frame kandidat wajib** sebelum render → render per segmen (ekstrak → concat lossless → overlay → subtitle terakhir; fade audio 30 ms per batas) → **self-eval visual atas hasil render di setiap batas potong, maks 3 putaran**, sisa masalah dilaporkan → QC dan gerbang yang sama (G-AUTO → G-HUMAN; G-SCRIPT-IN diganti strategi terkonfirmasi + daftar sumber beku). Reference yang sama memuat disiplin **pustaka b-roll** (contact sheet + tag + indeks yang bisa dicari) sebagai jembatan konsumsi ke `footage-finder` — registry-nya tetap milik footage-finder. Lane C **[T]**, tanpa produksi pembuktian, dan tidak menampung klip campaign dari video bicara (wilayah clipper K3/K4).

## 6. Antarmuka

**Masukan:**

- Dari `script-forge`: naskah TERKUNCI (Lane A) — satu-satunya sumber teks, timing hook, dan daftar pelafalan.
- Dari `footage-finder`: paket aset per shot + entri metadata siap-ledger + laporan celah (G-FOOTAGE); plus indeks pustaka b-roll (contact sheet + tag + catatan pemakaian) bila produksi memakai pustaka klip milik sendiri — dikonsumsi saat perakitan (Lane C §2), tidak dibangun di sini.
- Dari `video-analyzer` (lewat paket `footage-finder`): bidang **`brief_create`** per shot dari `spesifikasi-sumber.json` Lapis K — diterbitkan `keputusan_sumber.py` video-analyzer, dilampirkan footage-finder ke dokumen paketnya (footage-finder §1.4/§7.2), dan dikonsumsi di sini pada **Lane A langkah A2** (§4) sebagai brief produksi shot ber-rute create yang tidak terisi kandidat. Brief adalah masukan produksi, bukan izin belanja: panggilan berbayar untuk mengeksekusinya tetap digerbangi **G-BIAYA** (§3).
- Dari `pencipta-bgm-sfx`: dokumen `bgm-sfx-<slug>.md` + berkas bed/SFX terpilih + blok `musik`/`sfx` untuk `production.json`.
- Dari keputusan casting (`casting_suara` / lembar suara proyek): suara narator + suara dialog per tokoh.
- Dari user di gerbang masuk: bahasa, keputusan loudness proyek, judul kerja, pengecualian apa pun (tertulis, beralasan — pengecualian diam-diam tidak ada).

**Keluaran:**

- Berkas video final terverifikasi (ffprobe + sha256) + SRT/VTT + chapters + deskripsi draf.
- `production.json` (keputusan proyek, ledger gabungan, deviasi), `production-log.md` (semua generate/render + angka terukur), `review-sheet.md` (pertanyaan terbuka di atas kolom persetujuan).
- Status gerbang terakhir selalu dinyatakan apa adanya: berhenti di G-HUMAN berarti **SIAP TINJAU**, bukan selesai.

## 7. Yang dilarang

1. **Memproduksi dari naskah BELUM terkunci** (Lane A) — termasuk memakai keluaran konversi estimasi untuk render.
2. **Mencari, mengganti, atau menambal footage sendiri** di tengah produksi — kekurangan aset selalu kembali ke `footage-finder` lewat gerbangnya; substitusi diam-diam adalah kegagalan yang melahirkan gerbang G-FOOTAGE.
3. **Mengubah naskah kanon** demi pelafalan TTS atau demi durasi — pelafalan hidup di teks TTS; masalah isi kembali ke script-forge.
4. **Mengisi kolom QC asal-asalan** (`narasi_menambah`, `ai.realistis`, alasan WARN) supaya gerbang lolos — gerbang yang diakali lebih buruk daripada gerbang yang gagal.
5. **Mengklaim production grade** untuk jalur yang belum terbukti (§9) — termasuk menyebut Lane A "tervalidasi" melampaui bukti dua produksi Juliane, atau meminjam bukti Lane A untuk Lane B.
6. **Mengunggah / mempublikasikan tanpa perintah eksplisit**, atau mengerjakan login/OAuth/CAPTCHA atas nama user.
7. **Memakai aset tanpa baris ledger**, klip kreator lain, atau materi film/TV berhak cipta sebagai visual.
8. **Menyembunyikan deviasi** — fallback suara, aset di bawah lantai, peringatan QC yang diterima: semuanya tertulis di log + `production.json` dan terlihat di review sheet.

## 8. Sumber saduran & atribusi

- **Saduran utama (milik user):** `clipper-ultimate` — `references/K9-edutainment.md` (resep jalur dokumenter: konverter, daftar putih, ledger, pengungkapan AI, rencana shot, audio/loudness per-proyek, caption, render `still_fast`/`chunk_segments`, chapter/deskripsi/thumbnail, pemetaan gerbang, pipeline) dan SKILL.md induknya (lock subtitle/hook-waktu, G-HUMAN lock #11, disiplin verifikasi berkas, pola revisi K8). Skill ini **menggeneralisasi** K9 menjadi Lane A dan merujuk mesinnya (`scripts/` clipper dipakai apa adanya); lock K1–K8 clipper tidak diubah dan tidak diimpor ke sini.
- **Bukti produksi nyata:** `dokumenter-juliane-v2/produksi/production-log.md` (2026-12-01) dan `dokumenter-juliane-fern/produksi/production-log.md` (2026-12-02) — angka, kegagalan, dan deviasi di reference skill ini diambil dari dua log itu.
- **Antarmuka:** `pencipta-bgm-sfx` (paket suara: dokumen keputusan + blok `production.json`, audit C14/C21, uji dengar) dan `footage-finder` (paket aset + G-FOOTAGE, format ledger K9).
- **Donor open-source (DISERAP/DISADUR 2026-12-02;** riset + vonis: `workspace/riset-video-creator/kandidat-video-creator.md`**).** Semua metode di bawah **ditulis ulang dengan kata sendiri** dari berkas donor yang dibaca sebagai teks; tidak ada kode/teks donor yang disalin atau dijalankan.
  - **freecut** — Moh4696/freecut (**MIT**) — **DISERAP**: Lane C utuh (transkrip word-level → EDL → render per segmen → self-eval visual maks 3 putaran) + aturan kebenaran produksinya (tepi batas kata, padding 30–200 ms, subtitle terakhir dalam rantai, fade 30 ms, offset subtitle linimasa keluaran). Tinggal di `references/lane-c-footage-nyata.md`.
  - **clipify** — louisedesadeleer/clipify (**MIT**) — **DISERAP**: deteksi momen berbasis transien audio (fluks spektral per pita jenis bunyi) + verifikasi frame kandidat sebelum render. Tinggal di Lane C (C4–C5).
  - **lanshu-create-ai-presenter-video** — cclank/lanshu-create-ai-presenter-video (**MIT**) — **DISERAP**: mesin job lintas lane (status dihitung dari bukti, approval tercatat, gerbang biaya sebelum panggilan berbayar, narasi terkunci sebagai master clock, syarat selesai terverifikasi mesin, lanjutkan-dari-bukti). Tinggal di §3. Rute presenter manusia digitalnya **tidak** diambil.
  - **claude-video-editing-skills** — eliftforlife/claude-video-editing-skills (**MIT**) — **DISERAP**: cek terukur pra-QC sumber (HDR/range/luma/kliping), hitung encode lossy dalam rantai, limiter true-peak oversampling, dan QA baca-ulang transkrip final. Tinggal di `references/qc-dan-paket-review.md`.
  - **video-agent-skills** (bagian b-roll) — Melvynx/video-agent-skills (**MIT**) — **DISERAP SEBAGIAN**: disiplin pustaka b-roll saat perakitan (contact sheet + tagging + indeks teks yang bisa dicari + catatan pemakaian/penolakan) sebagai **rujukan antarmuka** ke `footage-finder`; pustaka/registry-nya sendiri tetap ranah footage-finder, tidak diduplikasi. Tinggal di Lane C §2.
  - **super-video-maker** — Bomx/OpenVideo (**tanpa lisensi**) — **DISADUR (metode saja, nol salinan)**: pipeline bertahap dengan status job per tahap; gerbang teks sebelum panggilan berbayar (menyatu ke G-BIAYA §3); routing b-roll **"footage nyata lebih dulu daripada generate" per fungsi beat**; **taksonomi fungsi shot** (Bukti · Mekanisme · Akibat · Aksi · Transisi — shot tanpa fungsi = pengisi, dipotong); QC layout aset sebelum rakit; larangan loop b-roll di beat panjang. Tinggal di §3, Lane A reference §4, dan `qc-dan-paket-review.md` §1a. Tulang API berbayarnya (avatar/presenter sintetis, generator klip berbayar) **tidak** diambil.

## 9. Status & kejujuran validasi

- **Lane A mewarisi status K9 [T].** Bukti terkuatnya saat ini: **dua produksi nyata selesai sampai G-HUMAN** — Juliane v2 (6:13, 62 shot, ledger 64 entri 0 FAIL, QC G-AUTO lolos pada keputusan −16/−1,5) dan Juliane-Fern (7:10, 85 shot, 66/66 unit naskah, QC G-AUTO lolos). Itu bukti jalur ini **bisa memproduksi**, bukan production grade.
- **Yang masih terbuka untuk menaikkan status** (mengikuti syarat K9): unggah nyata + pemeriksaan pasca-unggah (termasuk loudness terukur platform), produksi pada subjek/bahasa lain (pace bahasa Inggris belum terukur di jalur ini), durasi 10–20 menit dengan foto resolusi tinggi nyata, dan G-HUMAN/G-FINAL yang tuntas dari user pada satu produksi Lane A.
- **Lane B: [T], tanpa produksi pembuktian.**
- **Lane C: [T], tanpa produksi pembuktian** — metodenya diserap dari skill yang terbukti di luar (freecut/clipify), tetapi belum pernah dijalankan pada produksi kami.
- **Serapan open-source (2026-12-02, §8) adalah serapan METODE, bukan validasi.** Mengadopsi alur/aturan donor ke dalam skill tidak menaikkan status lane mana pun: status hanya naik lewat produksi nyata kami yang lolos gerbangnya, seperti dua produksi Juliane untuk Lane A. Donor yang terbukti di repo orang tetap [T] di sini sampai terbukti di sini.
- Angka kinerja mesin (kecepatan render `still_fast`/`chunk_segments`, batas OOM) dirujuk dari pengujian clipper di `K9-edutainment.md` §11 — angka itu milik mesin clipper pada lingkungan uji itu, bukan janji kinerja di lingkungan lain.
