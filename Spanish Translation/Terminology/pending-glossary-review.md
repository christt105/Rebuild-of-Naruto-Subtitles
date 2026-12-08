# Pending glossary review

Terms tagged inline with `{CODE}` during episode translation, staged here for
a periodic review pass (not resolved per-episode). Once a term is confirmed
against a reliable source (or fixed as this project's own convention), add it
to `naruto_glosario_es_es.yml` and strip the `{CODE}` tag from every episode
that used it.

Append new entries at the end — do not edit existing ones — so concurrent
episode translations don't conflict on this file.

Entry format (parsed by `scripts/build_site_data.py` to show a tooltip for
the tag in the site's episode viewer):

```
### `{CODE}` - short title
Free-text explanation of the term/decision, as long as needed.
```

---

### `{INOCERDA}` - Ino Pig (apodo que Sakura da a Ino)
Sakura llama a Ino «Ino Pig» (S01E06, cue 591). Se ha traducido como «Ino-cerda», con el mismo esquema que el apodo de Sakura («Pista de Aterrizaje»). Pendiente de contrastar con el doblaje de España. Comprobado 2026-09-24 contra la base OCR del manga/guía: sin coincidencia.

Rechecked against the local archive on 2026-12-08. Manga vol. 16, OCR p. 189, explains the boar wordplay in Ino's name. Searches for the actual nickname and variants such as cerda, cerdita and jabalina gave no verified equivalent for these cues.

### `{PAWENC}` - Paw Encyclopedia (S01E05)
English "Paw Encyclopedia", the book of cat paw prints Sasuke and Itachi compiled. Translated literally as "Enciclopedia de Patas". The official Spain rendering is unknown. Checked 2026-09-24 against the manga/guide OCR database: no hit — likely anime-filler content not covered by the manga.

Rechecked against the local archive on 2026-12-08. Searches for the encyclopedia and cat paw prints gave no match. The nekomata references in official guide vol. 4, OCR p. 351, are about a creature design.

### `{MATATABI}` - silvervine drink (S01E05)
English "silvervine drink" (the plant cats are drawn to, matatabi in Japanese). Kept as "bebida de matatabi" to preserve the cat-plant reference. Alternatives: "actinidia" or a plain "bebida para gatos". Checked 2026-09-24 against the manga/guide OCR database: no hit.

Rechecked against the local archive on 2026-12-08. Manga vol. 39, OCR p. 86, and official guide vol. 4, OCR p. 341, refer to a vial of cat herb extract in a different scene. Searches for matatabi and actinidia gave no match for the drink in this episode.

### `{VENDETTA}` - vendetta (S01E05)
English "vendetta" / "vendetta permit" / "34 vendettas" for the legal revenge-killing arc. Kept as "vendetta" (common in Spain Spanish) with "permiso de vendetta". Alternative: "venganza" / "permiso de venganza". Checked 2026-09-24 against the manga/guide OCR database: no hit (only unrelated "venganza" hits about Sasuke's arc) — this is an anime-filler arc, not in the manga.

Rechecked against the local archive on 2026-12-08. Searches for vendetta and a revenge permit gave no match for the Land of Key's revenge system.

### `{LOCK}` - Lock Village and Land of Key (S01E05)
English "Hidden Lock Village" in the "Land of Key", later shortened to "Lock Village" and "ninja of the Lock". Rendered "Villa Oculta del Cerrojo", "País de la Llave", "Villa del Cerrojo". The official village and country names are unverified (follows the "Villa Oculta de la Hoja" convention). Checked 2026-09-24 against the manga/guide OCR database: no hit — anime-filler location, not in the manga.

Rechecked against the local archive on 2026-12-08. Searches for the village and country under cerrojo, candado and llave gave no match for the anime location.

### `{PACHINKO}` - Pachinko Jutsu (S01E05)
Combination attack named "Pachinko Jutsu" in the English. Rendered "Técnica Pachinko". Unknown whether the Spanish edition transliterates or adapts it. Checked 2026-09-24 against the manga/guide OCR database: one hit (Naruto vol.18 p.59) but it's a footnote about a literal pachinko gambling machine, unrelated to this filler combo attack.

Rechecked against the local archive on 2026-12-08. Manga vol. 18, OCR p. 59, uses pachinko for the gambling machine. No match for Naruto's attack name.

### `{PESCA}` - Shadow Clone Jutsu: Fishing Version
Naruto's joke technique rendered "Técnica de Clones de Sombra: Versión Pesca", introduced by "Técnica especial:" (S01E07, cue 1010). Checked 2026-09-24 against the manga/guide OCR database: no hit — anime-filler joke technique.

Rechecked against the local archive on 2026-12-08. Searches for fishing as a clone technique gave no match for Naruto's joke.

### `{SANGRE}` - Hot-Blooded (young Lee's Academy nickname)
In the Academy-days flashback, Lee is mocked as "Hot-Blooded" / "Hot-Blooded loser" (S01E08, cues 1485-1490). Rendered "Sangre Caliente" / "Perdedor de Sangre Caliente". No source found for an official rendering; pending confirmation. Checked 2026-09-24 against the manga/guide OCR database: no hit — likely anime-only flashback content.

Rechecked against the local archive on 2026-12-08. Official guide vol. 3, OCR p. 21, uses sangre ardiente for a Cloud ninja. No match for the nickname in Lee's flashback.

### `{CHUNIN}` - Chūnin/Jōnin macron inconsistency
The glossary's verified:false entry for "Chūnin"/"Jōnin" keeps the macron, and S01E01/S01E03 used it that way, but S01E09 (Christian-reviewed, 2026-09-22) dropped the macron to "Chunin"/"Jonin" throughout. S01E10 continues directly from S01E09's arc, so it follows S01E09's no-macron spelling for consistency with the immediately preceding episode, diverging from the glossary and from S01E01/S01E03. Only the first occurrence in S01E10 is tagged (cue 102); the word is too frequent to tag every instance. Needs a decision on which spelling is canonical, then a pass to unify S01E01/S01E03 (or S01E09/S01E10) to match. Checked 2026-09-24: Planeta doesn't use "Chunin"/"Jonin" as loanwords at all — it translates the rank as "grado medio" throughout (e.g. Naruto vol.4 pp.140-164). Interesting, but doesn't settle the macron question on its own since the loanword itself isn't used in the source.

Rechecked against the local archive on 2026-12-08. Manga vols. 4 and 11 and official guide vol. 2, OCR p. 80, use grado medio, and manga vol. 10, OCR p. 161, uses ninja superior. The source translates the ranks. The open question concerns spelling within the project's existing Japanese rank vocabulary, so it remains open as a style decision.

### `{REINODIABLO}` - Realm of Devil's Beyond the Horizon
Part of Jiraiya's self-introduction bravado: "The legendary ninja Jiraiya's... Realm of Devil's Beyond the Horizon... will now rage!" (S01E11, cue 713-714). Rendered "el Reino del Diablo Más Allá del Horizonte". The English itself reads as garbled/non-standard grammar (possibly a mangled fansub line); translated as literally as the English allows. Flagging for review rather than just terminology. Checked 2026-09-24 against the manga/guide OCR database: no hit.

Rechecked against the local archive on 2026-12-08. Searches for the realm, horizon and devil wording gave no match for this part of Jiraiya's introduction.

### `{COMBONARUTO}` - Naruto's remaining comedic combo-move names
S01E11, cues 1249, 1295, 1307 and 1316. Only cue 1249 is tagged. The subtitles retain the provisional Placaje de Clones, the First Scroll and the Ninja Handbook names, and Ráfaga de Cuatro Mil Golpes.

Rechecked against the local archive on 2026-12-08. Manga vol. 16, OCR p. 194, and official guide vol. 2, OCR p. 201, confirmed Dos Mil Golpes Encadenados, now used at cue 1312. Gran golpe cuádruple in guide vol. 1, OCR p. 164, is the separate basic Uzumaki Naruto Combo. Clone Body Slam, the scroll and handbook names, and the 4,000-hit extension remain provisional.

### `{TABU}` - Shinobi's Three Taboos (S01E12)
Jiraiya's lesson to Naruto about "the 'Shinobi's Three Taboos'" (alcohol, women, money), cues 772-782 and reprised at cue 820. Rendered "los Tres Tabúes del Shinobi". No source found; appears to be filler-episode invented terminology, not core canon vocabulary. Checked 2026-09-24: "tabú" appears several times in the guide but always as a generic word (Naruto's fox secret, Chōji's weight, etc.), never as "Tres Tabúes del Shinobi" — consistent with this being filler-invented.

Rechecked against the local archive on 2026-12-08. Searches for the three taboos and for the combined alcohol, women and money wording gave no match for this title.

### `{DARKNIN}` - the legendary "Dark Ninja" (S01E12)
Epithet of the thug gang's leader, a former Chunin of the Hidden Stone Village: "the legendary 'Dark Ninja'" (cue 837). Rendered "el legendario 'Ninja de las Tinieblas'". Minor one-off filler character; no source found. Checked 2026-09-24 against the manga/guide OCR database: no hit.

Rechecked against the local archive on 2026-12-08. Searches for Ninja de las Tinieblas and related epithets gave no match for the filler gang leader.

### `{VIGOR}` - Youthful Vigor Herbal Pills (S01E14)
Guy's bitter pills in Lee's flashback, "Youthful Vigor Herbal Pills" (cue 168). Rendered "Píldoras Herbales del Vigor Juvenil". Literal translation of the English; filler flashback content, no official Spain rendering known.

Rechecked against the local archive on 2026-12-08. Searches combining píldora with vigor, hierbas and juventud gave no match for Guy's herbal pills in the flashback.

### `{HOMBREBESTIA}` - Ninja Art: Human Beast Mimicry / Beast Human Mimicry (S01E15)
Kiba and Akamaru's transformation before the new Fang Over Fang (cues 236-237). Rendered "Arte ninja: Imitación Hombre-Bestia" and "Arte ninja: Imitación Bestia-Hombre". The glossary has "Técnica animal" (Beast Mimicry) and "Multiplicación Bestial" (Man Beast Clone), both from Planeta; this variant does not match either exactly, so it was kept literal and flagged.

Rechecked against the local archive on 2026-12-08. Official guide vol. 1, OCR p. 196, names the older Multiplicación Bestial and shows both partners using Técnica animal. Official guide vol. 2, OCR p. 233, covers the later wolf transformation. Neither source distinguishes the two mirrored calls at S01E15 cues 236-237, so both remain provisional.

### `{E17SHISUI}` - Shisui of the Body Flicker (S01E17)
Shisui's epithet "Shisui of the Body Flicker" (cue 257), with "Body Flicker" referring to the high-speed movement jutsu. Rendered "Shisui del Cuerpo Parpadeante", a literal translation. The official Spain rendering of "Body Flicker" is unverified.

Rechecked against the local archive on 2026-12-08. Manga vol. 25, OCR p. 92, describes Shisui's feared speed in the matching scene without an epithet. Official guide vol. 1, OCR p. 198, verifies Técnica instantánea for the generic jutsu, and the Shisui profile in vol. 3, OCR p. 57, gives no corresponding nickname.

### `{MORIRSHINOBI}` - How a Shinobi Should Die (S03E02, cue 130)

Rendered «Cómo debe morir un shinobi». This is the title read from Kakashi's book. Searches for «cómo debe morir un shinobi», «cómo debe morir un ninja» and «muerte de un ninja» in the local Planeta OCR index did not identify this book.

### `{KAKASHIFRIO}` - Cold-Blooded Kakashi (S03E02, cue 217)

Rendered «Kakashi el de Sangre Fría». The local Planeta OCR searches for «Kakashi» with «sangre fría» and «Kakashi el frío» did not verify this epithet.

### `{KAKASHIAMIGOS}` - Friend-Killer Kakashi (S03E02, cue 857)

Rendered «Kakashi, el que mata a sus amigos». Searches for «mataamigos», «mató a su amiga» and «asesino de sus amigos» with «Kakashi» did not establish an official equivalent in the local Planeta OCR index.

### `{DERRUMBEROCAS}` - Rock Collapse (S03E02, cue 1245)

Rendered «Derrumbe de Rocas». The local Planeta OCR index did not identify the Prajñá pair's attack under «derrumbe de rocas», «derrumbamiento de rocas» or «caída de rocas». The guide's «Destrucción de la Gruta» names a similar technique that causes a cave to collapse.
