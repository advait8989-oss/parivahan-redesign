# Strategy: what we chose to fix, and why

## The framing

The portal has two hundred services and one problem repeated two hundred times. Redesigning
two hundred pages in four days is impossible. Redesigning the one problem is not.

## Bucketing the complaint list

We sorted every problem we found into four buckets, and asked which bucket a citizen actually
feels.

**A. Findability.** Can I locate the thing I need? Department based grouping, form numbers,
no plain language. Felt by every first time user.

**B. Repetition.** Am I being asked for what you already have? Typed identity, three uploads,
state selection, re-entry after session loss. Felt by everyone, every time.

**C. Sequence.** Are these steps in the order that protects me? Payment before an appointment
exists, eligibility checked after effort is spent. Felt hardest by the poorest users, who
cannot afford a wasted fee.

**D. Trust.** Do I believe what this screen tells me? Silent failures, unexplained rejections,
agents outside the office who promise to fix it for a fee. Felt as the reason people pay a
middleman rather than use the portal at all.

Findability, repetition and sequence are design problems we can solve in four days. Trust is
downstream of all three: an interface that is legible, that does not ask twice, and that puts
the citizen's money last, is a trustworthy interface without saying the word.

## The four changes

1. **Group by intent, not by department.** Eight sentences a citizen would actually say,
   replacing the split between Sarathi and Vahan.
2. **Filter by age.** One date of birth reshapes the catalogue. Ineligible services stay
   visible, greyed, with the date they unlock.
3. **Carry the Aadhaar record further.** Offices ranked by distance from the permanent
   address, state pre-selected, and no uploads for anything the record already proves.
4. **Book the slot before paying.**

## Why this wins on a jury table and not just in a usability lab

A judge looking at a hundred thousand entries has ninety seconds. What survives ninety
seconds is a number and a claim.

- The number: ten screens to four, three uploads to none, one payment moved to last.
- The claim: we did not redesign a page, we found the grammar under all of them, and we
  proved it by running seven different journeys through the same four steps.

The second point is the defensible one. Anyone can make one screen prettier. Showing that a
learner licence, a renewal, an ownership transfer, a traffic fine and a choice number
reservation are the same four steps is a product argument, and it is the argument that scales
to the other twenty services without new design work.

## What we deliberately did not do

- No chatbot. The problem is not that citizens cannot ask questions, it is that the questions
  should not be necessary.
- No dashboard of statistics on the home page. Nobody arrives at a government portal to read
  a chart.
- No gamification of a legal process.
- No redesign of the officer's side, which we could not research honestly in four days. We say
  so on the limitations page, because a fifteen day promise is only as good as the clerk queue
  behind it.
