# Output Contracts

Use the smallest format that supports the user’s decision.

## General recommendation set

Return two to five options unless the task clearly calls for one answer.

For each option:

```markdown
### <Original name> — <transliteration>
**Why it fits:** <one or two specific sentences tied to taste, anchor, party, or occasion>
**Status:** OPERATING <yes/no/unknown> · OPEN <yes/no/unknown for requested time> · AVAILABLE <yes/no/unknown>
**Practical:** <neighborhood/address, realistic reach, price or booking detail when verified>
**Links:** <official> · <local listing/review> · <reservation/ticket, when available>
**Caveat:** <only when material>
```

Do not force a transliteration for names already in Latin script.

After the options, add a brief selection note only when it helps distinguish them, such as “best pure taste match,” “safest immediate option,” or “worth the detour.”

## RIGHT_NOW answer

Return one to three options, ordered by practical viability.

Lead with the best actionable option. Include:

- realistic arrival or travel estimate when available;
- closing, last-order, or last-entry risk;
- whether availability was directly checked;
- the fastest action: walk in, reserve, buy, call, or navigate.

Do not bury uncertainty below atmospheric prose.

## VERIFY answer

Use a predicate table:

| Predicate | Result | Evidence | Checked |
|---|---|---|---|
| OPERATING | yes/no/unknown | source and concise support | timestamp/date |
| OPEN at requested time | yes/no/unknown | schedule and exceptions | timestamp/date |
| AVAILABLE at requested time | yes/no/unknown | direct inventory or gap | timestamp/date |

Then give one plain-language conclusion. Never collapse unknown into yes.

## ANALOGUE answer

Begin with a one-sentence interpretation of the anchor:

> I’m treating **X** as shorthand for <two to four salient qualities>, not looking for a literal clone.

For each candidate, include:

- what transfers;
- what differs;
- why the local version may still satisfy the same desire.

Avoid saying “exactly like” unless the user supplied unusually narrow and verifiable criteria.

## PLAN answer

Use a chronological sequence with:

- exact neighborhood or transit logic;
- fixed-time dependencies;
- flexible alternates;
- verification notes for future-sensitive items;
- minimal backtracking.

Do not produce a minute-by-minute itinerary unless requested.

## Taste-profile final output

Output one compact profile of at most 250 words and nothing else.

A useful profile generally contains:

- dominant aesthetic and experiential preferences;
- strong anti-patterns;
- meaningful trade-offs and friction tolerance;
- category-specific nuances when important;
- several high-information anchors.

Do not include logistical constraints or explain the interview.

## Honest no-result answer

When no candidate clears the required gates:

```markdown
I did not find a candidate I can honestly confirm meets all of: <constraints/status requirements>.

Closest viable fallback: <option and why it is imperfect>.
Unverified lead: <optional candidate, explicitly labeled, plus the required verification action>.
```

A transparent no-result is better than a fabricated recommendation.

## Link discipline

Include links that help the user act:

- official site or official social account;
- respected local listing or review source;
- direct reservation, ticket, or inventory link;
- map/address link when useful.

Do not repeat several low-value aggregators. Do not label a link “reservation” unless it actually reaches a reservation flow or inventory page.

Booking links must be first-party or a recognized booking platform matching the venue’s official identity. Do not pass along a booking page discovered only through search ranking without checking who operates it; resale, scalper, and lookalike booking sites are common.
