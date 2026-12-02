# homebrew-sdods

The Homebrew tap for the SDODS CLI (`@sdods/cli`, BDD test automation for UI, API and hybrid flows,
<https://sdods.com>). It holds one generated formula that installs the published npm tarball against
Homebrew's `node` on macOS and Linux. Users install with
`brew install yarlisaisolutions/sdods/sdods`.

## Layout

- `Formula/sdods.rb`: the formula. Generated; never edit it by hand.
- `README.md`: the install note for users.

There is no build, no package manifest and no CI here.

## How a release updates it

- `Formula/sdods.rb` is generated in the SDODS repository by `scripts/sync-channels.ts`, which
  downloads the `@sdods/cli` tarball from npm and computes the `sha256` from those bytes.
- A new version lands as one commit or pull request that replaces the whole file, titled like
  `chore: sdods 0.14.1`. To change the formula's logic (the `install`, `caveats` or `test` blocks),
  change the generator, not this file.
- A formula for a release published in the last 24 hours fails to install: Homebrew runs npm with a
  minimum release age, and npm refuses the new `@sdods/*` dependencies (ETARGET). Hold the update
  until the packages are a day old; #2 reverted #1 for exactly this, and #4 re-landed it.

## Never edit by hand

- `url`, `sha256` or the version in `Formula/sdods.rb`. A hand-typed checksum is one nobody
  verified, and it drifts from the release it claims to install.
- The `install` block's removal of foreign-architecture `prebuilds/*` directories: Homebrew rejects a
  keg that contains binaries for another architecture.
- `depends_on "node"`: the formula deliberately uses Homebrew's Node instead of vendoring one.

## Checking an update

These are the checks #4 recorded:

```bash
brew audit --strict --online yarlisaisolutions/sdods/sdods
brew upgrade --build-from-source yarlisaisolutions/sdods/sdods
brew test sdods
```

`brew test` runs `sdods --version`, then `sdods doctor`, which exits 1 on purpose: the test runs in
an empty directory with no SDODS projects. Also recompute the tarball's SHA-256 from the npm download
and compare it with the formula.
