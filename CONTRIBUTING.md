# Contributing

## Development Setup

Use the project runtime when possible:

```sh
mise trust
mise install
npm ci
```

If you do not use mise, install Node.js 22 or newer and run:

```sh
npm ci
```

`package.json` pins `npm@11.16.0` in `packageManager`, but Node.js 22 ships npm 10. `npm ci` never rewrites the lockfile, so either version works for setup. npm 10 drops the `libc` fields when it writes `package-lock.json`, so use npm 11 to add or update dependencies:

```sh
npx --yes npm@11.16.0 install
```

## Build

Compile the extension:

```sh
npm run compile
```

Watch TypeScript during development:

```sh
npm run watch
```

There is no test suite in this project yet. For changes that affect runtime behavior, verify with at least `npm run compile` and a local VSIX install.

## Local Packaging

Create a VSIX package:

```sh
npm run package
```

Install the generated package locally:

```sh
code --install-extension local-commit-ai-cli-*.vsix
```

The version in `package.json` stays at `0.0.1`; the release workflow sets the real version. If a published release is already installed, `code --install-extension` skips the older `0.0.1` build unless you pass `--force`. Packaging with a version above the latest release avoids that and makes the test build easy to tell apart in the Extensions view. It does not change `package.json`:

```sh
npm run package -- 1.0.1 --no-git-tag-version --no-update-package-json --out /tmp/local-commit-ai-cli-1.0.1.vsix
code --install-extension /tmp/local-commit-ai-cli-1.0.1.vsix --force
```

Reload the editor window after installing.

When checking package contents without writing a VSIX into the repo, use an explicit output path:

```sh
npm run package -- --out /tmp/local-commit-ai-cli.vsix
```

The extension package intentionally excludes repository-only files such as source files, release scripts, mise config, local editor settings, changelog, demo gif, and this contributing guide.

## Release Process

Releases are tag-based. Release tags must use semantic versioning with a `v` prefix, for example:

```sh
v0.3.1
```

Preferred release path:

1. Run the **Prepare Release** GitHub Actions workflow.
2. Enter the version without the `v` prefix, for example `0.3.1`.
3. The workflow updates `CHANGELOG.md`, commits the changelog when needed, creates the tag, pushes it, and triggers the release workflow.

The release workflow:

1. Checks out the release tag.
2. Sets `package.json` version from the workflow input.
3. Packages the extension.
4. Publishes to Open VSX.
5. Publishes to VS Code Marketplace.
6. Creates a GitHub release with the VSIX attached.

To prepare a changelog locally before tagging:

```sh
npm run changelog:release -- v0.3.1
```

Publishing requires these repository secrets:

- `OPEN_VSX_TOKEN`
- `VSCE_PAT`

## Documentation

Keep `README.md` focused on extension users because it is shown in VS Code and extension registries. Put maintainer-only instructions, packaging notes, and release details in this file.
