# Spec-Driven Development Framework

Spec-Driven Development Framework is a software development approach where the specification is the **primary artifact** and implementation is derived from it.

Instead of starting with code, teams start by clearly defining:
- the problem and related domain knowledge — concept
- entities (optional) - logical objects and their behavior
- expected behavior between entities (optional)
- specific desired implementation (optional)
- testing scenarios (optional)

Then humans or AI tools use that specification to generate, implement, test, and evolve the system.

> **The spec is the single source of truth. Code is an implementation of the spec.**

The specifications are defined as a set of **Markdown files with YAML front matter**, organized into folders based on their domain packages.

The file structure give users strong control over the implementation process.
They can choose how much detail to include, and this can be done separately for each package.

---

## File Naming Convention

```
{type}-{name}
{type}-{layer}-{name}     ← for component and test types
```

**Separator rules:**
- `-` (hyphen) separates structural parts: `type`, `layer`, and `name`
- `_` (underscore) joins words within a single part
- `name` must never contain a hyphen — use underscores for multi-word names

---

## File Organization

Files are organized into folders by **package** (bounded context). A **package** is a direct child folder of `specs/`. Folders *inside* a package are **groups** — sorting only; they do not get their own package identity or `concept-*` entry point. When a spec file is not clearly owned by any single package, it lives directly in the root `specs/` folder.

**Cross-package placement rule:** If a spec applies to more than one package and has no clear primary owner, place it at the root `specs/` level, regardless of type. A named folder directly under `specs/` is a package, not a catch-all for cross-cutting files.

**Package entry point:** In every package, start by reading `concept-{package}` at the **package root** (the concept named after that package). It is the overview of the package’s purpose and approach; other specs in the package — including those in groups — should be read after it.

**Groups:** Optional nested folders under a package organize related specs (e.g. by capability area). Groups may nest. They are not packages: the owning package is always the first path segment under `specs/`.

**Promotion:** When a group becomes its own capability, move it to `specs/{new-package}/` with its own `concept-{new-package}.md`.

```
specs/
  glossary-{term}.md                     ← cross-package: no single owner
  {package}/
    concept-{package}.md                 ← package entry point: read first
    concept-{name}.md
    entity-{name}.md
    flow-{name}.md
    component-{layer}-{name}.md
    test-{layer}-{name}.md
    {group}/                             ← sorting only; nestable
      entity-{name}.md
      flow-{name}.md
      component-{layer}-{name}.md
      test-{layer}-{name}.md
```

`specs/` holds definition Markdown only (`*.md`). Never put source, DDL, scripts, tests, or other code under `specs/`. Implementation lives under `app/…` and, when virtualization is used, `infra/<service>/<stack>/`.

---

## YAML Front Matter

Every file contains the following YAML parameters:

```yaml
---
package:    string        # package root name (first path segment under specs/) or empty; never a group path
type:       string        # see File Types chapter
layer:      string        # only for component and test — see layers in each type
name:       string        # semantic name only, words joined with underscores
version:    string        # semver e.g. 1.0.0
status:     string        # draft | review | approved | deprecated
tags:       []string      # free-form tags for categorization
---
```

---

---

### Version

The `version` field tracks the evolution of a spec file using **semantic versioning** (`MAJOR.MINOR.PATCH`). It reflects changes to the specification itself, not to the implementation.

New files start at `1.0.0`.

| Segment | Bump when |
|---|---|
| `PATCH` | Typos, wording clarifications, reformatting — no semantic change |
| `MINOR` | New content added: new attributes, new acceptance criteria, expanded behavior — backward-compatible |
| `MAJOR` | Breaking change: renamed or removed fields, changed invariants, altered contracts that invalidate existing implementations |

Spec version is independent of any implementation version. A component built against `entity-{name}` at a specific version should reference that version explicitly in its own documentation if version pinning matters to the team.

---

### Status

The `status` field describes the **review and approval state** of a spec file. It governs whether a spec is safe to implement against.

| Status | Meaning |
|---|---|
| `draft` | Work in progress. Content is incomplete or actively changing. Do not implement. |
| `review` | Ready for team review. Content is complete but not yet approved. |
| `approved` | Reviewed and agreed upon. Safe to implement. |
| `deprecated` | No longer active. Superseded by another spec or removed from scope. |

**Valid transitions:**

```
draft → review → approved → deprecated
draft → deprecated   (abandoned before approval)
approved → draft     (major rework required)
```

A spec should only be implemented against when its status is `approved`. Referencing a `draft` or `review` spec in a `component` is permitted during active development but must be resolved before that component reaches `approved` status itself.

---

## File Types

Each file belongs to a specific type that determines the information it contains and its relation to other files.
See the list of all file types and their layering:

| Type | Question answered | Technology-agnostic? | Cross-entity? |
|---|---|---|---|
| `glossary` | What does this specific term mean? | ✅ | ✅ |
| `concept` | What should we know about this topic, and where does it apply? | ✅ | ✅ |
| `entity` | What is this object and how does it behave alone? | ✅ | ❌ |
| `flow` | What happens across entity boundaries? | ✅ | ✅ |
| `component` | How is this implemented in a specific layer? | ❌ | — |
| `test` | How do we verify the spec is correctly implemented? | ❌ | — |

**File Types Layering**
```
glossary         ← term definitions, domain vocabulary
concept          ← scoped domain knowledge in typed statements (may reference glossary)
  └── entity     ← domain model, implementation-agnostic
       └── flow  ← cross-entity logic, policies, usecases
            └── component-{layer}  ← concrete implementation per layer
            └── test-{layer}       ← verification of spec per layer
```

Each layer depends on the ones above it. A `component` implements `entity` and `flow` definitions. A `flow` references `entity` definitions. An `entity` may reference `concept` files for statements it applies or shared terminology. A `concept` or `entity` may reference `glossary` entries for precise term definitions.

All the file types are defined in the following subchapters.

---

### `glossary`

**Question it answers:** *What does this specific term mean in this domain?*

Provides precise, unambiguous definitions for individual terms, abbreviations, or business vocabulary used across one or more packages. A glossary entry contains only meaning — no behavior, no pattern, no architectural rationale, no technology references. It is the most foundational spec type: everything else may reference it, but it references nothing.

**Distinction from `concept`:** A `concept` gathers related statements about a domain topic. A `glossary` entry defines what a word or phrase means in this domain — nothing more.

**Use for:**
- Business jargon or abbreviations that need a canonical definition
- Terms that appear in multiple packages with the same precise meaning
- Domain vocabulary that cannot be inferred from common usage

---

### `concept`

**Question it answers:** *What should we know about this topic, and where does it apply?*

A concept brings together related statements about a domain topic within a defined scope. It can describe what is true, what guides decisions, what must hold, what approach can be reused, or how something works.

A concept is completely technology-agnostic — it must never reference specific databases, storage engines, programming languages, frameworks, or any other implementation technology. How the concept is realized in a specific stack belongs in a `component` spec.

**Use for:**
- Package overviews — each package has a `concept-{package}` file (named after the package) that is the first file to read in that package
- Domain facts, principles, and policies shared across entities
- Reusable approaches and explanations of how they work

#### Concept attributes

Use the shared YAML front matter. Write the concept attributes as second-level headings in the Markdown body:

| Attribute (heading) | Required? | Description |
|---|---|---|
| `summary` (`Summary`) | Yes | What the concept describes. |
| `scope` (`Scope`) | Yes | Its semantic boundaries: where it applies and what it excludes. |
| `statements` (`Statements`) | Yes | One or more related conceptual statements. |
| `implications` (`Implications`) | No | Consequences derived from existing statements. |

Use the optional [References](#file-references) chapter or inline links for related specs. Statement `Sources` record provenance or evidence for a specific statement.

#### Statement attributes

Under `## Statements`, place the statement ID in a standalone HTML anchor (`<a id="statement_id"></a>`), then leave a blank line before the third-level heading named for the statement. Use bold labels for the remaining fields.

Link to a statement in the same document with `[link name](#statement_id)`. The text after `#` must match the anchor ID exactly.

| Attribute (Markdown representation) | Required? | Description |
|---|---|---|
| `id` (`<a id="statement_id"></a>`) | Yes | Stable logical identity, unique within the document. Keep it unchanged when the statement is renamed or reordered. |
| `name` (heading) | Yes | Semantic name that identifies the statement in isolation. |
| `type` (`Type`) | Yes | One primary kind of conceptual knowledge, from the types below. |
| `content` (`Content`) | Yes | One independently maintainable unit of knowledge. Split content that needs to be maintained independently. |
| `rationale` (`Rationale`) | No | Why the statement holds or was chosen. |
| `conditions` (`Conditions`) | No | Applicability, limitations, and exceptions specific to the statement. |
| `sources` (`Sources`) | Conditional | Traceable information origins or evidence. Required when the statement relies on external authority or on evidence; otherwise optional. Cite a link or precise reference that lets readers locate the relevant material. |

#### Statement types

| Type | Fundamental question | Classification criterion |
|---|---|---|
| `description` | What is true? | Describes a fact or characteristic. |
| `principle` | What should guide decisions? | Establishes a general guiding idea without directly defining a testable restriction. |
| `rule` | What must or must not be true? | Establishes a normative, evaluable constraint. |
| `pattern` | What reusable approach solves a recurring problem? | Describes a reusable solution within a particular context. |
| `mechanism` | How does something work? | Explains causal or functional relationships. |

#### Writing statements and implications

- **Define before use.** Define domain terms earlier in the document or link to a glossary entry.
- **Explain simply.** Use short sentences and one idea at a time without losing precision about rules, formulas, or exceptions.
- **Describe processes in order.** Introduce vocabulary first, then number the steps.
- **Derive implications from statements.** Do not introduce independent knowledge in `Implications`. If a consequence needs its own validation, provenance, or maintenance, make it a statement instead.

**Example Markdown body:**

```markdown
## Summary

This concept describes how initial loan terms are measured and set.

## Scope

Applies to initial terms for loans measured by elapsed time. Excludes renewals and calendar-based due dates.

## Statements

<a id="fixed_duration_day"></a>

### Length of a fixed-duration day

**Type:** `description`

**Content:** A fixed-duration day is 24 hours.

**Sources:** [BIPM SI Brochure, 9th edition, Table 8](https://www.bipm.org/en/publications/si-brochure).

<a id="standard_loan_term"></a>

### Initial term for standard loans

**Type:** `rule`

**Content:** The initial loan term must be seven fixed-duration days.

**Rationale:** A fixed term gives borrowers the same amount of time regardless of when they start a loan.

**Conditions:** Applies to standard loans.

## Implications

- A [standard loan's initial term](#standard_loan_term) lasts 168 hours based on the [length of a fixed-duration day](#fixed_duration_day).
```

---

### `entity`

**Question it answers:** *What is this domain object, what does it contain, and how does it behave on its own?*

Describes a logical domain object — its identity, attributes, invariants, and self-contained behavior. Completely independent of any specific implementation technology.

An entity must never define tables, functions, frameworks, or any implementation detail.

**Chapters:**

| Chapter | Purpose |
|---|---|
| `Summary` | Why this entity exists — its role and purpose in the domain. One or two sentences grounding the reader before any detail. |
| `Identity` | What uniquely identifies an instance — a surrogate key, natural key, or composite, described in domain terms only. |
| `Attributes` | All logical fields defined using the standard attribute format (see [Writing Attributes](#writing-attributes)). Domain types only — no implementation-specific types. |
| `Lifecycle` | Explicit list of states and valid transitions, expressed as a state machine. Omit for stateless entities. |
| `Invariants` | Rules that must always be true for this entity in isolation — constraints any implementation must enforce, regardless of caller or context. |
| `Behavior` | Actions this entity performs on itself — the operations it owns. For code these become methods; for business logic these are the responsibilities of whoever owns this entity. |

#### Writing Attributes

Attributes are defined using a YAML map. Each key is the attribute name; nested properties describe it.

```yaml
{attribute_name}:
  type:        {domain_type}
  source:      {source_value}
  constraints: [{constraint}, ...]
  description: {what this attribute represents}
```

**`source` values:**

| Value | Meaning |
|---|---|
| `user-provided` | Supplied directly by the actor initiating the action |
| `system-generated` | Created automatically by the system (e.g. UUID, timestamp) |
| `system-resolved` | Derived by the system from context (e.g. session or parent) |
| `derived` | Computed from other attributes of the same entity |

**Standard constraint vocabulary:**

| Constraint | Meaning |
|---|---|
| `required` | Must always have a value |
| `optional` | May be null or absent |
| `immutable` | Cannot be changed after creation |
| `immutable-once-set` | Cannot be changed after a non-null value is assigned |
| `unique` | Must be unique across all instances |
| `default: X` | Assigned this value if not provided |
| `min: N` / `max: N` | Numeric or length bounds |
| `references X.id` | Logical foreign reference to another entity |

**Domain type vocabulary** (entity layer only — no implementation types):

| Type | Meaning |
|---|---|
| `string` | Text value |
| `boolean` | True or false |
| `integer` | Whole number |
| `decimal` | Fractional number |
| `timestamp` | Point in time (date and time) |
| `date` | Calendar date without time |
| `UUID` | Universally unique identifier |
| `enum(a, b, …)` | Closed set of named values |
| `[]Type` | List of the specified type |
| `map[K]V` | Key-value map |

> The same attribute format is used in `component` specs for schema definitions. At the component layer, `type` uses implementation-specific types (e.g. `varchar(100)`, `timestamptz`, `jsonb`) instead of domain types.

---

### `flow`

**Question it answers:** *What happens across entity boundaries?*

Describes logic that cannot be owned by a single entity — cross-entity rules, lifecycle triggers, policies, and integrations with external systems. Flows are the home of acceptance criteria and multi-entity use-cases.

A flow is completely technology-agnostic — it describes what happens and why, not how it is implemented. No databases, frameworks, programming languages, or infrastructure details belong here; those go in a `component` spec.

**Use for:**
- Lifecycle events that affect multiple entities
- Business policies spanning more than one entity
- Multi-entity interactions and use-cases
- Integration with external systems

**Flow is named by its function, not by entity ownership.** When a flow clearly involves one primary entity, it can be grouped under that entity's name. When ownership is ambiguous, it gets an explicit descriptive name.

**Flow categories (expressed as tags):**

| Tag | Purpose |
|---|---|
| `lifecycle` | Creation, state change, or destruction triggering cross-entity effects |
| `policy` | Business constraint with no single entity owner |
| `interaction` | Multi-entity usecase driven by an actor |
| `integration` | Boundary with an external system |

**Chapters:**

| Chapter | Purpose |
|---|---|
| `Summary` | What this flow does, why it exists, and which entities it spans. |
| `Triggers` | What causes the flow to start — a user action, an external event, a state change, a schedule, or an internal condition. Includes the actor when one is present. |
| `Preconditions` | What must be true before the flow can begin — required entity states, permissions, or data that must exist. |
| `Steps` | The ordered sequence of actions and decisions that make up the flow, naming which entity is affected at each step. |
| `Acceptance Criteria` | Formal, testable conditions that define successful completion. The direct source of truth for test specs. |
| `Error Cases` | What can go wrong, what triggers each failure, and what the expected outcome is. |

#### Writing Acceptance Criteria

Each criterion is written using the **Given / When / Then** format — one criterion per scenario, numbered sequentially.

```
AC-1: <short title>
  Given <the state of the system or context before the action>
  When  <the action or event that occurs>
  Then  <the expected observable outcome>
  And   <additional outcome, if needed>
```

**Rules:**
- Each criterion must be independently testable and unambiguous.
- Write in domain language — no implementation details, no technology references.
- Cover the primary success path first, then edge cases within the happy path.
- Failure paths belong in `Error Cases`, not here.

#### Cross-Package Flows

Flows frequently span more than one package. The `package` field always contains a single string — the **owning package** (package root name), even when the file sits in a group subfolder. Cross-package dependencies are expressed through `references`, not through a multi-valued `package` field.

**Primary-package rule:** Place the flow under the package of the entity whose state is most fundamentally changed by the flow.

When the primary entity is ambiguous, apply these tie-breakers in order:

1. The entity that is *written to* — whose attribute or lifecycle state is mutated
2. The entity that is the *target* of the action, not the initiator
3. The more "downstream" or "owned" entity in the domain model

---

### `component`

**Question it answers:** *How is this implemented in a specific layer?*

A technology-specific **definition** of how entities and flows are realized in a given technical layer. It describes schemas, interfaces, signatures, and behavior in enough detail to generate or implement code elsewhere — it is not a place to store code. Tables, functions, endpoints, and services are specified here as definitions only; actual implementation files live under `app/…` and, when virtualization is used, `infra/<service>/<stack>/`.

**Naming convention:**
```
component-{layer}-{name}
```

**Layers:**

The following are common layers for typical software projects. Each project defines the layers relevant to its domain — this list is not exhaustive.

| Layer | Purpose |
|---|---|
| `db` | Tables, indexes, constraints, database functions, triggers |
| `app` | Application-level services and business logic functions |
| `api` | REST or GraphQL endpoints, request/response shapes |
| `worker` | Background jobs, scheduled tasks |
| `event` | Event definitions, publishers, consumers |

**Contains:**
- Overview of responsibility
- Schema or interface definition
- Functions with signature, logic, and error cases
- Dependencies on other components
- References to entities and flows being implemented
- Optional links to implementation paths under `app/…` or `infra/<service>/<stack>/` (never under `specs/`)

---

### `test`

**Question it answers:** *How do we verify that a flow or entity behaves as specified?*

Defines formal test cases derived directly from acceptance criteria in `flow` and invariants in `entity` files. Test files are the bridge between specification and verification — they make acceptance criteria executable.

**Naming convention follows the same pattern as `component`:**
```
test-{layer}-{name}
```

**Layers:**

| Layer | Purpose |
|---|---|
| `unit` | Isolated tests for a single entity invariant or component function |
| `integration` | Tests spanning multiple components within a layer (e.g. DB functions together) |
| `e2e` | End-to-end tests covering a full flow across all layers |

**Contains:**
- Reference to the flow or entity being tested
- Test cases with input, expected output, and expected errors
- Preconditions and setup requirements

---

## File References

Every file can include a `references` chapter — with list of paths to other spec files that are directly relevant to understanding or implementing the current spec.
Or reference another files directly in the text.

References make the dependency graph explicit and machine-readable, allowing both humans and AI tools to navigate from a definition to its implementation and from an implementation back to its specification.

---

### What to reference

| Type | Should reference |
|---|---|
| `glossary` | nothing (foundational layer; no upward references) |
| `concept` | `glossary` entries it uses; other `concept` files it builds upon (optional) |
| `entity` | `concept` files for applicable statements or shared terminology; `glossary` entries for key terms (optional) |
| `flow` | `entity` files involved in the flow |
| `component` | `entity` and `flow` files it implements; other `component` files it depends on |
| `test` | `flow`, `entity`, or `component` files it verifies |

---

### References Rules

- References are **unidirectional** — a higher-layer spec references lower-layer specs, not the reverse. A `component` references the `flow` it implements; the `flow` does not reference back to the `component`.
- References use the standard markdown links format and the **full path under `specs/`**, including groups when present. Package-root files: `[{package}/{type}-{name}]({package}/{type}-{name}.md)`. Files in a group: `[{package}/{group}/{type}-{name}]({package}/{group}/{type}-{name}.md)`. This maps directly to a file on disk.
- A spec with no meaningful references may omit the chapter or leave it as an empty list.
