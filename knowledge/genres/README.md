# Which genre is this? Fundamentals side by side, and how to choose

Read this first when the genre of a job is open, mixed, or not one of the three. Then read the guide it points to:
[tech house](tech-house.md), [bass house](bass-house.md), [progressive house](progressive-house.md). The
"what drives it" rows summarise those guides (the creators' teaching); the numbers are measured from the
reference shelf on 2026-11-21 (9 tracks per genre, min / median / max); lines marked **(inference)** are the
editor's reading. Nothing here has been judged by ear.

## The three genres in one table

| | Tech house | Bass house | Progressive house |
|---|---|---|---|
| One line | minimal and groovy: drums, a bassline, a vocal | a house beat carrying heavy sounds from other genres | a melody and its chords, made as big as possible |
| What drives the drop | the **groove bass**; it never stops | a **mid bass that is also the lead**, in two ideas taking turns | the **lead stack** playing the hook over the chords |
| Harmony | one minor chord or none; the bass implies it | a real progression in the break; the drop holds the tonic or the same notes in heavy sounds | one four-chord progression for break and drop, opened voicings |
| Melody | almost none: a two-note riff, an accent behind the vocal | simple on purpose; the effort goes into the sound | the point of the track; written on a piano first |
| Bass | plain, low, mono, plucky; plus an optional character bass | separate sub with its own bounce, under a distorted mid bass | follows the chord roots; supports, does not lead |
| Drums | carry the swing: ghost hits, shakers, top loops | the house frame plus crashes, rides and accent snares in the drop | simple and big; the kick and clap frame the lead |
| Vocal | a short hook processed like a synth | hype shots and a washed copy; a clean line in the break | often a full song vocal; the break belongs to it |
| Break and build | short; the groove rarely fully leaves | trance-like pluck and pad, then an eight-bar build | long, emotional, staged entries; the build previews the drop |
| Where the work goes | bass sound, vocal processing, groove | sound design and ear candy | writing, layering, width, arrangement |
| Tempo (references) | 123 / 126 / 132 | 126 / 127 / 132 | 126 / 128 / 132 |
| Drop loudness, LUFS | -11.6 / -7.0 / -6.4 | -8.1 / -5.5 / -2.7 | -11.5 / -5.8 / -4.0 |
| Crest, dB | 6.4 / 8.0 / 9.5 | 5.4 / 6.5 / 8.9 | 7.4 / 8.1 / 9.6 |
| Mid band, dB | -17.1 / -13.9 / -10.1 | -17.1 / -12.7 / -8.1 | -11.0 / -7.5 / -5.2 |
| Side energy, % | 0.9 / 2.2 / 7.2 | 0.6 / 5.1 / 11.4 | 4.0 / 16.2 / 21.5 |
| Transient contrast | 11.7 / 20.0 / 33.4 | 9.0 / 14.0 / 23.0 | 5.0 / 5.8 / 10.5 |
| Texture changes per minute | 5.5 / 7.8 / 11.4 | 7.7 / 11.1 / 12.9 | 7.5 / 12.5 / 16.2 |

What the numbers say **(inference from the measurements)**: tempo does not tell the three apart. Width, mid-range
weight and transients do. Tech house is nearly mono, hollow in the mids and all punch. Progressive house is wide,
full in the mids and smooth. Bass house sits between and is the loudest and most squashed. So a mix judged
against the wrong genre's references is told to fix things that are right: always compare within the genre.

## Choosing the genre for a job

Work down this list and stop at the first that answers it. Say which genre you chose and why in one line, and let
Rohil overrule it.

1. **He named it.** Use it.
2. **The project already declares it** (`song.meta["genre"]`, or the project's notes). Use it.
3. **The source decides.** What is the strongest thing he brought?
   - A sung melody over chords (a pop or Bollywood chorus, an anthem): the chords and the tune are the asset, so
     **progressive house**, or **bass house** with the progression kept in the break. Do not strip it to one
     chord unless he wants the tech house treatment.
   - A rap verse, a spoken phrase, a short chant: no harmony to honour, so **tech house** (Moonboy's hip-hop
     blend) or a **bass house** drop.
   - No vocal, a sound he likes: follow the sound. A plucky low bass is tech house; a nasty mid bass is bass
     house; a chord stack or a pluck melody is progressive house.
4. **The room decides** (from his sets, see `PREFERENCES.md` §9): daytime, sunset and singalong sets take major-key
   progressive house; peak-time club sets take bass house; a groove or warm-up slot takes tech house.
5. **Still open:** tech house or bass house, because he finds them easier to finish (§9), and say that this was
   the default.

A quick test when reading an open Logic project or a reference track: mute everything but the bass. If the track
still makes sense, it is tech house. If the drop's hook went with it, it is bass house. If the track is still
recognisable from what remains, it is progressive house. **(inference)**

## Hybrids: one genre per section

Most of what Rohil plays is a hybrid: a known vocal with a house drop under it. Treat it as sections, each with
one genre, and never average two guides inside one section.

- **Pop vocal, progressive break, bass house drop** (the common festival edit): break and build from the
  progressive guide, drop from the bass house guide, same notes in both
  ([bouncy drop](../techniques/bass/ryos-b-bouncy-drop-short-notes-octave-jumps-faster-changes.md) shows the
  conversion). References: `--genre BH,PH`.
- **Rap or pop vocal over a tech house groove**: tech house throughout; the vocal is processed as the hook and the
  original chords are dropped. References: `--genre TH`.
- **Bass house sound over a tech house groove**: the groove bass stays; the character sound answers it
  ([card](../techniques/bass/moonboy-groove-bass-under-a-character-bass.md)). References: `--genre TH,BH`.
- **A mashup or edit of finished records**: no genre guide applies to the parts, which are already made. Use
  `skill/mashups.md`; the genre only decides the references if a new drop is written.

Declare it in the song so every tool follows: `song.meta["genre"] = "bass house"` (or `"BH,PH"` for a hybrid).
`rick-rubin reference compare` then uses only those references and says so; `--genre` overrides it for one run.
With no genre it pools all three and warns, because the pooled ranges are too wide to mean anything.

## Outside the three

Afro house, drum and bass, dubstep, big room, future house and melodic techno all appear in his sets, and none
has a guide, cards or references here. When a job is in one of them: say so; use the general house notes in
`skill/genres.md` only for what house shares (phrasing, DJ-friendly intro and outro, sidechain); take the rest
from a reference track he names, measured and isolated (`reference add`, `isolate`); and do not present guesses
as the genre's rules. A new genre is added the way these three were: digests of creators who teach it, cards, a
guide, then at least six references named with a new prefix (add the prefix to `GENRES` in
`rick_rubin/reference.py`).

## The reference shelf by genre

`rick-rubin reference list --genre TH|BH|PH`. Nine each. Bass house and progressive house were topped up on
2026-11-21 from tracks in Rohil's own library, labelled by artist and style, not by ear: if he says one is in the
wrong genre, re-add it under the right prefix and delete the old entry from `.cache/references.json`.
