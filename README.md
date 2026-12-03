# Vestige Proof-Carrying PR Action

Fails a pull request when its git tree does not have a green test witness signed by a key you pin.

Verification uses standard **in-toto Statement v1** payloads inside **DSSE envelopes** signed with Ed25519 `did:key` identities. It runs 100% offline in CI with no cloud service and never opens a developer's local Vestige store.

## Usage

```yaml
name: Proof-carrying PR
on: [pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          fetch-depth: 0
      - uses: samvallad33/proof-carrying-pr-action@v1
```

## Configuration

Trusted signing keys are read from `.vestige/trusted-keys` and required commands from `.vestige/witness.toml` on the pull request's base branch. You can also pass `trusted-keys`, `require`, `strict`, `commit`, and `base` as action inputs.

Full documentation: [docs/PROOF-CARRYING-PRS.md](https://github.com/samvallad33/vestige/blob/main/docs/PROOF-CARRYING-PRS.md)
