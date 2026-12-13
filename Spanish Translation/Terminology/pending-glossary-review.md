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
