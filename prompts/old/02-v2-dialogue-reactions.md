# v2: Pip & Penny with character voices + strong reactions

The examples have no music. The audio is the characters' own voices: words, grumbles, "hmph",
kisses, snores and giggles. The joke is carried by **exaggerated facial reactions + voice**.

Dreamina: choose a Seedance model that generates **native audio**, and write the dialogue
in the prompt with timestamps (see the format below). Attach `ourCharcharteres/PipAndPenny.jpeg`.

Voice description to reuse:
- **Penny**: tiny, high-pitched, cute cartoon girl-bird voice, dramatic.
- **Pip**: small, soft, slightly nervous cartoon boy-bird voice.

Always add: `No background music. Only character voices and soft room ambience.`

---

## 1. Mirror: "Practicing my response just in case👀"

**What the example does (12 s):** She says *"Yes! Yes, I will!"* again and again, each time in a
totally different over-the-top style. The boy just stands behind her holding the ring box. He
doesn't move, and that's the joke.

| Time | Example reaction | Ours (v1) |
|---|---|---|
| 0–2 s | eyes closed, lips puckered, dreamy "Yes…" | soft smile |
| 2–4 s | ears pop UP, both hands on cheeks, squeals "YES!" | hides face, no sound |
| 4–6 s | teary, trembling lip, emotional "yes, I will…" | big smile |
| 6–8 s | smug side smirk, cool "yes." | smile |
| 8–10 s | real tears, sobbing "yes!" | mirror glitches |
| end | suspicious side-eye, boy is gone/hidden | — |

**Prompt (image-to-video, 10 s, static camera):**
```
Cozy wooden treehouse room, tall wooden mirror. Penny (pink bird with pink bow) stands in front
of the mirror rehearsing how she will accept a proposal. Pip (brown bird, blue scarf) stands
behind her holding an open ring box, frozen, watching. Pip does not move.
The mirror reflection always matches Penny exactly. Camera does not move.

0-2s: Penny closes her eyes, puckers her beak dreamily, whispers: "Yes..."
2-4s: Penny's eyes go huge, both wings slap her cheeks, she squeals: "YES! Yes, I will!"
4-6s: Penny's eyes fill with tears, lip trembling, emotional voice: "Yes... I will..."
6-8s: Penny gives a smug half-smile with one eyebrow raised, cool voice: "Yes."
8-10s: Penny bursts into happy tears, sobbing: "Yesss!"
Exaggerated cartoon facial expressions, 3D animated film style.
Audio: Penny's voice only, tiny high-pitched cute cartoon voice. No music.
```

---

## 2. Bed: "never go to bed angry 🌷"

**What the example does:** She's ANGRY, not sad. Furrowed brows, glaring side-eye, she turns away.
She grumbles "grrr", "hmph!", shrugs off his paw, and squeezes her eyes shut stubbornly. He keeps
trying. In the end she lets him hug her, but she *still* looks grumpy, which is the funny part.

| Example | Ours (v1) |
|---|---|
| angry eyebrows, glare, turns her back | sad, sleepy |
| "grrr…", "hmph!", annoyed huffs | silent |
| shrugs his hand off, he tries again | she accepts right away |
| hugged but still pouting | happy smile |

**Prompt (image-to-video, 10 s, static camera):**
```
Night, cozy round nest bedroom, starry round window, warm lantern. Penny (pink bird with pink bow)
lies in bed under a knitted blanket, turned AWAY from Pip, angry: furrowed brows, pouting beak,
glaring. Pip (brown bird, blue scarf) sits behind her, guilty and sad-eyed. Camera does not move.

0-2s: Penny glares sideways and grumbles: "Grrr... hmph!"
2-4s: Pip gently taps her shoulder with his wing and whispers: "Penny...?"
      Penny shrugs his wing off with an annoyed huff: "Hmph!"
4-6s: Pip tries again, softly: "I'm sorry..." Penny squeezes her eyes shut stubbornly.
6-8s: Pip hugs her from behind and snuggles his face into her head. Penny still pouts angrily.
8-10s: Penny, still grumpy, mumbles "...fine." and pulls his wing tighter around herself.
Exaggerated cartoon facial expressions, 3D animated film style.
Audio: cute tiny cartoon voices, grumbles, huffs, soft blanket rustle. No music.
```

---

### If Dreamina gives a silent video
- Make sure the model you picked generates audio (Seedance audio models), and generate again.
- Or send me the silent clip plus the voice lines recorded separately (your own voice, a friend's,
  or a TTS like ElevenLabs). I'll pitch them up to a cute voice and sync them to the video with ffmpeg.
