# video-creator

**Video Creator** (skill name `video-creator`) — the production machine of
the documentary pipeline: it takes a locked script (`script-forge`), a
planned shot list (`story-and-shots`), a proven asset package
(`footage-finder`), recorded voice-over, and a music/SFX package
(`pencipta-bgm-sfx`), and assembles them into a finished video that passes
machine QC and stops at the human gate. It is the creator counterpart of
`video-analyzer`.

Three lanes: **Lane A** — 16:9 documentary/edutainment from a locked
script, through the gate sequence G-SCRIPT-IN → G-FOOTAGE → G-SOUND →
G-AUTO → G-HUMAN; **Lane B** — assembly of finished clips + VO + music;
**Lane C** — editing real raw footage (talking head, interview, montage)
from a word-level transcript → EDL → per-segment render + visual
self-evaluation.

The skill is written in Bahasa Indonesia.

## Contents

- `SKILL.md` — the skill: the routing map, the three lanes, the job engine
  and the G-BIAYA cost gate, the `brief_create` input contract, G-AUTO
  (including sidecar subtitle-timing checks for all lanes), and the Lane A
  build pointers — maps built from a structured spec over real geographic
  data (with the PETA-GERAK motion treatment when the spec calls for it),
  schemas built from a text source of truth with numbers held in structured
  value fields, and schema motion (SKEMA-GERAK) rendered as a pure function
  of frame number.
- `references/lane-a-dokumenter.md` — Lane A, the generalized documentary
  lane, in detail.
- `references/lane-b-rakitan-klip.md` — Lane B, finished-clip assembly.
- `references/lane-c-footage-nyata.md` — Lane C, real-footage editing.
- `references/qc-dan-paket-review.md` — QC checks and the human review
  package format.

## Version history

- **1.2.0** (2026-12-05) — meaning-level QC and closing standards from the Peraliya v2 human-gate rounds. New §3 claim-test discipline, preceding technical QC in all lanes: (1) a one-sentence claim test per shot, including internal plausibility (a steaming train that does not move fails); (2) a QC note ≠ a pass — any noted implausibility flips the shot to FAIL until fixed or explicitly accepted by the user at G-HUMAN; (3) subject motion in generated I2V shots must run *in the subject's facing direction* (front leads; tail-first = FAIL), verified by measured landmark-relative displacement rather than impression, with the note that a horizontal flip can never repair reversed motion; (4) mixed-ratio framing — footage must fill the frame, and the blurred-background treatment does not automatically pass on dark or far-smaller sources (the 320×240 wreck-clip case), where subject-anchored scale-to-fill is the accepted repair. Also: a closing source credit-card standard for all lanes (compiled from the ledger, not typed freely), the Lane A REKONSTRUKSI route (PARALLAX-2.5D / THREEJS-3D), and the G-AUTO executor scripts now ship in `scripts/` (`qc_teks_layar.py`, `qc_aset_ulang.py`, `qc_hening.py`) — a check without an executor may no longer be claimed to run.
- **1.1.0** (2026-12-03) — gate and lane hardening, from an Opus-led fix round against a combined three-lens critique of the family's productions. G-AUTO gains four FAIL checks: `teks-bocor` (internal-code grep over all viewer-facing text before assembly, with a written whitelist in production.json), `tabrakan-zona` (text elements may not overlap), `margin-aman` (5% inset of the 7/8 picture area — the check that would have caught the clipped PUERTO INCA map title), and `aset-ulang` (an asset in >2 shots is now a FAIL, not a warning, unless a written `crop_detail` exception exists). The flat ≤8 s shot cap becomes a named `hold` exception (≤120 s with motion or added narration; the no-narration ≤8 s safety rule is retained), planned sub-second montage is recognised, and the QC coverage line reports the rhythm distribution (p10/p50/p90, <1 s, ≥10 s, per-motion shares). G-SOUND now passes only with a finished music package or a written no-music decision — a room-tone-only bed is a `PLACEHOLDER` that holds the final at G-HUMAN. Lane A gains §7a, the unifying stage & register standard [T] (one unifying grade over all visual classes with before/after signalstats measurement, one archive-stage template per film) with a `register-visual` QC warning, the VO step is owned by the new `produksi-vo` skill (pace lock + G-VO before assembly), and recurring-device paragraphs are replaced by references to the canonical text.
- **1.0.1** (2026-12-03) — subtitle band layout standard (Lane A): the canvas stays 1920×1080, all picture content is composed in the top 7/8 (945 px), and narration subtitles live only in the bottom 1/8 band (135 px), never over the picture; internal content text stays in the picture area.
- **1.0.0** (2026-12-03) — initial release: the three lanes and gate
  sequence, the cost gate, the subtitle-timing sidecar checks, and the
  Lane A build pointers for maps (spec + real data, PETA-GERAK motion) and
  schemas (text source of truth, SKEMA-GERAK motion). Production-tested on
  the Tambora, Mount St. Helens v2, and Peraliya 2004 documentaries.

## License

Proprietary — all rights reserved. See `LICENSE`.
