# Assistant Guide

Use Node.js 26 or later and npm. See [Installation](README.md#installation). The generator needs no TypeScript build, dev server or database.

Run `npm run typecheck`, `npm run lint` and `npm test`. PDF tests use Playwright Chromium by default. See [Verification](docs/code-conventions.md#verification) for the full checks. Test with temporary copies of fictional examples; leave `examples/` and the owner's `cv/` untouched.

For CV edits, follow the [Agent Guide](docs/agent-guide.md). Work in the owner's private repository and get their consent before sending personal CV data to an external service.
