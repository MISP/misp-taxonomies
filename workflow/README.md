# Four-eyes review

Use the exclusive `workflow:four-eyes` predicate to record the status of an independent review. It can coexist with one `workflow:state` value. The existing `workflow:todo="review"` and `workflow:todo="review-before-publication"` tags describe tasks and do not record a decision.

For example, a team requiring a second analyst before completing an event can use this sequence.

1. The author keeps `workflow:state="incomplete"` and adds `workflow:four-eyes="requested"`.
2. If changes are needed, the reviewer replaces the request with `workflow:four-eyes="changes-requested"`. After revising the event, the author requests review again.
3. On approval, the reviewer replaces the request with `workflow:four-eyes="approved"`. The team can then replace `workflow:state="incomplete"` with `workflow:state="complete"` and retain the approval.
4. After a substantive change, reopen the event, remove the old approval and request a fresh review.

Use local tags for an internal review. Record the reviewer, time and version reviewed in the audit trail or an appropriate analyst note. A tag alone cannot verify the reviewer's identity or bind a decision to an event revision. Publication remains a separate decision.
