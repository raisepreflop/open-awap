# Open AWAP 3.0 — Draft specification

**Augmented Writing Audit Protocol** · Rais Busom · December 2026 · CC BY 4.0

> **Status: draft 2, open for comment.** It replaces draft 1 entirely.
> [Versión en español](SPEC-3.0.es.md). [`SPEC.md`](SPEC.md) (AWAP 2.0) remains the stable version. Nothing may be
> described as "AWAP 3.0 conformant" until this document leaves draft. Legal passages describe the
> author's reading of public sources and have not been reviewed by counsel ([§18](#18-open-points)).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as in RFC 2119.
Sections marked *informative* set no requirements.

**Contents:** [1 Thesis](#1-thesis-and-principles) · [2 Terms](#2-terms) ·
[3 Evidence](#3-evidence) · [4 Tracing](#4-tracing-authorship) ·
[5 Authorship table](#5-the-authorship-table) · [6 HAS](#6-the-human-authorship-score) ·
[7 Coverage](#7-coverage-and-position) · [8 Report](#8-the-authorship-report) ·
[9 Registration](#9-registration) · [10 Date](#10-independent-proof-of-date) ·
[11 States](#11-states-and-versions) · [12 Uses](#12-using-the-report) ·
[13 Verification](#13-verification) · [14 Privacy](#14-privacy) ·
[15 Attack surface](#15-attack-surface) · [16 Conformance](#16-conformance) ·
[17 Migration](#17-migration-from-20) · [18 Open points](#18-open-points) ·
[19 References](#19-references)

---

## 1. Thesis and principles

**Whoever conceives the work is its author.** The intellectual owner of the bible, meaning the premise, the
characters, the plot and the scenes, is the author of the hybrid work, even when an AI system drafted part
of the prose.

AWAP exists to defend the *augmented writer*: a person who works a book with AI, and not one who
automates it. To do so it needs a policy on what counts as authorship and how much. That policy is the
authorship table of [§5](#5-the-authorship-table). It is AWAP's own standard. Publishers, platforms and
registration offices may use the report, but none of them sets its criteria.

Version 1.0 already stated that authorship is conceiving the work, not typing the words. Version 2.0 added the
discipline of observing instead of assuming. Version 3.0 joins both, and adds the analysis of the traces that
working with AI leaves behind: chats, drafts and versions.

1. **Analysis, not declaration.** The author hands over the traces. AWAP finds who contributed what. The
   author's word alone never earns a point.
2. **Every finding cites its evidence.** A result that cannot point to a dated message or document is not
   a result.
3. **AWAP certifies on what it has,** and says how much that is.
4. **No AI-text detector.** Authorship is read from the process and never guessed from the style of the
   text.
5. **A low score MUST be reachable.** It is what gives a high one its value.
6. **A gap MUST NOT help.** What cannot be traced earns nothing.
7. **The weights are policy,** so they are published, versioned and open to criticism.

## 2. Terms

| Term | Meaning |
|---|---|
| **Author** | The person, or persons, credited with the work |
| **Bible** | Premise and theme, characters and world, plot and outline, scene script, voice and style. It may be one document, several, or be reconstructed from chats |
| **Trace** | Any dated material of the process: chat, draft, note, version |
| **Element** | One unit of the bible: a character, a plot event, a scene, a rule of the world |
| **Facet** | One separate fact about an element, such as "she is a widow" or "the letter is forged" |
| **First appearance** | The earliest point in the traces where a facet can be read |
| **Untraced** | Present in the work, with no first appearance in the traces |
| **Audit** | Analysis of the traces of a book already started or finished |
| **Meter** | Recording of the process from its first day |
| **HAS** | Human Authorship Score, 0–100 ([§6](#6-the-human-authorship-score)) |
| **Coverage** | How much of the process the evidence shows ([§7](#7-coverage-and-position)) |

## 3. Evidence

### 3.1 Two routes

| | Audit | Meter |
|---|---|---|
| `mode` | `audit` | `meter` |
| Starts | With the book begun or finished | On the first day |
| Receives | Exported chats, every version of the manuscript, the bible, notes | The folder and the chat project that the author connects |
| Does | Rebuilds the timeline and looks for first appearances | Records what appears and shows the score as it stands |

Both produce the same report with the same table. They MAY be combined: a book audited today can be
metered from now on (`mode` = `both`).

### 3.2 What the author hands over

An audit SHOULD receive everything available: full exports of the chats with each AI system, all manuscript
files, the bible in every version, notes, outlines, and dated messages with editors or coaches. The
implementation MUST:

1. store the SHA-256 of every file received, before analysing it;
2. ask whether chats or versions are missing, and record the answer;
3. keep the original files unchanged, and work on copies;
4. record it if the author hands over only a selection, and state so in the report.

### 3.3 Strength of evidence

| Grade | Evidence | Can it establish a first appearance? |
|---|---|---|
| **A** | Recorded by a meter as it happened | Yes |
| **B** | Complete export from the platform, with its dates | Yes |
| **C** | Dated versions of a document, consistent with each other or with a chat | Yes |
| **D** | Copied text, screenshots, a single file, undated documents | Only with support from A, B or C |

The report MUST show how many findings rest on each grade.

### 3.4 The meter

1. The author MUST connect it knowingly and choose what it covers: a folder, a chat project, or both.
2. It MUST record the author's messages, the AI's replies, the files that appear or change, and the
   times, in an append-only log in which each entry carries the hash of the previous one.
3. It MUST be possible to see at any time that it is running, and to pause it. A pause is recorded as a gap.
4. **A connector alone is not enough.** By design, a Model Context Protocol server does not see the
   whole conversation [1]. An implementation based on MCP MUST complete the record by watching the folder
   and by importing the chat export, and MUST reconcile the three sources. What the server did not
   receive MUST NOT be presented as recorded.
5. A running score is provisional. It MUST be recalculated from all the evidence when the report is
   issued.

## 4. Tracing authorship

### 4.1 Inventory

The analysis begins with a list of what has to be attributed:

1. **The bible.** Every element of the premise, characters, plot and scenes, split into facets. If there is
   no written bible, or if it leaves out something that is in the work, the elements are taken from the
   work itself. A book always has a premise, characters, a plot and scenes, so these four lists MUST
   NOT be empty.
2. **Voice and style.** The instructions that define how the text should sound, if there are any.
3. **The decisions.** Changes to plot, character, point of view, chronology or ending made after the
   first version of the outline.
4. **The prose.** Every passage of the final text.

### 4.2 The rule of first appearance

For each facet, the implementation looks for its first appearance and applies these rules in order:

| | First appearance | Credited to |
|---|---|---|
| 1 | A message or document written by the author | Author |
| 2 | A proposal by an AI system | AI, even if the author accepts or praises it |
| 3 | A question by the author that already contains the fact | Author |
| 4 | Long text that appears all at once, in a message or a document, with no earlier trace | Untraced, until its drafts or source are found |
| 5 | Nowhere in the traces | Untraced |

When the author transforms a proposal, the facets that change are the author's and those that remain are the
AI's. That is why elements are split into facets: nobody has to judge "how much" a character
changed.

Choosing one of several proposals does not turn it into the author's. The choice is credited under
*Selection and rejection*.

### 4.3 The prose

Each passage of the final text has one source:

| Source | Meaning |
|---|---|
| `author` | It appears first in a version or message by the author |
| `generated` | It comes from text produced by an AI system, whether or not the author revised it |
| `untraced` | It appears in a version with no trace of how it was made |

For each generated passage, the words that survive from the original are measured with a published
method. The proposed one is `lcs-word-1`: both texts are normalised to Unicode NFC and lower case and split into
words, and the surviving words are the length of their longest common subsequence. Words that
coincide by chance count as surviving, so the method leans against the author.

### 4.4 The analyser

An AI system MAY help to split elements, find first appearances and classify messages. In that case:

1. each attribution MUST cite the literal excerpt, its file, its position and its date;
2. excerpts MUST be checked mechanically against the source file, and an attribution whose excerpt is not
   there MUST be rejected;
3. the report MUST name the analyser and its version;
4. the resulting list of attributions MUST be stored and sealed. The score is calculated from
   that list by a deterministic program, never by a model;
5. the author MUST be able to dispute any attribution **with evidence**. The dispute and its outcome are
   recorded.

## 5. The authorship table

Weight set `3.0-draft.2`:

| Block | Variable | Key | What the traces are searched for | Weight |
|---|---|---|---|---|
| **Bible: 55** | Premise and theme | `premise` | Who raises the idea and the meaning of the work | 12 |
| | Characters and world | `characters` | Who creates traits, relations and rules | 12 |
| | Plot and outline | `plot` | Who decides what happens and in what order | 14 |
| | Scene script | `scenes` | Who sets what happens in each scene | 12 |
| | Voice and style | `voice` | Who defines how it should sound | 5 |
| **Direction: 25** | Narrative decisions | `decisions` | Who originates the changes of plot, character, point of view, chronology or ending | 12 |
| | Instructions with content | `instructions` | Specific directions, as opposed to "go on" or "ok" | 5 |
| | Selection and rejection | `selection` | Proposals rejected or sent back | 5 |
| | Continuity | `continuity` | Distinct days of work | 3 |
| **Prose: 20** | Own text | `own_text` | Words that did not come from an AI system | 12 |
| | Rewriting | `rewriting` | How much of the generated text the author changed | 8 |

**Why 55.** With this weight, the bible decides. A person who owns the whole bible reaches 55 even if they do
nothing else. A person with no part in the bible cannot pass 45, however much prose they write. Nobody
reaches the line of 50 without having taken part in conceiving the work, which is the thesis of the
protocol.

**Why direction outweighs prose.** Deciding what the book does, and refusing what it should not do, is closer to
conceiving than to typing.

An implementation MUST publish the table with every report and identify it by `has_version`. It MUST
NOT change the weights within a project without recalculating and saying so. Scores with
different `has_version` are not comparable.

## 6. The Human Authorship Score

### 6.1 Value of each variable

Each variable takes a value from 0 to 1:

| Variable | Value |
|---|---|
| `premise`, `characters`, `plot`, `scenes`, `voice` | Mean, over the elements of the list, of (facets by the author / all facets). Every element weighs the same |
| `decisions` | Decisions originated by the author / all decisions |
| `instructions` | Instructions with content / all instructions to generate or revise |
| `selection` | Proposals rejected or sent back / all proposals decided |
| `continuity` | min(1, distinct days of work / 7) |
| `own_text` | Words with source `author` / all words of the final text |
| `rewriting` | (Generated words − surviving words) / (generated words + untraced words) |

An instruction has content if it carries at least one facet, decision or correction of the work. "Write me a
novel about love" has none; "she must find the letter before the funeral" does.

### 6.2 Calculation

```
         Σ weightᵥ · valueᵥ
HAS =  ────────────────────── · 100        over the variables that apply
             Σ weightᵥ
```

The same formula, restricted to its variables, gives a figure for each block. **The bible figure MUST be
shown next to the HAS**, because it answers the central question: who conceived the work.

### 6.3 Missing data

1. Anything untraced stays in the denominator and earns nothing.
2. If AI took part in any form, `voice` and the four direction variables always apply. If there is no data for
   one, its value is 0.
3. If no AI took part, the variables that make no sense are excluded and the weights of the rest are
   normalised. `rewriting` is excluded when all the prose is traced to the author. The report MUST
   list what was excluded.
4. If nothing can be traced, or only the finished file was handed over, there is **no score**.

Rules 1 and 2 exist so that a visible gap never raises the result. They cannot detect a chat removed without
leaving a gap ([§15](#15-attack-surface)).

### 6.4 Arithmetic

1. Calculations MUST use exact fractions until the final rounding: nearest integer, halves up.
2. 0 and 100 are reserved for exact values. Any other result is limited to 1–99.
3. The HAS MUST be shown as an integer together with its band of 10, as in 2.0.

### 6.5 Input and errors

The input is the count drawn from the list of attributions:

```json
{
  "entry_point": "premise",
  "bible": {
    "premise": [{"author": 10, "ai": 0, "untraced": 0}],
    "characters": [{"author": 10, "ai": 0, "untraced": 0}],
    "plot": [{"author": 10, "ai": 0, "untraced": 0}],
    "scenes": [{"author": 9, "ai": 1, "untraced": 0}],
    "voice": [{"author": 10, "ai": 0, "untraced": 0}]
  },
  "direction": {
    "decisions": {"author": 19, "ai": 1, "untraced": 0},
    "instructions": {"substantive": 40, "empty": 10},
    "selection": {"rejected": 5, "accepted": 5},
    "days": 30
  },
  "prose": {
    "author": 10000, "untraced": 0,
    "generated": [{"words": 90000, "kept": 54000}]
  }
}
```

Invalid input MUST be rejected, not repaired:

| Code | Cause |
|---|---|
| `not_an_object`, `not_a_list` | Wrong structure |
| `unknown_key` | Any other key, including `detector` or a score declared by the author |
| `missing_key` | A block or one of the four compulsory lists is missing |
| `empty_inventory` | A list without elements, or an element without facets |
| `invalid_count` | Negative, fractional or above 2⁵³ − 1, or more surviving words than words |
| `invalid_entry_point` | Value outside the table of §7.1 |

### 6.6 Worked cases

*Informative.* Invented cases. The complete input is in
[`examples/score-vectors-3.0.json`](examples/score-vectors-3.0.json).

| Case | Bible | Direction | Prose | HAS |
|---|---|---|---|---|
| Own bible, AI prose directed and partly rewritten | 98 | 84 | 22 | **79** |
| Own bible, AI prose almost untouched | 94 | 50 | 0 | **64** |
| AI bible, prose written by the person | 19 | 70 | 100 | **43** |
| Own idea, AI bible, AI prose retouched | 31 | 42 | 11 | **30** |
| Fully automated | 2 | 2 | 0 | **2** |

## 7. Coverage and position

### 7.1 Coverage

Coverage says how much of the process the evidence shows. It starts from the earliest stage with
evidence of grade A, B or C:

| `entry_point` | The traces begin when | Anchor |
|---|---|---|
| `premise` | Not one word of the work exists | 100 |
| `bible` | There is a premise or synopsis | 85 |
| `outline` | There is a structure and no prose | 75 |
| `partial_draft` | There is incomplete prose | 50 |
| `manuscript` | There is a complete manuscript | 20 |
| `file` | There is only the finished file | 0 |

```
coverage = anchor · traced share
```

The *traced share* is the mean of two proportions: the facets of the bible that have a first appearance, with
the weights of §5, and the words of the final text whose source is known.

**This is the main change from 2.0.** There, a book that entered as a finished manuscript stayed at 20 forever,
because its origin had not been watched. But someone who works with AI leaves a dated record of the
whole process in their chats. If the traces show the premise being born, the coverage begins at the
premise, even if the audit is made two years later. The report MUST still say whether each part
was metered or audited.

### 7.2 Position

| | HAS 50 or more | HAS below 50 |
|---|---|---|
| **Coverage 50 or more** | **Q1 · Verified authorship** | **Q4 · Documented generation** |
| **Coverage below 50** | **Q2 · Authorship with partial evidence** | **Q3 · Unaccredited** |

Without a score the position is Q3. Coverage and HAS MUST NOT be added or averaged: one says how much
is known, the other what it shows. The lines at 50 do not separate natural categories, so the
report MUST show the figures and not only the quadrant.

## 8. The authorship report

### 8.1 Contents

1. **Conclusion.** The sentence of §8.2, HAS with its band, bible figure, coverage and quadrant.
2. **The bible.** Element by element: who created it, when, and the excerpt that shows it.
3. **Direction.** The narrative decisions that shaped the book, with excerpts, and the proposals
   rejected.
4. **The prose.** Own, generated and rewritten text, by chapter, so that a rewrite concentrated at the beginning
   can be seen.
5. **The table.** Each variable with its value, weight and data.
6. **Evidence.** What was received, its hashes and grades, and the AI systems that took part.
7. **Gaps and warnings.** What is missing, what could not be traced and what looks odd.
8. **What this report does not accredit.** The fixed text of §8.3.

The full report belongs to the author. A **certificate** is its public summary: sections 1, 5 and 8, the
credits, the date proofs and the hash of the report.

### 8.2 Conclusion

| Position | Sentence |
|---|---|
| **Q1** | "Under the AWAP 3.0 table, [name] is the intellectual author of this work. The evidence covers [coverage] out of 100 of the process and shows a human authorship of [HAS]: bible [b], direction [d], prose [p]." |
| **Q2** | "The evidence available shows an authorship by [name] of [HAS] under the AWAP 3.0 table. It covers only [coverage] out of 100 of the process, and nothing is stated about the rest." |
| **Q4** | "The process of this work is documented. Under the AWAP 3.0 table it shows a human authorship of [HAS], below the level at which AWAP recognises intellectual authorship." |
| **Q3** | "The evidence received does not allow AWAP to accredit the authorship of this work." |

The Q1 sentence MUST NOT be used if the bible figure is below 50. In that case the Q4 sentence applies, with the
real figures and without its final clause.

### 8.3 Fixed text

> This report analyses the evidence supplied by the author and applies the AWAP 3.0 authorship table. It
> does not accredit that the evidence is complete, contains no AI-text detector, does not grant copyright and
> does not replace registration with a public office.

### 8.4 Prohibitions

Neither the report nor any related marketing MUST say "human work", "AI-free" or "guaranteed copyright", present the
HAS as a percentage of the text, or omit the coverage where the HAS appears.

## 9. Registration

### 9.1 Two registrations

The bible and the work MAY be registered separately. Registering the bible before writing the prose is
RECOMMENDED: it fixes the date of the conception, which carries most of the weight.

| `type` | Carries |
|---|---|
| `bible` | The bible figure only |
| `work` | The full report, and a link to the bible registration if there is one |

If the bible was sealed after the first generation of prose, both certificates MUST say so. Credits MUST
name persons, with their part. An AI system is listed as a tool, never as an author. The link states a
relation and does not transfer any score.

### 9.2 Record

| Field | Content |
|---|---|
| `spec` | `awap-3.0-draft.2` |
| `id`, `type`, `version`, `previous` | Identity and version chain. `previous` is a `record_hash` or `null` |
| `title` | Private until published |
| `file_hash` | SHA-256 of the **bytes** of the sealed file |
| `mode`, `entry_point` | §3.1 and §7.1 |
| `credits[]`, `tools[]` | Persons with their part; AI systems with their use |
| `evidence[]` | `{hash, kind, grade, from, to}` for each item received |
| `attributions_hash` | Hash of the sealed list of attributions (§4.4) |
| `analyser`, `similarity_method` | Name and version of each |
| `result` | HAS, band, blocks, coverage, quadrant, exclusions, `has_version`. In a bible, only its figure |
| `first_generation` | Date of the first generation of prose, or `null` |
| `link` | `record_hash` of the bible, or `null` |
| `sealed_at` | The issuer's clock. Not a proof of date |
| `nonce` | At least 128 random bits, in hexadecimal |

Dates are RFC 3339 in UTC. Hashes are `sha256:` followed by 64 lower-case hexadecimal digits.

```
record_hash = "sha256:" + hex( SHA-256( JCS( record ) ) )
```

`JCS` is the JSON Canonicalization Scheme of RFC 8785 [2]. State, date proofs and `record_hash` are kept outside
the record, in an envelope, because they appear or change after it is sealed. The `nonce` prevents anyone from confirming a
guess about a private title.

Examples with invented data: [bible](examples/registration-bible-3.0.json) and
[work](examples/registration-work-3.0.json).

## 10. Independent proof of date

### 10.1 Two proofs

The issuer's own clock proves nothing to a third party. Version 3.0 uses two independent proofs over the
same 32 bytes, those of `record_hash`:

| `type` | Mechanism | What it gives | Limits |
|---|---|---|---|
| `eidas-qualified` | RFC 3161 [3] time-stamp token from a qualified provider in the EU trusted list | In the EU, a legal presumption of the accuracy of the date and time and of the integrity of the data (Regulation 910/2014, art. 41.2) [3] | Depends on certificates that expire |
| `opentimestamps` | Merkle path from the hash to a Bitcoin block [4] | Proof that the hash existed when the block was mined; needs no company to survive | Takes hours; precision of a block, not of a second; no legal presumption by itself |

1. A registration MUST have at least one valid external proof before it is called final. It SHOULD have
   both.
2. Only the hash is sent. The file, title and names MUST NOT be sent.
3. The author MUST receive the proof files, not just a statement that they exist.
4. The provider MUST be replaceable without changing the record or its hash.
5. A third-party deposit service MAY be added. It MUST NOT be required.

### 10.2 Envelope entry

```json
{
  "type": "opentimestamps",
  "target": "record_hash",
  "proof_file": "bible-v1.ots",
  "proof_hash": "sha256:…",
  "status": "confirmed",
  "time": "2026-12-29T00:00:00Z",
  "bitcoin_block": 0
}
```

`status` is `pending` or `confirmed`. An OpenTimestamps proof that a calendar server has accepted but that
does not yet reach a block header is `pending`, and MUST NOT be shown as anchored.

### 10.3 Validation

For a **qualified time stamp**, a verifier checks that the message imprint equals `record_hash`; that the token's
signature is valid; and that the provider was qualified for time stamps, in the EU trusted list, at
the time of the token.

For **OpenTimestamps**, a verifier applies the operations of the proof to `record_hash`, and checks
that the result equals the Merkle root of the stated Bitcoin block header, from a node or from at
least two independent sources. The date is the time of that block.

### 10.4 Preservation

A qualified time stamp SHOULD be renewed before its certificate or algorithm loses validity, by stamping the
earlier token together with its validation data. The earlier token MUST be kept.

### 10.5 What a date proves

It proves that the hash, and therefore a record naming that exact file, existed **no later than**
that time. It does not prove when the file was written, who wrote it, or that the record is true.

## 11. States and versions

| State | Meaning |
|---|---|
| `provisional` | Sealed by the issuer; no confirmed external proof |
| `sealed` | A valid qualified time stamp exists |
| `anchored` | A valid proof in a Bitcoin block exists |
| `superseded` | A later version replaces it |
| `withdrawn` | The author or the issuer has withdrawn it, with a public reason category |

A registration may be `sealed` and `anchored` at once. `provisional` ends with the first confirmed
proof. An issued certificate is immutable: a change produces a new version that cites the previous
`record_hash`. Superseded and withdrawn registrations MUST keep their page and proofs, because deleting them
would hide that they existed.

## 12. Using the report

### 12.1 Publishers

*Informative.* This is the main use. The report lets a publisher see who conceived the book, how AI was
used and what has to be disclosed. An implementation SHOULD offer a summary of one page with the
conclusion, the bible in five lines, the use of AI by chapter and the gaps.

### 12.2 Registration offices and the USCO

AWAP and a copyright office answer different questions. AWAP asks who is the author of the work as a
whole. The United States Copyright Office looks at the human expression that can be perceived in the output,
and does not protect ideas as such [6]. **A high HAS supports the author's position but does not bind the
Office**, and an implementation MUST say so when it offers this export.

1. The HAS, the blocks and the quadrant MUST NOT be placed in an application. The Office uses no
   numeric threshold.
2. The report MAY be used to draft, for the author to confirm:

   | Situation of the text | Author Created | Material Excluded |
   |---|---|---|
   | No appreciable AI text remains | Text | *(blank)* |
   | Text by the author, with AI text | Text; *revisions to AI-generated text*, if there are any | *Some text generated by artificial intelligence* |
   | Prose almost wholly generated | Only a creative selection, coordination or arrangement, if it exists | *Text generated by artificial intelligence* |
   | Part of the text cannot be clarified | No automatic text. State truthfully that there is AI-generated material that cannot be fully separated | |

3. "Appreciable" is a judgement under the Office's *de minimis* criterion [5] and MUST NOT be decided from a score.
4. The bible, as a text of the author's own, can be registered separately. That protects its text and not its
   ideas.
5. An implementation MUST NOT file, sign or certify on the author's behalf.

## 13. Verification

**The record** can be checked by anyone, without the issuer:

1. compute SHA-256 over the bytes of the file and compare it with `file_hash`;
2. canonicalise the record, compute its hash and compare it with `record_hash`;
3. validate each date proof (§10).

**The analysis** can be checked by whoever the author allows:

4. compare the hashes of the evidence with `evidence[]`;
5. check that each excerpt is in its file and at its date;
6. recalculate the HAS from the list of attributions with the published table.

A second auditor may disagree with an attribution, but MUST be able to see exactly which one and why. This is
what makes the score open to debate instead of a matter of faith.

## 14. Privacy

An audit needs the author's chats, which may contain far more than a book.

1. Analysis SHOULD run on the author's machine. If anything is sent to a service, the implementation MUST say
   first what is sent, to whom, for how long it is kept and whether it is used to train models, and MUST
   obtain consent.
2. Before the analysis, the author MUST be able to leave out chats that are unrelated to the book. The report
   says that a selection was made, without describing what was left out.
3. Evidence MUST NOT be kept after the report is delivered unless the author asks for it.
4. Personal data of third parties MUST NOT appear in the public certificate.
5. The public page shows, by default, only the hash, date proofs, type, version and state. Title, credits and
   results are published only with the author's permission. If the HAS is published, the bible figure, the
   coverage and `has_version` MUST go with it.
6. Time-stamp providers and public ledgers receive only a hash.

## 15. Attack surface

*Informative.* Forgery cannot be ruled out in any system of this kind. AWAP makes it laborious and says where it
remains possible.

| Attack | Response | Prevented? |
|---|---|---|
| Delete the chats where the AI proposed the plot | If a gap shows, those facets are untraced: they earn nothing and coverage falls. If the author keeps a dated document with those ideas and no gap shows, they will be credited to the author | **Partly** |
| Hand over a fabricated bible as if it were earlier | A loose document is grade D and needs support from chats or versions | Attenuated |
| Edit a chat export | Cross-checked against dates, other chats and versions. A careful edit may pass | **Partly** |
| Ask an AI in another account and retype its idea as one's own | It looks like a message by the author. The author is asked about other accounts | **No** |
| Paste AI text into a document as one's own | Long pasted text without a trace is untraced | Attenuated |
| Retype generated text by hand | With a meter, text that appears without drafts or corrections is flagged | **Partly** |
| Send many empty instructions | Only the proportion with content counts | Yes |
| Reject everything to raise selection | It weighs 5, and proposals are shown | Attenuated |
| Pad the bible with trivial elements of one's own | Every element is listed in the report; there is no automatic defence yet | **No** |
| Choose the auditor that gives the best result | Analyser, table and attributions are published to whoever checks | Partly |

An implementation MUST publish a warning when it finds jumps in the dates, text that appears all at once,
or chats and versions that contradict each other. A warning is not an accusation, and MUST be
worded as a fact.

## 16. Conformance

An implementation will be **AWAP 3.0 conformant** if it:

1. gathers evidence as in §3 and records its hashes and grades before analysing it;
2. attributes by first appearance (§4), with a verified excerpt for each finding;
3. uses the table of §5 and publishes it with its identifier;
4. calculates as in §6 and §7 and passes every case in
   [`score-vectors-3.0.json`](examples/score-vectors-3.0.json);
5. issues the report of §8 with its conclusion, fixed text and gaps;
6. seals the record as in §9, and obtains a confirmed external date proof before calling it final;
7. allows the checks of §13;
8. respects §14, and §12.2 if it offers an export for registration offices.

A meter additionally meets §3.4. An implementation MAY offer only the audit or only the meter, and
MUST say which.

## 17. Migration from 2.0

| 2.0 | 3.0 |
|---|---|
| Two axes, coverage and score, never combined | Kept |
| Quadrants | Kept. Q2 changes its name |
| Published, versioned weights | Kept, with a new table |
| No AI-text detector; a low score must be reachable | Kept |
| HAS and MAS, the same formula with two names | HAS only; the coverage beside it makes the difference clear |
| Text weighs 5 and prior documents 2, out of 18 | The bible weighs 55 out of 100 |
| Documents counted by their existence | Each fact in the bible is attributed |
| A finished manuscript stays at coverage 20 | Dated chats and versions can raise it |
| Without generations there is no score | A traced process without AI can have one |
| Anchoring in the issuer's registry | An external date proof is needed |

**Why the table changes.** In 2.0, someone who writes the prose of a story conceived by an AI could score higher
than the person who conceived a story and directed an AI to write it. In the invented cases of §6.6 the 2.0 weights give
about 70 to the first and about 57 to the second. That contradicts the thesis of the protocol. The
3.0 table gives 43 and 79.

Certificates issued under 2.0 stay valid as 2.0 certificates. They MUST NOT be compared with 3.0 scores. A work
can be audited again under 3.0 if its traces are available.

## 18. Open points

1. **Calibration.** The table has been tested only with invented cases. It needs real books, with their
   chats, before it leaves draft.
2. **Agreement between auditors.** It must be measured whether two independent analyses of the same
   traces reach similar results, and what margin the HAS should carry.
3. **Weight of each element.** All elements weigh the same, so a minor character counts as much as the
   protagonist. A distinction between central and secondary elements may be needed.
4. **Export formats.** Each platform has its own, and they change without notice.
5. **Continuity threshold.** Seven days is the provisional value already used in the reference
   implementation.
6. **Several authors.** How to divide the credits when the bible and the prose belong to different people.
7. **Other genres.** The table was designed for the novel.
8. **Legal review** of §12.2 and of the use of chats that contain third-party data.

## 19. References

1. [Model Context Protocol, *Architecture*](https://modelcontextprotocol.io/specification/2026-07-28/architecture),
   design principles.
2. [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785), *JSON Canonicalization Scheme (JCS)*.
3. [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161), *Time-Stamp Protocol (TSP)*, and [Regulation (EU) No
   910/2014](https://eur-lex.europa.eu/eli/reg/2014/910/oj) (eIDAS), articles 41 and 42, as amended.
4. [OpenTimestamps](https://opentimestamps.org/).
5. U.S. Copyright Office, [*Copyright Registration Guidance: Works Containing Material Generated by
   Artificial
   Intelligence*](https://www.federalregister.gov/documents/2023/03/16/2023-05321/copyright-registration-guidance-works-containing-material-generated-by-artificial-intelligence),
   88 Fed. Reg. 16190 (16 March 2023).
6. U.S. Copyright Office, [*Copyright and Artificial Intelligence, Part 2:
   Copyrightability*](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf)
   (January 2025).

---

© 2026 Rais Busom · CC BY 4.0. Cite as: *Busom, R. — Open AWAP 3.0: Augmented Writing Audit Protocol,
draft 2 (2026).*
