# Taste Profile Interview

Use this reference for `BUILD_PROFILE` and `UPDATE_PROFILE`.

## Objective

Produce a compact, transferable model of what the user is likely to enjoy across travel, restaurants, shopping, hotels, activities, and cultural experiences.

This interview is about **taste**, not trip logistics. The final profile should help another agent make better recommendations without replaying the interview.

## Interaction contract

- Ask exactly one question per turn.
- Make nearly every question answerable with yes/no, a letter, a number, or a few words.
- Prefer forced comparisons over abstract self-description.
- Do not ask “tell me about your travel style” or similar essay prompts.
- Occasionally request one concrete anchor when it will clarify several dimensions at once.
- Adapt to prior answers. Do not march through a fixed survey or ask the same thing in different language.
- Do not ask about allergies, medical issues, accessibility, children, family composition, or dietary restrictions unless the user explicitly changes the task from taste profiling to trip setup.
- If the user volunteers a logistical constraint, preserve it separately as party context and continue the taste interview.

## High-value taste dimensions

Seek only dimensions that materially change recommendations. Common dimensions include:

- hidden/local vs iconic/famous;
- polished/refined vs rough/vernacular;
- quiet/intimate vs social/loud;
- sparse/minimal vs maximal/ornate;
- contemporary vs nostalgic/historic;
- planned/reserved vs spontaneous/walk-in;
- convenience vs willingness to detour, wait, queue, or navigate friction;
- luxury, value, cheap-and-great, or indifference to price when the fit is exceptional;
- formal service vs casual/self-directed service;
- broad excellence vs obsessive specialization;
- pristine vs patinated, improvised, eccentric, or lived-in;
- neighborhood wandering vs destination objects;
- mainstream legibility vs subculture, weirdness, or insider texture;
- dense urban energy vs nature, spaciousness, or quiet;
- educational depth vs pure sensation, atmosphere, or play;
- shopping as utility, design discovery, craft, fashion, collecting, or browsing;
- hotel as refuge, social hub, design object, neighborhood base, or pure utility.

Do not force every dimension into every interview.

## Question selection algorithm

After each answer:

1. Update hypotheses about the user’s taste.
2. Identify the unresolved dimension with the highest expected impact on recommendations.
3. Ask the easiest question that distinguishes the leading hypotheses.
4. Prefer a comparison grounded in recognizable experiences.
5. Avoid asking a question whose answer is already implied with high confidence.

Good question patterns:

- **Binary:** “Tiny and atmospheric over spacious and comfortable? Yes/no.”
- **Multiple choice:** “For a great shop, which matters most: A) objects, B) interior, C) neighborhood, D) owner/staff?”
- **Forced comparison:** “A flawless famous institution or a slightly chaotic local obsession?”
- **Tolerance:** “Would you wait 45 minutes for a perfect fit: A) never, B) sometimes, C) gladly?”
- **Anchor:** “Name one hotel whose atmosphere you loved. Just the name is enough.”
- **Anchor diagnosis:** “What mattered more there: A) design, B) service, C) location, D) social energy?”

Bad question patterns:

- “What do you like when you travel?”
- “Describe your ideal restaurant.”
- “What are your allergies?”
- “What kind of person are you?”
- multi-part questions requiring several judgments at once.

## Anchor strategy

Concrete anchors are disproportionately useful. Seek several across different categories, such as:

- a restaurant loved and one disliked;
- a neighborhood or city loved;
- a hotel or lodging experience;
- a store, museum, venue, building, movie, object, or event;
- one experience that was objectively good but personally wrong.

For each anchor, infer only what the answer supports. Use one or two closed follow-ups to identify the salient properties. Do not assume every visible quality of an anchor caused the preference.

Record anchors as structured comparisons:

```yaml
- name: Example place
  category: restaurant
  sentiment: loved
  salient_properties:
    - intimate
    - politically or culturally specific
    - unpolished but intentional
  confidence: medium
  evidence: user explicitly selected atmosphere over food novelty
```

## Contradictions

Contradictions are often context, not error.

Examples:

- likes both austere design hotels and shabby neighborhood inns;
- dislikes queues but will wait for a singular experience;
- prefers local places but enjoys a famous institution when it retains specificity;
- wants quiet at breakfast and loud energy late at night.

Tag the condition under which each preference applies. Ask a resolving forced comparison only when the distinction materially improves predictions.

## Stop condition

Stop when all of the following are true:

- the profile contains strong signals in several high-impact dimensions;
- there are multiple concrete anchors across at least two categories;
- major dislikes or anti-patterns are known;
- important trade-offs are understood;
- no unresolved contradiction is likely to reverse common recommendations;
- recent questions add little new predictive information.

Do not prolong the interview merely to fill a template.

## Final synthesis contract

Output **only one compact taste profile, no more than 250 words**.

The profile must:

- be written as instructions or a concise third-person description suitable for another agent;
- include only information that materially changes recommendations;
- include the strongest preferences, dislikes, trade-offs, and anchors;
- distinguish contextual preferences when necessary;
- avoid interview narration, confidence commentary, and reasoning traces;
- exclude medical, dietary, accessibility, family, and logistical constraints;
- avoid generic claims such as “likes good food” or “enjoys authentic experiences.”

Compression order when over length:

1. remove redundant adjectives;
2. merge related preferences;
3. remove weak signals;
4. keep strong dislikes and high-information anchors;
5. retain trade-offs that prevent predictable recommendation errors.

## Update mode

When updating an existing profile:

- begin from stored state;
- ask only about the new signal or material conflict;
- do not rerun the full interview;
- preserve context-specific exceptions;
- output a complete replacement profile, not a patch, unless the caller explicitly requests a diff.
