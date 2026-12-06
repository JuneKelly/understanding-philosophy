# Sources

Provenance of every quotation in the written units, how each was verified, and editions worth
reusing. "Verified" means the wording was read from the source text in the session named.

## Practical notes

- **Fetch limits (2026-12-05).** The web-fetch tool caps each verbatim quotation from sites that
  aren't preapproved (Wikisource included) at about 125 characters, so longer passages arrive in
  pieces. Long pages are also cut off. Of Burnet's Heraclitus chapter, only the first ~40k of
  ~102k characters were read verbatim (through §65), the Parmenides chapter to about §94, and the
  Milesian chapter to about §18. Text past those points came back only as model summaries, which
  are not usable for quotation. To quote later sections, fetch again and ask for the specific
  passage.
- When a quotation was joined from two separately returned pieces, it's flagged below as **joined**.
- Fetch agents often get a model summary for the unread part of a long page, and these summaries
  have contradicted the verbatim text (claiming passages were absent when they weren't). Tell
  agents to rely only on verbatim text.
- No PDF tools are installed locally (`pdftotext` and `pdftoppm` are missing). PDFs with custom font
  encodings can't be read. Prefer HTML or plain-text sources.

## Known-good editions

- **John Burnet, *Early Greek Philosophy*, 3rd ed. (1920), public domain, on Wikisource.**
  - Index: https://en.wikisource.org/wiki/Early_Greek_Philosophy
  - Herakleitos: https://en.wikisource.org/wiki/Early_Greek_Philosophy/Herakleitos_of_Ephesos
  - Parmenides: https://en.wikisource.org/wiki/Early_Greek_Philosophy/Parmenides_of_Elea
  - Milesians: https://en.wikisource.org/wiki/Early_Greek_Philosophy/The_Milesian_School
  - The index also lists chapters on the rest of the Presocratics (useful for the atomists in
    unit 4). Burnet numbers Heraclitus's fragments after Bywater, and Parmenides' after Diels.
- **Candidates, not yet located or checked:** Jowett's translations of Plato (public domain) for
  unit 2; W. D. Ross's translations of Aristotle (public domain) for unit 3.

## Unit 01-being-and-becoming

Verified 2026-12-05 (via a web-fetch sub-agent reading the Wikisource text verbatim):

| Block | Text | Source |
|---|---|---|
| c1-q01 | "(2) Water is the material cause of all things." | Burnet ch. 1 §9; §10 "Aristotle gives them as conjectures" (paraphrased in c1-p05) |
| c1-q02 | River, version 1 | Burnet §65 fr. 41, 42 |
| c1-q03 | River, version 2 | Burnet §65 fr. 81 |
| c1-q04 | Exchange for Fire | Burnet §65 fr. 22 |
| c1-q05 | Ever-living Fire | Burnet §65 fr. 20 |
| c1-q06 | "hearken… to my Word" | Burnet §65 fr. 1 |
| c1-q07 | "Though this Word is true evermore…" (truncated with ellipsis) | Burnet §65 fr. 2 |
| c1-q08 | Way up and down | Burnet §65 fr. 69 |
| c1-q09 | Bow and lyre (**joined** at "tensions, / like that") | Burnet §65 fr. 45 |
| c1-q10 | War the father of all | Burnet §65 fr. 44 |
| c1-q11 | Nature loves to hide | Burnet §65 fr. 10 |
| c1-q12, c1-p39 | First way; "that none can learn of at all" | Burnet ch. 4 §85 fr. 4, 5 |
| c1-q13 | "thou canst not know what is not…" (**joined** with "for it is the same thing…") | Burnet §85 fr. 4, 5 |
| c1-q14 | Fragment 8, lines 1–5 (**joined** at "complete, / immovable") | Burnet §85 fr. 8 |
| c1-q15 | Fragment 8, lines 8 and 10, with ellipsis | Burnet §85 fr. 8 |
| c1-p46 | "Nor is it divisible, since it is all alike," and "it is wholly continuous; for what is, is in contact with what is." | Burnet §85 fr. 8, lines 24–26 |

The three **joined** quotations (c1-q09, c1-q13, c1-q14) were re-checked on 2026-12-05. Each is
continuous in Burnet; only footnote markers come between the pieces.

Further references verified on 2026-12-05 (the unit was corrected where they differed):

| Block | Claim | Verified against |
|---|---|---|
| c1-p22, p26, p29, p31, p34 | DK numbers for Heraclitus: B12, B49a, B90, B30, B50, B1, B60, B51, B53, B123. Burnet's fr. 41–42 is DK B12; DK B91 is Plutarch's shorter variant. (The unit first said "B12, B91"; corrected.) | https://en.wikisource.org/wiki/Fragments_of_Heraclitus_(annotated) (labels each Burnet fragment with its DK number) and https://en.wikiquote.org/wiki/Heraclitus |
| c1-p40, p43 | DK numbers for Parmenides: Burnet's (4, 5) = DK B2 and B3; (8) = DK B8 | https://en.wikiquote.org/wiki/Parmenides |
| c1-t01 | Sphere: "like the mass of a rounded sphere", fr. 8 line 43 (Burnet §86 cites "fr. 8, 43"). (The unit first said "well-rounded sphere"; corrected.) | Burnet, Parmenides chapter |
| c1-p23 | *Cratylus*: Socrates on Heraclitus, "that antediluvian philosopher who cannot walk twice in the same stream" (Jowett); *panta chōrei kai ouden menei* attributed to Socrates in the *Cratylus*. | Jowett, https://www.gutenberg.org/cache/epub/1616/pg1616.txt ; https://en.wikipedia.org/wiki/Panta_rhei_(doctrine) |
| c1-p23 | Aristotle, *Metaphysics* IV.5: Cratylus "only moved his finger" and thought one could not step into the same river "even once" (Ross). | https://classics.mit.edu/Aristotle/metaphysics.mb.txt (Book IV, Part 5) |
| c1-p49, c1-l03 | Aristotle, *Physics* VI.9: Zeno's four arguments; Achilles is "the quickest runner can never overtake the slowest" (no tortoise; the unit now says so). Aristotle rejects the arrow because "time is not composed of indivisible moments". | Hardie and Gaye, https://classics.mit.edu/Aristotle/physics.6.vi.html |
| c1-p36 | Nietzsche, *Twilight*, "'Reason' in Philosophy" §2: "But in declaring that Being was an empty illusion, Heraclitus will remain eternally right"; "Even Heraclitus did an injustice to the senses"; the senses "do not lie at all". The translator isn't named on the page. (The unit first said "empty fiction"; corrected.) | https://americanliterature.com/author/friedrich-nietzsche/book/twilight-of-the-idols-and-the-antichrist/twilight-reason-in-philosophy |
| c1-p51 | Bergson, *Creative Evolution* (1907; trans. Mitchell 1911), ch. 4: "the mechanism of our ordinary knowledge is of a cinematographical kind" (p. 306); Zeno's arguments "have no other meaning"; reconstituting change from states "implies the absurd proposition, that movement is made of immobilities" (p. 308). | https://gutenberg.org/files/26163/26163-h/26163-h.htm |
| c1-p51, c1-p54 | *Bergsonism* 1966; *Difference and Repetition* 1968. | https://en.wikipedia.org/wiki/Gilles_Deleuze and https://en.wikipedia.org/wiki/Henri_Bergson (verbatim text) |

**Still not fully verified:**

- *Cratylus*: the exact Stephanus number. The unit says "around 402a–b". Wikipedia's *Cratylus*
  article cites 402b for the adjacent Rhea/Cronus passage, and the Jowett text has no Stephanus
  numbers.
- *Cinema 1*, 1983: from a model summary of Wikipedia's works table, not verbatim text.
- "PLURALISM = MONISM": only a secondary source (a Taylor & Francis chapter, seen in search
  results) attributes the "magic formula … PLURALISM = MONISM" to D&G. Which book it's in is
  unconfirmed. The unit no longer names the book. Four attempts on the primary text failed: the
  Warwick "Rhizome" PDF uses a custom font encoding, the alternative host doesn't resolve, and
  there are no PDF tools locally.

## For later units (verified 2026-12-05)

- **Unit 23 (Bergson):** *Creative Evolution* ch. 3, pp. 241–244 (Mitchell): "It is otherwise with
  the second principle of thermodynamics"; it is "the most metaphysical of the laws of physics"
  (p. 243). The law of the degradation of energy "expresses the fact that all physical changes
  have a tendency to be degraded into heat". He names Clausius's entropy. Ch. 4, pp. 308–313: the
  full discussion of Zeno (the arrow, Achilles), including "all movement is articulated inwardly"
  (p. 311). Same Gutenberg URL as above.
- **Unit 3 (Aristotle):** *Physics* VI.9–10 rejects the arrow because time is not made of moments,
  "just as a line is not composed of points". Same MIT URL as above.

## Cited from memory in page replies (unverified; not in unit text)

Replies to the learner sometimes cite works from memory. These aren't unit quotations, but verify
them before any unit relies on them.

- 2026-12-06, t10: Aristotle, *Metaphysics* I.6. Plato took the flux of sensibles from Cratylus
  and definitions from Socrates, which led to the Forms. Paraphrased; due in unit 2 (see threads.md).
- 2026-12-06, t21: Bergson and Einstein met at the Société française de philosophie in 1922.
  Date from memory; due in unit 23.
- 2026-12-06, t23: Plato on Parmenides as "venerable and awesome", *Theaetetus* 183e. Wording put in
  quotation marks from memory (it matches the Levett/Burnyeat rendering as I recall it); Jowett's
  public-domain wording differs. Fetch Jowett before using it in unit 2.
- 2026-12-06, t25: Plato, *Sophist*, "is not" as "is other than" (around 257b). From memory; due in unit 2.
- 2026-12-06, t31: Russell's "at-at" theory of motion (*Principles of Mathematics*, 1903, around §447) as the
  reply to the Arrow that gives up P3. From memory; verify before units 3 or 23 use it.
