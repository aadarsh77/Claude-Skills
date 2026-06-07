---
name: grantha-mss-collation
description: >-
  Read and collate hand-written Sanskrit MANUSCRIPTS — palm-leaf/tāḍapatra
  folio scans in Grantha, Tigalari, Malayanma, Nandināgarī or Śāradā — of the
  same text sūtra-by-sūtra, and record results into a critical-edition project:
  a spreadsheet (xlsx) with one column per manuscript siglum (V1, AD2, G1…) and
  a thesis (docx) with apparatus footnotes. Use WHENEVER the user has two or
  more manuscript-folio PDFs/images and wants to decode them to Devanagari, do
  pāṭhasamīkṣā / पाठसमीक्षा, find पाठभेद/पाठान्तर/variants, crop a hard palm-leaf
  scan high-res to read line by line, fill siglum columns, or add variant
  footnotes to Word. Triggers: "collate these manuscripts", "हस्तलेखों की
  तुलना", "पाठभेद ढूँढो", "ग्रन्थ लिपि पढ़ो", "decode this folio", "सिग्ला कॉलम
  भरो". For HAND-WRITTEN manuscripts (script images) — right even if no script
  is named. NOT for comparing PRINTED editions, translating, describing a
  SINGLE folio, writing a Sanskrit critical note, IAST↔Devanagari, xlsx charts,
  or unrelated Word footnotes.
---

# Grantha Manuscript Collation → xlsx + docx footnotes

This skill captures a repeatable, scholar-in-the-loop workflow for collating
hand-written Sanskrit manuscripts (palm-leaf, usually Grantha script) against a
base edition and recording the result into a working spreadsheet and a thesis
document. It exists because the work recurs sūtra after sūtra, folio after
folio, and the mechanical parts (high-res rendering, spreadsheet entry, docx
footnote surgery) are error-prone to redo by hand each time.

The reading itself is genuinely hard and partly human: palm-leaf Grantha is
rounded, uses *scriptio continua*, has fused conjuncts, and the rare Vedic
mantra words are exactly where both the script and the machine are least
reliable. So the guiding principle is **honest division of labour** — the
machine renders, transcribes the easy stretches, records, and formats; the
scholar confirms the hard glyphs. Never fabricate a reading to fill a gap.

## The four steps

1. **Render** — turn manuscript PDF pages into legible high-resolution image crops.
2. **Read (confirm-loop)** — transcribe akṣara-by-akṣara with the scholar confirming.
3. **Record** — write per-sūtra diplomatic readings into the sigla columns of the xlsx.
4. **Footnote** — add confirmed variants to the docx in the project's existing style.

Do them in order, but expect to loop 1↔2 many times within one sūtra.

---

## Step 0 — Setup (once per machine)

The rendering needs **poppler** (`pdftoppm`) and the file edits need **Python +
openpyxl + lxml**. If missing, install (Windows example):

```
winget install --id oschwartz10612.Poppler --accept-source-agreements --accept-package-agreements --disable-interactivity
winget install --id Python.Python.3.12 --accept-source-agreements --accept-package-agreements --disable-interactivity
python -m pip install openpyxl lxml defusedxml
```

The host process's PATH is often stale right after install, so the bundled
scripts locate `pdftoppm` themselves (PATH + winget Packages dir). See
`references/setup.md` for paths, the **file-lock fallback** trick, and other
environment notes. Read it if anything in setup or saving misbehaves.

Establish and write down the **project facts** before reading: which PDF is
which siglum, where the text starts in each, the xlsx path + which column =
which siglum, the docx path + its footnote style. Keep these in a small project
note so the next session starts fast.

---

## Step 1 — Render legible crops

Use `scripts/render_crop.py`. Palm leaves are very wide and usually **tilted**,
which makes per-line horizontal crops drift off the leaf. Two reliable modes:

- **Region crop** at high DPI for a specific word/phrase once you know roughly where it is:
  ```
  python scripts/render_crop.py PDF --page N --r 600 --x X --y Y --W W --H H --out PREFIX
  ```
- **Vertical strips** (full leaf-height, split across the width) — the robust
  default for a whole line/leaf, because each strip contains the line at every
  point of the tilt:
  ```
  python scripts/render_crop.py PDF --page N --r 600 --strips 5 --y0 TOP --y1 BOTTOM --out PREFIX
  ```

Then **view the PNGs** (Read tool). Start coarse (render the whole page at
~r150 to find the right page and the text block), then zoom. Reading dark
incised leaves and pale inked leaves both work at r600; if a crop comes back
black you are off the leaf — widen the y-window or render the whole leaf first
to measure line positions.

---

## Step 2 — Read with the scholar (the confirm-loop)

This is where honesty matters most. Read `references/reading-method.md` for the
palaeographic details (script ID, pre-posed e/o mātrās, puḷḷi, na/ṇa & sibilant
confusions, conjuncts, sigla for marking uncertainty). The loop:

1. Render the next chunk (a few akṣaras to one line) at r600.
2. Transcribe what you can **see**, marking every doubtful glyph `[?]`.
3. Anchor against the known edition text to *verify* glyphs — never to *generate* them.
4. Present your tentative reading and ask the scholar to confirm/correct.
5. Each confirmed glyph calibrates that scribe's hand; record anchors so later lines get easier.

**Rare Vedic/Ṛgvedic mantra words** (e.g. *gorudhāya, dyukṣa*) are the hardest
and carry the least lexical support — do not assert them; let the scholar read
them and you verify glyph-consistency. The scholar may simply hand you a full
diplomatic transcription per line; if so, your job shifts to Steps 3–4.

Sandhi note: manuscripts write continuously and apply sandhi across sūtra
boundaries (e.g. *pākayajñāḥ + hutā → pākayajñā hutā*, visarga elided). Such a
missing visarga is correct orthography, not a variant — record it as a sandhi
note, not a पाठभेद.

---

## Step 3 — Record readings into the xlsx

The spreadsheet has one row per sūtra (columns for adhyāya/kaṇḍikā/number/text)
plus one column per manuscript siglum. Re-segment the scholar's **line-based**
transcription into **sūtra-based** cells (map each MS line onto the edition's
sūtra rows), then fill with `scripts/fill_sigla.py`:

```
python scripts/fill_sigla.py XLSX --col E --col-name "V1 (Vadodara 06181)" --data data.json
```

`data.json` maps row number → diplomatic reading for that siglum. Preserve the
scholar's editorial notation verbatim (parentheses for corrections, `*` for
visarga-lopa, `[...]` for gaps). The script **backs up** the file and, if it is
open/locked, writes to a `*_FILLED.xlsx` fallback so no work is lost — then you
sync once the user closes it. Add new sigla columns to the right; never
overwrite the edition text column.

Record agreement honestly: if a witness agrees with the edition, that is a
result (no variant), not a footnote.

### Notes column (pāṭhasamīkṣā summary)

Scholars often want a **Notes column** to the right of the sigla columns
holding a one-line critical summary per sūtra — what each witness does relative
to the edition, the nature of each variant, and stemmatic hints. Write it with
the same `fill_sigla.py`, just targeting that column:

```
python scripts/fill_sigla.py XLSX --col G --col-name "Notes (पाठसमीक्षा)" --data notes.json
```

Keep each note short and in the scholar's working language (here Sanskrit/Hindi).
Useful patterns to state plainly:
- **agreement**: "सहमतम्" (or "सन्धिमात्रभेदः" when only sandhi differs);
- **variant**: lemma → each witness's reading + the *nature* of the change
  (विसर्गलोपः, द्वित्वम्, द्राविडः ळ, वृद्धिलोपः, ह्रस्व↔दीर्घ, लेखकप्रमादः …);
- **overlap with an existing siglum** (e.g. G2) when relevant —
  e.g. "षड्लेखा → G2:षड्येखा; V1:षड्रेखा; AD2:षळ्ळैखा (त्रयः भिन्नाः)";
- **stemmatic hint** where two witnesses share an innovation, e.g.
  "उभयोः सरलीकृतद्वित्वानि — निकटपरम्परासूचकम्".

These notes are the bridge between the raw xlsx readings and the docx footnotes:
they let the scholar see, sūtra by sūtra, which variants are footnote-worthy.

---

## Step 4 — Add variant footnotes to the docx

Only **confirmed** variants become footnotes. Match the project's existing
style exactly — typically `reading SIGLUM`, with the siglum's trailing digit as
a superscript (e.g. `पकयज्ञा AD²`). Use `scripts/add_footnotes.py`.

### Footnote policy — append vs. new (important)

A thesis usually already has footnotes from other witnesses (e.g. `G1`, `G2`).
Respect them:

1. **Never remove or rewrite an existing footnote.** Leave G1/G2 as they are.
2. **Same word/lemma as an existing footnote** — whether the new witness agrees
   with that footnote's variant OR differs from it — **append into that same
   footnote**, do not create a parallel one. The result reads e.g.
   `षड्येखा G²; षड्रेखा V¹; षळ्ळैखा AD²`. This keeps all readings of one lemma
   together, which is how an apparatus is meant to work.
3. **A genuinely new variant** at a word with no existing footnote → create a
   **new** footnote.
4. A witness that simply agrees with the printed lemma needs no footnote at all
   (record the agreement in the xlsx instead).

The `notes.json` list therefore mixes two entry shapes:

```json
[
  {"append_to": "20", "text": "; संपन्ना V1, AD2"},
  {"anchor": "नैके काञ्चन", "after": "काञ्चन", "text": "कञ्चन V1"}
]
```

- **append entry** `{append_to, text}` — `append_to` is the existing footnote's
  `w:id`; the text is appended into that footnote (start it with `"; "`).
  Find the id by reading footnotes.xml (each `<w:footnote w:id="N">`) and
  matching the existing reading to the word.
- **new entry** `{anchor, after, text}` — `anchor` is a unique substring of the
  sūtra paragraph; `after` is the substring within one run after which the
  marker is placed; `text` is the footnote (trailing digits of CAPITAL sigla
  auto-superscript: `V1`→V¹, `AD2`→AD²).

If a target word is split across runs (common when the editor highlighted it),
`after` must match the sub-run that ends at the split point — inspect the runs
(`<w:t>` contents) and pick an `after` that actually lives in one run.

The script clones an existing footnote's style, assigns fresh unique ids for
new notes, refreshes a **single** `*_BACKUP.docx` (no sprawl), and on a lock
writes a fixed `*_FOOTNOTES.docx` fallback. Word renumbers footnotes by
document order automatically — pre-existing notes shift down; that is expected.
A pre-existing `w:hint="cs"` validator warning is the author's, not yours.

After writing, ask the scholar to open the docx and confirm placement, sigla,
and readings. It is their thesis — confirm before and verify after.

---

## Honest limits (state these)

- Reading from photographs is harder than the original under raking light — flag uncertainty generously.
- The machine is most reliable as the **render + record + format engine**; the scholar is the eyes for hard glyphs.
- Do not invent variants to populate a spreadsheet or footnote — a marked gap is far more valuable to an editor than a confident error.
