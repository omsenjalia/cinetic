# ONE DAY, ONE PIZZA — production learnings

What was built, what was measured, what went wrong, and what to reuse next time.
Project: one-day vlog cut from `footage/1.mp4` … `footage/7.mp4` in strict source
order, delivered as a 16:9 long-form film and a 9:16 vertical short, plus thumbnails.

The deliverables were rendered to `output/v5/` and uploaded to YouTube. The
`output/`, `work/` and `footage/` trees were then deleted, and the output was
removed from git (it briefly landed on GitHub, then was purged because it did not
need to live in the repo). This page is the record of how the films were made and
what was learned.

## 1. Deliverables (uploaded to YouTube; removed locally)

| File | Format | Length | Size |
|---|---|---|---|
| `output/v5/one_day_one_pizza_16x9.mp4` | 1920×1080, 30 fps, H.264 High + AAC LC 48 kHz stereo | 297.47 s (4:57.47) | 844.8 MB |
| `output/v5/one_day_one_pizza_9x16.mp4` | 1080×1920, 30 fps, H.264 High + AAC LC 48 kHz stereo | 79.43 s (1:19.43) | 93.4 MB |
| `output/v5/one_day_one_pizza_16x9.en.srt` | SubRip, 75 cues | — | small |
| `output/v5/one_day_one_pizza_9x16.en.srt` | SubRip, 22 cues | — | small |
| `output/v5/thumbs/*_16x9.jpg/.png` | 1280×720 JPG + 1920×1080 PNG master | — | 291 KB / 1.4 MB |
| `output/v5/thumbs/*_9x16.jpg/.png` | 1080×1920 JPG + PNG master | — | 536 KB / 1.6 MB |
| `output/v5/split/` | byte-exact <98 MB parts + `manifest.json` + `rejoin.py` | — | 10 + 1 parts |

Both MP4s were verified from the decoded export, not from the project files:
0 decode errors, CFR 30 with zero off-cadence frames, 0 black windows, 0 silence
gaps over 0.6 s, −14 LUFS integrated (long −14.0, short −13.9), peak −1.1 / −1.3 dBFS.
Contact sheets and the QA log were delivered alongside the films in `output/v5/qa/`.

## 2. Film grammar that worked

- **One timeline module, two cuts.** `layout.py` reads `CINETIC_CUT=long|short`
  and every module (timeline, prep, graphics, audio, assembly) keys off it. Beat
  lists in `timeline.py` are explicit frame-accurate data, so durations, captions,
  SRTs and audio events cannot drift apart.
- **Cold open proof, then rewind.** The hook sells the payoff first: hot pizza,
  "top class", uploading, hungry, golden hour, one-hand cleaning, pizza plan,
  "eat it quickly" — then the title card and a chronological 01–07 body. Each
  chapter maps to exactly one source clip, preserving `1 → 7` order in the main
  body for both cuts.
- **Chapter stamps, not lower-thirds.** A top-left numbered stamp with a clock
  label (e.g. `01 · 9:30 AM / THE EDIT`, `04 · 3 PM / UPLOAD HOUR`) does the
  structural work without covering faces. A seven-tick progress rail carries the
  day arc through the body in both formats.
- **Panels turn talk into graphics.** The long middle section (plan card, upload
  status rows, setup checklist) uses status panels instead of a third of the film
  sitting on talking heads. Rows and placeholders animate in on cue so the screen
  is never a stale static card.
- **Short is a re-cut, not a crop.** The 9:16 cut has its own hook, pacing and beat
  list (22 beats). The 16:9 picture sits as a 1080×608 card at y=318 over a blurred
  fill; hook words/chapter stamp live in the top band, captions at y=1432, rail at
  y=1760, panels overlay the card. This keeps faces and landscape framing intact.
- **Thumbnails repeat the film's visual system.** Sunset plate from clip 6
  (~20.8 s) + fresh-pan cutout from clip 3 (~8.8 s), Segoe UI Black headline,
  gold→ember gradient on `PIZZA.`, and the film's tilted `TOP CLASS` stamp.

## 3. Source prep and rendering

- Sources are VFR-ish (≈28.8–58 fps). Each beat is conformed individually to CFR
  30 fps with `-ss/-t` before concat. Per-beat prep (60 long beats, 22 short) makes
  re-cutting one shot cheap and keeps frame timing exact.
- Always compare planned frame count with `ffprobe` count after concat
  (`base_full.mp4: 8924 frames (plan 8924)`, `base9_full.mp4: 2383 frames`).
  A silent off-by-a-few-frames errors only shows up at the end of a long render.
- Render pipeline: raw RGB frames → Skia overlay → ffmpeg x264 `-preset fast -crf 16`
  with BT.709 tagging + AAC 192k. At 30 fps the long cut rendered in ~9 min and the
  short in ~4 min on this machine. Benchmark `graphics.py --bench` before full runs.
- Disk is the hidden cost: intermediates for a ~940 MB delivery peaked at ~10.3 GB
  (`base_full.mp4` alone 1.24 GB, plus per-beat clips, speech/mix WAVs, test renders).
  Delete per-beat clips once the base concat and speech stems are verified.
- Network/DNS and long exports are fine in the background, but never start a second
  render over the same output paths. Wait for the job, then run QA.

## 4. Captions and translation

- `faster-whisper large-v3` with `task="translate"` produced usable English from
  Gujarati/Hindi speech, plus word-level timings. Word timing dumps (`words_*.txt`)
  were the ground truth for caption in/out points, not sentence timestamps.
- **Do not print uncertain ASR proper nouns.** Suspect tokens (`Babashi`,
  `Shri Krishna Shri Gokulen Dujayati`, `Shigoku Lendu Jai`, `mansion` vs
  `Havelia`, `13.05 am`) were neutralised to "festival", "haveli", "1:05 PM",
  "Jai Shri Krishna, Jai Gokul." or omitted. No names or facts were invented.
- Captions were re-timed after review: several lines started before/after the
  spoken words (e.g. clip 1 plan line, clip 5 bath line, short `s201`, hook cuts).
  Short hook cut durations were also trimmed so captions finish with the cut.
- `Segoe UI` regular (`segoeui.ttf`) is the caption face; `seguisb.ttf`/bold were
  rejected by the lettering weight check (weight 600/700). Headlines use
  `bahnschrift.ttf`, labels `consola.ttf`. A shrink-once fallback in
  `gfx_core._cap_rig` can still leave a 3-line caption at 54 px — preview every
  long caption, especially the 8–11 s beats.

## 5. Audio

- Score and SFX are original, synthesised in `audio.py`: lo-fi bed in D major at
  92 BPM, ducked 9.5 dB under speech, with SFX keyed to beat IDs and graphic
  events (hook cuts, title hit, chapter boundaries, checklist rows, upload status,
  stamp, endcard). No sample library, no licensing trail.
- Speech is levelled per beat from `speech_levels_*.json`, then cleaned with a
  high-pass, presence lift, gentle compression and fades.
- Master chain targets −14 LUFS / TP ≤ −1.5 dBTP. Measured pre-AAC:
  long −14.00 LUFS / −1.67 dBTP, short −14.00 LUFS / −1.77 dBTP.
  **AAC encoding adds ~0.3–0.5 dB of sample peak**, so the decoded files measure
  −1.1 / −1.3 dBFS. Leave that headroom before AAC and always re-measure the
  decoded export with `ebur128=peak=true`.
- Watch for path/cut bugs: `audio.py` initially referenced `timeline.CUT`, which
  did not exist until `CUT = L.CUT` was exported. Smoke-test each entry-point module
  for both cuts before launching background renders.

## 6. QA that caught real issues

- Preview stills via `graphics.py --preview <seconds...>` caught: caption blocks
  whose first row had not animated in yet (empty upload panel rows), missing
  backdrop strip in the vertical top band, and the `TOP CLASS` stamp overflowing
  its badge on thumbnails (fixed by fitting type to badge inner width).
- Export QA (`qa_v5.py`) decodes the whole MP4, checks stream specs, frame cadence,
  loudness/true-peak with `ebur128`, black frames (`blackdetect`), silence gaps
  (`silencedetect`), and writes contact sheets from the exported file. Use decoded
  exports as evidence — not a mux log.
- The short initially rendered before the long finished; running QA per cut
  (`python work/v5/qa_v5.py short`) kept feedback fast while the long encoded.
- SRT sidecars come from the same beat/caption data as the burned captions, so
  cues match the on-screen text timing by construction. Regenerate both after
  any timing edit.

## 7. Thumbnails

- Composition beats complexity: one warm background plate, one clear subject
  cutout, one dominant headline, one badge. 16:9 uses a left type block with the
  sun and pizza on the right; 9:16 stacks sunset → pill → headline → pan, keeping
  important text above the bottom UI zone.
- Pan cutout: elliptical alpha mask around the pan rim with a feathered edge,
  warm grade, slight rotation, baked warm glow + soft drop shadow. Grade the
  cutout warmer/more saturated than source so it holds up against the sunset.
- Font measurements were checked with Skia before layout: Segoe UI Black at
  164–200 px fits `ONE PIZZA.` in ~950 px, so the headline is fitted by measuring
  the actual string rather than guessing sizes. Gradient fill on `PIZZA.` uses a
  real Skia shader; text shadows are blurred masks, not flat offsets.
- Fixes made during review: pill dot collided with the first glyph (recompute pill
  width from dot + gap + label), stamp label overflowed badge edges (auto-shrink
  label to `badge_width - 78`), and the vertical caption-band background was
  missing until a navy strip was drawn above the card.

## 8. Reuse checklist for the next vlog

1. Put clips in `footage/1.mp4` … `N.mp4`; keep them, they are not in git.
2. Transcribe/translate per clip (`translate.py`, `words.py` from the v5 pipeline)
   and review word-timing dumps before writing captions.
3. Recreate the v5 modules in a fresh `work/vNext/` directory (they expect
   `ROOT/footage`, `skills/cinetic-studio/scripts`, and sibling work files). The
   v5 scripts were removed with the `work/` cleanup; the module map in section 4
   names each file and its job.
4. Edit `layout.py` geometry/vertical constants, then write explicit long/short
   beat lists in `timeline.py`; run `timeline.py` for both cuts and check totals.
5. `prep.py` both cuts → verify frame counts → delete per-beat clips.
6. `audio.py` both cuts → check LUFS/TP on `mix_*.wav`.
7. Preview stills → fix layout → test 4 s renders → full renders in background,
   one at a time → `make_srt.py` → `qa_v5.py` on decoded exports.
8. Build thumbnails from a chosen plate + cutout; check at feed scale, including
   mobile (320 px wide) and Shorts safe zones.

## 9. Git and delivery constraints

- GitHub rejects any single file over 100 MB. The 844.8 MB long cut was first split
  into 10 byte-exact parts (<88.6 MB each) and the short into 1 part, with SHA-256
  manifests and a rejoin script. Pushing ~943 MB of video into git was unnecessary:
  the output was uploaded directly to YouTube, so `output/` was deleted locally and
  removed from git history. Lesson: keep render outputs out of the repo from the
  start (`.gitignore` now ignores `/output/`).
- Stale work from earlier takes (`work/` referencing clips 8–14, `docs/take-three.md`)
  was removed. `/footage/`, `/work/` and `/output/` are ignored in `.gitignore` so
  large local media cannot be committed accidentally if recreated.
- The pre-existing `output/take3/` references in older audit scripts are legacy;
  v5 paths were `output/v5/` and `qa_v5.py`.

## 10. What to improve next time

- Generate caption layout checks automatically: flag any caption whose fitted
  height exceeds two lines at 54 px before rendering.
- Add a `--dry-run` frame budget/perf estimate to `assemble.py` and a disk-space
  check before prep (10 GB intermediates for <1 GB output).
- Keep an explicit pronunciation/name sheet during transcription so proper nouns
  are decided once instead of patched later in captions.
- If the project moves beyond local delivery, upload videos to a release/artifact
  store rather than chunking them into git (clone size is ~1.9 GB with chunks).
