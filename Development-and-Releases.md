# Development and releases

## Requirements

- Node.js 22
- npm
- Stream Deck 6.4 or newer for local installation and testing

## Build and validate

```bash
npm ci
npm run build
```

The build runs the test suite, JavaScript syntax checks, plugin preparation,
Elgato CLI validation, and packaging. The finished installer is written to:

```text
dist/fm.kenku.remote.streamDeckPlugin
```

Individual checks are also available:

```bash
npm test
npm run check
npm run validate:plugin
npm run package:plugin
```

## GitHub Actions

The [build workflow](https://github.com/dahjin/kenku-fm-stream-deck/actions/workflows/build.yml)
runs for pull requests and pushes to `main` or `feature/**`. Its installable
artifact is retained for 14 days.

## Tagged releases

The version tag must match both `package.json` and `manifest.json`:

```bash
git tag v1.1.0
git push origin v1.1.0
```

A matching tag creates a
[GitHub Release](https://github.com/dahjin/kenku-fm-stream-deck/releases) and
attaches the `.streamDeckPlugin` installer.
