# pnpm-1229-release-probe

Multi-feature release probe for pnpm 12.29. Exercises four
categories of new features introduced in that release.

## Probe metadata

| Field              | Value                              |
|--------------------|------------------------------------|
| Pattern            | pnpm-1229-release-probe            |
| pnpm version       | 12.29.0                            |
| Node version       | 22.11.0                            |
| Lockfile version   | 9.0                                |
| Generated          | 2026-12-10                         |
| Schema version     | 1.2 (pm_version_under_test)        |

Categories exercised:
1. `tree_structure` — optional deps via `dependenciesMeta`
2. `registry_source` — new tool dependency protocols
3. `install_command` — `--filter` selector syntax
4. `checksum_signing` — empty integrity validation change

## Workspace layout

```
pnpm-1229-release-probe/
  package.json              # root (private: true)
  pnpm-workspace.yaml       # packages: ["packages/*"]
  pnpm-lock.yaml            # v9 single-document
  .whitesource              # Bucket A versioning pin
  packages/
    app/                    # chalk dep via dependenciesMeta
      package.json
    tools/                  # toolDependencies block
      package.json
```

## Feature exercised

### 1. tree_structure — `dependenciesMeta` optional flag

pnpm 12.29 adds `optional: true` support inside
`dependenciesMeta`. A package declared in `dependencies` can
be marked optional without moving it to
`optionalDependencies`. This separates the semantic meaning
(the dep is optional) from the dependency field used (still
`dependencies`).

In `packages/app/package.json`:

```json
{
  "dependencies": {
    "chalk": "^5.3.0"
  },
  "dependenciesMeta": {
    "chalk": { "optional": true }
  }
}
```

**Mend failure modes to watch:**
- Mend reads only the lockfile importer `dependencies`
  section and reports chalk as `optional: false` because the
  `dependenciesMeta` hint is in the manifest, not the
  lockfile.
- Mend does not read `dependenciesMeta` at all and silently
  drops the optional attribute.
- Mend treats `dependenciesMeta.optional` the same as moving
  the dep to `optionalDependencies` (may or may not be
  correct — verify).

The expected tree records chalk with `"optional": true`. Any
scan result that reports `"optional": false` for chalk is a
detection gap.

### 2. registry_source — New tool dependency protocols

pnpm 12.29 introduces `toolDependencies` in `package.json`
with four new source protocols:

| Protocol           | Meaning                               |
|--------------------|---------------------------------------|
| `crate:<n>@<v>`    | Rust crate from crates.io             |
| `rustup@tool:<tc>` | Rust toolchain via rustup             |
| `aqua:<pkg>@<v>`   | Aqua CLI package manager entry        |
| `gh-release:<o>/<r>@<v>` | GitHub release binary          |

In `packages/tools/package.json`:

```json
{
  "toolDependencies": {
    "ripgrep":        "crate:ripgrep@14.1.1",
    "rust-toolchain": "rustup@tool:stable",
    "jq":             "aqua:jqorg/jq@1.7.1",
    "gh":             "gh-release:cli/cli@2.65.0"
  }
}
```

**Lockfile note.** pnpm 12.29 may store `toolDependencies`
resolutions in a separate env lockfile document (a second
YAML document in `pnpm-lock.yaml`, separated by `---`),
similar to how `configDependencies` behave in pnpm 11+.
This probe ships a single-document lockfile because the exact
multi-document format for tool deps was not confirmed at
probe creation time. If a real `pnpm install` produces a
second document, Mend UA must parse both (see the
`config-dependencies` pattern and SCA-5972 for the analogous
multi-document bug).

**Mend failure modes to watch:**
- `toolDependencies` field ignored entirely (source protocols
  not in Mend UA's parser).
- `crate:`, `rustup@tool:`, `aqua:`, `gh-release:` prefix
  strings reported verbatim as the version instead of being
  parsed.
- If a second lockfile document is present, Mend UA throws
  `expected a single document in the stream` and scans zero
  deps (the SCA-5972 class of bug).

The expected tree omits tool deps (marked as a warning).
Downstream comparison should flag any tool dep appearing in
Mend's output as an exploratory finding, not a regression.

### 3. install_command — `--filter` selector syntax

pnpm 12.29 extends the `--filter` selector for
`pnpm install`. The filter can be used to install only a
subset of workspace packages.

**Example commands:**

```bash
# Install only the "app" package and its dependencies
pnpm install --filter @probe/app

# Install all packages under packages/ and their deps
pnpm install --filter "./packages/*"

# Install @probe/app and all workspace packages that
# depend on it (dependents chain)
pnpm install --filter "...^@probe/app"

# Install @probe/tools and nothing else
pnpm install --filter @probe/tools

# Install by directory glob — matches packages/app only
pnpm install --filter "./packages/app"
```

pnpm 12.29 changes/extends `--filter`:
- Glob patterns in `--filter` now apply during `install`,
  not just during `run`/`exec`.
- The `...^<pkg>` syntax (dependents-of) is now honoured
  during install, allowing targeted installs that include
  only packages whose build chain requires the filtered
  package.
- When `--filter` limits the install set, pnpm writes only
  the filtered importer's snapshot to `pnpm-lock.yaml`,
  leaving other importers unchanged. This can produce a
  partially-updated lockfile that Mend UA must still parse
  correctly.

**Mend failure modes to watch:**
- Mend UA reads only the first importer's lockfile section
  and misses workspace packages that were `--filter`-
  excluded from the last install.
- A partially-updated lockfile (some importers have stale
  snapshots) confuses Mend's dependency graph builder.

### 4. checksum_signing — Empty integrity validation

pnpm 12.29 changed how empty `integrity` fields are handled
in `pnpm-lock.yaml`:

**Before 12.29:** An entry like
`resolution: {integrity: ""}` was silently accepted and
treated as "no checksum available". pnpm would download and
install the package without checksum verification.

**pnpm 12.29 behavior:** An empty `integrity` string is now
a hard validation error:

```
ERR_PNPM_LOCKFILE_MISSING_INTEGRITY: The lockfile entry for
<package>@<version> has an empty integrity field. This is
not allowed for registry packages. Remove the integrity field
or provide a valid sha512 checksum.
```

**Exceptions:** `git:` and `file:` (local path) dependencies
legitimately have no integrity checksum. pnpm 12.29 only
rejects empty integrity for registry (`https://`) sources.

This probe includes chalk@5.3.0 with a valid sha512:

```
sha512-Da+v4+HDXeF9DtnluggLXAnUD9Y68y1CQNOes6AKmrZdaN4Fe
UPXOg3lHvHJM8G5D7E3L+rPXHnIlCbgk/kA==
```

**Impact on Mend UA tree parsing:**
- If Mend UA parses a lockfile that was generated by an
  older pnpm version (pre-12.29) and contains
  `integrity: ""`, the UA must handle the empty field
  gracefully rather than crashing.
- If Mend UA validates integrity strings and rejects empty
  ones for registry packages, it now matches pnpm 12.29
  behaviour — but probes targeting older lockfiles need a
  UA config flag to disable this check.
- Downstream comparators should check that the `hashes`
  field in the expected tree is populated (non-empty) for
  all registry packages.

## Expected dependency tree summary

The dependency tree expected from this probe:

```
pnpm-1229-release-probe (workspace root)
  @probe/app (workspace, local)
    chalk@5.3.0 (registry, optional=true)
  @probe/tools (workspace, local)
    [tool deps: not tracked in main lockfile]
```

Packages in `expected-tree.json`:

| Package         | Version | Source   | Optional | Notes                    |
|-----------------|---------|----------|----------|--------------------------|
| @probe/app      | 0.1.0   | local    | false    | workspace package        |
| @probe/tools    | 0.1.0   | local    | false    | workspace package        |
| chalk           | 5.3.0   | registry | true     | dependenciesMeta feature |

Tool dependencies (`crate:`, `rustup@tool:`, `aqua:`,
`gh-release:`) are listed in `warnings[]` as not expected
to appear in Mend's output given current UA parser support.

## Mend config

Bucket A — `js-pnpm` has no dynamic version detection from
the manifest. This probe emits `.whitesource` with
`scanSettings.versioning` pinning:

- `pnpm: "12.29.0"` — the release version under test
- `node: "22.11.0"` — compatible LTS Node version

`configMode` is `"AUTO"` (no `whitesource.config` ships with
this probe). No additional dimensions (branch routing,
project-token, resolver-toggle) are needed — the default
lockfile-driven detection path is what this probe targets.

If the resolver file for `## 6. pnpm Resolver` does not
mention `toolDependencies` or the new source protocols, every
tool-dep detection assertion in this probe is **exploratory**
rather than regression-bound. Document any Mend output for
tool deps in the probe baseline for future comparison.
