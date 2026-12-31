# Synthetic Exercise World Format in MISP

Use global event tags for synthetic material, including corrections and debriefs. Keep the existing `exercise:synthetic-model="nacre"` tag for discovery. Apply `sewf:scope="exercise-only"` to every exercise event, including participant-created events and MISP event extensions. Verify each event separately.

## Classify a Delta Port inject

A controller asks several organisations to assess the consequences of a dispatch delay using transport dependencies. While preparing the event, apply the following tags.

```text
exercise:synthetic-model="nacre"
sewf:scope="exercise-only"
sewf:scenario="nacre-01"
sewf:setting="nacre"
sewf:extension="transport"
sewf:depth="relationships"
sewf:level="operational"
sewf:mode="tabletop"
sewf:role="inject"
sewf:handover="hold"
```

Choose one highest decision level (technical, tactical, operational, strategic) and one depth (setting, entities, relationships, simulation). These scales are conventions for this taxonomy. A technical analyst can use a full simulation. A strategic discussion may need only fictional place names. Leave unknown dimensions unset.

Add each applicable world extension, mode and role. Use Galaxy clusters for individual entities. For a local case use `sewf:scenario="custom"` and record the case and run identifier in the event title. Use a separate sharing group for each run. World extensions describe source collections. A MISP event extension is a separate contribution to an event.

The [source snapshot](https://github.com/MISP/Synthetic-Exercise-World-Format/tree/0ba3f3cdf86c571692e4a886ab6119109f8ffd7e) lists the scenarios and 44 extension directories. Preserve directory slugs when updating the vocabulary.

## Keep exercise data inside the exercise

Tags alone cannot stop synchronisation. Follow the [MISP exercise guide](https://github.com/MISP/Synthetic-Exercise-World-Format/tree/main/misp-exercise).

1. Use isolated exercise instances with production peers, feeds, notifications and detection integrations disconnected. Start unpublished with **Your organisation only** distribution. Keep controller ground truth private.
2. Where non-exercise connections exist, block `sewf:scope="exercise-only"` in outbound push rules and corresponding receiving pull rules. Restrict exports and API access separately. A block list misses untagged events, so restrict distribution even with filters enabled.
3. For an authorised handover, review the content and audience, select the exercise-only sharing group, replace hold with `sewf:handover="approved"` and retain the scope tag. On the exercise peer allow approved events from the expected source and block `sewf:handover="hold"`. Withhold events with missing or conflicting approvals.
4. Before scheduling sync, test with isolated peers and synthetic records. Use **Test Pull Rules**, then verify received UUIDs. Only the approved in-group pilot should arrive. Check that held, unapproved, private and out-of-group controls stay out. Verify that a simulated external peer receives none. Stop exchange if any control fails.
