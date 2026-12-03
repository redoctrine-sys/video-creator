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

- **1.0.0** (2026-12-03) — initial release: the three lanes and gate
  sequence, the cost gate, the subtitle-timing sidecar checks, and the
  Lane A build pointers for maps (spec + real data, PETA-GERAK motion) and
  schemas (text source of truth, SKEMA-GERAK motion). Production-tested on
  the Tambora, Mount St. Helens v2, and Peraliya 2004 documentaries.

## License

Proprietary — all rights reserved. See `LICENSE`.
