# Azure Resiliency Slide Authoring

[Back to the talk](../README.md)

Build, theme, and publishing notes for maintainers. Run commands from the
repository root.

## Presentation Scope

Merging to `main` triggers the Pages workflow, which builds and publishes both
artifacts together.

The talk retains its existing slide content and visuals. Six focused additions
cover survivor capacity, end-to-end throttling, retry contracts, retry
amplification, controlled recovery, and combined load/failure tests. Sources and
qualifications are in speaker notes; the worked numbers are illustrative.

## Authoring and Building Slides

The tooling follows [marp-slides-template](https://github.com/codebytes/marp-slides-template),
with the Azure presentation, images, table styling, and footer settings preserved.

| Component | Version | Configuration |
|-----------|---------|---------------|
| Marp CLI | 4.5.0 | Pages Docker image and local/review commands |
| Mermaid | 11.17.2 | Optional runtime; add only when a deck contains Mermaid source |
| Font Awesome Free | 7.3.1 | Versioned CSS import in the custom themes |

Open `slides/Slides.md` with the Marp for VS Code extension, or reopen the
repository in its Debian Bookworm devcontainer. The container includes Node.js
24 and the Marp, Markdown, Mermaid, and draw.io extensions. VS Code is configured
for HTML export, live overflow diagnostics, and smart editable-PPTX export
(editable export requires LibreOffice and may fall back to non-editable output).

### Local Preview and Export

Use Node.js 18.3+; Node.js 24 LTS is recommended. No global Marp installation or
package manifest is required:

```bash
# Start Marp's local slide server.
npx --yes @marp-team/marp-cli@4.5.0 --server --html --theme-set slides/themes --input-dir slides

# Build the same HTML and assets as GitHub Pages.
mkdir -p build
cp -R slides/img slides/themes build/
npx --yes @marp-team/marp-cli@4.5.0 --theme-set slides/themes --html -o build/index.html -- slides/Slides.md

# Export PDF (requires Chrome/Chromium, Edge, or Firefox locally).
npx --yes @marp-team/marp-cli@4.5.0 --theme-set slides/themes --html --allow-local-files -o build/Slides.pdf -- slides/Slides.md
```

Use `-o build/Slides.pptx` instead for PowerPoint export. The Pages workflow uses
the pinned Marp Docker image, which includes a browser, to publish HTML, PDF,
images, and themes. Generated `build/` output is ignored by Git.

### Themes, Icons, and Diagrams

The current deck uses `custom-default`. The optional `vsl` theme is adapted
from the Visual Studio Live San Diego speaker template and retains its embedded
title/content backgrounds. Other alternatives are `custom-gaia`,
`custom-uncover`, and the minimal `custom`. All include Font Awesome, centered
images (`![center](img/example.png)`), two/three-column wrappers
(`<div class="columns">` / `columns3`), and a smaller-text slide class
(`<!-- _class: small -->`). Keep using wrappers for slides with mixed headings,
lists, and images rather than turning the entire slide into a grid.

Use icons such as `<i class="fa-brands fa-github"></i>`. Font Awesome's imports
must remain before ordinary CSS rules, with terminating semicolons.

The current talk uses image-based diagrams and does not load Mermaid at runtime.
For a deck that needs Mermaid, use version 11.17.2 and add the initializer once,
then define diagrams with:

```html
<pre class="mermaid">
flowchart LR
    Detect --> Recover --> Learn
</pre>
```

Plain fenced Mermaid blocks are not automatically rendered by the Marp CLI.
CDN access is required for Mermaid and Font Awesome; use pre-rendered local
diagrams when offline or when a diagram must render identically in every export.

The talk contains both editable `.drawio.svg` / `.drawio.png` diagrams and
regular image exports. Use the shared `drawio-diagrams` skill when a diagram
must remain editable, and store diagrams and any source specifications in
`slides/img/`.

The Reliability Journey diagram is generated from
`slides/img/layers-roadmap.spec.json` with the shared `drawio-diagrams` skill.
Its full-width rows place layer names beside their practices so the smallest
labels remain at least 24px at the deck's native 1280x720 size. Regenerate the
editable SVG when changing the specification.

The WAF introduction uses `slides/img/waf-overview.drawio.svg`, generated from
the adjacent `waf-overview.spec.json` with the same skill. It replaces the
low-resolution `waf.png` with larger, high-contrast vector labels while preserving
the original Pillar/People groups and relationships.

Twenty-eight figures are hand-written plain SVGs in the same palette and type scale as
the generated diagrams, drawn at the slide's 1120px content width with labels
of at least 22px: `composite-sla.svg`, `rpo-rto.svg`,
`user-flow-criticality.svg`, `dependency-map.svg`, `scaling-strategies.svg`,
`zone-loss.svg`, `async-patterns.svg`, `safe-deployment.svg`,
`dr-strategies.svg`, `incident-lifecycle.svg`, `deployment-stamps.svg`,
`health-model.svg`, `reliability-tradeoffs.svg`, `validation-matrix.svg`,
`maturity-model.svg`, `scale-loop.svg`, `bulkhead.svg`, `outbox.svg`, `retry-amplification.svg`,
`throttling-boundaries.svg`, `circuit-breaker.svg`, `controlled-recovery.svg`, `active-active-passive.svg`,
`availability-zones.svg`, `zonal.svg`, `zone-redundant.svg`,
`shared-responsibility-reliability.svg`, and `telemetry-pipeline.svg`. They are not draw.io
editable; edit the SVG text directly or regenerate them with `drawio-diagrams`.
The `.drawio.png` files and `zone-loss-capacity.svg` they replaced are no longer
referenced by the deck.

`custom-default` starts slide content at the top so titles sit at the same
position on every slide. Use `<!-- _class: divider -->` for the six layer
dividers (navy background) and `<!-- _class: statement -->` for a
single-statement slide that should stay vertically centred. The title, bio, and
closing slides are centred by the theme.

### Slide Review and Copilot Guidance

Use the shared `marp-slide-review` skill before presenting or publishing. Follow
the installed skill's setup and command instructions for overflow checks, then
inspect the rendered HTML/PDF for footer overlap, padding, and readability.

The [repository instructions](../.github/copilot-instructions.md) document the
authoring conventions and shared skills used by this deck.

## Demos

The deck includes a proposed load/failure experiment with example acceptance
criteria. This is teaching material, not a deployed demo or a report of an
executed Azure experiment.
