# Annex — From an AWAP 2.0 certificate to a USCO application or a KDP disclosure

**Informative. Not part of the conformance requirements of [`SPEC.md`](../SPEC.md) §11.** Rais Busom ·
CC BY 4.0 · Official sources last checked on 28 December 2026 ([§8](#8-sources-and-what-was-not-verified)).

> This annex is not legal advice. Fields, fees and policies change: check both portals on the day
> you file.

---

## 1. Three different questions

| Who asks | What it asks | What answers it |
|---|---|---|
| AWAP | What was observed of the process, and from when? | The certificate |
| U.S. Copyright Office (USCO) | Which expression is human, and which material must be excluded? | The applicant |
| Amazon KDP | Did an AI tool create any of the text, images or translations? | The publisher |

Neither USCO's guidance nor KDP's policy asks for a score, a band or a quadrant. **Coverage, HAS, MAS
and the quadrant must not be used as the answer to either form.** The certificate is the author's
evidence for filling them in accurately; it does not fill them in.

Two consequences run through everything below:

- **What AWAP did not observe, the author still has to answer.** `[NOT RECORDED]` is a complete
  answer in a certificate. It is not one in an application or a disclosure.
- **An answer about unobserved text is the author's, never AWAP's.** SPEC §7.5 forbids any claim about
  origin on the Transformation track in the certificate *or in derived material*. The author may
  tell USCO or KDP what they know about V0, in their own name and without citing AWAP for it.

## 2. What each section of the certificate is good for

| Certificate section (SPEC §7.1) | USCO | KDP | Disclosure |
|---|---|---|---|
| 1. Identification | Title and author; must match the deposit | Title, author or pen name | Public |
| 2. Origin | Origin track: dates of the author's own documents. Transformation track: nothing about V0 | Same limit | Summary only |
| 3. Recorded process | Private backing if an examiner writes | Private backing if KDP asks | Private |
| 4. Position | Not used | Not used | Author's choice |
| 5. Transformation (depth is optional in 2.0, §11) | Helps describe the human revisions | Helps judge how extensive the editing was | Private |
| 6. Declared and recorded AI use | Main source for *Material Excluded* | Main source for the AI answer | Summary only |
| 7. What it does not accredit | Limits what may be attributed to AWAP | Same | Always shown with the certificate |
| 8. Hash chain and signature | `cert_hash` may be cited **once anchored** (§8.3) | Same | Hash only |

The public identifier of a certificate is its `cert_hash` (§8.5). While `awap:provisional` is `true`
nobody outside can check it, so do not cite it to a third party.

## 3. Deciding by facts, not by quadrant

The quadrant is the wrong switch for a filing:

- **Q4 does not mean "mostly generated".** §7.4.1: a low score can sit on a text that is almost
  entirely the author's. Only `pure_human_text`, known and below 0.5, supports that statement.
- **Q1 and Q2 do not mean "no AI text".** A heavily rewritten AI draft can score high and still
  contain AI-generated text for both USCO and KDP.
- **Q3 covers more than `file`.** With no generation events there is no score and the position is Q3
  *whatever the coverage* (§4.4.2), including a work entered at `premise`.
- **`partial_draft` can land in Q1** (§7.4.2) and is still on the Transformation track.

Use these two facts instead.

**Fact A — `ai_text_window`: AI text kept during the observed window**

| Value | When |
|---|---|
| `recorded` | `pure_human_text` is known and below 1 |
| `none_recorded` | `pure_human_text` is known and exactly 1, from word counts and not from a rounded figure |
| `unknown` | The component was excluded, the final manuscript was not provided, or there are no generation events |

`none_recorded` means what it says. Text generated elsewhere and pasted in is not prevented by the
protocol (SPEC §10), so the author must still confirm it.

**Fact B — `ai_text_base`: AI text in what existed before entry**

| Value | When |
|---|---|
| `not_applicable` | Origin track: no prose existed at entry |
| `not_observed` | Transformation track, **always** |

On the Transformation track `pure_human_text` says nothing about V0. It counts words not produced by
a *recorded* generation, so an unobserved base passes through it untouched.

## 4. USCO

### 4.1 The rules that decide the form

1. Use the **Standard Application** [1]. Do not list an AI tool or its vendor as an author [1].
2. AI-generated content that is **more than *de minimis*** must be excluded [1]. The Office's test: would
   that material be copyrightable if a human had written it? There is no word count or
   percentage [2].
3. Brainstorming that leaves no AI text in the book needs no disclosure; neither does AI
   spell-checking, grammar or formatting [2].
4. **Revisions the author makes to AI text can be claimed as revisions**, while the AI text itself
   is excluded [2]. The changes must be original enough on their own [3].
5. Prompts alone do not make the user the author of the output [3].
6. A brief, general statement is enough. The Office says it will never require a detailed
   spreadsheet of AI use [2].
7. If *Material Excluded* is completed, *New Material Included* must be too, and vice versa [2]. What
   goes in *New Material Included* should be repeated in *Author Created* [4].
8. A complete copy of the work is deposited, AI passages included [2].

### 4.2 An unobserved draft is not, by itself, excluded material

This is the easiest mistake to make when translating a Transformation certificate. USCO's categories of
unclaimable material are: previously published, previously registered, public domain, owned by someone
else [4], and AI-generated [2]. "Not observed by AWAP" is not one of them.

The Compendium gives the exact case: an author's own first draft, never published or registered, is
**not** unclaimable material and needs no limitation of claim [4]. So:

- Excluding a V0 that the author wrote gives up a claim to their own text for no reason.
- Excluding a V0 that contains AI text as "unverified" hides the one fact USCO requires.

### 4.3 What to write

Checkbox names vary slightly between forms; the quoted text goes in the *Other* spaces. Claim
"selection and arrangement" only if it really was creative.

| Case | Author Created | Material Excluded | New Material Included |
|---|---|---|---|
| **U1.** No AI text in the final work | ☑ Text | *(blank)* | *(blank)* |
| **U2.** Human text plus some AI text, left as generated | ☑ Text | `some text generated by artificial intelligence` | ☑ Text |
| **U3.** As U2, and the author also revised AI text | ☑ Text · `revisions and modifications to AI-generated text` | `some text generated by artificial intelligence` | ☑ Text · `revisions and modifications to AI-generated text` |
| **U4.** Prose essentially AI-generated; the human contribution is creative arrangement | `selection, coordination, and arrangement of [human content] created by the author and [AI content] generated by artificial intelligence` | `text generated by artificial intelligence` | Same as *Author Created* |
| **U5.** Prose AI-generated from prompts alone | No human-authored text to claim | — | — |

**Which case applies**

| `ai_text_window` | `ai_text_base` | Case |
|---|---|---|
| `none_recorded` | `not_applicable` | U1, once the author confirms nothing was generated outside the record |
| `recorded` | `not_applicable` | U1 if what survives is *de minimis*; otherwise U2–U5 |
| `unknown` | `not_applicable` | The author answers from their own knowledge |
| any | `not_observed` | Answer the questions about V0 first |

**Questions about V0** (Transformation track; the author answers, AWAP does not)

| What the author knows about V0 | Effect |
|---|---|
| Wrote it; never published or registered | Nothing to exclude for V0. The window alone decides the case |
| It contains AI-generated text beyond *de minimis* | U2–U5, whatever the window shows |
| It was published or registered before | Also exclude `previously published version` or `previously registered version`, with the number in *Previous Registration* |
| Someone else owns it | Also exclude `text by [name]`; check the right to adapt it |
| Does not know whether it contains AI text | Find out, or take advice, before certifying. The certificate cannot settle it |

An applicant who knows there is AI material but is unsure how to complete the form may simply state
that the work contains AI-generated material; the Office will then write to them [1].

### 4.4 *Note to Copyright Office*: leave AWAP out unless it helps

The note is optional and the certificate is not needed to register. Completed registration records and
the related official correspondence are open to public inspection [5], so whatever is sent there may
be read by anyone. If a reference is useful and the certificate is anchored:

> *The author kept a contemporaneous record of the writing process from [entry date] to [issue date]
> (Open AWAP 2.0, certificate hash [cert_hash]). The record covers that period only and is offered as
> process documentation, not as a measure of authorship.*

On the Transformation track add: *It makes no statement about text predating [entry date].* Never
send prompts, raw events or the score.

### 4.5 Registering human work first

The Office calls registering the human-authored work *before* combining it with AI material "the
cleanest claim" [2].

- **Translations.** If a book is written in Spanish and translated by AI, register the Spanish
  original. The Office says it would likely refuse an AI translation, and copying one would infringe the original too [2].
- **Story bible or outline.** It can be registered as a text if it is one. That protects its
  *expression*, not the plot ideas, premise or world as such (17 U.S.C. § 102(b)). If an appreciable part
  of it reappears in the novel, exclude it there as previously registered.

### 4.6 If something was left out

Pending application: contact the Public Information Office. Completed registration: file a
supplementary registration [1]. A court may disregard a registration if the applicant *knowingly* gave
inaccurate information that would have led to refusal (17 U.S.C. § 411(b)) [1].

### 4.7 Dates and fees

| | Until 4 January 2027 | From 5 January 2027 [6] |
|---|---|---|
| Standard Application (online) | $65 | **$85** |
| Supplementary registration (online) | $100 | **$85** |

On 5 January 2027 eCO also discards drafts created on or before 1 December 2026 and stops accepting
`.pub` deposits [7].

## 5. Amazon KDP

### 5.1 The rule

KDP requires disclosure of AI-generated text, images or translations when publishing a new book **and
when editing and republishing an existing one** [8].

| | KDP's definition [8] | Disclose? |
|---|---|---|
| **AI-generated** | An AI tool created the actual content, "even if you applied substantial edits afterwards" | Yes |
| **AI-assisted** | You created the content and used AI to edit, refine, error-check or improve it, or to brainstorm | No |

USCO and KDP therefore treat edited AI text differently. USCO may register the author's revisions. KDP
still counts the passage as AI-generated.

### 5.2 Text

| `ai_text_window` | `ai_text_base` | Answer |
|---|---|---|
| `recorded` | any | **Yes**, however high the score (see the note below) |
| `none_recorded` | `not_applicable` | **No**, once the author confirms nothing was generated outside the record |
| `none_recorded` or `unknown` | `not_observed` | Whatever is true of V0, on the author's word |
| `unknown` | `not_applicable` | Whatever is true, on the author's word |

**Note on AI editing.** AWAP logs `text.generated` whenever an AI produces text, including when it
polishes a paragraph the author wrote. KDP calls that second case AI-assisted. The event does not tell
them apart, so if *every* recorded generation was an edit of the author's own prose, the author may
answer No and should keep the evidence. In doubt, answer Yes.

### 5.3 Extent and degree of editing

Third-party guides from 2026 report that, after a Yes, KDP asks separately about texts, images and
translations, with these options for text [9]:

- Some sections, with minimal or no editing
- Some sections, with extensive editing
- Entire work, with minimal or no editing
- Entire work, with extensive editing

This wording was **not** checked against the live form, which needs a KDP login. KDP's guidelines [8]
give no thresholds, and this annex does not invent any. `pure_human_text` helps the author judge
the extent; the `edited` decisions and their `similarity`, and section 5 where present, help judge
the editing.

### 5.4 What a text certificate does not cover

AWAP records writing. The **cover, interior images and translations** are separate KDP answers [8] and
need their own, even when the text answer is No.

## 6. Wording

| Never | Instead |
|---|---|
| "Human work", "written by a human", "AI-free" | "Writing process recorded from [date] to [date] under Open AWAP 2.0" |
| "82% human (HAS 82)" | "The certificate documents the process observed in the recorded window. It is not a percentage of humanity" |
| "V0 was probably human", attributed to AWAP | "The origin of the text predating [entry date] was not recorded" |
| "Scores higher than a Q4 book" | Describe only this work and its window |
| "AWAP guarantees copyright" | "AWAP provides process evidence. Registrability is decided by the Copyright Office and the courts" |

## 7. *Filing Export View* (proposal, version 0.1)

An optional file that an implementation MAY generate **beside** the credential. It is not part of the
JSON-LD of SPEC §8.4 and does not change `cert_hash`.

Rules:

1. **No position.** It carries no coverage, score, band or quadrant, so that none can be pasted
   into a form.
2. **Three sources, never mixed:** `record` (derived from events), `author` (answered by the author,
   unverified) and `draft` (proposed text).
3. **No draft without answers.** While an answer it depends on is `null`, the draft is `null`.
4. **No default for V0.** On the Transformation track `ai_text_base` is `not_observed` and the
   implementation MUST ask. It MUST NOT prefill from `declarationOptions` without showing the
   author what will be stated.
5. **No citation while provisional.** `draft.usco.note` stays `null` until the certificate is anchored.
6. **Nothing that reconstructs the text** (SPEC §9): no prompts, passages or raw events. A map of human
   and generated passages, if kept, stays on the author's machine and is not referenced here.

| Field | Values |
|---|---|
| `record.ai_text_window` | `recorded` · `none_recorded` · `unknown` ([§3](#3-deciding-by-facts-not-by-quadrant)) |
| `record.ai_text_base` | `not_applicable` · `not_observed` |
| `author.base_ai_text` | `none` · `de_minimis` · `appreciable` · `unknown` · `null` (unanswered) |
| `author.base_status` | any of `unpublished_own` · `published` · `registered` · `third_party`, or `null` |
| `author.window_ai_text_appreciable` | `true` · `false` · `null` |
| `author.generated_outside_record` | `true` · `false` · `null` |
| `author.recorded_ai_only_edited_own_text` | `true` · `false` · `null` ([§5.2](#52-text)) |
| `author.ai_images`, `author.ai_translation` | `true` · `false` · `null` |
| `draft.usco.case` | `U1`–`U5` · `null` |
| `draft.kdp.*` | `yes` · `no` · `null` |

Example, built from [`examples/certificate.jsonld`](../examples/certificate.jsonld), before the author
has answered anything:

```json
{
  "filingExportView": "0.1",
  "certHash": "sha256:f4164f580cd672c706b4dea087e66afe220861e29e6e946228ede7076de84458",
  "provisional": true,
  "record": {
    "track": "transformation",
    "entryPoint": "manuscript",
    "window": {"from": "2026-09-11T09:14:03Z", "to": "2026-09-12T10:26:00Z"},
    "aiModels": ["anthropic/claude-sonnet-5"],
    "ai_text_window": "recorded",
    "ai_text_base": "not_observed"
  },
  "author": {
    "verified": false,
    "base_ai_text": null,
    "base_status": null,
    "window_ai_text_appreciable": null,
    "generated_outside_record": null,
    "recorded_ai_only_edited_own_text": null,
    "ai_images": null,
    "ai_translation": null
  },
  "draft": {
    "usco": {"case": null, "author_created": null, "material_excluded": null, "new_material_included": null, "note": null},
    "kdp": {"text": null, "images": null, "translations": null}
  }
}
```

If the author then answers that V0 is their own unpublished text with no AI in it, that the AI text kept
in the window is appreciable and was not merely an edit of their own prose, that they revised part of it,
and that nothing else was generated, the USCO
draft becomes case U3 and the KDP text answer becomes `yes`. The note stays `null`, because the
certificate is provisional.

## 8. Sources, and what was not verified

1. USCO, [*Copyright Registration Guidance: Works Containing Material Generated by Artificial
   Intelligence*](https://www.federalregister.gov/documents/2023/03/16/2023-05321/copyright-registration-guidance-works-containing-material-generated-by-artificial-intelligence),
   88 Fed. Reg. 16190 (16 March 2023). Still the guidance linked from
   [copyright.gov/ai](https://www.copyright.gov/ai/) on the date of checking.
2. USCO, [webinar transcript on registering works with AI-generated
   content](https://www.copyright.gov/events/ai-application-process/Registration-of-Works-with-AI-Transcript.pdf)
   (28 June 2023). Worked examples by Office staff; less authoritative than [1].
3. USCO, [*Copyright and Artificial Intelligence, Part 2:
   Copyrightability*](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf)
   (January 2025).
4. USCO, *Compendium (Third)*, [chapter 600](https://www.copyright.gov/comp3/chap600/chap600-draft.pdf),
   §§ 621.1–621.3. The copy consulted is a draft hosted by the Office; confirm against the
   [current edition](https://www.copyright.gov/comp3/). The four categories also appear in the
   [eCO help page](https://www.copyright.gov/eco/help-limitation.html).
5. [37 C.F.R. § 201.2](https://www.law.cornell.edu/cfr/text/37/201.2)(b)–(c). Files still in process are
   generally not public.
6. USCO, [*Copyright Office Fees*](https://www.federalregister.gov/documents/2026/11/18/2026-23415/copyright-office-fees),
   final rule (18 November 2026).
7. USCO, [eCO updates](https://www.copyright.gov/eco/updates/).
8. Amazon KDP, [Content Guidelines](https://kdp.amazon.com/en_US/help/topic/G200672390), "Artificial
   intelligence (AI) content".
9. Unofficial: [kdpbook.io](https://kdpbook.io/guides/kdp-ai-content-disclosure),
   [selfpubwithdale.com](https://selfpubwithdale.com/blog/blog/how-to-publish-a-book-on-amazon-kdp),
   [inkfluenceai.com](https://www.inkfluenceai.com/blog/amazon-kdp-ai-disclosure-policy-2026).

**Not verified:** the live eCO and KDP screens, which need an account. The case labels U1–U5, the
decision tables and the Filing Export View are this annex's own; neither body has reviewed them.

**Unsettled law:** *Allen v. Perlmutter* (D. Colo., No. 1:24-cv-02665), on whether extensive prompting can
amount to authorship, was [reported as pending](https://ipwatchdog.com/2026/12/24/what-the-copyright-offices-2026-agenda-means-for-rights-owners-in-the-new-year/)
on 24 December 2026. A decision could change §4.
