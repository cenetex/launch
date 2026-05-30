# .launch — Token Launch File Format

A `.launch` file is a zip archive containing everything needed to launch a
token, its liquidity pools, its NFT collections, and its on-chain programs.
It is the contract between identity providers and launch tools.

**Format spec:** [SPEC.md](SPEC.md)
**License:** MIT-0 (no attribution required)

## Quick start

A `.launch` file is a zip with this structure:

```
project.launch
├── manifest.json       # Required — what this launch contains
├── signatures.json     # Required — who vouches for it
├── token.json          # Token config (name, supply, decimals, logo)
├── pools.json          # Liquidity pool config (SOL, flywheels, ladders)
├── yield.json          # Yield-split contract config
├── migration.json      # Burn-to-mint migration config
├── nft/                # NFT pack and collection configs
└── assets/             # Images (logo, collection art, card art)
```

Only `manifest.json` and `signatures.json` are required. Everything else
depends on what kind of launch this is.

## Design principles

1. **Self-contained.** No live fetches at launch time.
2. **Verifiable.** Every asset carries a content hash. The file can be
   verified offline.
3. **Encryptable.** Zip encryption for private launches.
4. **Minimal.** Describes what to launch, not how to launch it.
5. **Extensible.** Chain-specific and tool-specific extensions via namespaced
   `extensions` blocks.

## Who produces .launch files

- **Token registries** (e.g., RATi) produce `.launch` files with canonical
  addresses, supply parameters, and authority state.
- **NFT projects** (e.g., Ruby High) produce `.launch` files with card
  catalogs, collection definitions, and pack configurations.
- **Anyone** can produce a `.launch` file. The signatures tell you who
  vouches for its contents.

## Who consumes .launch files

- **Launch tools** (e.g., Trebuchet) open `.launch` files to pre-fill their
  launch wizards with canonical parameters.
- **Validators** verify `.launch` files against published registry hashes.
- **Indexers** read `.launch` files to index launch provenance.

## Why a file format

A file is simpler than an API. It can be shared by email, hosted on a static
site, committed to a repo, or sent over Signal. It can be encrypted for
private launches. It can be verified offline. It doesn't require the identity
provider to maintain a live service.

The format is MIT-0 licensed. Anyone can implement it. No attribution
required.

## Related projects

- [Trebuchet](https://github.com/AnOversizedMooseWithSocks/Trebuchet) — token launcher that consumes `.launch` files
- [RATi](https://github.com/cenetex/rati) — token registry that produces `.launch` files
- [Signal](https://github.com/cenetex/signal) — game where tokens are mined
- [Ruby High](https://github.com/cenetex/app-ruby-high) — school that produces pack `.launch` files
