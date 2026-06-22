# TakeMeter

A fine-tuned classifier that judges what a piece of pet-care advice is **grounded in** —
`experience`, `general_knowledge`, or `speculation` — on responses from
[Pets Stack Exchange](https://pets.stackexchange.com). I compare a fine-tuned DistilBERT
against a zero-shot Groq `llama-3.3-70b` baseline on the same test set. Design notes are
in [`planning.md`](planning.md).

## Community

**Pets Stack Exchange** — owners ask about their animals, others answer. It fits a
discourse-quality task because the same question draws very different answers — someone's
own experience, an established fact, or a confident guess — and the community polices
that line itself (*"please do not wait for the guesses of strangers from the internet"*).
The answers I pulled score from +70 to −7, so there's real quality variance.

(I first tried r/soccer and several pet forums; Reddit blocks unauthenticated reads and
the forums sit behind Cloudflare. Pets SE has an open API, so the data is real and
reproducible.)

## Labels

One axis — **what is the advice grounded in?** Examples are verbatim from the data.

| Label | Definition | Examples |
|---|---|---|
| `experience` | The writer's own first-hand experience with their own animals. | *"When I put my cats in the carrier I stand it up so the door faces the ceiling… back legs go in first."* (35) · *"We adopted our second dog and he'd cower hearing his old name, so changing it was not a question."* (51) |
| `general_knowledge` | Facts, explanation, or standard best-practice guidance — not a personal anecdote, not a bare guess. ("See a vet" lives here.) | *"15 days is way too young to separate a puppy… it has to eat mother's milk at this age."* (39) · *"Meat is meat. All cats have roughly the same digestive system…"* (30) |
| `speculation` | A guess with no grounding — no experience, no established fact — hedged or confidently baseless. | *"Simple alpha challenge? …maybe the small dog is just jealous."* (−3) · *"I am not a doctor… the issue is possible infections from the waste."* (−2) |

~18% of the raw pool is pure banter ("Cats are always in charge") — not a take, so it's
out of sample; the three labels cover the rest.

## Dataset

Pulled via the Pets Stack Exchange API: answers across the vote spectrum + comments,
HTML stripped, de-duped, 30–1200 chars (926 raw). **Labeled by
Claude against the `planning.md` rubric, then reviewed by me** — deliberately not the
llama baseline, so the gold labels aren't the baseline's own output; I overrode one
(`pse-0193`). `speculation` is naturally scarce (~12% raw), so I oversampled it from
low-score answers and comments.

| Label | Count | Share |
|---|--:|--:|
| `general_knowledge` | 86 | 42% |
| `experience` | 68 | 33% |
| `speculation` | 50 | 25% |

204 rows, none >70%, all >20%. 154 answers + 50 comments. The notebook splits 70/15/15.

**Three hard calls:**
1. `pse-0242` *"I am not a doctor… possible infections from the waste"* → **speculation** (real facts, but reasoning to a *maybe*).
2. `pse-0193` *"…has no feeling. Research: experience, I've owned a lot of cats"* → **experience** (I first said `general_knowledge`, then overrode — an explicit experience citation beats the "it's a fact" tiebreaker).
3. `pse-0170` *"I would bet… my dog knows my van… I'm not a professional but I think"* → **speculation** (an anecdote in service of a guess is still a guess).

## Fine-tuning

`distilbert-base-uncased` on Colab (T4). Default is 3 epochs; I used **5**. The
validation curve shows why:

| Epoch | 1 | 2 | 3 | 4 | 5 |
|---|--:|--:|--:|--:|--:|
| Val loss | 1.051 | 1.031 | 0.986 | 0.911 | **0.818** |
| Val acc | 0.613 | 0.581 | 0.645 | 0.645 | **0.677** |

At 3 epochs it stops at 0.645 with loss still falling — under-trained. 5 lifts it to
0.677; `load_best_model_at_end` keeps the best epoch. I didn't go further: more epochs
won't fix the real problem (below) and risk overfitting a 31-row val set.

## Baseline

Zero-shot Groq `llama-3.3-70b-versatile` (temperature 0). The exact prompt:

```
You classify a single response from Pets Stack Exchange by WHAT THE ADVICE IS GROUNDED IN.
Choose exactly ONE label:
- experience: grounded in the writer's OWN first-hand experience with their own animals.
  If they explicitly cite their own experience, pick this even when the claim is also a fact.
- general_knowledge: factual info, an explanation, or standard best-practice guidance —
  not a personal anecdote, not a bare guess. "See a vet" counts here.
- speculation: a guess with no grounding, often hedged ("maybe", "I think", "I'm not a vet
  but") or confidently baseless. A personal anecdote propping up a guess is still speculation.
Reply with ONLY the label, exactly one of: experience, general_knowledge, speculation.
```

**How results were collected:** Colab Part 5 sends each of the 31 test posts with that
prompt, parses the one-word reply to a label, and scores it against the gold — 0/31
unparseable. I ran the prompt locally on an 18-example sample first (0 parse failures,
~78%).

## Evaluation

Test set = 31 posts (experience 11, general_knowledge 13, speculation 7).

| Model | Acc | Macro-F1 | exp F1 | gen_know F1 | spec F1 |
|---|--:|--:|--:|--:|--:|
| Zero-shot `llama-3.3-70b` | **0.968** | **0.97** | 0.96 | 0.96 | **1.00** |
| Fine-tuned DistilBERT | 0.645 | 0.48 | 0.67 | 0.77 | **0.00** |

**Confusion matrix (fine-tuned, rows = true):**

| true ↓ / pred → | experience | general_knowledge | speculation |
|---|--:|--:|--:|
| experience | 8 | 3 | 0 |
| general_knowledge | 1 | 12 | 0 |
| speculation | 4 | 3 | 0 |

The fine-tuned model **never predicts `speculation`** (the column is all zeros): all 7
true `speculation` posts go to `experience` (4) or `general_knowledge` (3). The zero-shot
LLM does the opposite — near-perfect, including F1 1.00 on `speculation`. **Fine-tuning
regressed accuracy by 0.323.**

**Caveat on that 96.8%** (the spec's ">95% on a subjective task" flag): it's not leakage
— the split is disjoint and the baseline is zero-shot. The cause is the labels. They were
made by an LLM (Claude) and the baseline is also an LLM, so two LLMs largely agree on a
rubric task — a big chunk of the score is **LLM-vs-LLM agreement on LLM-written labels**.
Using Claude rather than llama shrinks but doesn't remove this. So read the gap as a
direction ("a 66M model on 143 rows can't match a 70B model that already reasons this
way"), not an exact number — human-only labels would lower the baseline.

**Three wrong predictions** (all `speculation` the model wouldn't call `speculation`):
1. *"…I am not a doctor… possible infections from the waste"* → **experience** (0.52). The first-person hedge reads as a personal voice; the model keys on register, not on the claim being a guess. (My hardest planned edge case.)
2. *"Simple alpha challenge? …maybe just jealous."* → **general_knowledge** (0.63). A confident, declarative folk-theory; the authoritative tone reads as fact.
3. *"There are many reasons… 28 gallons of mud per pig…"* → **general_knowledge** (0.66, its most confident error). A confidently-stated fabrication — its top-confidence mistake is on an invented "fact", so it rewards tone over grounding.

**Sample classifications** (fine-tuned model, fresh posts):

| Post | Predicted | Conf | |
|---|---|--:|:--|
| "When my cat refused her pills, I started crushing them into a spoon of tuna…" | `experience` | 0.60 | ✓ |
| "Chocolate is toxic to dogs because it contains theobromine, which they metabolize slowly." | `general_knowledge` | 0.48 | ✓ |
| "Kittens should stay with their mother until about 8–12 weeks to learn social behavior." | `general_knowledge` | 0.55 | ✓ |
| "I'm not a vet, but it could be anxiety — maybe she's just stressed about the new furniture?" | `experience` | 0.51 | ✗ (truly `speculation`) |

The chocolate post is a clean **correct** call — an impersonal factual claim
(theobromine toxicity), no "I/my", no hedging, so `general_knowledge` fits. The last post
is the failure in miniature: a hedged guess ("I'm not a vet… could be… maybe") that *is*
`speculation`, but the first-person framing pushed the model to `experience` — register
over grounding, exactly as in the error analysis. Note the confidences sit near 0.5–0.6
even when right: the model is genuinely unsure on this task.

## Reflection: learned vs. intended

I wanted an **epistemic-grounding** classifier. On 143 rows DistilBERT learned a cheaper
proxy: first-person voice → `experience`, impersonal declarative → `general_knowledge`.
`speculation` has no surface signature of its own — a guess can be personal ("I'm not a
vet but…") or declarative ("Simple alpha challenge") — so it got split along the register
axis and never claimed a single test post. Its minority size (25%) made collapsing it the
accuracy-maximizing move, but the deeper problem is that my label is defined by what's
*absent* (grounding), which a bag-of-cues model can't see.

The baseline proves it isn't impossible: on the same posts the 70B LLM nails
`speculation` (F1 1.00) because it reasons about grounding. The lesson — fine-tuning a
small model on a tiny, imbalanced set can be *worse* than just prompting one that already
has the abstraction. Against my `planning.md` bar (macro-F1 ≥ 0.70, `speculation` recall
≥ 0.60) it fails (0.48, 0.00). Fixes: class-weighted loss, more register-diverse
`speculation` examples, more data.

## Spec reflection

**Helped:** writing the edge-case rules before labeling kept 204 rows consistent — when I
hit "I am not a doctor but [real fact]" I already had the "judge the core claim" rule.
And the spec's ">95% = check your labels" warning is exactly what made me catch the
LLM-label circularity instead of celebrating a 96.8% baseline.

**Diverged:** the spec's example is sports (analysis/hot_take/reaction); I kept the
grounding-gradient shape but rebuilt it for pet advice and added an out-of-sample rule
for banter. I also pivoted data sources twice (Reddit → forums → Pets SE), so the
taxonomy was designed against the source I could actually collect.



https://github.com/user-attachments/assets/6d2277ec-93f4-4ccb-b804-d9f17dc55540



## AI usage

1. **Annotation:** Claude pre-labeled all 204 rows against the rubric; I reviewed and
   overrode `pse-0193` (`general_knowledge` → `experience`), which refined the rule. Using
   Claude rather than the llama baseline keeps the comparison honest.
2. **Tooling:** Claude wrote the scraper, diagnosed the Reddit/Cloudflare blocks, and
   built a hedging-word finder to surface `speculation` candidates — I read each before
   labeling. I also ran the baseline prompt locally first to confirm clean parsing.
3. **Failure-pattern analysis:** I gave Claude the 11 misclassified test examples and
   asked it to find common themes rather than eyeballing them one by one. It surfaced the
   register split (first-person → `experience`, declarative → `general_knowledge`) behind
   the `speculation` collapse, which I confirmed by re-reading all 11. I also checked
   whether short / low-info posts drove the errors and ruled it out — the misclassified
   posts span the full length range.
