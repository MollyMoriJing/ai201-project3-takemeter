# TakeMeter — planning.md

> Written before I labeled the 200-example set, right after reading ~40 real
> responses to design the labels. I'll update it during annotation if the boundaries
> shift (they probably will — that's the point of reading first). The "Difficult
> cases" section at the bottom is a running log I add to as I label.

---

## Community

**Pets Stack Exchange** (`pets.stackexchange.com`) — a Q&A community where people
ask about their pets ("my one-month-old puppy paces in circles and cries", "can I
rename a shelter dog", "is cat litter dangerous for my pregnant wife") and other
owners answer.

**Why this community fits a discourse-quality classifier.** Pet advice is exactly
the kind of place where *what an opinion is grounded in* matters more than whether it
sounds confident. The same question gets three very different kinds of answer: someone
describing what worked with their own cat, someone stating an established fact about
animal care, and someone confidently guessing at a diagnosis they have no basis for.
The community itself polices this line — you see top-voted comments like *"please do
not wait for the guesses of strangers from the internet"* — so the distinction isn't
something I invented, it's a norm the regulars already enforce. There's also real
quality variance: I pulled answers scored from +70 down to −4, so the dataset isn't
all polished, high-rep prose.

**Why not the obvious choices.** I started on r/soccer, but Reddit hard-blocks
unauthenticated reads (403 at the edge) and even the OAuth path needs a registered
app. Then I tried independent pet/vet forums — TheCatSite, BackYardChickens,
PetForums.co.uk, DogForum — and every one of them sits behind a Cloudflare or
proof-of-work challenge (403/202, "Just a moment…"). Pets Stack Exchange was the one
pet source with a clean, open, documented API (`api.stackexchange.com`, no key needed
at our volume), so the data is real and the collection is reproducible. The full
story is in the AI Tool Plan / data-source notes below.

---

## Labels

Three labels, on a single axis: **what is the advice grounded in?** This is the pet
analog of the spec's analysis / hot_take / reaction — a substance gradient, not a
topic split. Examples are verbatim from the data I pulled.

| Label | One-sentence definition | Example A | Example B |
|-------|-------------------------|-----------|-----------|
| `experience` | The response is grounded in the writer's **own first-hand experience** with their own animals — what they personally did, tried, or observed. | *"When I put my cats in the carrier I stand the carrier up so the door is facing the ceiling, pick up the cat, and put it in so its back legs go in first…"* (score 35) | *"We adopted our second dog from a shelter and he was so conditioned on his name that he'd cower in fear hearing it, so changing it was not a question."* (score 51) |
| `general_knowledge` | The response gives **factual information, an explanation, or standard best-practice guidance** from general knowledge — stated as how things are or what one should do — not anchored to a personal anecdote and not a bare guess. ("See a vet" as responsible standard advice lives here.) | *"15 days is way too young to separate a puppy from the mother… the puppy has to eat mother's milk at this age to be healthy."* (score 39) | *"Meat is meat. All cats have roughly the same digestive system and metabolism, so their choice of prey is more about size than nutrition."* (score 30) |
| `speculation` | The response **guesses** at a cause or solution with no grounding — no first-hand experience and no established fact — usually hedged or confidently baseless. | *"Simple alpha challenge? Bigger dogs accepts you as the alpha and smaller does not. Or maybe the small dog is just jealous."* (score −3) | *"From what I understand, and I am not a doctor, the issue is possible infections from the waste…"* (score −2) |

**Why these are mutually exclusive enough.** The test is a single question with one
answer: *what makes this response worth listening to?* If it's "they've done it" →
`experience`. If it's "that's just a known fact / the standard advice" →
`general_knowledge`. If it's "nothing, really — they're guessing" → `speculation`. A
reader applying that question lands in the same place on most posts.

**Scope — what counts as a sample.** About 18% of what I pulled is pure social or
emotional content with no attempt to answer the question (*"Cats are always in charge,
that's the lesson here"*, *"glad everything is fine :)"*). These aren't takes about the
pet problem, so I treat them as **out of sample** and don't collect them. With banter
removed, the three labels cover essentially 100% of what's left — no "other" bucket
needed.

---

## Edge cases (the ones I expect to be hard)

These are real responses from the pool that genuinely sit between two labels. Writing
the decision rule now, before annotating, is the whole point of this section.

**1. Hedged-but-factual — `general_knowledge` vs `speculation`.**
*"From what I understand, and I am not a doctor, the issue is possible infections from
the waste… urine is sterile… a pregnant woman is more susceptible."* The disclaimer
("I am not a doctor", "from what I understand") screams `speculation`, but the content
is actually established fact (toxoplasmosis comes from feces; pregnant women are at
higher risk).
**Rule:** judge the **core claim**, not the hedging. If the substance is an
established, checkable fact, it's `general_knowledge` even with a polite disclaimer. If
the core is a guess at a cause the writer doesn't actually know, it's `speculation`.
This particular one → I'll call it `speculation`, because the framing ("possible
infections", no specifics) is the writer reasoning toward a maybe, not stating the
known mechanism cleanly.

**2. "See a vet" + an admission of ignorance — `general_knowledge` vs out-of-sample.**
*"Please do not wait for the guesses of strangers from the internet. Instead visit a
vet… Sadly I am not expert in dogs and have no idea how to help you."* It defers to a
professional (sound standard advice → `general_knowledge`) but also says "I have no
idea" (→ closer to no-content/social).
**Rule:** if the operative content is the responsible "see a professional" guidance,
it's `general_knowledge`. Only if the response is *just* "I don't know" with no usable
direction does it fall out of sample. This one → `general_knowledge`.

**3. Regional how-it-works vs personal experience — `experience` vs `general_knowledge`.**
*"Here in Germany, many pet shelters are looking for volunteers who take dogs for a
walk… I don't know specifically about England."* "Here in Germany" feels first-hand,
but the writer isn't describing something they did with their own animal.
**Rule:** `experience` requires the writer's **own action or observation with their
own pet**. A general statement about how things work in their region is
`general_knowledge`. This one → `general_knowledge`.

---

## Data collection plan

- **Source:** Pets Stack Exchange via the official Stack Exchange API
  (`scripts/scrape_pets_se.py`). Unit of analysis = **answers + on-topic comments**
  (responses to a pet question). Each row keeps the question title for context.
- **Target:** ≥ 200 labeled rows, aiming for **~70 per label** so each class is
  comfortably ≥ 20% and none is anywhere near the 70% ceiling.
- **The balance problem I already see.** From reading ~40 items, `experience` and
  `general_knowledge` are everywhere, but `speculation` is scarce (~12%) — Stack
  Exchange downvotes and deletes bad guesses, so the site is *biased toward good
  answers*. If I just grabbed the top answers I'd have almost no `speculation` and a
  useless classifier.
- **How I'll fix under-representation.** Oversample `speculation` on purpose: pull
  **low / negative-score answers** (`sort=votes` ascending), **recent un-vetted
  answers** (`sort=creation`), and **comments** (more off-the-cuff guessing than
  answers). If `speculation` is still under 20% after curation, I'll pull more pages of
  negative-score answers and grep comments for hedging markers ("maybe", "I think",
  "not sure", "I'm not a vet/doctor but"). I'd rather hand-balance the set than ship a
  classifier that only ever predicts `general_knowledge`.
- **Splits:** I save one fully-labeled CSV; the Colab notebook does the 70/15/15
  train/val/test split itself.

---

## Evaluation metrics

Accuracy alone is not enough here, for two concrete reasons: the classes won't be
perfectly balanced, and the classes aren't equally important.

- **Overall accuracy** — reported for both models, but as a sanity check, not the
  headline. On a 3-way task, ~33% is the floor.
- **Per-class precision / recall / F1** — the real story. I care most about
  **`speculation` recall**: in an advice-quality tool, the expensive mistake is
  labeling a confident guess as if it were grounded knowledge (a false "this is fine").
- **Macro-F1** — the headline number. It averages the three classes equally, so the
  scarce `speculation` class can't be ignored by a model that just learns to predict
  the majority.
- **Confusion matrix** — to see *where* it breaks. My bet is the `general_knowledge` ↔
  `speculation` boundary (edge case #1) eats most of the errors, in that direction.

**Why these and not just accuracy:** a model that predicts `general_knowledge` for
everything could score ~50% accuracy and be worthless. Macro-F1 and per-class recall
expose that immediately; accuracy hides it.

---

## What "good enough" means

Concrete bar, so I can actually decide pass/fail at the end:

1. **Fine-tuned macro-F1 ≥ 0.70.** On a genuinely subjective 3-way task, that's
   "useful tool", not "solved".
2. **Beats the Groq llama-3.3-70b zero-shot baseline by ≥ 0.10 macro-F1.** If
   fine-tuning can't clear the baseline by a real margin, it didn't earn its keep and I
   should say so.
3. **`speculation` recall ≥ 0.60.** It has to actually catch the ungrounded takes,
   since that's the class the tool exists to flag.

If it hits all three, I'd trust it to pre-screen responses in a real pet community. If
it hits (1) but not (2), the task was just easy. If it misses (3), it's an
accuracy-chaser that ignores the class that matters.

---

## AI Tool Plan

This project generates no pipeline code, so AI shows up in three specific places:

- **Label stress-testing.** I'll hand Claude the three definitions plus the edge-case
  rules above and ask it to generate 8–10 posts that deliberately sit *between* label
  pairs (a hedged-but-factual one, an experience-vs-knowledge one, etc.). If I can't
  cleanly classify what it generates, my definitions are still too loose and I tighten
  them before touching the 200-set.
- **Annotation assistance.** I'll pre-label the pool with **Claude**, then review every
  single row myself, adjudicating the flagged borderline cases by hand and spot-checking
  the rest. **Deliberate choice: I do *not* pre-label with the llama-3.3-70b baseline
  model.** If I did, the gold labels would partly *be* the baseline's own output, and
  the baseline would look artificially strong against labels it helped write. Using a
  different model keeps the baseline an honest, independent comparison. The CSV keeps
  both the auto-label and my final label so the correction rate is auditable, and it's
  disclosed in the README.
- **Failure-pattern analysis.** Before writing the error analysis, I'll paste the
  misclassified test examples to an LLM and ask it to find systematic patterns (a
  specific label pair? short posts? hedging language? sarcasm?), then verify each
  proposed pattern by re-reading the actual examples. The LLM surfaces candidates; the
  re-read is what I actually trust.

---

## Annotation outcome (filled in after labeling)

Final set: **204 rows** — `general_knowledge` 87 (43%), `experience` 67 (33%),
`speculation` 50 (25%). No label over 70%, all over 20%, ≥ 200 total. Source mix: 154
answers + 50 comments. `speculation` came out scarce exactly as predicted, so I
oversampled it from the low/negative-score answers (`sort=votes` ascending) and from
comments — that's why it still cleared 25% instead of the ~12% it was in the raw pool.
Labeling workflow and disclosure are in the AI Tool Plan above; the per-row calls
(and notes on the borderline ones) live in `data/takemeter_labeled.csv`.

## Difficult cases (the calls I actually had to make)

The genuinely hard ones from labeling, each with the text, the labels it sits between,
and what I decided. These feed the README's "difficult examples" requirement.

1. **`pse-0242`** *"…I am not a doctor, the issue is possible infections from the
   waste…"* — `general_knowledge` vs `speculation` → **speculation**. The facts behind
   it are real (toxoplasmosis), but the writer is reasoning toward a *maybe*, not
   stating the mechanism cleanly. Core = a guess.
2. **`pse-0193`** *"The scruff of the neck on a cat has no feeling… Research:
   experience, I've owned a lot of cats."* — `experience` vs `general_knowledge`. I
   first called this **general_knowledge** (the claim is a stated anatomical fact), but
   on review DJ overruled it to **experience**, and I agree: when an author *explicitly*
   grounds the claim in their own first-hand experience, that self-declared source
   outranks the "established fact" tiebreaker. We adopted that as the refined rule — the
   one place my pre-label got overridden.
3. **`pse-0170`** *"I would bet they are recognizing your flute… My dog knows the sound
   of my van… I am not a professional but I think…"* — `experience` vs `speculation` →
   **speculation**. A real personal anecdote is present, but it's deployed to support a
   *bet* ("I would bet", "I think"). Anecdote in service of a guess is still a guess.
4. **`pse-0521`** *"I got my tabby from a No Kill shelter… Probably about a year old… I
   suspect after she got help she got friendly, or she might have been a stray…"* —
   `experience` vs `speculation` → **experience**. Lots of hedging, but the hedging is
   about the cat's *unknown past*, not about the advice. The grounding is his own
   animal.
5. **`pse-0709`** *"…visit a vet… Sadly I am not expert in dogs and have no idea how to
   help you."* — `general_knowledge` vs out-of-sample → **general_knowledge** (the "see
   a vet" guidance is the operative content, even with the self-deprecation).
6. **`pse-0260`** *"Cat bites are never to be taken lightly… 9 out of 10 become
   infected… Cat bites are 80% dangerous on scales."* — `general_knowledge` vs
   `speculation` → **general_knowledge**. The real core (cat bites get infected, see a
   doctor) carries it, despite the made-up "80% dangerous on scales" stat.
