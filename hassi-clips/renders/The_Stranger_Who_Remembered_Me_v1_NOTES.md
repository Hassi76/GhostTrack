# The Stranger Who Remembered Me — Hassi Clips (v1)

Vertical animated short, 1080x1920, 30 fps, 53.6 s. Made with the *master-animated-shorts* skill (locked look: flat-paint characters in a lit 3D world, Remotion + three.js), voiced with ElevenLabs.

**Files in this folder**

| File | What it is |
|---|---|
| `The_Stranger_Who_Remembered_Me_Gatsby_v1.mp4` | The reel (h264, crf 17, AAC 256k) |
| `The_Stranger_Who_Remembered_Me_cover.jpg` | Cover / thumbnail, 1080x1920 (title in the centre band, safe for the 4:5 grid crop) |
| `The_Stranger_Who_Remembered_Me_v1.srt` | Subtitles (phrase by phrase), for YouTube's subtitle upload |
| this file | Script, shot list, sound plan, honesty note, checklist, captions and hashtags |

Project source: `hassi-clips/stranger/` (cues, cast, set, mixer, voice take, stems).

---

## 1. Topic check

This is an **imagined story** (an original fiction from the owner's brief), not a real-mechanism film, so the fact check does not apply. Nothing in it is presented as real. Invented: every character, the café, the photograph and its message. No real people, places or brands.

## 2. Hooks (pick: B)

- A. "A stranger sat down at his table and said, 'You're late today.'" (12 words)
- **B. "312 evenings at table four, same black coffee. Then a stranger said, 'You're late today.'"** (15 words). Picked: it has the strangely specific detail (312, table four) and the line lands by 7 s.
- C. "He'd never seen the old man before. The old man knew his table." (13 words)

## 3. Titles

1. The Stranger Who Remembered Me
2. "You're Late Today," Said the Stranger
3. The Man at Table Four
4. The Photograph He Was Never Meant to Find (Yet)
5. Same Table. Same Coffee. Same Father?

## 4. Script (as recorded, tightened timings)

| Time | Beat | Line |
|---|---|---|
| 0.0–6.9 | Hook | 312 evenings at table four, same black coffee. Then a stranger said, "You're late today." |
| 7.1–12.9 | Re-ground | You see, he'd never seen this man before. Grey coat, wooden cane, a crooked brass ring. |
| 13.2–16.1 | Time cue | He checked the clock. Six forty, same as always. |
| 16.7–19.0 | Wrong way | "Sorry... I think you've got the wrong person." |
| 19.0–22.6 | | But the old man just smiled, and took the empty chair across from him. |
| 22.7–27.2 | Rule of three | "Your father used to sit here too. Every evening. Same table. Same coffee." |
| 27.3–32.6 | Stakes | The cup stopped halfway to his mouth. His father left when he was four. Nobody ever said why. |
| 33.1–34.4 | **Turn (62%)** | "You knew my father?" |
| 34.4–37.1 | | "He told me that one day... you'd come looking for him." |
| 37.1–40.9 | Proof | The old man slid a photograph across the table, soft at the corners. |
| 41.2–44.9 | Rule of three | Table four. A black coffee. A baby on a young man's knee. |
| 44.9–49.9 | Reveal | He turned it over. Faded ink: "To my son. When you're old enough to understand." |
| 50.3–52.9 | Closer (7 words) | Some stories wait years to be told. |

**Rewatch clue (picture only, never said):** the young father in the photograph wears the same crooked brass ring the old man wears, and the old man's ring is shown in close-up at 12 s. The story never says who the old man is.

## 5. Voice (ElevenLabs)

- Voice: **Gatsby – Warm Fiction Audiobook Narrator** (`RBHpCuDUvkOODDFWI5nf`), model `eleven_v4`, one narrator for every part. Take B of 2, 61.1 s raw.
- Tightened by `tools/tighten_eleven.py`: pauses trimmed at the audio level, with a kept beat before "You knew my father?" (0.5 s) and before the closer (0.85 s), then sped up ×1.10. Final: 52.9 s of speech, **176 wpm**. This is deliberately under the skill's 200–230 wpm: the story is emotional and needs its pauses.
- Directed text (as sent):

```
[intrigued] 312 evenings at table four, same black coffee. Then a stranger said, [elderly voice] [warmly] "You're late today."
[curious] You see, he'd never seen this man before. Grey coat, wooden cane, a crooked brass ring.
[casual] He checked the clock. Six forty, same as always. [nervous] "Sorry... I think you've got the wrong person."
[mysteriously] But the old man just smiled, and took the empty chair across from him.
[elderly voice] [softly] "Your father used to sit here too. Every evening. Same table. Same coffee."
[serious] The cup stopped halfway to his mouth. His father left when he was four. Nobody ever said why.
[trembling voice] [quietly] "You knew my father?"
[elderly voice] [softly] "He told me that one day... you'd come looking for him."
[warmly] The old man slid a photograph across the table, soft at the corners.
[softly] Table four. A black coffee. A baby on a young man's knee.
[sad] He turned it over. Faded ink: [whispers] "To my son. When you're old enough to understand."
[pause] [deep voice] [slowly] Some stories wait years to be told.
```

## 6. Characters

| | The boy (hero) | The old man |
|---|---|---|
| Head | wide bean, tipped +0.04 | egg, tipped −0.05 |
| Hero marker | **mustard knit scarf** `#D9A23A` | tweed flat cap + crooked brass ring `#D4A53A` |
| Costume | open waxed-cotton field jacket `#4F6A4E`, brown corduroy collar, flap pockets, cream cable-knit jumper `#EADFC6`, dark jeans `#2C3446` | long charcoal herringbone overcoat `#5C5A60`, double-breasted, peak lapels, brown cardigan `#7A5A3E`, knit tie, white collar, walnut cane with brass ferrule |
| Hair / face | side-parted dark brown hair `#3A2A22` | white mustache and brows, eye bags |
| Head / line | `#FCF9F4` / `#160C0E` (locked) | same |
| Default → signature | deadpan → worried / moved (one tear) | calm smile → tender (arc eyes) |

The young father (in the photograph only) shares the boy's build and wears the brass ring.

## 7. World

One set: a small corner café at dusk. Polished cream-and-terracotta hexagon tiles (they mirror the lamps), dark oak wainscot, deep green damask walls, a timber-beamed ceiling. Table four (walnut top, cast-iron pedestal) under a green enamel pendant, which is **the visible light in every shot**. Two bentwood chairs, the cup and saucer, a brass "4" stand, a sugar pot. The back wall has a window onto a wet green street (rooftops, lit windows, a lamp post), a wall clock at 6:40 and a chalk menu. The counter has a marble top, a chrome espresso machine and shelves of jars. Three more empty tables, plants, the door with its brass bell, and a barista in the wides.

**Palette and hue shift:** warm amber key with violet fill and a cool teal window spill (S1–S11) → bluer and colder at the turn (S12–S13) → golden for the photograph (S16–S18) → black.

## 8. Shot list

| # | Time | Narration | Camera | Character / expression | Sound |
|---|---|---|---|---|---|
| 1 | 0.0 | 312 evenings… coffee. | Macro at table height on the steaming cup and brass "4", pulling back to find the boy | boy deadpan | cup on saucer |
| 2 | 4.4 | Then a stranger said, | Low wide from the front: the boy at table four, the old man standing with his cane | boy turns puzzled | door bell, two cane taps |
| 3 | 5.8 | "You're late today." | Close on the old man, slow push | tender smile | — |
| 4 | 7.0 | You see, he'd never seen… | Close on the boy | puzzled | — |
| 5 | 9.7 | Grey coat, wooden cane, a crooked brass ring. | Crane down the old man: coat → cane → ring | calm | — |
| 6 | 13.1 | He checked the clock. Six forty… | Over the boy's head, rack focus to the clock, zoom to the face at 6:40 | boy glances up | clock ticks, whoosh on zoom |
| 7 | 16.6 | "Sorry… wrong person." | Two-shot across table four | boy awkward smile + sweat drop | — |
| 8 | 19.0 | But the old man just smiled, and took the empty chair… | Front right; he smiles, sits (wind-up, lower, hold) | tender | chair scrape, cane set down |
| 9 | 22.6 | "Your father… Every evening." | Close on the old man, seated | tender → calm | — |
| 10 | 25.4 | "Same table. Same coffee." | Insert over the table top: his ringed hand, then the cup | — | cup clink |
| 11 | 27.2 | The cup stopped halfway… | The boy, cup raised, frozen | shock on "stopped" | cup off saucer |
| 12 | 29.2 | His father left… why. | Low, the cold window behind him; slow push | sad | drizzle in the bed |
| 13 | 33.0 | "You knew my father?" | **The turn:** slow push to a huge face | worried | low drone, music thins |
| 14 | 34.3 | "He told me… looking for him." | Over the boy's shoulder, the old man facing us | tender | drone |
| 15 | 37.0 | The old man slid a photograph… | High three-quarter over the table; the photo slides and stops | — | card slide, music returns warm |
| 16 | 41.1 | Table four. A black coffee. A baby… | Macro over the photo (sepia: table four, coffee, the young father with the baby, the ring) | — | glockenspiel |
| 17 | 44.8 | He turned it over. Faded ink: | The photo lifts, turns, lies face down | — | paper flip |
| 18 | 46.9 | "To my son." | The handwriting from above (captions off, the words are on the card) | — | — |
| 19 | 47.8 | "When you're old enough to understand." | The boy, close; one tear wells and runs | moved | music stops 0.7 s before the closer |
| 20 | 50.2 | Some stories wait years to be told. | **Cut to black**, the line fades in word by word | — | low impact, held chord |

## 9. Sound

All synthesised by `tools/mix_stranger.py` (no library samples), timed from the word timings:

- **Bed:** café room tone, a low hum, a far murmur band; drizzle rises in S12–S14.
- **Score:** a sparse music-box line in A minor at 72 bpm with soft pad chords (Am–F–C–E). It thins to a single low drone with tremolo at the turn, then comes back warmer (glockenspiel and piano, Am–F–C–G–Am) for the photograph. Hard silence 0.7 s before the closer, then one low impact on the cut to black and a held A-minor chord.
- **Foley:** cup on saucer, door bell, cane taps, chair scrape, clock ticks, a whoosh on the clock zoom, the photo's slide and flip.
- **Levels (measured):** voice −14.3 LUFS, music −31, effects −33, bed −36 (16–22 LU under the voice); final mix **−14.6 LUFS integrated, LRA 2.5 LU**, limited under −1 dBTP.

## 10. Honesty and rights note

- Original fiction; framed as a story, not as a true event.
- Voice: ElevenLabs library voice "Gatsby". **Please confirm your ElevenLabs plan allows commercial use** before monetising (brand.json still has `commercial_use_confirmed: false`).
- Music and effects are synthesised for this film, so no third-party licence is needed.
- Fonts: Inter, Caveat, Homemade Apple and Cormorant Garamond (Google Fonts, Open Font License / Apache 2.0).
- Café, clockmaker ("Hassi & Fils"), menu and studio stamp are invented.

## 11. Final checklist (pass / fail)

**Setup**
- [x] brand.json read; channel (Hassi Clips), format (1080x1920, 30 fps), no host; voice updated to ElevenLabs Gatsby

**Story**
- [x] Hook done by 6.9 s, no intro, specific detail (312, table four). *Slightly past the skill's 6 s, to keep the line "You're late today." in the hook.*
- [x] Something goes the wrong way before the turn ("wrong person", 31–35%)
- [x] Turn at 62% ("You knew my father?") after a calm time cue earlier ("Six forty")
- [x] Rule of three: "Every evening. Same table. Same coffee." / "Table four. A black coffee. A baby…"
- [x] Promised answer delivered (the photograph and its message)
- [x] Closer 7 words, no call to action, last word ends 0.7 s before the end

**Picture**
- [x] First frame shows the cup and "4", camera already moving
- [x] Camera always moving, new set-up every 1.4–4 s by hard cut
- [x] Spoken claims visible: coat, cane, ring, clock at 6:40, cup, table, photo contents, the writing
- [x] One visible light per shot (the pendant; the clock and photo inserts are lit by it), violet shadows, mirrored floor
- [x] Depth of field on every shot (aperture per camera key, rack focus on the clock)
- [x] Characters in the locked look; boy's hero marker constant
- [x] Still of every shot reviewed after the last fix round (stills in `stranger/out/stills/`)
- [ ] **Not run:** the per-frame picture audit (`audit.mjs`), `overlap_check.ts` and `cam_check.ts` were not ported to this set, so card-against-chair contact (the seated cards sit in front of their chair seats) is checked only by eye on stills
- [ ] **Not done:** the references lock (2–4 web references logged per object). No browser tool was available in this session. The café objects (bentwood chair, enamel pendant, espresso machine, hex tile) follow well-known real designs from memory, not from logged references.

**Sound and captions**
- [ ] 200–230 wpm: **176 wpm**, deliberately slower for an emotional drama
- [~] Words checked against the script: the timings come from ElevenLabs' own transcription of the take, which matched the script word for word; the take was **not** re-transcribed after trimming and speed-up (the local Whisper model needs huggingface.co, which this environment blocks)
- [x] −14.6 LUFS, music and effects well under the voice
- [x] Captions one word at a time, Inter Black 66 px, white with black edge, at y 1150; off on S18 (handwriting) and the black card
- [ ] Effects not checked with an audio-analysis tool; **please listen**

## 12. Social media package

**YouTube Shorts title:** The Stranger Who Remembered Me 🕰️☕ #shorts

**YouTube description:**
> Every evening, same table, same black coffee. Then a stranger said, "You're late today."
> An original short story from Hassi Clips.
>
> #shorts #animation #storytime #shortfilm #mystery

**Instagram captions (pick one):**
1. 312 evenings at the same table. One stranger who knew why. ☕🕰️ Watch to the end, then watch his hands. #HassiClips
2. "You're late today." He'd never seen the old man before. The old man had been waiting for years. 🤍 Some stories wait to be told.
3. Same table. Same coffee. Same seat his father used to take. 📷 What would you do if a stranger handed you this photograph?

**10 hashtags:** #HassiClips #ShortFilm #AnimatedShort #Storytime #Mystery #EmotionalStory #FatherAndSon #CafeStories #Animation #Reels

**Pinned comment:**
> Did you notice the ring? 💍 Watch his left hand at 0:12… then look at the photograph again. 👀

**Cover concept:** the old man, close, tender, his ringed hand at the bottom of the frame, the pendant glowing. Title in the middle band: **"YOU'RE LATE TODAY."** in Inter Black with a heavy black edge, and a gold italic serif line beneath: *He had never seen this man before.* "HASSI CLIPS" small at the top.

## Delivery check (final render)

- File: `The_Stranger_Who_Remembered_Me_Gatsby_v1.mp4`. h264 1080x1920, 30 fps, 1609 frames, 53.63 s, AAC 48 kHz 256k, 53 MB.
- Loudness (ffmpeg ebur128): **-14.7 LUFS integrated**, LRA 2.4 LU, true peak **-1.5 dBFS**.
- Rendered in 9 resumable chunks of 200 frames, joined by stream copy. Frames either side of each join (6.6 s, 13.3 s, 46.6 s) were checked and are continuous.
- 20 frames sampled across the film and compared with the words spoken: each one shows its line (ring on "crooked brass ring", clock on "six forty", photo on "four. A black coffee", handwriting on "When you're old enough", the black closing card on "Some stories wait years to be told.").
- Known nit: in S18 the one-word caption ("ink") sits just over the end of the handwritten "understand." on the photo's back.
- Not verified here: how the voice sounds to a listener, and playback in motion (frames only).

## v2 fixes and delivery check

File: `The_Stranger_Who_Remembered_Me_Gatsby_v2.mp4` (cover: `The_Stranger_Who_Remembered_Me_cover_v2.jpg`)

**Fixes**
- Hands going into the table: both seats moved further from the table (±0.7 m), and the arms were re-posed so hands rest in the lap or on top of the tabletop, never through it. A per-frame hand-against-table check across all 1609 frames reports CLEAN.
- The old man's moustache: it now sits on the upper lip, between the eye bags and the mouth, drawn over the mouth with one outline.

**Delivery check**
- 1080×1920, 30 fps, 1609 frames, 53.63 s, h264 + AAC.
- −14.7 LUFS integrated, LRA 2.4 LU, true peak −1.5 dBFS.
- Frames sampled at 135, 520, 735, 790, 1140, 1250, 1470 and 1600: hands are clear of the table, and the moustache is in place.
- Unchanged from v1: in S18 the caption "ink" still overlaps "understand.".
