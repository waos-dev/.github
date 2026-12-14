# waos-dev/.github

Shared reusable GitHub Actions workflows for the `waos-dev` organization.

## `publish-wapk.yml`

Builds a WaOS (`wasm32-wasip3`) application with warm Rust caching, packs it into a `.wapk`,
verifies host linking against the latest `WaOS` Linux CLI release, and publishes `.wapk`, icon,
and `index.json` to a GitHub Release.

Call it from a `workflow_dispatch` workflow on your development branch (so `Swatinem/rust-cache`
stays warm across releases):

```yaml
name: WaOS Release

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Release version (e.g. 0.2.5)'
        required: true
        type: string
      skip_release:
        description: 'Build and verify only without publishing a release'
        required: false
        default: false
        type: boolean

jobs:
  release:
    uses: waos-dev/.github/.github/workflows/publish-wapk.yml@main
    with:
      version: ${{ inputs.version }}
      skip_release: ${{ inputs.skip_release }}
      build_command: cargo build --release --target wasm32-wasip3
      wasm_path: target/wasm32-wasip3/release/my_app.wasm
      bin_name: my-app.wasm
      title_prefix: My App for WaOS
```
