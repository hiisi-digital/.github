# hiisi-digital/.github

Shared workflows, actions, and community health files for the hiisi-digital organization.

## Reusable Workflows

### Deno CI

Basic CI workflow for Deno packages - type checking and testing.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: hiisi-digital/.github/.github/workflows/deno-ci.yml@main
```

**Inputs:**

| Input | Description | Default |
|-------|-------------|---------|
| `deno-version` | Deno version to use | `v2.x` |
| `working-directory` | Working directory | `.` |
| `check-entry` | Entry point for type checking | `mod.ts` |
| `test-args` | Additional arguments for `deno test` | `""` |

### Deno Release

Full release workflow with version bumping, JSR publishing, changelog generation, and GitHub releases.

```yaml
# .github/workflows/release.yml
name: Release

on:
  workflow_dispatch:
    inputs:
      bump:
        description: "Version bump type"
        required: true
        type: choice
        options:
          - patch
          - minor
          - major
      dry_run:
        description: "Dry run (validate without publishing)"
        required: false
        default: true
        type: boolean
      prerelease_tag:
        description: "Prerelease tag (e.g. alpha.1, beta.2)"
        required: false
        default: ""
        type: string

jobs:
  release:
    uses: hiisi-digital/.github/.github/workflows/deno-release.yml@main
    with:
      bump: ${{ inputs.bump }}
      dry_run: ${{ inputs.dry_run }}
      prerelease_tag: ${{ inputs.prerelease_tag }}
      import-example: 'import { something } from "@hiisi/your-package";'
```

**Inputs:**

| Input | Description | Default |
|-------|-------------|---------|
| `bump` | Version bump type (patch/minor/major) | *required* |
| `dry_run` | Validate without publishing | `true` |
| `prerelease_tag` | Prerelease tag (e.g. `alpha.1`) | `""` |
| `deno-version` | Deno version to use | `v2.x` |
| `working-directory` | Working directory | `.` |
| `check-entry` | Entry point for type checking | `mod.ts` |
| `test-args` | Additional arguments for `deno test` | `""` |
| `allow-slow-types` | Allow publishing with slow types | `true` |
| `import-example` | Import example for changelog | `""` |

**Features:**

- Automatic version bumping in `deno.json`
- Updates README dependency versions (for `@hiisi/viola` references)
- Runs type checking and tests before publishing
- Publishes to JSR with provenance
- Generates changelog from commit history
- Creates GitHub Release with changelog

## Requirements

For JSR publishing to work, you need to:

1. Set up the package on [jsr.io](https://jsr.io)
2. Configure GitHub as a trusted publisher in JSR settings

## License

MPL-2.0
