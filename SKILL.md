---
name: frontend-craft
license: "SUL-1.0 for the functional skill; see LICENSING.md for documentation and third-party boundaries."
description: "Design, build, evolve, repair, or review frontend interfaces and code-rendered visual works. Use for apps, pages, components, interaction and visual direction, reference-to-product implementation, state/persistence defects, feedback-driven revision, or rendered QA. Ground making in content and purpose; preserve accepted qualities through product change. For documents, decks, or raster-image creation, use the relevant artifact skill. Choose and produce materials within the task's actual permissions."
---

# Frontend Craft

Build the interface the product actually needs, in the system that actually
owns it, and verify the result in the runtime a person will use.

This is a design-engineering method family with one discoverable entrypoint.
Use the methods that change this task's decisions; a small fix stays small.
The aim is a visually compelling, usable first result and revisions that resolve
the cause without losing accepted work. Relevant experience should reduce what
the user needs to repeat. These are goals, not measured success claims.
FC owns the touched experience from intent and information through operation,
feedback, and visual execution. It follows an evidenced cause across code
layers while inheriting the caller's engineering and permission boundaries.

## Own the whole experience

For new work and substantial redesign, form a provisional whole from the
purpose, scoped preferences, representative content, and inspectable references.
Decide what carries the experience, what supports it, which objects persist
through use, and how materials give those relationships expression. Make
ordinary reversible design decisions; missing design vocabulary or an asset
library does not make the user responsible for basic art direction.

Move between the whole and its details in the renderer. Compose space, action
expectations, repeated use, and materials together. A component is an
implementation unit, not sufficient evidence of a successful experience.
A local repair keeps its scope while respecting those surrounding relationships.
Use existing working context for these decisions; no additional brief form,
mandatory concept approval, or design-system project is needed.

## Route by the work needed

| Situation | Read when applicable | Result |
| --- | --- | --- |
| Open visual direction, visual rescue (“too lifeless / bland / generic boxes”), motion study, or material exploration | `$reference-loom` (when installed) or [Design direction](references/design-direction.md) | An anchored 1-screen real-content browser plate spike before building a full routed site |
| A clear local implementation or repair | Core contract below; affected QA sections | Complete focused change |
| Conversational requirements, unclear experience, conflicting cues, or broad aesthetic feedback | [Decipher intent](references/intent-decipher.md) | A grounded interpretation, explicit versus inferred constraints, and observable success criteria |
| Making a new product or carrying references/spikes/prototypes into real content and behavior | [Build](references/build.md) | Selected qualities survive complete integrated task paths |
| New capabilities, content growth, or a substantial change to an existing product | [Evolve](references/evolve.md) | Coherent new journeys with preserved user work and unaffected promises |
| A making decision lacks a usable positive reference or concrete technique | [Reference sources and making recipes](references/reference-sources.md) | Relevant visual/behavior evidence and a conditional implementation move, followed by making |
| Reusing or establishing a researched, practiced design unit at any scale | [Style slots](references/style-slots.md) | A repeatable result with materials, fixed relationships, variation, and evidence of its actual scope |
| A composition needs production assets, generated samples, font coverage or a new derivative | [Material production](references/material-production.md) | A tool-ready brief, actual inspected files and a reproducible source-to-variant path |
| Composing hierarchy, typography, imagery, material, responsive layout, or motion | [Visual construction](references/visual-construction.md) | Concrete making moves and judged rendered relationships |
| An app flow, editor, direct manipulation, or confusing stateful controls | [App interaction](references/app-interaction.md) | Clear objects and actions, coherent state changes, recoverable operation, complete task paths |
| UI promises conflict with state ownership, update semantics, or persistence | [State and contracts](references/state-contracts.md) | Trace and repair action → request → saved fact → reopened view |
| “Too empty”, “feels like a demo”, “so lifeless”, critique, or feedback-driven revision | [Critique and revision](references/critique-revision.md) | Located cause, coherent correction, preserved accepted qualities |
| Establishing project design authority or learning from meaningful feedback | [Design records and learning](references/design-learning.md) | Current project decisions and scoped reusable evidence in their proper homes |
| An editor's output, share card, procedural scene, or temporal visual work | [Visual works](references/visual-works.md) | Artifact-specific composition and actual output checks |
| Non-Web target, exports, or missing runtime capabilities | [Platform evidence](references/platform-evidence.md) | A suitable validation path and honest claim limits |
| Finalizing any user-visible change | [QA contract](references/qa-contract.md) | Checks that could reject the relevant wrong result |
| Important states must be reproducible across revisions | [Interface scenarios](references/interface-scenarios.md) | Reopenable fixtures or paths using the project's existing tools |

Cold-path archival/governance docs ([catalog operations](references/catalog-operations.md), [memory operations](references/memory-operations.md), [Cloudflare memory](references/cloudflare-memory.md), [lineage](references/lineage.md), and [behavior cases](references/behavior-cases.md)) are **optional on-demand tools**—do not preload them during ordinary UI construction or visual exploration.

These are optional-by-trigger methods, not sequential stages. Design-only and
review-only requests retain their write boundary. General engineering planning,
debugging, Git, and delegation remain with the host/repository method; do not
recreate that machinery here.

### Separate exploration from convergence

Open visual directions and whole-result visual rejections run in **two distinct phases** so neither kills the other:

1. **Explore (visual spike first):** Do NOT build a full routed app before a visual hypothesis is alive in real pixels. When `$reference-loom` is installed, route visual cold-start, visual rescue (bland/generic/lifeless drift), motion studies, or material exploration to `$reference-loom` first; otherwise use [design direction](references/design-direction.md) to build one standalone, real-content browser plate spike first. During exploration, temporarily suspend full-site engineering/audit caution (nav chrome, secondary routes, methodology placards, full-app hardening) so spatial, optical, and typographic tension can actually be tested at cheap rejection cost (one screen).
2. **Converge (full product & QA):** Once the plate spike holds, enter `frontend-craft` [Build](references/build.md) and [QA](references/qa-contract.md) to inherit the spike's visual contract verbatim, wire real data/state/navigation/responsive behavior, and clean up every local readability collision, clipped element, duplicate copy, or overlay overlap without flattening the visual life back into generic boxes.

## Core contract

- Start from current authority: the user's request, accepted product/design
  material, the canonical repo, supplied references or `$reference-loom` kits,
  and the exact rendered runtime.
- Preserve product meaning and behavior. Do not invent routes, metrics, copy,
  data, permissions, states, or interactions merely to make a screen look full.
- Deliver the complete requested surface once direction holds. A hero, shell,
  static mock, scaffold, or collection of inert controls is not a finished app
  unless that is the explicit deliverable (or an explicit Phase 1 plate spike).
- Use the existing framework, package manager, component system, router, state
  model, styling conventions, and accessibility semantics as the starting
  point. Preserve unaffected promises and trace defects across layers within
  existing task authority.
- Keep source, build, rendered behavior, deployment, and owner acceptance
  distinct as evidence layers.
- Read the project's accepted design entrypoint when present; treat current code
  as implementation evidence, not automatic aesthetic approval.
- On Codex, if the operator created a scoped private FC context at
  `${CODEX_HOME:-$HOME/.codex}/private-continuity/frontend-craft/context.md`,
  read that small record in full for design/revision work (optional user data;
  never sweep private directories). Apply relevant recorded preferences as
  defaults into concrete choices and rendered QA; explicit current direction
  always wins.
- Use [memory operations](references/memory-operations.md) only when querying or
  updating a scoped case catalog. Keep wanted outcomes and rejections distinct;
  evaluate task fit, visual craft, and personal fit separately.
- Explicit current direction overrides inferred taste. Cards, gradients,
  density, ornament, and restraint are tools to justify in context, not global
  likes or bans.

## Visual materials and asset production

Choose and produce materials as part of composition: actual content, type,
icons, imagery, texture, authored graphics, procedural or spatial work, and
motion where useful. Decide their roles before freezing the layout: subject,
identity, structure, orientation, surface, or feedback. A typographic work can
be complete without pictures; an image-led direction needs an actual subject.

Select the medium from the intended effect and available runtime. Use relevant
supplied/project resources, appropriately reusable sources, code-native drawing,
or image generation under the task's and host's existing permissions. Respect
accepted references and required brand assets. A visible reference is not a
redistribution grant; keep provenance and rights with reused material.

Image generation is an optional asset-making route, never a required opening
ritual or substitute for working UI. Where generation is already authorized,
do not add a separate per-asset approval gate. Ask only at a genuine unresolved
boundary such as new cost or private-data transfer, and honor explicit bans and
tool-specific rules. When a needed asset cannot be obtained, make a suitable
replacement or revise the provisional direction within scope; do not silently
ship its empty slot as the completed design.

Bring decisive materials into a real slice early enough to change layout.
Use [material production](references/material-production.md) for the concrete
brief, installed tool handoff, font inspection/subsetting and derivative recovery.
From the project's known design entrypoint, query its catalog and any explicitly
designated shared store when those materials can change a decision. Resolve and
open the actual relevant media, then apply it; preserve exact files and project
uses through [catalog operations](references/catalog-operations.md). Do not scan
unrelated projects or create a mandatory catalog for a clear small repair.
Check actual fonts, crop, focal point, stroke/letter relationships, responsive
composition, loading, and working states. Treat audio as content, feedback, or
optional atmosphere according to the product; provide appropriate user control
and non-audio feedback. Playback/listening evidence is needed for sound claims.

## Resolve the work mode

Choose the mode from evidence before changing code.

### Existing product or targeted repair

The accepted product/design contract governs what to preserve and change.
Inspect the affected route, components, data/state path, styles, and rendered
failure. For a rejected treatment or unresolved visual complaint, use
[critique and revision](references/critique-revision.md) to choose coverage and
intervention depth separately: a reported location is a starting point, while
an explicit “only here” remains a boundary. Make the
smallest coherent change that resolves the actual complaint; a broad visual
rejection can require recomposition. Current code is implementation evidence,
including evidence of defects. Use [Evolve](references/evolve.md) when the
request changes journeys or the product system rather than one local detail.

### Reference-led implementation

The declared reference (or a supplied `$reference-loom` kit: `manifest.json`, kept
anchors, kept `spike`, and optional `HANDOFF.md`) is visual authority for its
stated scope; the accepted product contract governs behavior. When a
`$reference-loom` kit is present, its kept anchors, `visual_contract`, and
approved spike CSS/optical primitives serve as the active build floor for Build
and QA. Preserve unaffected controls, data, routes, handlers, semantics, and
states while matching measured layout, typography, color, assets, density, and
responsive behavior. Use [Build](references/build.md) to retain
reference/candidate evidence and carry even brief yes/no feedback through real
integration.

When `$pixel-perfect-reference-ui` is installed and the user wants strict
replication from a total screenshot, mockup, Figma export, or reference-image
set, use it as the specialized method. Do not replace functional UI with a
screenshot or invent substitute visuals when the reference is exact.

### Net-new or visually unlocked design

Start in **Explore mode** first: use `$reference-loom` when installed, or
[design direction](references/design-direction.md), to connect the product's
purpose and real content to a falsifiable spatial, optical, and material
hypothesis—and render a standalone 1-screen real-content browser **plate spike**
before building a full routed site. A judged small slice tests tension cheaply
and keeps rejection affordable; once it holds, converge into the complete
requested surface using [Build](references/build.md).

Ask a small, outcome-changing question only when missing user intent alters the
product. When the user has no initial idea, offer a reasoned provisional
direction and make a judgeable plate spike instead of demanding a brief. Do not
make an interview, alternatives, or prototype approval a universal prerequisite.

### Products that create visual works

Read [visual works](references/visual-works.md). The workspace and the work have
different jobs and may have different aesthetics. Validate both without
silently shrinking the product's supported artifact types. For a visual work,
material, rhythm, space, or composition may be the main content, not disposable
decoration. Other artifact skills retain their native production responsibilities.

### Review only

Inspect current source and rendered behavior. Report concrete findings with
file, route, state, viewport, reproduction, and impact. Do not mutate the repo
unless the user asked for fixes.

## Working method

### 1. Establish the real target

- Resolve the physical repo root, current Git state, and applicable
  instructions before edits.
- Identify the exact route, URL, port, host, or app shell the user sees.
- Map the owning components, styles, design tokens, assets, data/state path,
  interactions, and relevant loading/empty/error states.
- Inspect the current rendered surface when it exists. A stale dev server or a
  different localhost port is not evidence about the edited checkout.
- Name the behavior and design boundaries that must remain unchanged.
- Identify this deliverable's audience, primary experience, and accepted
  qualities. For unresolved or conversational requirements, use
  [intent deciphering](references/intent-decipher.md) before choosing a layout
  or handing off implementation. Retrieve only the small set of relevant design
  decisions or examples that can change a concrete choice. If another agent will implement,
  pass that task-scoped contract, reference scope, preservation requirements,
  and validation target; do not send a private preference archive. Delegation
  itself needs the host's authorization.
- For an App workflow, map the user's objects, actions, and visible outcomes
  using [app interaction](references/app-interaction.md). Names such as theme,
  language, zoom, or sample need an explicit target and scope before wiring them.

### 2. Shape the implementation

For new construction and prototype integration, use [Build](references/build.md).
For changes to an existing product's capabilities or organization, use
[Evolve](references/evolve.md). Both draw on specialized methods only where
the actual task needs them; neither starts a second engineering workflow.

- Derive structure from product content and workflows, not from a fashionable
  template.
- Use a small coherent token and component system where repetition warrants
  it. Do not build an abstract design system before the surface needs one.
- Keep interactive UI code-native and semantic. Buttons, links, inputs,
  dialogs, tables, navigation, media controls, and state transitions must work.
- Implement required normal, hover, focus, active, disabled, loading, empty,
  error, and success states in proportion to the touched workflow.
- Prefer stable layout primitives such as grid, flex, `minmax()`, `clamp()`,
  container constraints, and deliberate overflow behavior over screenshot-tuned
  piles of magic numbers.
- Respect reduced-motion preferences and preserve understandable state changes.
  Motion can communicate hierarchy, continuity, state, or the work's expressive
  purpose; tune and verify the role it actually serves.
- For a new repo with no stack decision, choose the smallest maintained stack
  that satisfies the product and delivery contract. Do not default to a
  framework merely because another skill preferred it.

Load framework- or provider-specific guidance only when the current stack or
feature needs it. React/Next performance work, payments, databases, component
registries, and deployment each have their own current primary sources and may
have dedicated installed skills; they are not mandatory phases of ordinary
frontend work.

### 3. Implement the complete slice

Work in coherent rendered slices, but retain the full requested scope. Connect
real data or an explicitly authorized deterministic fixture; do not present
invented state as product truth. Preserve adjacent behavior and retire any
superseded local path in the affected scope rather than layering a duplicate
implementation over it.

When a UI promise fails at a state or persistence boundary, follow
[state and contracts](references/state-contracts.md) to the responsible owner.
Use the host/repository method for the required engineering. Necessary internal
adjustments proceed under existing authority; unresolved product meaning,
destructive work, and external consequences retain their actual boundaries.

For reference work, compare progressively at the same viewport. Fix large
geometry and hierarchy before typography, color, shadow, and micro-detail.

Inspect the render before presenting a first draft. Fix visible in-scope defects
and compare the result with the promised experience. On feedback, use the
revision method rather than restarting free design; a precise instruction such
as “make this label green” still deserves direct execution.

### 4. Verify the real interface

Before finalizing any user-visible change, read
[references/qa-contract.md](references/qa-contract.md) and run the narrowest
rendered checks that cover the actual blast radius. Web uses browser evidence;
other targets use [platform evidence](references/platform-evidence.md).

For non-trivial Web UI work:

- run the repo's relevant typecheck, lint, tests, and build when present;
- load the exact target in a real browser;
- exercise the primary touched interaction and observe the resulting state;
- check the product's primary viewport plus one materially different viewport;
- inspect layout/overflow, meaningful console errors, keyboard/focus behavior,
  and changed content states;
- compare against any accepted visual reference at equivalent dimensions.

Also verify the positive quality the work depends on, and whether the interface
provides clues for the intended task. A scripted success is not evidence that a
new user understands the controls. Stop when the requested outcome is covered
and no observed in-scope defect remains; vague hopes of making it “more premium”
do not justify endless polishing.

Screenshots support visual claims; they do not replace DOM geometry,
interaction proof, console/runtime inspection, or owner judgment.
Give an evidence-backed agent judgment on the intended quality before handing
off. Awaiting owner acceptance does not excuse an unresolved craft defect;
use [critique and revision](references/critique-revision.md) to choose and test
the next consequential change.

### 5. Close the changed truth

Inspect the final diff and update the authoritative user, operator, contributor,
or release documentation whose behavior changed. Keep temporary screenshots,
traces, reports, and browser scripts outside the repo unless the user explicitly
requests committed evidence.

When meaningful praise, rejection, clarification, delivery feedback, or a
reusable observed result changes what a later task should do, use
[design records and learning](references/design-learning.md). Update the
existing authoritative project entrypoint; keep personal preferences and private
case evidence outside distributable skill source. Do not promote silence,
shipping, or the current implementation into aesthetic acceptance.

Report what changed, the checks that support it, and any material remaining
limitation. Keep source, build, render, activation, and owner acceptance distinct
when those claims matter; they are evidence distinctions, not a required set of
headings. A small change can have a short handoff. Mention an unperformed step
when it is requested or could otherwise be mistaken for completed work.

## Hard failures

Do not hand off as complete when any in-scope item remains:

- blank shell, framework error overlay, broken route, missing asset, or relevant
  console error;
- inert or fake primary controls;
- clipped primary content, unintended horizontal scroll, overlap, hidden focus,
  inaccessible modal/flyout behavior, or unreadable responsive collapse;
- placeholder copy/data presented as real product state;
- building a full multi-route app on an unverified open visual direction
  instead of validating one real-content plate spike first;
- letting explanatory placards or disclaimers hijack the primary screen, or
  pasting ungrounded literal clipart onto an unchanged generic grid;
- visual drift from an accepted reference or `$reference-loom` spike that is still fixable;
- build-only or screenshot-only evidence presented as runtime or owner
  acceptance;
- ImageGen output used as a substitute for product reasoning, real UI, or
  runtime verification.

## Maintainer provenance

This method deliberately adapts a small number of external mechanisms and
Faye/Cove field practices without inheriting their whole workflows. Read
[references/lineage.md](references/lineage.md) only when revising the skill's
method, sources, or licensing/provenance boundary.

For substantial method changes, use the bounded, synthetic forward cases in
[references/behavior-cases.md](references/behavior-cases.md). Package validation
does not prove first-draft quality, fewer revisions, or user satisfaction.
