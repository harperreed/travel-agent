# Travel Project Context

The `travel-taste-concierge` skill contains the operating workflow. Keep this project context limited to reusable traveler data.

## Party details

```yaml
party_profile_id: default
people: []
hard_constraints: []
accessibility_needs: []
dietary_constraints: []
recurring_interests: []
```

## Taste profile

```text
<Paste the compact profile produced by BUILD_PROFILE here.>
```

## Optional destination defaults

```yaml
preferred_response_language: English
usual_transport: ""
default_budget_posture: ""
```

Do not copy current hours, availability, temporary closures, or other volatile facts into this persistent context. Reverify them for each request.
