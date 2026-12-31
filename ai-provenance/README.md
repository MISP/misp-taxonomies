# AI provenance

Tag the attribute that identifies the artifact under assessment. For a file, use
its hash when available. Scope the tags to that artifact, even when the event
also contains the original and several derivatives.

Use one `generation` value when the role of AI is supported. Add as many
`content` and `basis` values as apply. Record the source, relevant segment,
validation results and limitations in a comment or linked evidence. Use
`misp:confidence-level` to express analyst confidence separately.

## Worked examples

A recorded video has a synthetic voice-over. The publisher disclosed the change
and supplied the corresponding generation record. Tag the final video's hash
with the following machine tags.

- `ai-provenance:generation="composite"`
- `ai-provenance:content="audio"`
- `ai-provenance:basis="disclosure"`
- `ai-provenance:basis="generation-record"`

The video track and original recording receive no AI label from this claim. If a
separate audio file is available, assess it independently. Use MISP object
references to identify which action created each output and which inputs it used.

If only a detector flagged a picture, use `ai-provenance:basis="detector"` and
`information-origin:uncertain-origin`. Omit `generation`. A detector score
does not establish the model, authorship, intent or authenticity of the content.

## Related taxonomies

- [information-origin](../information-origin/) records a broad origin assessment.
- [ai-computer-assisted](../ai-computer-assisted/) describes the creation and review
  of the intelligence package itself.
