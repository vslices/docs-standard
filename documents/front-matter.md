# Document front-matter

This document defines the current semantic identity and explicit documentary relationships carried by a VSlices Document artifact.

It is intentionally smaller than the front-matter explored in `vslices/docs`. The research surface remains evidence and design history; fields are promoted here only when the executable authoring model gives them a demonstrated responsibility.

## Current persisted identity

A newly created Document persists its artifact family, Document type, and the concrete semantic subject it explains. Documents with justified direct relationships also persist `metadata.relates`:

```yaml
---
artifact:
  kind: document
  type: context
  target: Alive ERP — identity, accounts, and tenancy
---
```

The same shape applies to every Document type. For example, a Structure Document changes only the type:

```yaml
---
artifact:
  kind: document
  type: structure
  target: Alive ERP — identity, accounts, and tenancy
---
```

### `artifact.kind`

Identifies the artifact family.

For the artifacts governed by this directory its value is `document`.

The artifact carries this value because the Markdown file must remain self-describing independently of its filename or location.

### `artifact.type`

Identifies the stable Document type whose vocabulary is resolved through the installed Docs Standard.

The artifact persists the type identity, not the type definition.

For example, `artifact.type: context` allows Tooling to resolve the Context definition and recover its root question, descendants, admitted scopes, and other type-owned semantics from the installed standard.

### `artifact.target`

Identifies the **concrete subject explained by this Document**, at the granularity justified by the continuity being documented. The target may be a domain context, process, concept, capability, initiative or another meaningful subject; its name does not require the whole containing domain to be documented.

New Documents must declare a nonempty, human-understandable target whose referent is sufficiently distinguishable in the documentation workspace. Existing Documents without a target remain readable as legacy instances and should be assigned a target when reviewed or materially edited; missing target is not evidence that their subject is unknown.

`artifact.target` does **not** declare that the Document covers its subject exhaustively, that the subject is an architectural bounded context, that the target has a particular hierarchical parent, or that the same target cannot be explained by Documents of different types.

The target expresses **semantic referent**, not artifact identity, filesystem location, or the complete definition of its subject. Target naming alone is not a stable global identifier. If two names are ambiguous, clarify them using the relevant context in their value or accompanying documentation instead of silently merging subjects.

`artifact.scope` remains deferred: it would classify the kind, nature or scale of `artifact.target`, rather than how broadly or deeply a Document answers its root question. Do not invent scope values merely to introduce a target.

The target of a concrete Document is not automatically the target of a Continuity Path instance, even when both participate in the same continuity. A Path can connect Documents about multiple subjects.

## Explicit documentary relationships: `metadata.relates`

`metadata.relates` is a **persisted documentary contract**, not an experimental annotation. Its purpose is to make semantically justified dependencies and influences discoverable so readers and tools can identify **candidates for review when knowledge changes**. A Document without known justified direct relations may omit the field; do not invent edges merely to fill it.

For Markdown Documents in one documentation workspace, the minimal supported representation is:

```yaml
---
artifact:
  kind: document
  type: consistency
metadata:
  relates:
    - target: ../vocabulary/identity.md
      relation: depends-on
      reason: The account rule relies on the meaning of identity defined there
---
```

Each entry must preserve:

- **`target`**: a nonempty, resolvable POSIX-style relative path to an existing Document in the same documentation workspace. Resolve relative to the source document's directory. Do not use an absolute path, remote URL, or an unresolved placeholder as a valid local relationship.
- **`relation`**: a nonempty semantic predicate describing the relationship **from the declaring document to the target**. The vocabulary remains open; distinguish a directional dependency or constraint from mere topical relatedness. Do not assume symmetry or transitivity.
- **`reason`**: a nonempty explanation of the particular knowledge that justifies this relation. The reason must identify a meaningful aspect of the relationship rather than restating the predicate. Trace its source or decision where evidence is available.

A path is a **locator**, not immutable artifact identity. When moving or renaming documents, update their incoming relationships and verify resolution. A future reference model may add stable artifact identifiers without invalidating the responsibility to preserve relationships.

Validate syntactic presence and local target resolution separately from semantic justification. A working link does not prove that a relation is true. Tags may help discover shared topics, but **a shared tag is not a relation edge**.

A change in one Document can justify examining directly related Documents as **impact candidates**, recording the relationship and reason for review. Do not assert that every candidate is affected, automatically propagate along arbitrary relations, or treat documentary traversal as an established causal impact algorithm.

## Question identity

The front-matter does not list the questions materialized in the Document.

Each materialized question carries its own stable question identity in Tooling-managed hidden metadata next to its answer. The visible question text is resolved from Docs Standard and is not semantic identity.

This gives the artifact two complementary identity layers:

```text
front-matter
  -> what Document type is this, and what concrete subject does it explain?

question metadata
  -> which questions from that type are materialized?
```

Neither layer should duplicate the vocabulary owned by Docs Standard.

## Authority classification

The broader front-matter explored during research is classified as follows for the current authoring model:

| Field | Current status | Authority / reason |
| --- | --- | --- |
| `artifact.kind` | persisted | Artifact family identity required for a self-describing file. |
| `artifact.type` | persisted | Stable reference to a Document definition owned by Docs Standard. |
| `artifact.scope` | deferred | Semantic metadata may be useful, but the authoring need and transition have not yet been demonstrated. Admitted values remain type-owned vocabulary. |
| `artifact.target` | persisted for newly authored Documents | Identifies the concrete semantic subject explained; legacy instances without it remain readable pending review. |
| `artifact.language` | deferred | Potential artifact metadata; not required to reconstruct the current progressive Document state. |
| `metadata.status` | deferred | Lifecycle semantics should be introduced from a real lifecycle case. |
| `metadata.relates` | persisted when justified relations exist | Direct, reasoned documentary edges with a locally resolvable relative target enable navigation and impact-review candidates; the path is a locator, not immutable identity. |
| `document.question` | derived, not persisted | The root question is owned by the Document definition in Docs Standard. Persisting its text would create a second source of truth. |
| `tooling.schema.version` | deferred | Introduce only when the persisted artifact schema actually needs versioned interpretation or migration. |
| `tooling.template.*` | not part of the current model | Progressive Documents are not instances of a rigid template. Tooling materializes the currently traversed question surface. |

Deferred does not mean rejected. It means the current evidence does not justify making the field part of the required persisted contract yet.

## Invariants

1. A newly authored VSlices Document must identify its artifact family, Document type, and concrete semantic target without relying on its filename, path, visible heading text, or current Docs Standard wording.
2. Docs Standard owns Document vocabulary: type definitions, stable question ids, question text, question relationships, admitted scopes, and other type-specific constraints.
3. Tooling owns the authoring and materialization mechanism.
4. Visible question text is not durable identity.
5. The root question must not be copied into front-matter when it can be resolved from `artifact.type`.
6. A question block must not repeat Document type identity when the artifact front-matter already establishes it.
7. Adding ordinary questions or changing question wording in Docs Standard must not require rewriting the artifact front-matter schema.
8. Fields should be promoted into persisted front-matter only when a real authoring or reconstruction requirement needs them.
9. Justified direct Document relationships must be represented through `metadata.relates`; all referenced local targets must resolve and every edge must have a meaningful semantic predicate and reason.
10. The absence of known justified relations must not be filled with speculative edges; relationship traversal indicates review candidates, not established causal impact.
11. `artifact.target` is not a replacement for `metadata.relates[].target`: the former identifies what the source Document explains, while the latter locates a related Document.
12. Do not infer exhaustive domain coverage, a hierarchical parent, or a technical boundary from a target name.

## Compatibility

Early experimental Documents encoded the Document type repeatedly inside Tooling-managed question or placeholder comments.

Tooling may continue to read that representation as a compatibility bridge, but newly materialized Documents should use front-matter for family/type and target reference, keeping question metadata limited to stable question identity. Existing documents without `artifact.target` remain readable; assigning and validating a concrete target is an authoring migration, not an assertion that current Tooling already implements it.

Compatibility syntax is a Tooling concern, not normative Document vocabulary.
