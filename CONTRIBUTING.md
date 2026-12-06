# Contributing

Thanks for helping improve claudecode-statusline. Bug reports, fixes and small
features are welcome. By taking part you agree to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

For security problems, see [SECURITY.md](SECURITY.md) instead of opening an issue.

## Before you start

- Open an issue first for anything bigger than a small fix, so we can agree on
  the approach.
- Keep the default statusline compact. New segments must be opt-in.
- The renderer (`hooks/caveman-statusline.js`) runs on every refresh. Keep it
  fast and free of dependencies. Only Node.js 18 or newer is required.

## Setup

```bash
git clone https://github.com/FahimFBA/claudecode-statusline.git
cd claudecode-statusline
npm test            # node --test, no install step
npm run demo        # preview the statusline without Claude Code
SL_ORDER=all npm run demo
```

## Making a change

1. Create a branch from `main`.
2. Make the change. Add or update tests in `test/`.
3. Run `npm test`. CI also runs on Linux, macOS and Windows with Node 18, 20 and 22.
4. If you touch an installer, change **both** versions: `install.sh` and
   `install.ps1` (and `uninstall.sh` / `uninstall.ps1` for removal logic). Behavior
   must match on every platform.
5. If you change the look of the statusline, regenerate the README images with
   `node scripts/gen-images.js`.
6. Open a pull request and fill in the template.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`,
`fix:`, `docs:`, `ci:`, `test:`, `refactor:`. Mark breaking changes with `!`
(for example `feat!:`).

## Changelog and releases

Do not edit `CHANGELOG.md` in a normal pull request unless asked. Pushing a new
`## [x.y.z]` section to `main` publishes a release automatically, so the
maintainer adds it when a release is ready. The version in `package.json`, the
renderer and the top changelog heading must match (a test checks this).
