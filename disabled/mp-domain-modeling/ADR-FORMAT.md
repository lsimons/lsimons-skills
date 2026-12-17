# ADR Format

## Where ADRs live

Check what the repo already has before picking a location. Never stand up a second, competing decision-record system:

- **`docs/adr/` already exists**: keep using it. Sequential numbering: `0001-slug.md`, `0002-slug.md`, etc.
- **`docs/spec/` (or similarly-named directory) already exists as a numbered/indexed spec corpus**, meaning an `SNN-<slug>.md` naming scheme (or similar) plus an index file listing entries by number and status: record the decision there instead, as a new entry in that same corpus, following its existing numbering, status vocabulary, and index-update convention. Specs already carry the "why did we do this" role in a repo like this; a separate `docs/adr/` would just duplicate it.
- **Neither exists**: default to `docs/spec/`, not `docs/adr/`. Create it lazily, only when the first decision is needed: `docs/spec/S01-slug.md`, `docs/spec/S02-slug.md`, etc., zero-padded to at least two digits.

## Template

```md
# {Short title of the decision}

{1-3 sentences: what's the context, what did we decide, and why.}
```

That's it. An ADR can be a single paragraph. The value is in recording *that* a decision was made and *why*, not in filling out sections.

## Optional sections

Only include these when they add genuine value. Most ADRs won't need them.

- **Considered Options**: only when the rejected alternatives are worth remembering
- **Consequences**: only when non-obvious downstream effects need to be called out

## When a decision changes

The code says _what_ the app does, and stays the source of truth for it. An ADR adds _why_. When the code moves on from an ADR, write a new ADR for the new decision, list the old approach in its Considered Options ("we did this, and dropped it, because..."), and delete the old ADR. Git keeps it. Also delete any ADR that fails the bar below. In a `docs/spec/` corpus with its own status vocabulary, follow that instead: mark the old entry superseded in place and in the index rather than deleting it.

## Numbering

Scan the decision-record directory (`docs/adr/` or `docs/spec/`, per "Where ADRs live" above) for the highest existing number and increment by one. If it has an index file, add a row to it.

## When to offer an ADR

All three of these must be true:

1. **Hard to reverse**: the cost of changing your mind later is meaningful
2. **Surprising without context**: a future reader will look at the code and wonder "why on earth did they do it this way?"
3. **The result of a real trade-off**: there were genuine alternatives and you picked one for specific reasons

If a decision is easy to reverse, skip it: you'll just reverse it. If it's not surprising, nobody will wonder why. If there was no real alternative, there's nothing to record beyond "we did the obvious thing."

### What qualifies

- **Architectural shape.** "We're using a monorepo." "The write model is event-sourced, the read model is projected into Postgres."
- **Integration patterns between contexts.** "Ordering and Billing communicate via domain events, not synchronous HTTP."
- **Technology choices that carry lock-in.** Database, message bus, auth provider, deployment target. Not every library: just the ones that would take a quarter to swap out.
- **Boundary and scope decisions.** "Customer data is owned by the Customer context; other contexts reference it by ID only." The explicit no-s are as valuable as the yes-s.
- **Deliberate deviations from the obvious path.** "We're using manual SQL instead of an ORM because X." Anything where a reasonable reader would assume the opposite. These stop the next engineer from "fixing" something that was deliberate.
- **Constraints not visible in the code.** "We can't use AWS because of compliance requirements." "Response times must be under 200ms because of the partner API contract."
- **Rejected alternatives when the rejection is non-obvious.** If you considered GraphQL and picked REST for subtle reasons, record it; otherwise someone will suggest GraphQL again in six months.
