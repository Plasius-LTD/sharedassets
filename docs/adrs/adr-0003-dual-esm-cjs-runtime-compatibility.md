# ADR-0003: Dual ESM and CJS Runtime Compatibility

- Date: 2026-03-01
- Status: Accepted

## Context

`@plasius/sharedassets` publishes dual ESM and CJS entry points. This package currently emits CJS output under `dist-cjs/*.js` while the repository root uses `type: module`. Without an explicit CommonJS boundary for `dist-cjs`, Node can interpret those files as ESM and fail at runtime for `require(...)` consumers.

## Decision

Keep dual output and identify the CommonJS JavaScript files by:

- generating `dist-cjs/package.json` with `{ "type": "commonjs" }` as part of `build:cjs`;
- validating this metadata in `pack:check`;
- ensuring the packed artifact includes `dist-cjs/package.json`.

## Consequences

- The CommonJS marker selects the JavaScript module format. Both entry points
  also import SVGs. A browser build must resolve those assets to URL strings
  for the five named exports. Plain Node.js has no built-in SVG loader, so
  neither an unbundled import nor a direct require can load the package.
- Keep the existing imports, artwork and theme slots. Use Vite's default asset
  handling or an equivalent SVG URL loader. See the [browser build example](../../README.md#usage).
- Package checks verify CommonJS metadata. Exercise the packed package with
  both import and require plus the shell's dynamic import to verify asset URLs.
  Mocked SVG imports alone cannot demonstrate that the bundler emits the files.
