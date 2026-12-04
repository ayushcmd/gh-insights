# Contributing to GH Insights

Thank you for helping improve GH Insights, an independent GitHub developer analytics project. Contributions to correctness, accessibility, documentation, performance, and usability are welcome.

Please read the [Code of Conduct](CODE_OF_CONDUCT.md), [Support guide](SUPPORT.md), and [Security notes](../SECURITY.md) before contributing.

## Getting started

1. Search [existing issues](https://github.com/ayushcmd/gh-insights/issues) and [pull requests](https://github.com/ayushcmd/gh-insights/pulls).
2. For a substantial change, open an issue first to agree on scope.
3. Fork the repository and create a focused branch from `main`.

```sh
git clone https://github.com/YOUR-USERNAME/gh-insights.git
cd gh-insights
git switch -c fix/short-description
npm run dev
```

Use Node.js 20 or newer. There are no runtime npm dependencies. Open http://localhost:3000. GitHub analysis works without credentials, subject to unauthenticated rate limits. Optional configuration is explained in [Environment Setup](../docs/ENVIRONMENT_SETUP.md). Never commit tokens, keys or `.env.local`.

## Development guidelines

- Preserve the existing homepage design and top-level Insights, V/S and Activity navigation unless a change is explicitly agreed upon.
- Scope Insights-specific styles to the report; avoid regressions in other views. Check light and dark themes and mobile and desktop layouts.
- Keep the existing vanilla JavaScript, native Node.js and Vercel architecture unless a change is justified and discussed.
- Treat upstream text as untrusted. Use safe DOM APIs and existing URL validation rather than interpolating untrusted HTML.
- Use public GitHub data only. Keep secrets on the server and do not request unnecessary token permissions.
- Distinguish measured metrics, derived indicators and AI interpretations. Document metric scope, denominator, date range, limitations and partial coverage; do not silently convert unavailable measurements into zero.
- Do not equate repository counts, stars, language distribution or event counts with programming ability. Avoid unsupported AI claims.
- Add or update tests and documentation when behavior, metric definitions or API contracts change.

## Testing

```sh
npm run check
```

The existing checks cover syntax, analysis, validation, API routing, local HTTP behavior and activity tracking with mocked upstream responses. They do not establish live API accuracy or visual correctness.

For UI changes, manually check keyboard navigation, long repository names, empty and partial data, both themes, and narrow and wide screens. For analytics changes, test duplicate records, missing values, API limits and boundary dates. For Gemini changes, test malformed output, unsupported references and upstream failure. Record what was actually verified; do not claim tests you did not run.

## Pull requests

Keep changes small and focused. Link the relevant issue, describe the behavior before and after, include reproducible tests, and attach redacted screenshots for visual changes. Explain API compatibility and known limitations. Use a draft PR if work is incomplete. Maintainers may request changes before merging.

## Licensing

See the [Apache License 2.0](../LICENSE), [NOTICE](../NOTICE) and [historical MIT license](../LICENSES/MIT-previous.txt). Submit only work you have permission to contribute under applicable project licensing. Disclose third-party material and preserve required attribution; do not remove or override existing license notices.
