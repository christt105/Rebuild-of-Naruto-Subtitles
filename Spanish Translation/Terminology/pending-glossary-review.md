# Pending glossary review

**Closed on 2026-12-13.** Every code staged here was resolved in the final
glossary pass: all 206 codes are now entries in `naruto_glosario_es_es.yml`
(their `source` ends with `Review code: CODE` so each one can be traced), and
no `.es.srt` contains an inline tag any more. The previous entries, with the
manga and guide searches behind each decision, remain in the git history of
this file.

Inline `{CODE}` tags are no longer allowed: `scripts/check_episode.py --strict`
and the CI fail on any tag in a `.es.srt`, documented or not.

If a later correction raises a new or uncertain term, write the best Spanish
rendering directly in the subtitle (no tag), add a short note here with the
episode, cue and reasoning, and mention it in the PR description so the
glossary can be updated in the same or a follow-up PR.

## S07E01 (The Last), terms to review

New terms from the film, written directly in the subtitle with no tag:

- **Rinne Festival** → «Festival Rinne» (cues 88-97; sign in capitals: FESTIVAL RINNE). Cue 852 says "Rebirth Festival" in English; it is translated as «Festival Rinne» because it is the same winter festival.
- **Celestial Decree / Hamura's Celestial Decree** → «mandato celestial» (cues 58-59), «Mandato Celestial de Hamura» (717, 748, 802, 935, 943, 1232).
- **Byakugan Princess** → «Princesa del Byakugan» (466, 601, 805...).
- **Tensei Eye** (inscription) → «Ojo Tensei» (594, 597); **Tenseigan** stays as is.
- **Shinobi of the Moon / of Earth** → «los shinobi de la Luna / de la Tierra» (719-746, 835).
- **Main family / branch family (Otsutsuki)** → «Familia Principal / Familia Secundaria» (800-803), following the Hyuga entries.
- **Room of Rebirth** → «Sala del Renacimiento» (768). **Otsutsuki Treasure** → «tesoro de los Otsutsuki» (777, 879, 1098).
- **Chakra Diffusion Cannon / Chakra Transportation Cannon / Chakra Cannons** → «Cañón de Difusión de Chakra / Cañón de Transporte de Chakra / Cañones de Chakra».
- **Silver / Golden Wheel Rebirth Explosion** → «Rueda de Plata / Rueda de Oro: Explosión del Renacimiento» (1137, 1185). **Puppet Rebirth** → «Renacimiento de las Marionetas» (1225).
- **Rasen-Rampage** (1184) → «Rasen rangan»: treated as the glossary's Rasenrangan (乱丸 "ran" = rampage). Uncertain; check against the film.
- **Eight Trigrams Twin Lion Surging Shot** (1057) → «Signos hakke: Embestida de los Leones Gemelos». It follows «signos hakke» and the S04E22 «Golpe de los dos leones», but it may be a different technique.
- **Wind Style! Sky Sand Defensive Wall!** (998) → «¡Técnica de viento! ¡Muro Defensivo de Arena del Cielo!». **Crane Wing Formation** (1000) → «Formación en Ala de Grulla». Own translation.
- **Shadow Paralysis Jutsu** (969) → «Técnica de Parálisis de Sombras». In S01E07 the name was a misnomer for the Sombra Imitadora; check whether the film means that technique.
- **Cursed Jutsu** on the eye (1053) → «técnica maldita», lowercase, distinct from the «Sello Maldito».
- With no glossary entry, the subtitle follows earlier episodes: **Sage of Six Paths** → «Rikudó Sennin», **Ten-Tails** → «Jûbi», **Gedo Statue** → «Gedó Mazó», **Super Beast Scroll** → «Representación de Grandes Bestias» (S04E07). Consider adding glossary entries.
- **Lady Hinata** (puppet servants, 761, 880) → «señorita Hinata», following the specific `Lady Hinata (Hinata-sama)` entry. The general `-sama` entry gives "Lady Hinata" → "Hinata" as its example, so the two verified entries conflict.
