# FIMI evidence

Use one scope and one claim type on the **judgment attribute** of an `intelligence-judgment` object. The tags classify the question even when the answer is uncertain or negative.

| Judgment | Scope | Claim type |
| --- | --- | --- |
| The extract shows the notice on one site. | `fimi-evidence:scope="incident"` | `fimi-evidence:claim-type="appearance"` |
| The available evidence does not establish common direction. | `fimi-evidence:scope="operation"` | `fimi-evidence:claim-type="coordination"` |
| The operator remains unknown. | `fimi-evidence:scope="campaign"` | `fimi-evidence:claim-type="attribution"` |

Use separate judgments for the authenticity of the notice and whether it influenced an audience. Record source reliability and information credibility with [Admiralty](../admiralty-scale), and likelihood and analytic confidence with [estimative language](../estimative-language). Document source dependence for each contribution to a judgment. A publisher may reuse a photograph and independently obtain an interview.

The vocabulary is a MISP application of the evidence questions discussed by [Gouliev and Spillane (2026)](https://doi.org/10.3389/fcomm.2026.2006858).
