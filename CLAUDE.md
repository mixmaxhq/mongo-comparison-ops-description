# mongo-comparison-ops-description — repo card

> A map, not a manual. Keep it ~1 screen; point to detail, don't inline it.

## What it is

Zero-dependency npm library that converts a human-readable rule condition ("greater than", "is empty", ...) into a Mongo/Sift comparison operator (`{ $gt: value }`, `{ $in: [null, ''] }`, ...) via `create(operator, value)`, and back via `parse(query)`. Built for "Rules" condition UIs; sibling of `mongo-regex-description`, which does the same for text/regex operators.

## serves

role: shared npm utility — two-way mapping between rule-condition descriptions and Mongo comparison operators (`create`, `parse`, `supportedOperators`)
referenced-by: [app, notifications, rule-distribution]

## Code map

- Entire implementation (`create`, `parse`, `supportedOperators`) -> src/index.js
- Tests -> spec/src/indexSpec.js
- Browser bundle build -> rollup.config.js
- CI/publish pipeline -> Jenkinsfile

## Conventions

- npm (package-lock v2); Jasmine tests (`spec/support/jasmine.json`); ESLint + Prettier (Mixmax shared configs)
- Rollup + Babel build a browser CJS bundle to `dist/browser/index.js`; Node consumers get untranspiled `src/index.js` (`main`); `prepublishOnly` runs the build
- CI/publish: Jenkins `npmModulePipeline` from `scm-service-library`; no GitHub Actions workflows
- Stable/done, not evolving: source unchanged since v1.3.0 (2018; style-only touches 2020), chore-only commits since — but actively consumed, all consumers pin `1.3.0`
- README example is stale copy-paste from `mongo-regex-description` (shows `$regex` and an object-arg API) — trust src/index.js: args are positional, output is comparison ops

## Run / test

- `npm install`
- `npm test` — Jasmine
- `npm run ci` — lint + test (what Jenkins runs)
- `npm run build` — Rollup browser bundle

## Load the matching domain card

- Cross-cutting library — load the consuming capability's card, not a domain-* for this repo.
