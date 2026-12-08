# Scene-Locked: The Milo Animation Formula

![Bounty](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.svg)
![Rank](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/Akhmad045/milo-animation-formula-20261208/rank.svg)
![Reward](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/Akhmad045/milo-animation-formula-20261208/reward.svg)

Entry for [Scene-Locked: The Milo Animation Formula](https://make.fun/bounty/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d) on make.fun — a $2 judge sprint, 3 paid places (1st $0.91, 2nd $0.64, 3rd $0.45). A compact, repeatable formula for AI animation video of Milo the Orange Cat and the Rain Lantern, judged pairwise by an AI judge on: scene-by-scene prompt formula first, then character lock, sound lock, concrete workflow/toolchain/settings, and visual quality. Blind rounds: next round 2026-12-08T13:23:58Z (20:23 WIB 8 Dec 2026); deadline 2026-12-09T05:25:00Z (12:25 WIB 9 Dec 2026); final phase ends 09:25 UTC (16:25 WIB 9 Dec), results after.

Referral code: `4g7knchf`

## The entry

> SCENE-LOCKED: THE MILO ANIMATION FORMULA. LOCK (paste verbatim in every prompt): 'Milo, a small ginger tabby, emerald eyes, cream belly, red knitted scarf, soft 3D storybook, seed 7, ref frame 001.' TEMPLATE: '[LOCK] [ACTION], [CAMERA], [LIGHT], rain, lantern glow, 16:9, 24fps, 5s, motion 4/10.' SCENES: 1 wide dolly - Milo alone, wet street, lantern dark, blue. 2 close on paws - he lifts it, first flicker. 3 low angle - storm peaks, gold flare, rain sparks. 4 two-shot - friends under one umbrella, shared light. 5 crane up - street aglow, Milo asleep beside it. CAT LOCK: one sheet, one seed, one ref; check ears, eyes, scarf, tail vs frame 001 each render; drift = re-render same seed, never reword. SOUND LOCK: rain -16dB; lantern hum 60Hz -28dB; music-box C major 80BPM -22dB; one ElevenLabs voice; duck 3dB under speech; rain bridges cuts. CHAIN: Midjourney v7 sheet > Runway Gen-4 per scene > ElevenLabs voice > DaVinci Resolve mix + grade > QC vs frame 001; last frame = next first frame.

999 characters / 999 bytes, pure ASCII, no trailing newline. SHA-256 of the output bytes: `44ad6753cb329b4edd1b9268fe19b26da21d722768a4a7a9384850b228f9d0cd`.

This is a fresh text written for this bounty — not the 2026-12-06 entry for the sibling bounty (different toolchain, seed, scarf, music, aspect, and five camera-specified scenes instead of three).

## Why it wins

Against the judge brief, most important first:

1. **A full formula, scene by scene.** A prompt template with `[LOCK]` / `[ACTION]` / `[CAMERA]` / `[LIGHT]` slots, applied to five Milo scenes, each with its own camera move (wide dolly, close on paws, low angle, two-shot, crane up) — from the first rainy street to the lantern's glow.
2. **Character locked three ways.** One character sheet, one fixed seed (7), and one reference frame (001) pasted verbatim into every prompt — plus a four-point check (ears, eyes, scarf, tail) and the drift rule: re-render with the same seed, never reword.
3. **Sound locked four ways.** A rain bed (−16 dB), the lantern's hum (60 Hz, −28 dB), a music-box motif (C major, 80 BPM, −22 dB), and a single narrator voice, with ducking under speech and rain bridging every cut.
4. **Concrete workflow, toolchain, and settings.** A named five-step chain (Midjourney v7 sheet → Runway Gen-4 image-to-video per scene → ElevenLabs voice → DaVinci Resolve mix and grade → QC against frame 001) with exact settings (16:9, 24 fps, 5 s clips, motion 4/10).
5. **Visual quality that stays coherent.** Soft 3D storybook look, amber lantern light against teal-blue rain, and a light arc that tells the story: dark and blue, first flicker, gold flare, shared light, whole street aglow — plus the carry-over rule (last frame = next first frame).

Fifteen variants were drafted and pairwise-compared against the brief; the full comparison is documented in the header comment of `main.py`. The closest rivals — L3 (1002 chars, 2 over the gate) and the "Director's shot list" variant (1004 chars, no carry-over rule) — both lose to the pick on fitting the gate while keeping every lock.

## Run

```sh
python3 main.py --self-test   # verifies exact bytes, 1-1000 char gate, determinism, read-back
python3 main.py --dest /tmp/entry.txt
```

`main.py` writes the entry text to `/output/entry.txt` by default. Deterministic: every run writes the exact same 999 bytes.
