# TowerOfLLM — French

This is an experiment by Marcus Engene to solve his own problem: learning
languages efficiently.

The 1,000 most common French word forms, taught one at a time in frequency
order, each with short example sentences, English translations, grammar notes
and an audio file. Every sentence uses only words you have already met (an
"n+1" course), so you can read and listen from the first page.

- **Books:** the course as four printable PDFs of 250 words each, all with a
  verb appendix: [words 1–250](first%20250%20french%20words.pdf),
  [words 251–500](french%20words%20251-500.pdf),
  [words 501–750](french%20words%20501-750.pdf),
  [words 751–1,000](french%20words%20751-1000.pdf).
- **Audio:** `audio/` — one mp3 per word: the word, then each example
  sentence in French followed by its English translation.
- **Data:** [`json/`](json) — the same content as structured JSON, for apps,
  flashcard decks or your own tools.

This repo holds only the finished course. The tools that build it live in the
hub repo, [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).

## How the course works

- **Each inflected form is its own word.** `suis`, `es` and `est` (all forms
  of *être*, "to be") are separate entries, because that is how you meet them
  in real text.
- **Elided forms count as the full word.** `j'`, `c'`, `n'`, `qu'` are learned
  as `je`, `ce`, `ne`, `que`; `l'` counts toward `le` and `la`.
- **1990 spelling.** Words follow the rectified spelling of 1990
  (*rectifications orthographiques*): `connait`, `boite`, `évènement`,
  `weekend`. Traditional spellings found in the source were counted under the
  rectified form.
- **Frequency order, lightly adjusted.** Words come in the order of how often
  they appear in French text, with small moves (at most 50 places) so that
  useful sentences are possible early: `il` and `est` come first, and by
  entry 8 the course can already say *C'est moi.*
- **Known words only.** A sentence in entry N uses only words 1 to N. The rare
  exceptions are marked in the data (`"ahead": true`).
- **Grammar when it first appears.** When a sentence first uses a new grammar
  point, a short note explains it.

## Files

Every word has a five-digit learning-order number and keeps it everywhere:

```
first 250 french words.pdf    book 1, words 1–250
french words 251-500.pdf      book 2, words 251–500
french words 501-750.pdf      book 3, words 501–750
french words 751-1000.pdf     book 4, words 751–1,000
audio/00001 il.mp3            word 1, audio
json/entries/00001 il.json    word 1, text: meanings, sentences, translations, notes
json/timings/00001 il.json    word 1, when each line of its mp3 starts and ends (for apps)
audio/00002 est.mp3
json/entries/00002 est.json
...
json/words.json               the word list in learning order (with frequency data)
json/grammar.json             the grammar notes, each tied to the entry that introduces it
json/verbs.json               the most common verbs, fully conjugated (the book's appendix)
```

- The number sorts the files into learning order, so `00001` is the first word
  to learn and `01000` the last.
- An mp3 and its JSON always share the same name (`00001 il`).
- Filenames keep accents (`00044 à.mp3`, `00036 où.mp3`) and are UTF-8, NFC.
- The JSON field names are documented in the hub's
  [`docs/format.md`](https://github.com/ehsmeng/TowerOfLLM/blob/main/docs/format.md).

## How it is made

The sentences, translations and notes are written by an LLM (Claude) and
checked by script against the known-words rule. The audio is synthetic speech
(Chatterbox Multilingual TTS); every line is transcribed back with Whisper and
re-recorded until it matches the text. Mistakes can still slip through:
corrections are welcome as issues on the
[hub repo](https://github.com/ehsmeng/TowerOfLLM/issues).

## Suggest a sentence

Have a good example sentence for a word? See [CONTRIBUTING.md](CONTRIBUTING.md)
for how to send it. Readers who sent sentences are listed in
[THANKS.md](THANKS.md).

## Licence and credits

- **Course content** (the PDFs, audio and JSON in this repo) is licensed under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/);
  full text in [LICENSE](LICENSE).
  You may share and adapt it, also commercially, as long as you give credit,
  e.g. "TowerOfLLM French course, https://github.com/ehsmeng/TowerOfLLM-French,
  CC BY 4.0".
- **Word frequencies** are derived from French sentences in the
  [Tatoeba](https://tatoeba.org) collection, licensed under
  [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/). Only word
  counts were used.
  The course sentences were written by an LLM (Claude). Some, especially short
  ones, may coincide with sentences that already exist, in Tatoeba or
  elsewhere.
- **Audio voice:** synthetic speech made with
  [Chatterbox Multilingual](https://github.com/resemble-ai/chatterbox); the
  French voice is based on a clip made with the
  [Piper](https://github.com/rhasspy/piper) voice `fr_FR-siwis-medium`, from the
  [SIWIS French Speech Synthesis Database](https://datashare.ed.ac.uk/handle/10283/2353)
  (Yamagishi, Honnet, Garner and Lazaridis, 2017), licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **The audio is synthetic.** No person recorded this course: the French voice
  was made by imitating a short reference clip, itself made with a synthetic
  voice trained on recordings of a real speaker (credited above), and the
  English lines use Chatterbox's built-in voice. No speaker endorses this
  project or is affiliated with it.
- The tools that generate the course are MIT-licensed, in
  [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).
