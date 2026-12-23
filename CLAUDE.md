# Interactive Panoptic Quality Playground

Single-page web app (Vite, React, TypeScript, package name `autc-interactive`) that demonstrates the Area Under Threshold Curve (AUTC) metric of [panoptica](https://github.com/BrainLesion/panoptica). Users drag prediction circles over reference circles and the Panoptic Quality (PQ) versus IoU-threshold curve and the AUTC value update live. The README lists the deliberate deviations from panoptica ("Deviations from panoptica"), it is a teaching demo and not a port.

## Layout
- `src/lib/`: the logic with one test file per module: `geometry.ts` (exact circle IoU and union area), `hungarian.ts`, `matchers.ts` (matching strategies), `metrics.ts` (PQ, SQ, RQ, AUTC), `urlState.ts` (state in the URL), `scene.ts`.
- `src/components/`: React components (`Scene`, `CurveChart`, `CalcReadout`, `OffsetSlider`, `Legend`), `src/App.tsx`.
- `.github/workflows/static.yml`: **every push to `main` deploys the app to the public GitHub Pages site** (`npm ci`, `npm run build`, Node 20).

## Commands
```bash
npm ci
npm run dev        # development server
npm test           # vitest run
npm run lint       # eslint
npm run build      # tsc -b && vite build
```

## What to check in a review
- Formulas: IoU, PQ, SQ, RQ and AUTC against the definitions in the README and in panoptica. A pair matches only if IoU is strictly greater than the threshold (`IoU > t`).
- Matching: one-to-one and many-to-one assignment, ties, and empty prediction or empty reference sets.
- A change of a URL parameter name or format breaks the links in the README and in the paper. It needs a migration or a note.
- New logic in `src/lib/` needs a test next to it.
- Do not comment on formatting.

## Rules for reviews and answers
- This repository is public, so everything you write here is public. Never quote credentials or private information about people.
- Claude pushes only when a user with write access asks for it with `@claude`. It never pushes to `main`, because a push to `main` deploys the public site, and it never force-pushes. It works on the branch of the pull request, or on a new branch. For a pull request from a fork it pushes to a branch `pr-N` of this repository, not to the fork. A review that nobody asked to fix does not push.
- Never write a slash command (a word that starts with `/`) in a comment.
