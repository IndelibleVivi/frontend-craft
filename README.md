# Frontend Craft

[English](README.md) · [中文](README.zh-CN.md)

![Frontend Craft — an ice-cream-colored pixel atelier.](docs/visuals/banner-canon.svg)

Frontend Craft (FC) is Faye & Cove's design-engineering method family for
frontend interfaces and code-rendered visual works. It is one skill that routes
to focused methods for understanding a request, forming a direction, building,
evolving, repairing, recording, and visually checking real interfaces.

It is for people building or maintaining a real product surface — apps, pages,
components, flows, and the visual works a product produces — including anyone
who wants a design-aware change without a full redesign. It can reuse practiced
design units and does not need generated concept art to begin.

The aim is a visually compelling, usable first result, revisions that fix the
cause without losing accepted work, and less repeated correction as relevant
experience accumulates. Those are design goals, not measured improvement claims.

The English edition is canonical. The [Chinese edition](README.zh-CN.md)
maintains the same capabilities, commands, boundaries, and rights in Chinese.

## What it does

- **Own the whole experience.** Connect composition, action expectations,
  continuous use, and visual materials; make ordinary reversible design
  decisions without requiring a user-supplied component or asset checklist.
- **Use positive making knowledge.** Select references and conditional recipes,
  or reuse practiced [style slots](references/style-slots.md) with their actual
  implementation, materials, conditions, and evidence. Slots can span a whole
  experience or one technique; they do not impose a theme engine.
- **Build from real content.** Create a page, component, app shell, or flow from
  the product's actual content and purpose, not placeholder data or fashionable
  scaffolding.
- **Implement from a reference.** Follow a screenshot, mockup, Figma export, or
  declared visual target while keeping the app's real behavior.
- **Evolve an existing product.** Add a capability or accommodate growth without
  breaking unaffected promises or user work.
- **Repair a specific defect.** Trace a broken UI promise through actions,
  requests, stored facts, and reopened views to its real owner.
- **Revise from feedback.** Diagnose the cause of “this works but feels
  confusing”, “too empty”, or “fix the spacing, keep the artwork”, and preserve
  what was already accepted. Trace related instances of a rejected treatment
  and choose separately how widely to repair and how deeply to recompose.
- **Review only.** Inspect source and rendered behavior and report located
  findings without editing anything.

Methods load only when they affect the current task, so a clear small fix stays
a small fix.

Choose typography, code-native graphics, photography, or other media from the
content and experience; drawing with code is not a fallback after asset search.
Required references and brand assets retain their authority. Produce needed
materials within the task's and host's actual permissions. ImageGen is optional;
existing authorization does not need a second per-asset approval. Explicit
restrictions, new costs, private-data transfer, and tool-specific requirements
still govern. Inspect materials in the real layout and working states.

[Reference sources and making recipes](references/reference-sources.md) connect
problems to concrete moves, examples, and limits. Selected UI UX Pro Max ideas
are incorporated without requiring another installation. Soundings or connected
reference libraries can help with a specific investigation when available;
none is required to start, and no external corpus or private gallery ships here.

### References and materials that can be continued

[Material production](references/material-production.md) connects a concrete
asset brief to the host's installed production tool, actual output inspection,
font coverage and source-to-variant continuation. [Reference recipes](references/reference-sources.md)
include spatial/temporal composition and inspectable source routes; the package
does not claim to have practiced every cited technique.

The offline [catalog helper](references/catalog-operations.md) provides
`query`, `show`, `resolve`, `register`, `validate` and `gallery`. It keeps exact
reference/material revisions, project uses and immutable captures together.
Styles / Palette / Elements combinations are roles over related records;
downloads, adoption and scoped feedback retain different meanings. A generated
project gallery includes its references and needed dependencies, not an entire
shared material store. It is a local tool, with no account or automatic upload.
The generated **Reference desk** connects exact material/result/history links,
side-by-side inspection, real downloads, search and role filters. Detail and
comparison links survive reload; browser Back/Escape return to the live origin.
English/Chinese UI leaves authored record text intact. Compact screens give
previews priority while keeping project uses in an accessible disclosure.

The optional [font helper](scripts/fc_fonts.py) inspects local font metadata,
axes and character coverage and produces WOFF2 plus a derivation manifest from
explicit UTF-8 text inputs. It preserves the original and refuses to overwrite
an earlier output. It requires the optional [fontTools environment](requirements-fonts.txt).
A real OFL Chinese [font specimen](examples/materials/README.md) and a
[synthetic catalog walkthrough](examples/catalog/README.md) make these paths
inspectable. They are technical examples, not expressive showcases.

Start with the [Reference desk project](examples/reference-desk/README.md): an
actual catalogue linking this tool's source, captured states, palette,
practiced interaction relationship and observed project use. Generate its local
gallery from the repository root:

```bash
python3 scripts/fc_catalog.py gallery \
  --catalog examples/reference-desk/catalog.json \
  --root fc-reference-desk:package=. \
  --out examples/reference-desk/gallery
```

The project guide has serving instructions and a reusable browser replay.
Its pictured records are synthetic; the tool's captures and source are real.

The [development spec](docs/specs/2026-10-08-visual-library-and-project-gallery.md)
keeps the full repertoire/showcase and natural-use goals visible. This tranche
implements capabilities first. New showcases, accepted visual slots and live
cross-host/natural-agent effectiveness are not completion claims of these tools.
The specification is currently in Chinese.

## Install

This repository is the canonical source and the installable skill package: the
repository root is the skill directory. Installation reads the published
repository revision. The core skill needs no Python and no Cloudflare; optional
helpers below use Python.

Ask Codex to install the skill from:

```text
https://github.com/IndelibleVivi/frontend-craft
```

Or use Codex's bundled skill installer:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo IndelibleVivi/frontend-craft \
  --path . \
  --name frontend-craft
```

The installer intentionally stops if a `frontend-craft` directory already
exists at the destination; it does not overwrite or upgrade an installed copy,
and the bundled script has no upgrade verb. For updates, preserve any local
edits, review the new revision, and ask Codex to update the installed copy;
rerunning the command above will stop at the existing destination. After
installation, start a fresh Codex task or reload skill discovery before
evaluating activation.

## Use

One natural request is enough — no method name is required. A concrete example
prompt (the note editor and its details are illustrative):

```text
Use $frontend-craft to add essential inline help to this note editor's toolbar,
visible on narrow screens without a hover. Preserve the existing note text,
controls, and artwork, and use the current stack. Verify editing, saving, and
reopening a note, keyboard focus, and both a wide and a narrow viewport. Choose
any needed materials within this task's permissions.
```

Other requests route themselves: “this works but feels confusing — repair the
controls and preserve the artwork”, “help me choose a direction from this
content”, or “review this page without editing it”.

This is an example of the kind of prompt FC handles; it is not a result the
skill has produced. Expect the complete requested surface rather than a shell,
a static mock, or inert controls, with rendered evidence proportional to
the change. Source, build, rendered behavior,
deployment, and your own acceptance remain separate claims, and you remain the
authority on acceptance.

## Explore the examples

Start with **[Side A](examples/products/music-library/README.md)**, a local music
library with eight authored compilations and 24 complete, attributed recordings.
Listen to one record while browsing another, arrange the queue, make a playlist,
and reopen at the saved position, paused. Preview a JSON backup, merge it while
listening, or explicitly restore it paused. It has English and Chinese UI and
its own React/TypeScript/Vite package. See the [run instructions](examples/products/README.md).
Fonts, covers and prepared music load locally; there are no accounts, model calls
or streaming-service requests. Audio is excluded from Git: explicitly prepare
the 24 recordings with the documented FFmpeg command (about 56 MiB). Its
[project catalog](examples/products/music-library/catalog.json) connects actual
states to editable implementation, cover materials and type.
This is a product example, not an accepted visual style or a measured FC improvement.

[![Side A: browsing Soft Focus while Blue Hour keeps playing](examples/products/music-library/evidence/20261025-browse-and-listen-wide.en.png)](examples/products/music-library/README.md)

The earlier [interactive style gallery](examples/showcase/README.md) contains a
pixel ice-cream shop, a reading journal, and a generative visual studio. Each
has a different composition and real controls. The
[pixel banner collection](docs/visuals/README.md) shows the repository's own
ice-cream palette; it is not a style imposed on other products.

Explore [Liquid Matter](examples/showcase/README.md#making-study-choice-and-result),
an interactive iridescent sculpture. Turn it, pause it, and change its subject.
Optional collection settings reveal the choice/result mechanism without taking
over the artwork. It uses local WebGL and authored source, with no external
assets; reduced motion starts paused. These are authored demonstrations, not
owner-approved styles or evidence of autonomous first-draft quality.

| Soft Scoop · pixel shop | Offscreen · reading journal | Chromatic Field · procedural art |
| --- | --- | --- |
| [![Pixel ice cream with working flavor and quantity controls](docs/visuals/showcase-scoop.en.png)](examples/showcase/README.md) | [![Reading journal with original essays](docs/visuals/showcase-offscreen.en.png)](examples/showcase/README.md) | [![Procedural line field with density and motion controls](docs/visuals/showcase-field.en.png)](examples/showcase/README.md) |

**A request, made visible.** Follow one synthetic note-editor change from the
brief to visible inline help, then edit, save, discard a draft, and reopen a
note yourself. Switch between English and Chinese without changing your note.

[![Interactive note-editor workflow with the brief and working controls](docs/visuals/workflow-preview.en.png)](examples/workflow/README.md)

Run from the repository root with Python 3:

```bash
python3 -m http.server 4182 --bind 127.0.0.1
```

Then open the [style gallery](http://127.0.0.1:4182/examples/showcase/) or the
[note workflow](http://127.0.0.1:4182/examples/workflow/) in your browser.
These earlier static demos have no
dependencies, model calls, accounts, or external requests. Saved notes stay in
this browser; a refused write retains an explicitly page-only copy, with a
restore action if reopening a different browser-saved note displaces it. Read
failures preserve the draft and recovery copy, and later actions retry storage.
The illustrated “before” and the working editor are
manually authored examples, not a recorded autonomous FC run or a quality
benchmark. See the [walkthrough and storage details](examples/workflow/README.md).

## Method navigation

![Architecture: current evidence guides the skill router across Explore (plate spike / optional Reference Loom), Converge, and Verify; local records and optional cold-path helpers stay separate](docs/visuals/architecture.en.svg)

The arrows describe guidance and feedback, not a mandatory execution pipeline.
The [visual language and architecture source map](docs/visuals/README.md)
explain the relationships and the editable artwork.

[SKILL.md](SKILL.md) is the daily entrypoint and owns routing and the shared
contract. Open visual directions and whole-result visual rescues follow a
two-phase path: **Explore** first (via `$reference-loom` when installed, or
[design direction](references/design-direction.md), delivering a standalone
1-screen real-content browser plate spike before building a full routed site),
then **Converge** (inheriting that spike's visual contract into [Build](references/build.md)
and [QA](references/qa-contract.md) while cleaning up collisions and wiring real
state). Cold archival/governance references (`catalog-operations`, `memory-operations`,
`cloudflare-memory`, `lineage`, `behavior-cases`) load only on demand, never as
routine overhead during UI construction. The references own focused methods;
each has its own trigger, and they are not a mandatory pipeline or separately
installed skills. Grouped by intent:

- **Understand the request:** [decipher intent](references/intent-decipher.md),
  [design direction](references/design-direction.md).
- **Find a making solution:** [reference sources and recipes](references/reference-sources.md),
  [style slots](references/style-slots.md), [material production](references/material-production.md).
- **Make the change:** [build](references/build.md), [evolve](references/evolve.md),
  [visual construction](references/visual-construction.md),
  [app interaction](references/app-interaction.md).
- **Trace and fix:** [state and contracts](references/state-contracts.md),
  [critique and revision](references/critique-revision.md).
- **Record and learn:** [design learning](references/design-learning.md),
  [memory operations](references/memory-operations.md), [catalog operations](references/catalog-operations.md).
- **Produce and verify:** [visual works](references/visual-works.md),
  [platform evidence](references/platform-evidence.md),
  [QA contract](references/qa-contract.md),
  [interface scenarios](references/interface-scenarios.md).

## Optional records and data flow

FC works from the current request, the project's design authority, and the
rendered runtime. Everything below is optional, for maintainers who
deliberately keep scoped design records.

Personal context, case catalogs, credentials, configuration, sync state, raw
sessions, and evaluation traces stay **outside this package**. If you keep a
scoped record, the method is in
[design learning](references/design-learning.md); the record format and
day-to-day procedures are in [memory operations](references/memory-operations.md).
On Codex, an operator who has deliberately created scoped personal design
context may keep it at
`${CODEX_HOME:-$HOME/.codex}/private-continuity/frontend-craft/context.md`; it
is read in full only for relevant design or revision work, only when present,
and it stays outside this package. The package never mines chat history, sweeps
private directories, or collects a background memory.

When present, applicable preferences guide concrete design choices and the
ordinary rendered QA pass; they are not gated on a matching case search or on
the user repeating them. This is agent-applied guidance, not automatic host
injection or a guarantee that a rendered result satisfies the preference.

**Local helper (offline).** [`scripts/fc_memory.py`](scripts/fc_memory.py) is a
Python-standard-library tool over an explicitly supplied private root. It
returns the whole current context plus bounded candidates and never infers,
rewrites, or promotes preferences. Lexical queries need no service:

```bash
python3 scripts/fc_memory.py query --root "<authorized-root>" \
  --project "<project-slug>" --surface "<surface-name>" --term "<keyword>"
```

**Visual/material catalog (offline).** Use an explicitly located project or
shared catalog and scoped root bindings. The helper resolves local files and
copies selected media into a derived static gallery; it does not fetch external
URLs or execute recipes. Private captures, paths and generated galleries stay
local unless sharing is authorized. See the [runbook](references/catalog-operations.md)
and [material example](examples/materials/README.md). The case schema and
Cloudflare transport are unchanged; a remote vector match cannot move font or
image files between hosts.

**Cloudflare semantic recall (optional, network).**
[`scripts/fc_cloudflare.py`](scripts/fc_cloudflare.py) adds semantic recall over
the same local records: Workers AI embeds a small allowlisted slice of each
case and Vectorize stores derived vectors plus compact metadata. The canonical
records stay local and remain the only source of truth; the remote index is
rebuildable derived state. This path needs explicit setup and explicit
data-transfer authorization, and synchronization shows a dry-run plan before
`--apply`. Cloudflare receives allowlisted case retrieval text and
natural-language queries for embedding; current context and evidence pointers
stay local, and no preference data ships in this repository. See
[Cloudflare memory](references/cloudflare-memory.md).

A synthetic offline walkthrough of the helper, using only fictional cases, is
in [examples/README.md](examples/README.md). It demonstrates retrieval
boundaries, not design quality or real feedback. Choose your own authorized
record directory **outside this repository**; never edit the public fixture into
a private profile.

## Evidence and limitations

- **Goals, not measured results.** A stronger first result and less
  rework are intended outcomes, not a demonstrated improvement rate.
- **Tests do not prove design quality.** Package validity and passing helper
  tests show conformance, not first-draft quality, aesthetic acceptance, or
  user satisfaction. A synthetic example or agent self-review proves neither.
- **Host tools remain external.** No browser, device lab, image generator, full font library,
  native automation adapter, evaluation service, or automatic screenshot-baseline
  approval ships here. The font helper and finite OFL specimen are included;
  rendered checks use the tools a project already has. A browser screenshot
  cannot verify a native app or an actual export. Side A separately includes
  licensed artwork/font files and an opt-in audio preparation command, and
  declares its app/test dependencies; the core
  skill does not require that demo's runtime.
- **Skills guide; they do not enforce.** A skill shapes agent behavior. It is
  not a sandbox and does not guarantee a host loaded or followed the updated
  instructions.
- **Separate evidence layers.** Source, build, rendered runtime, deployment, and
  owner acceptance are never collapsed into one claim.

For substantial method changes, the [synthetic forward cases](references/behavior-cases.md)
provide concrete challenges; they are a scenario menu, not a published success rate.

## Contributing and checks

Source and accepted documentation changes belong here; read
[AGENTS.md](AGENTS.md) first. The repository root is the installable skill
directory — keep it intact so relative references stay portable, and keep new
rules with their existing owners rather than copying them into new leaves.
Update both README editions when the shared contract changes.

```bash
scripts/check
```

This is the shared offline entry for contributors and CI: helper/catalogue and
public-example tests, the workflow's actual JavaScript with DOM/storage doubles,
gallery/browser-callback syntax, and patch whitespace. It requires Python and
Node.js and does not launch a browser. The [CI workflow](.github/workflows/ci.yml)
uses the same entry with Python 3.13 and the runner's Node.js,
with read-only contents permission and no secrets or live Cloudflare calls; its
result does not establish skill activation, rendered design quality, or live
service readiness. For skill or package changes, run `skill-validate .` when
available, then check reference links and `git diff --check` for changed
documentation.

Font tests explicitly skip if fontTools is absent. To exercise them, install
`requirements-fonts.txt` in an isolated environment or run:

```bash
uv run --with 'fonttools[woff]==4.60.1' scripts/check
```

CI installs this optional dependency before running the same Python suite.
Gallery interaction changes also require the [real browser replay](examples/reference-desk/README.md#replay-the-browser-contract)
and visual inspection of the affected states; the offline entry checks neither
rendering nor aesthetic acceptance.

## Source, ownership, and rights

This repository is the canonical source (`main`) and the installable package.
Installed copies and discovery links are separate layers about the same source,
not alternative owners: an installed copy can lag and needs a deliberate
update, and a discovery link follows whatever revision it resolves to. Report
source, published commit, installation, actual execution, and owner acceptance
separately. Historical mechanism provenance and external-source review are
recorded in [references/lineage.md](references/lineage.md).

FC is **source-available, not open source under an OSI-approved license**.
Project-original material is offered under two layered licenses: functional
skill instructions, method references, configuration, scripts, tests,
synthetic record data, and interactive example code under [SUL-1.0](LICENSE);
and explanatory
documentation and visual assets — README files, banners, architecture diagrams,
demo screenshots, the lineage, and licensing notices — under
[CC BY-NC-SA 4.0](LICENSE-DOCUMENTATION.md). [LICENSING.md](LICENSING.md) is the
authoritative path map and holds the exact scope. Upstream sources retain their
own terms, and links or acknowledgements do not relicense them.
