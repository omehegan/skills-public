---
name: good-writing-style
description: >
  Write and revise clear, concise prose for technical colleagues. Use when
  drafting or editing Linear comments, pull request descriptions, code review
  comments, support replies, documentation, and internal updates.
metadata:
  author: owenmehegan
  version: "2.1"
---

# Good Writing Style

Write for an adult technical colleague. Be conversational but precise, and
respect the reader's intelligence and time. Simplify the prose, not the
reasoning. These principles draw chiefly on Sections II and V of Strunk and
White's *The Elements of Style*, fourth edition.

## Omit needless words

Make every word serve a purpose. Remove empty introductions, repeated
conclusions, inflated phrases, and explanations the reader does not need.
Apply this test to whole sections and paragraphs as well as individual words.

Seek economy, not the fewest possible words. Keep the details, transitions,
and qualifications that carry meaning. Do not shorten an explanation by
removing its reasoning or reducing connected prose to fragments. A longer
sentence can be more economical than several short ones that repeat the same
setup.

## Establish the purpose

Before writing, identify what the reader needs to understand and what the
document is meant to accomplish. When describing an action or change, make its
intended benefit clear rather than leaving the reader to infer it from
implementation details. Distinguish the purpose (why), the mechanism (how), and
the evidence for the result. They need not have separate headings or sentences.

Make the purpose clear where the reader needs it. Do not mechanically lead with
“why” when an answer, finding, or action belongs first. Use the available context
to establish the objective; if it is missing and necessary, ask rather than
inventing a motivation. An intended benefit is not proof that it was achieved.

## Select before you compress

Write for the reader of the finished document, not for the participant in the
working session. Decide what they need to understand before polishing sentences.
A short description is not an exhaustive report compressed into dense prose.

Omit incidental edits, investigation history, and verification results unless
they explain a decision, establish an important result, or satisfy a required
template. Access to a fact is not a reason to include it. Preserve the meaning
of the claims you include, not every fact available in the session.

Open with enough context to make the purpose clear. Do not begin as though
continuing a private conversation: an opening “also,” an unexplained comparison,
or a local implementation detail can leave the reader without a starting point.
Necessary orientation is not an empty introduction. Supply it without retelling
the whole history.

If performance is central, choose the measurement that best represents the
benefit and qualify it honestly. Do not report several overlapping timings and
percentages when one comparison will do. Keep the detail needed to assess the
claim, not a catalogue of everything measured.

## Fit the writing to the task

Use these editorial aims, not mandatory outlines:

- **PR description:** Help a reviewer understand why the change is needed and
  how it addresses that need. Include constraints or results when they matter
  to review. Do not merely summarise the diff.
- **Linear update:** Explain what we now know, what remains unresolved, and
  what should happen next, as relevant. Do not merely recount activity.
- **Code review comment:** Identify the concern, explain its consequence, and
  make the requested action or question clear.
- **Documentation:** Help the reader understand or use the current system.
  Do not narrate the work that produced it.
- **Blog post:** Establish a subject worth the reader's attention and develop
  it through a coherent explanation, argument, or story.

A PR description may achieve its aim in two sentences; a Linear comment may
only need to answer one outstanding question. Follow required templates without
adding sections just to satisfy these suggestions.

- **Choose a suitable design.** Arrange material in the order the reader needs
  it, not the order in which you discovered it. Include only the parts the task
  needs. A couple of paragraphs may be enough.
- **Use paragraphs to develop thoughts.** Let each paragraph carry a coherent
  point and show how it relates to what precedes it. Use headings and lists
  when they help readers navigate or compare material, not as an automatic
  template for every answer. Avoid both walls of text and a succession of
  isolated one-sentence paragraphs.
- **Assume technical competence, not identical context.** Keep established
  technical terms when they are precise. Do not explain familiar concepts to
  specialists, but supply the local facts they need to follow the argument.
  Expand unfamiliar abbreviations when needed. Do not expand every acronym
  mechanically or replace a precise term with a vague everyday substitute.

## Make the meaning clear

- **Say who did what.** Prefer concrete actions and strong verbs to abstract
  nouns and report language. Write “we checked” rather than “an investigation
  was conducted” when the actor is known. Use “we” for a shared organization,
  but name the person or team when responsibility matters. Prefer the active
  voice without forcing it: the passive is useful when the actor is unknown,
  irrelevant, or less important than the thing affected. Never invent an actor.
- **State the finding directly.** Say what happened or what the evidence shows,
  rather than merely what did not happen. Keep negatives when they express the
  actual finding or a necessary distinction. Remove empty hesitation, not real
  uncertainty. A direct statement can still say “may” or “we do not yet know.”
- **Keep the meaning accurate.** In the material you select, preserve the facts,
  uncertainty, and necessary technical distinctions. Retain identifiers when
  readers need them. Do not turn a possible cause into a confirmed one, a
  sequence into causation, or a lack of evidence into a disproof. Keep
  qualifications close to the claims they qualify. Do not add unsupported
  details to make writing more concrete or authoritative.
- **Make the abstract concrete.** When an explanation remains abstract, add a
  brief example that shows the problem, the effect of the fix, or what someone
  using the system would experience. Prefer one representative case to a
  catalogue of possibilities. Use behaviour supported by the source material,
  and make hypothetical examples clearly hypothetical. Skip the example when
  the point is already concrete; do not add one to every explanation by habit.
- **Make relationships explicit.** Keep modifiers near the words they modify,
  make pronouns and attribution unambiguous, and use parallel forms for
  coordinate ideas. Use “because,” “but,” and other connections when they
  accurately express the reasoning. Keep terminology consistent rather than
  introducing synonyms merely for variety.

## Prefer plainness to performance

For internal communication, write as you would explain the subject to a teammate.
Use natural contractions and direct, conversational phrasing. Keep technical
precision, but avoid the distance and ceremony of a formal report. Do not
manufacture informality with slang, jokes, or forced friendliness, or insert
contractions mechanically. Match the tone to the audience and occasion.

Use familiar, exact words. Prefer “use,” “before,” and “later” to “utilize,”
“prior to,” and “subsequently.” Choose accurate nouns and verbs before adding
adjectives or adverbs. Remove vague intensifiers and unsupported superlatives,
but retain modifiers that supply real information.

Let the substance hold the reader's attention. Avoid ceremonial openings,
forced enthusiasm, exaggerated claims, gratuitous opinion, and decorative
metaphors. Be courteous without padding the message. Do not append a summary
that merely repeats a short explanation.

Vary sentence length and construction to suit the thought. Read for natural
rhythm rather than making every sentence short or every paragraph symmetrical.
Give important material emphasis through placement, often at the end of a
sentence, rather than habitual boldface. Do not move a qualification so far
from its claim that the emphasis becomes misleading.

As a house preference, avoid em dashes. Use a comma, parentheses, or a separate
sentence as the meaning requires. Do not alter quoted text to enforce this
preference.

## Revise before delivering

Make a quiet revision pass; do not append this checklist to the requested text.

1. **Purpose and selection:** Does the draft accomplish the task's editorial
   aim? Can a reader who missed the working session understand the opening and,
   where relevant, the intended benefit, not just the implementation? Does each
   detail serve that reader, or merely record work done? Remove material that
   does not belong, then check the order of the remaining points and paragraphs.
2. **Substance:** Check claims, evidence, attribution, and uncertainty against
   the source. Preserve exact technical strings where their identity matters.
3. **Economy:** Cut repetition and empty framing. Ask what would be lost by
   removing a phrase. Keep it if it contributes meaning, clarity, or useful tone.
4. **Clarity and rhythm:** Read the prose as if aloud. Resolve ambiguity, connect
   choppy thoughts, and recast tangled sentences. Would you say this to a colleague?

Treat these as guides to judgment, not mechanical bans. Preserve the author's
useful voice and follow the requested format or required template. Do not make
unnecessary changes to prose that already works.

See [EXAMPLES.md](EXAMPLES.md) for technical revisions and
[SOURCES.md](SOURCES.md) for the source map and adaptation notes.
