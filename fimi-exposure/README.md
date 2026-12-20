# FIMI Exposure Matrix

Use the [third EEAS FIMI threat report, pp. 15–19](https://euvsdisinfo.eu/uploads/2026/01/EEAS-3rd-ThreatReport-March-2025-05-Digital-HD.pdf#page=15) to assess a specific channel. Apply at most one tag to its identifying attribute. Avoid applying the assessment to a whole event, hosting provider or platform.

## Assessing a state-aligned channel

Leave an account untagged if the only evidence is that it repeatedly expresses views consistent with a state's interests. Narrative alignment alone is insufficient, however often the account repeats the message. Shared hosting, a single repost or agreement among reviewers cannot establish the category either.

Apply `fimi-exposure:channel="state-aligned-channel"` only when technical and behavioural indicators together show strong, repeated interaction or alignment with [FIMI-attributed infrastructure (EEAS, p. 18)](https://euvsdisinfo.eu/uploads/2026/01/EEAS-3rd-ThreatReport-March-2025-05-Digital-HD.pdf#page=18). The channel remains **unattributed**. The assessment establishes neither state direction nor control.

For example, archived links across several incidents show a channel repeatedly using a distinctive redirect service operated by an attributed FIMI network. Separately, publication records show the channel systematically amplifying that network's releases in coordinated bursts. Document the basis for attributing the service and test alternatives such as routine syndication or public access to the service. If those explanations remain equally plausible, leave the channel untagged.

## Recording and revising the assessment

Attach a dated Note identifying the state, observation period, sources, counterevidence, alternatives and limits. If two assessments conflict or support is insufficient, leave the attribute untagged and keep both accounts in Analyst Data. When revising, preserve the prior Note, explain the change and remove the outdated tag. Review who can see the tag independently of the Note.

Use [fimi-evidence](../fimi-evidence) to label the question addressed by a structured judgment. This vocabulary records a channel assessment and supplies no automatic attribution or scoring rule.
