# Changelog

The protocol specification is v1.0. The versions below are versions of the `agent-actions` skill (`skills/agent-actions/SKILL.md`).

## 1.6.0 (2026-12-07)

- Page tags: `<meta name="aap:tags" content="...">` in an HTML page, a top-level `tags` array in an A2UI page (object form). The dashboard lists, filters and edits them. Spec: `spec/08-page-tags.md`.
- When rewriting a page, keep its tags; the user may have edited them.

## 1.5.0 (2026-12-02)

- Opt-in 3D and cinematic pages: three.js r158 (with GLTFLoader) and cannon-es 0.20 physics, inlined into the page by `scripts/build-3d-page.sh`, because a canvas page cannot load a CDN.
- Templates: WebGL check, step-by-step explainer, before/after, bill of materials, rigid-body physics, three-body gravity, running engine, pool table, Blender model viewer.
- `assets/scene-kit.js`: WebGL check with a text fallback, 30 fps cap, pause when the tab is hidden, still frames when reduced motion is on.
- `references/3d-pages.md`: when to use 3D, rules, the Blender pipeline (headless, glTF export, Cycles stills) and known problems.
- A 3D page is about 700 KB (physics adds about 120 KB). Do not use it for reports, tables or approvals.
- The skill description names 3D models and animated explainers, so those requests find the skill.
- A built page carries the three.js and cannon-es licence notices (MIT) above the inlined library code.
- Pages that need a model (`bom`, `physics`, `engine-run`) mark it with `<!--GLB:required-->`; the build stops when `GLB` is not set.
- With reduced motion on, the physics page shows the scattered and the assembled states without animating between them.

## 1.4.0

- Pick the page format: A2UI pages (`.a2ui.json`) when the user has to act, HTML when the user has to look. See `references/a2ui-pages.md`.

## 1.3.0

- Shorter skill body for current models; worked examples moved to `references/page-examples.md`.
