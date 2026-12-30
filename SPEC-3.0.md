# Open AWAP 3.0 — Draft specification

**Augmented Writing Audit Protocol** · Rais Busom · December 2026 · CC BY 4.0

> **Status: draft 1, open for comment.** [Versión en español](SPEC-3.0.es.md). [`SPEC.md`](SPEC.md) (AWAP 2.0) remains the stable version.
> Nothing may be described as "AWAP 3.0 conformant" until this document leaves draft. Legal
> passages describe the author's reading of public sources and have not been reviewed by counsel
> ([§17](#17-open-points)).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as in RFC 2119.
Sections marked *informative* set no requirements.

**Contents:** [1 Purpose](#1-purpose-and-principles) · [2 Terms](#2-terms) ·
[3 Moments and registrations](#3-three-moments-two-registrations) · [4 Events](#4-events-and-evidence) ·
[5 Origin](#5-origin-of-each-unit) · [6 Scores](#6-the-three-scores) ·
[7 Record](#7-the-registration-record) · [8 Date](#8-independent-proof-of-date) ·
[9 States](#9-states-and-versions) · [10 Certificate](#10-the-certificate) ·
[11 USCO export](#11-copyright-office-export) · [12 Verification](#12-offline-verification) ·
[13 Privacy](#13-privacy) · [14 Attack surface](#14-attack-surface) ·
[15 Conformance](#15-conformance) · [16 Migration](#16-migration-from-20) ·
[17 Open points](#17-open-points) · [18 References](#18-references)

---

## 1. Purpose and principles

AWAP 3.0 documents works written by a person with the help of AI: works that are neither wholly
generated nor untouched by a machine. It records who contributed what, at which stage, and since when
a third party can confirm that the file existed.

Version 2.0 measured one work with one score. That hides a distinction that publishing and film have
always made: conceiving a story, planning it and writing its prose are different contributions, often
by different people. An author may invent every character and scene and let a model draft the prose;
another may write every word of a plot suggested by a model. A single figure cannot tell them apart.

1. **Three contributions, three scores.** Conception, direction and writing are scored apart and are
   never combined.
2. **Two registrations.** The story bible and the work are registered separately and linked.
3. **Observe, do not infer.** What the record did not see is shown as unrecorded, not guessed. No
   AI-text detector takes part in any calculation.
4. **Uncertainty is shown as an interval,** not resolved in anyone's favour.
5. **Declared is not observed.** The author may state anything; the certificate says that the author
   stated it.
6. **The date does not depend on the issuer.** Anyone can check it if the issuer disappears.
7. **The text stays with the author.** Only hashes leave the author's machine by default.

AWAP is evidence of a process. It grants no rights and does not replace registration with a public
office.

## 2. Terms

| Term | Meaning |
|---|---|
| **Moment** | One of three stages of contribution: *conception*, *direction*, *writing* |
| **Bible** | The document holding the conception and direction of a work, including its full outline and scene script |
| **Work** | The final text |
| **Scene script** | The part of the bible with one card per scene |
| **Card** | A structured entry about one character, place, plot line, theme or scene, made of named fields |
| **Unit** | What is counted: a card in conception and direction, a word in writing |
| **Registration** | A sealed record of one version of a bible or a work |
| **Observed** | Recorded while it happened |
| **Reconstructed** | Derived afterwards from kept versions or logs |
| **Received finished** | Brought in complete; its making was not recorded |
| **Unrecorded** | Present, but the record does not show where it came from |
| **Declared** | Stated by the author, without evidence that the record can show |
| **Implementation** | Software that records, scores, seals or issues under this specification |

## 3. Three moments, two registrations

### 3.1 The moments

| Moment | What it covers | Registered in | Unit |
|---|---|---|---|
| `conception` | Characters, world, plot, theme | Bible | Card |
| `direction` | Full outline and scene script, one card per scene | Bible | Card |
| `writing` | The final prose | Work | Word |

The moments are conceptual, not chronological. An author may go back to a character while writing;
the change belongs to `conception` and is recorded there.

### 3.2 The registrations

1. A registration MUST have `type` `bible` or `work`. Each registration MUST have its own identifier,
   file hash, record hash, date proofs and statement of AI use.
2. Credits MUST name persons, including co-authors and writers for hire, with the moments each
   contributed to. An AI system MUST be listed as a tool and MUST NOT be credited as an author.
3. The bible SHOULD be sealed before the prose is written. If it changes afterwards, the new state MUST
   be sealed as a new version and the previous one kept.
4. If the bible was sealed after the first recorded AI generation of prose, the certificates of both
   registrations MUST say so.
5. The work SHOULD be sealed when its text is final.
6. A work MAY be registered without a bible. Its certificate then says that conception and direction
   were not registered.

What is registered is the text of the bible, not the ideas in it.

### 3.3 The link

A work that has a registered bible MUST cite its `record_hash` and declare one relation:

| `relation` | Use when |
|---|---|
| `derives_from` | The work develops characters, scenes or sentences already written in the bible |
| `related_to` | The work shares only ideas or theme with the bible |

The author declares the relation. The implementation MUST show, card by card, what it finds of the
bible in the work, so that the declaration can be checked. That comparison stays private unless
the author publishes it.

**The link does not transfer authorship.** An implementation MUST NOT state or suggest that the work
inherits the bible's scores, its human authorship or its protection. In United States law, copyright in a
derivative work extends only to the material contributed by its author, and does not affect the
pre-existing material (17 U.S.C. § 103(b)) [1]. The Copyright Office looks at the human expression that
can be perceived in the output [7]. A fully human bible shows who conceived the story. It
does not turn generated prose into human prose.

## 4. Events and evidence

### 4.1 The log

The event log of [2.0 §2](SPEC.md) continues to apply: append-only, with intentions recorded before
execution and the method of each decision reported. Version 3.0 adds:

| Event | Recorded when | Minimum payload |
|---|---|---|
| `card.proposed` | A person or an AI system proposes content for a card | card id, field names, proposer, content hash, tool if any, instruction hash if any |
| `card.decided` | The author accepts, edits or discards a proposal | card id, field names, decision, method, resulting content hash |
| `registration.sealed` | A registration is sealed | registration id, version, `record_hash` |
| `proof.received` | A date proof arrives or is upgraded | registration id, proof type, proof hash |

1. An event MUST NOT be edited or removed. A correction is a new event that refers to the old one.
2. A change of plot made while writing MUST update the affected scene card, keeping the previous
   version. Otherwise the scene script stops describing the book.
3. Discarded proposals MUST be counted and shown. They MUST NOT change any score.

### 4.2 Record state

Each moment has one `record_state`:

| Value | Meaning | Score |
|---|---|---|
| `observed` | Recorded as it happened | Yes |
| `reconstructed` | Rebuilt from kept versions, drafts or logs | Yes, labelled as reconstructed |
| `received_finished` | Brought in complete | No |
| `none` | No record | No |

If a moment mixes observed and reconstructed units, its `record_state` MUST be `reconstructed`.

### 4.3 Material that existed before the record

Material written before the record began is excluded from the score and counted in `prior`. The
certificate MUST show which share was observed (`observed_percent`). A score of 90 over 10% of a book is
a statement about that 10%.

When a work enters as `partial_draft`, `manuscript` or `file`, the duties of 2.0 §3.3 still apply: seal the
starting file by its bytes, store the provenance scan whole, and obtain a signed declaration of
origin that the protocol does not verify.

## 5. Origin of each unit

### 5.1 Card fields

Every filled field of a card has one origin:

| `origin` | Use when | Group |
|---|---|---|
| `author` | A person credited in the registration wrote it | H |
| `dictated` | An AI system only put into words what the author's instruction already said, **and** the instruction is kept | H |
| `ai` | An AI system proposed the content, even if the author accepted it | A |
| `unrecorded` | The record does not show where it came from | U |
| `declared` | Only the author's statement supports it | U |

1. Accepting a proposal does not change its origin. Rewriting it does, for the fields rewritten.
2. For `dictated`, the implementation MUST keep the instruction on the author's machine and record its
   SHA-256 as `evidence`. Without it, the field counts in group U.
3. The test for `dictated` is one of content: could the fact in the field be read in the instruction? "Make
   her a widow who distrusts doctors" supports those two traits and nothing else.
4. An empty field is not counted. A card with no filled fields is not counted.

### 5.2 Words

Each word of the observed text belongs to one group:

| Group | Words |
|---|---|
| **H** | Written by a credited person |
| **A** | Generated by an AI system and kept unchanged |
| **R** | In paragraphs that mix generated text and the author's revision |
| **U** | Of unrecorded origin (such as pasted text) or only declared |

Within group R, a fraction **s** of the words is what survives of the generated text. Those words count
as AI, and the rest as the author's.

### 5.3 Measuring what survives

An implementation MUST publish the method used to obtain *s*, with a version identifier, and print the
identifier on the certificate. The proposed baseline is `lcs-word-1`:

1. Normalise the generated paragraph and the final paragraph to Unicode NFC and lower case.
2. Split both into words. A word is a maximal run of letters, marks and digits; an apostrophe or
   hyphen between two of them belongs to the word.
3. Compute the longest common subsequence *L* of the two word sequences.
4. The AI words of the paragraph are |L|. The author's words are the remaining words of the final
   paragraph. So *s* = |L| / words in the final paragraph.

The method leans against the author: common words that coincide by chance count as the AI's. It
does not see paraphrase: a sentence rewritten with other words but the same content counts as
rewritten. Both limits MUST be stated where the method is published.

### 5.4 Clarifying an origin

A unit in group U moves to another group only when evidence supports it, such as an earlier draft, a dated
message or a conversation log. The evidence MUST be referenced by hash. The author's word alone changes
the label to `declared` and leaves the unit in group U.

## 6. The three scores

### 6.1 Formula

Each score answers one question: how much of what was observed in this moment came from the
author?

```
                 H + R · (1 − s)
score = 100 ·  ───────────────────
                   H + A + R
```

With units of unrecorded origin, the score is an interval. The minimum treats them all as AI and the
maximum treats them all as the author's:

```
                 H + R · (1 − s)                      H + R · (1 − s) + U
min   = 100 ·  ───────────────────      max = 100 ·  ─────────────────────
                 H + A + R + U                          H + A + R + U
```

When U = 0, both are the same figure. The AI share is the complement: `[100 − max, 100 − min]`.

### 6.2 Conception and direction

For a card *i* with *hᵢ*, *aᵢ* and *uᵢ* filled fields in groups H, A and U, and *n* counted cards:

```
min = 100 · (1/n) · Σ  hᵢ / (hᵢ + aᵢ + uᵢ)
max = 100 · (1/n) · Σ (hᵢ + uᵢ) / (hᵢ + aᵢ + uᵢ)
```

**Every card weighs the same, however many fields it has.** Otherwise a long card about a minor
character would outweigh a short one about the ending. A partly generated card is its own mixed
case, so *s* is not used here.

### 6.3 Writing

Writing is counted in words over the whole observed text, so long paragraphs weigh more than short
ones. The words of each mixed paragraph are first split into author and AI words (§5.3).

### 6.4 Arithmetic

1. Calculations MUST use exact rational numbers or integers up to the final rounding. Floating-point sums
   give different results on different machines.
2. Results are rounded to the nearest integer, with halves rounded up.
3. **0 and 100 are reserved for exact values.** Any other result is limited to the range 1–99. One generated
   word in a hundred thousand gives 99, not 100.
4. The calculation is identified as `awap3-1`. Any change to it, including rounding, MUST change
   the identifier.

### 6.5 Input and output

| Input, per moment | Type | Notes |
|---|---|---|
| `record_state` | §4.2 | Required |
| `cards[]` | `{fields: [{origin, evidence?}]}` | Conception and direction |
| `paragraphs[]` | `{author, ai, unrecorded, declared}` | Writing. Word counts, each 0 if absent |
| `prior` | integer | Units that existed before the record |
| `discarded` | integer | Proposals discarded |
| `declared_figure` | `{figure, reason?}` | The author's own figure, 0–100 |

| Output, per moment | Notes |
|---|---|
| `status` | `scored`, `declared` or `unscored` |
| `label` | `observed`, `reconstructed`, `declared` or `no_evidence` |
| `score` | `{min, max}` or `null` |
| `ai` | `{min, max}` or `null` |
| `declared_figure` | As entered, never merged with `score` |
| `units` | Counts behind the score (§6.7). Not included in the score vectors |
| `observed_percent`, `discarded`, `method` | Always shown |

Algorithm for one moment:

```
validate(input)                                  # §6.6
if record_state in {received_finished, none}:
    score = null
elif there are no counted units:
    score = null
else:
    (min, max) = exact fractions of §6.2 or §6.3
    score = {round(min), round(max)}             # §6.4

status = scored    if score
         declared  if not score and declared_figure
         unscored  otherwise
```

### 6.6 Errors

Invalid input MUST be rejected, not repaired. In particular, an unknown key is an error. This is what keeps a
detector result or a global score from entering the calculation by the back door.

| Code | Cause |
|---|---|
| `not_an_object`, `not_a_list` | Wrong structure |
| `unknown_key` | Any key not listed in §6.5, including `detector` or `global` |
| `invalid_record_state`, `invalid_origin` | Value outside its table |
| `invalid_evidence` | Not `sha256:` followed by 64 lower-case hexadecimal digits |
| `invalid_count` | Negative, fractional, non-numeric or above 2⁵³ − 1 |
| `units_without_record` | Cards or paragraphs in a moment that was not recorded |
| `invalid_figure`, `invalid_reason` | Declared figure outside 0–100, or a reason that is not text |
| `missing_reason` | Declared figure next to a calculated score, without a reason |

### 6.7 Presentation

1. The units behind each score MUST be shown next to it: how many cards or words, and how many in each
   group.
2. An interval MUST be shown as an interval, never as its midpoint.
3. The author MAY add a different figure with a reason. Both MUST be shown, each with its label.
4. **There is no overall score.** An implementation MUST NOT compute, print or imply one, whether as a
   sum, an average, a rank, a badge or a colour.
5. The result of an AI-text detector MUST NOT appear on a certificate or alter a score.
6. A score MUST NOT be described as a percentage of humanity or as a threshold for copyright.

### 6.8 Worked examples

*Informative.* Machine-readable cases are in
[`examples/score-vectors-3.0.json`](examples/score-vectors-3.0.json).

| Case | Calculation | Result |
|---|---|---|
| 60,000 author words, 25,000 AI, 15,000 mixed with *s* = 0.4 | (60,000 + 15,000 × 0.6) / 100,000 | Writing 69, AI 31 |
| 90,000 author words and 10,000 pasted, origin unknown | 90,000 / 100,000 to 100,000 / 100,000 | Writing 90–100 |
| Prose wholly generated; every bible card by the author | Scored apart | Writing 0, Conception 100 |
| One scene card with 5 fields by the author and 3 by AI | 5 / 8 = 62.5 | Direction 63 |
| Bible brought in finished; the author states 95 | No calculation | No score. Declared: 95 |
| 99,999 author words and 1 AI word | 99.999, limited to 99 | Writing 99 |

## 7. The registration record

### 7.1 Fields

| Field | Type | Req. | Content |
|---|---|---|---|
| `spec` | string | ✓ | `awap-3.0-draft.1` |
| `id` | string | ✓ | Stable identifier of the registration |
| `type` | string | ✓ | `bible` or `work` |
| `version` | integer | ✓ | From 1, increasing |
| `previous` | hash or null | ✓ | `record_hash` of the version replaced |
| `title` | string | ✓ | Private until published (§13) |
| `file_hash` | hash | ✓ | SHA-256 of the **bytes** of the sealed file |
| `record_started` | date-time | ✓ | When the record began |
| `entry_point` | string | ✓ | As in 2.0 §3.1, without its coverage number |
| `sealed_at` | date-time | ✓ | Issuer's clock. Not a proof of date |
| `credits[]` | object | ✓ | `{name, moments[], role}`; persons only |
| `tools[]` | object | ✓ | AI systems used: `{name, moments[], use}`; empty if none |
| `scores` | object | ✓ | Output of §6.5 for the moments of this type |
| `similarity_method` | string or null | ✓ | §5.3; `null` in a bible |
| `first_generation` | date-time or null | ✓ | First recorded AI generation of prose |
| `link` | object or null | ✓ | `{relation, record_hash}`; `null` in a bible |
| `log_hash` | hash | ✓ | Head of the event log when sealed |
| `nonce` | string | ✓ | At least 128 random bits, in hexadecimal |

Dates are RFC 3339 in UTC. Hashes are `sha256:` followed by 64 lower-case hexadecimal digits. A `bible`
carries `conception` and `direction`; a `work` carries `writing`.

### 7.2 Record hash

```
record_hash = "sha256:" + hex( SHA-256( JCS( record ) ) )
```

`JCS` is the JSON Canonicalization Scheme of RFC 8785 [2], encoded in UTF-8. It fixes the order of keys and
the form of numbers and strings, so that any language obtains the same bytes. The 2.0 credential
relied on the key order of one JavaScript function.

The hash covers every field of §7.1. The state, the date proofs and the record hash itself are kept
**outside** the record, in an envelope, because they appear or change after it is sealed:

```json
{ "record": { }, "record_hash": "sha256:…", "state": [ ], "date_proofs": [ ] }
```

The `nonce` prevents anyone from confirming a guess about a private title or credit by recomputing
the hash.

Complete examples with invented data: [bible](examples/registration-bible-3.0.json) and
[work](examples/registration-work-3.0.json).

## 8. Independent proof of date

### 8.1 Two proofs

The issuer's own clock proves nothing to a third party. Version 3.0 uses two independent proofs over the
same 32 bytes, those of `record_hash`:

| `type` | Mechanism | What it gives | Limits |
|---|---|---|---|
| `eidas-qualified` | RFC 3161 [3] time-stamp token from a qualified provider in the EU trusted list | In the EU, a legal presumption of the accuracy of the date and time and of the integrity of the data (Regulation 910/2014, art. 41.2) [4] | Depends on certificates that expire |
| `opentimestamps` | Merkle path from the hash to a Bitcoin block [5] | Proof that the hash existed when the block was mined; needs no company to survive | Takes hours; precision of a block, not of a second; no legal presumption by itself |

1. A registration MUST have at least one valid external proof before it is called final. It SHOULD have
   both.
2. Only the hash is sent. The file, title and names MUST NOT be sent.
3. The author MUST receive the proof files, not just a statement that they exist.
4. The provider MUST be replaceable without changing the record or its hash.
5. A third-party deposit service MAY be added. It MUST NOT be required.

### 8.2 Envelope entry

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

### 8.3 Validation

For a **qualified time stamp**, a verifier checks that the message imprint equals `record_hash`; that the token's
signature is valid; and that the provider was qualified for time stamps, in the EU trusted list, at
the time of the token.

For **OpenTimestamps**, a verifier applies the operations of the proof to `record_hash`, and checks
that the result equals the Merkle root of the stated Bitcoin block header, from a node or from at
least two independent sources. The date is the time of that block.

### 8.4 Preservation

A qualified time stamp SHOULD be renewed before its certificate or algorithm loses validity, by stamping the
earlier token together with its validation data. The earlier token MUST be kept.

### 8.5 What a date proves

It proves that the hash, and therefore a record naming that exact file, existed **no later than**
that time. It does not prove when the file was written, who wrote it, or that the record is true.

## 9. States and versions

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

## 10. The certificate

A certificate covers one registration and has these sections, in this order:

1. **Identification.** Title, type, version, hashes, state.
2. **Credits and tools.** Persons, with the moments of each, and AI systems with their use.
3. **Record.** Start date, entry point, what was observed, reconstructed or received finished.
4. **Scores.** Conception and direction, or writing, each with units, interval, label and method.
5. **Author's declarations.** Figures, reasons and origin statements, labelled *Declared*.
6. **Link.** The bible or work cited, the relation, and the notice of §3.2(4) when it applies.
7. **Date proofs.** Type, status, time, and where the proof files are.
8. **What this certificate does not accredit.** The fixed text below.

Section 8 MUST carry this text, or its official translation in a certificate in another language:

> This certificate accredits what was registered, what the author declared, and on what date the file
> existed. It does not accredit that the declarations are true, does not grant copyright, and does not
> replace registration with a public office.

A section without data MUST stay in place and say so. While the state is `provisional`, section 7 MUST say
that no external proof of the date exists yet, and the fixed text MUST be preceded by: *The date is
the issuer's own and has not been confirmed by a third party.*

The prohibitions of 2.0 §7.5 still apply. In particular, a certificate and any related marketing MUST NOT
say "human work", "AI-free" or "guaranteed copyright".

## 11. Copyright Office export

An implementation MAY prepare text to help the author complete an application to the United States
Copyright Office (USCO). The applicant files it and answers for it.

### 11.1 Rules

1. **No score in the application.** The Office does not use a numeric threshold. Scores MUST NOT appear
   in the proposed text for any field.
2. An implementation MUST NOT file, sign or certify on the author's behalf.
3. It proposes a case with its reasons. The author confirms or changes it before any text is
   produced.
4. Every fact shown to the author MUST carry one label: *Observed*, *Reconstructed*, *Declared* or
   *No evidence*. Material labelled *No evidence* MUST NOT be presented as human-authored.
5. The bible and the work need separate decisions, and separate applications if both are filed.

### 11.2 Choosing the case

The questions are asked in this order. The first one that decides ends the process.

| | Question | Answer | Case |
|---|---|---|---|
| a | Does an appreciable amount of AI-generated text remain? | No | **E1.** No appreciable AI text |
| b | Are there parts whose origin the author cannot clarify? | Yes | **E2.** The author cannot separate them |
| c | Is there text by the author, or appreciable changes to the generated text? | Yes | **E3.** Author's text with AI text, revised or not |
| | | No | **E4.** Prose almost wholly generated |

"Appreciable" follows the Office's *de minimis* criterion [6]. It is a judgement and not a percentage, so an
implementation MUST NOT decide it from a score.

### 11.3 Proposed text

*Informative.* Field names vary between forms.

| Case | Author Created | Material Excluded | New Material Included |
|---|---|---|---|
| **E1** | Text | *(blank)* | *(blank)* |
| **E2** | No automatic text. State truthfully that the work contains AI-generated material that the author cannot fully separate, and expect the Office to write | | |
| **E3** | Text; *revisions to AI-generated text*, if there are any | *Some text generated by artificial intelligence* | Same as *Author Created* |
| **E4** | Only a creative selection, coordination or arrangement, if it exists | *Text generated by artificial intelligence* | Same as *Author Created* |

If the bible was registered with the Office first and an appreciable part of it reappears in the work,
the application for the work also excludes the previously registered material and cites its
number. This follows from the Office's rules on limiting a claim. Its use for a bible and its
novel is this specification's reading and awaits legal review.

### 11.4 Supporting statement

The export SHOULD include a statement of one page, for the author to keep and to send only if the
Office asks. It covers, moment by moment: what the author did, what the AI system did, what was kept, and
which evidence exists with its label and date. It MUST NOT include prompts or unpublished text
unless the author adds them.

## 12. Offline verification

A verifier needs the envelope, the sealed file and the proof files. No account and no contact with the
issuer are required.

1. Compute SHA-256 over the bytes of the file and compare it with `record.file_hash`.
2. Canonicalise `record` (§7.2), compute SHA-256 and compare it with `record_hash`.
3. Validate each date proof against `record_hash` (§8.3).
4. If there is a `link`, repeat step 2 with the envelope of the linked bible and compare the hashes.
5. If there is a `previous`, repeat step 2 with that version.
6. If the unit counts are supplied, recompute the scores with the stated method.

| Outcome | Meaning |
|---|---|
| Steps 1–3 pass | This exact file and record existed by the proven date |
| Step 1 fails | It is another file, or another version of it. Not proof of fraud |
| Step 2 fails | The record was altered after it was sealed |
| Step 3 has no confirmed proof | The registration is provisional |

Checking an OpenTimestamps proof requires Bitcoin block headers, and checking a qualified time stamp requires
the trusted list. Both can be obtained without the issuer and stored for later use.

## 13. Privacy

1. The manuscript, bible, cards, instructions and event log MUST stay on the author's machine unless the
   author exports them.
2. A public page shows, by default, only the record hash, date proofs, type, version and state.
3. Title, credits and each score are published only with the author's permission, given field by field.
4. If one score of a registration is published, its interval, units and label MUST be published with it.
5. An author MAY keep the title reserved until publication without affecting the date.
6. Time-stamp providers and public ledgers receive only a hash. A hash in Bitcoin cannot be removed, so
   it MUST NOT be computed directly from personal data; the `nonce` of §7.1 serves this purpose.

## 14. Attack surface

*Informative.* A system that does not publish its limits cannot be audited.

| Attack | Response | Prevented? |
|---|---|---|
| Paste generated text as one's own | Pasted text is unrecorded and widens the interval; the minimum does not rise | Visible, not prevented |
| Retype generated text by hand | Indistinguishable from writing. Timing patterns are not used as proof | **No** |
| Generate the bible elsewhere and bring it in | `received_finished`: no score, only a declaration | Yes, as to the score |
| Seal the bible after generating the novel | Notice on both certificates, from the recorded events | If the generation was recorded |
| Label AI content as `dictated` | Requires the hash of the kept instruction, which can be asked for in a dispute | Attenuated |
| Split or pad cards to raise an average | Card counts are shown; every card weighs the same, so padding remains possible | **Partly** |
| Shuffle synonyms to lower *s* | `lcs-word-1` counts them as changes. The limit is published | **No** |
| Show only the best score | §13(4) requires its interval, units and label | Partly |
| Backdate a registration | External proofs bound the date | Yes, from the proof onwards |
| Rewrite the local log before sealing | Detected only against copies or hashes made earlier; sealing early versions narrows the window | Partly |
| Issuer disappears or misbehaves | Proofs verify without the issuer | Yes, as to date and integrity |

## 15. Conformance

An implementation will be **AWAP 3.0 conformant** if it:

1. meets AWAP 2.0 except where this document replaces it ([§16](#16-migration-from-20));
2. registers bible and work separately, and links them as in §3.3;
3. records the events of §4 append-only and shows discarded proposals;
4. assigns origins as in §5 and publishes its similarity method;
5. calculates the three scores as in §6, passes every case in
   [`score-vectors-3.0.json`](examples/score-vectors-3.0.json), and produces no overall figure;
6. seals records as in §7 and obtains at least one confirmed external proof before calling a
   registration final;
7. gives the author the proof files and supports the verification of §12;
8. issues the sections of §10 with the fixed text;
9. follows §11 if it offers a Copyright Office export;
10. follows §13.

Behaviour to be tested beyond the score vectors:

| Test | Expected |
|---|---|
| A bible sealed after the first AI generation of prose | Notice on both certificates |
| One byte of the sealed file changed | Verification fails at step 1 |
| One field of the record changed | Verification fails at step 2 |
| The issuer's servers are offline | Date and integrity still verify |
| Only a pending OpenTimestamps proof | State stays `provisional` |
| A new version is sealed | The previous one becomes `superseded` and still verifies |

## 16. Migration from 2.0

| 2.0 | 3.0 |
|---|---|
| Event log, sealing, version chain, origin declaration, offline verification | Kept |
| Ban on a single percentage of humanity | Kept |
| One registration per work | Bible and work, linked |
| HAS and MAS | Replaced by three scores |
| Coverage figure (0–100) | Replaced by the start date and entry point |
| Quadrants Q1–Q4 | Removed |
| Bands of 10 | Replaced by intervals that come from the data |
| `JSON.stringify` as canonical form | RFC 8785 |
| Anchoring in the issuer's public registry | No longer sufficient; an external proof is needed |
| Fixed text of section 7 | Replaced by the text of §10 |

**Why the scores change.** HAS weighed seven signals with weights set by policy, and mixed planning with
prose. With wholly generated prose, the other signals could still reach 10 of the 18 points, a score of
56. In 3.0 each score measures one thing, with
no weights to argue about.

Certificates issued under 2.0 stay valid as 2.0 certificates. They MUST NOT be recalculated,
relabelled or compared with 3.0 scores.

## 17. Open points

Comments are welcome in the repository's issues.

1. **Legal review.** The relation between a registered bible and its novel, and the texts of §11, need
   review by United States copyright counsel. Other jurisdictions have not been studied.
2. **Similarity method.** `lcs-word-1` is a proposal. It needs testing on real revisions and in languages
   that do not separate words with spaces.
3. **Card fields.** There is no standard list of fields per card yet. Until there is, scores
   from different implementations are not comparable in conception and direction.
4. **Credential format.** The JSON-LD credential of 2.0 §8.4 has to be adapted to the envelope of §7.2.
5. **Official translations** of the fixed text, starting with Spanish.
6. **Other genres.** The model was designed for the novel. Non-fiction has no scene script and
   needs its own definition of `direction`.

## 18. References

1. [17 U.S.C. § 103](https://www.law.cornell.edu/uscode/text/17/103), *Subject matter of copyright:
   Compilations and derivative works*.
2. [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785), *JSON Canonicalization Scheme (JCS)*.
3. [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161), *Internet X.509 Public Key Infrastructure Time-Stamp
   Protocol (TSP)*.
4. [Regulation (EU) No 910/2014](https://eur-lex.europa.eu/eli/reg/2014/910/oj) (eIDAS), articles 41 and 42,
   as amended.
5. [OpenTimestamps](https://opentimestamps.org/).
6. U.S. Copyright Office, [*Copyright Registration Guidance: Works Containing Material Generated by
   Artificial
   Intelligence*](https://www.federalregister.gov/documents/2023/03/16/2023-05321/copyright-registration-guidance-works-containing-material-generated-by-artificial-intelligence),
   88 Fed. Reg. 16190 (16 March 2023).
7. U.S. Copyright Office, [*Copyright and Artificial Intelligence, Part 2:
   Copyrightability*](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf)
   (January 2025).

---

© 2026 Rais Busom · CC BY 4.0. Cite as: *Busom, R. — Open AWAP 3.0: Augmented Writing Audit Protocol,
draft 1 (2026).*
