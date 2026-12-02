# Changelog

## 1.0.7 (unreleased)

- Upgrade to Storybook 11 and its server-side component metadata. Align Bun 1.4.5 with CI and refresh Vite and Vitest tooling.
- Update TanStack Form to 1.33.6 and retain React 18 compatibility.

## 1.0.6 (unreleased)

- Pin patched glob and minimatch versions for the Storybook docgen dependency.

- Update Vitest and coverage tooling to 5.1.0 and the Vite React plugin to 6.2.1.

- Align Storybook and its official addons on 10.6.5; refresh the lockfile.
- Clarify that the npm package is unpublished; keep quick-start examples here and
  detailed usage and benchmark evidence in linked guides.
- Use Bun 1.4.4 for formatting and type checking, replacing Biome. Run independent
  source checks in parallel before building; keep semantic checking separate from
  TypeScript’s `--noCheck` declaration emission.
- Host artifact-build tools under Bun without changing package formats or declarations.
  [Measured build results](docs/build-performance.md) preserve three-run timings and
  identical-output fingerprints; compatible dependency security fixes are included.
- Pin Actions to verified stable release commits and use frozen `bun ci` installs.
- Preserve React 18 and matching types. Remove the stale Bun configuration so local
  dependency-cache defaults match Actions.

## 1.0.5 (unreleased)

- Refresh Storybook and its addons to 10.6.2, Vitest/coverage/UI to 5.0.4, Vite to 8.3.4, and Zod to 4.6.7. Preserve React 18 and matching type declarations.

## 1.0.4 (unreleased)

- Update compatible development tooling and refresh dependency security fixes.

## 1.0.3 (unreleased)

- Update the locked source-map-js development dependency to 1.2.2 to address its denial-of-service advisory.
- Run independent CI checks in parallel and check GitHub Actions updates weekly.

## 1.0.2 (unreleased)

- Refresh compatible dependencies and GitHub Actions; update Storybook to 10.6.1.

## 1.0.1 (unreleased)

- Refresh Vite to 8.3.1 and Vitest/coverage/UI to 5.0.2.
- Declare the user-event dependency already imported by the test suite.
- Add a provider setup example and replace stale composition/testing guidance with current APIs.
- Treat invalid date picker values as empty rather than passing invalid dates to Base Web.
