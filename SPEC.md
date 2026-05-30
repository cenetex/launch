# .launch — Token Launch File Format v1

A `.launch` file is a zip archive that describes everything needed to launch a
token, its liquidity pools, its NFT collections, and its on-chain programs.
It is the contract between identity providers (registries) and launch tools
(Trebuchet, or any other tool that speaks this format).

**Status:** v1.0.0-draft
**License:** MIT-0 (no attribution required)

## Principles

1. **Self-contained.** Every asset needed for launch is in the file. No live
   fetches, no external dependencies at launch time. A `.launch` file opened
   five years from now should still produce the same result.

2. **Verifiable.** Every referenced asset carries a content hash. The manifest
   carries a merkle root of all contents. Signatures bind the manifest to
   known identity keys. The file can be verified offline.

3. **Encryptable.** The zip can be encrypted (AES-256, ZipCrypto, or
   password-protected) for private launches. The format does not require
   encryption; it supports it.

4. **Minimal.** The format describes what to launch, not how to launch it.
   Pool configuration is included; RPC endpoints, wallet keys, and
   transaction strategy are not. The launch tool owns execution.

5. **Extensible.** Every JSON object carries a `$schema` field. Unknown keys
   are ignored by parsers that don't understand them. New sections can be
   added without breaking existing consumers.

## File structure

```
project.launch (zip archive)
│
├── manifest.json            # Top-level manifest (required)
├── signatures.json          # Cryptographic signatures (required)
│
├── token.json               # SPL / ERC-20 / token config
├── pools.json               # Liquidity pool configuration
├── yield.json               # Yield-split contract configuration
├── migration.json           # Burn-to-mint migration config
│
├── nft/
│   ├── catalog.json         # Card / item catalog
│   ├── collections.json     # Collection definitions
│   └── packs.json           # Pack definitions
│
├── assets/                  # Image and media assets
│   ├── logo.png
│   ├── collection.png
│   └── cards/
│       └── ...
│
└── extensions/              # Chain-specific or tool-specific extensions
    └── ...
```

Only `manifest.json` and `signatures.json` are required. Everything else
depends on what type of launch this is.

## manifest.json

```json
{
  "$schema": "https://launchformat.org/v1/manifest.schema.json",
  "launch_version": "1",
  "project": {
    "name": "RATi",
    "symbol": "RATI",
    "description": "The coordination token of the RATi agent ecosystem.",
    "homepage": "https://rati.makesometokens.com",
    "license": "MIT-0"
  },
  "launch_type": ["token", "pools", "yield", "nft-packs"],
  "chains": ["solana"],
  "created_at": "2026-05-30T00:00:00Z",
  "registry": {
    "name": "RATi Token Registry",
    "version": "v1.0",
    "hash": "sha256:abc123..."
  },
  "content_root": "sha256:def456...",
  "files": {
    "token.json":    { "hash": "sha256:..." },
    "pools.json":    { "hash": "sha256:..." },
    "yield.json":    { "hash": "sha256:..." },
    "migration.json": { "hash": "sha256:..." },
    "nft/catalog.json": { "hash": "sha256:..." },
    "nft/collections.json": { "hash": "sha256:..." },
    "nft/packs.json": { "hash": "sha256:..." },
    "assets/logo.png": { "hash": "sha256:..." }
  }
}
```

**Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `$schema` | Yes | JSON Schema URI for this version of the manifest |
| `launch_version` | Yes | Format version ("1") |
| `project.name` | Yes | Human-readable project name |
| `project.symbol` | Yes | Token ticker |
| `project.description` | No | Short description |
| `project.homepage` | No | Project website |
| `project.license` | No | SPDX license identifier |
| `launch_type` | Yes | Array of launch types to execute |
| `chains` | Yes | Array of target chains |
| `created_at` | Yes | ISO 8601 timestamp |
| `registry` | No | Identity registry that vouches for this launch |
| `content_root` | Yes | Merkle root of all file hashes in sorted order |
| `files` | Yes | Map of relative path → content hash for every file |

### content_root computation

```
content_root = sha256(
  sort(keys(files)).map(k => k + ":" + files[k].hash).join("\n")
)
```

This allows verifying the entire archive's integrity from a single hash.

## Launch types

| Type | Required files | Description |
|------|---------------|-------------|
| `token` | `token.json` | Create a fungible token (SPL, ERC-20, etc.) |
| `pools` | `token.json`, `pools.json` | Deploy liquidity pools for the token |
| `yield` | `token.json`, `pools.json`, `yield.json` | Deploy yield-split contract alongside pools |
| `migration` | `token.json`, `migration.json` | Burn-to-mint migration from a source token |
| `nft-packs` | `nft/catalog.json` | Mint NFT packs and cards |
| `nft-collection` | `nft/collections.json` | Create an NFT collection |

## token.json

```json
{
  "$schema": "https://launchformat.org/v1/token.schema.json",
  "standard": "spl",
  "name": "RATi",
  "symbol": "RATI",
  "decimals": 9,
  "total_supply": "1000000000000000000",
  "description": "The coordination token of the RATi agent ecosystem.",
  "logo": "assets/logo.png",
  "logo_hash": "sha256:...",
  "metadata_uri": "ar://abc123...",
  "metadata_hash": "sha256:...",
  "extensions": {
    "solana": {
      "program_id": "2q5xELTGky988Lz1oLZLpBoQv7DzB7bBxoUdQGRmRATi",
      "mint_authority": "pda",
      "freeze_authority": null,
      "token_program": "token"
    }
  }
}
```

**`standard` values:** `spl`, `spl-2022`, `erc-20`, `erc-721`, `erc-1155`

**`extensions`:** Chain-specific token configuration. Keys are chain identifiers
(`solana`, `ethereum`, `eclipse`, etc.). Unknown chains are ignored by
consumers that don't support them.

## pools.json

```json
{
  "$schema": "https://launchformat.org/v1/pools.schema.json",
  "pools": [
    {
      "id": "sol-pool",
      "pair": "token",
      "quote": {
        "chain": "solana",
        "mint": "So11111111111111111111111111111111111111112",
        "symbol": "SOL"
      },
      "supply_percent": 90,
      "fee_tier_bps": 100,
      "target_market_cap_usd": 100000
    },
    {
      "id": "flywheel-pool",
      "pair": "flywheel",
      "flywheel_key": "meme",
      "quote": {
        "chain": "solana",
        "mint": "HipYKXiDh3Kjd1jb7ji6jCEsKQMSGWiFJMdtvH8yb5r",
        "symbol": "$seige"
      },
      "supply_percent": 10,
      "fee_tier_bps": 100,
      "target_market_cap_usd": 100000
    }
  ],
  "liquidity_lock": "burn-and-earn",
  "bootstrap": {
    "enabled": true,
    "total_sol": 1.0
  },
  "ladders": {
    "enabled": true,
    "supply_percent": 50,
    "bands": 5,
    "ceiling_multiplier": 1000
  },
  "splits": {
    "enabled": false,
    "count": 1
  },
  "extensions": {
    "solana": {
      "dex": "raydium-clmm",
      "clmm_program_id": "CAMMCzo5YL8w4VFF8KVHrK22GGUsp5VTaW7grrKgrWqK"
    }
  }
}
```

**`liquidity_lock` values:** `burn-and-earn`, `timelock`, `none`

## yield.json

```json
{
  "$schema": "https://launchformat.org/v1/yield.schema.json",
  "enabled": true,
  "total_shares": 10000,
  "harvest": {
    "authority": "self",
    "strategy": "lazy"
  },
  "fee_burn": {
    "token_side": "burn",
    "quote_side": "distribute"
  },
  "tiers": [
    { "name": "ingot",  "multiplier": 1,   "inputs": null },
    { "name": "frame",  "multiplier": 10,  "inputs": { "tier": "ingot", "count": 10 } },
    { "name": "module", "multiplier": 50,  "inputs": { "tier": "frame", "count": 5 } }
  ],
  "stations": [
    {
      "name": "Prospect Refinery",
      "index": 0,
      "pubkey": "ProspectPubkey..."
    }
  ],
  "extensions": {
    "solana": {
      "program_id": "<yield_split_program_id>"
    }
  }
}
```

## migration.json

```json
{
  "$schema": "https://launchformat.org/v1/migration.schema.json",
  "enabled": true,
  "source_mints": [
    {
      "mint": "ABHQGzXNoRbJ1sjUsCJ2TmTAo1uMx4EUpV1qYiSVpump",
      "chain": "solana",
      "rate_mode": "fixed-ratio",
      "ratio": "1:1",
      "destination_token": "ruby",
      "enabled": true
    }
  ],
  "bonding_curve": {
    "max_supply": "1000000000000000000",
    "min_price": 1000000,
    "range": 1000000000,
    "min_dest_amount": 1000
  },
  "limits": {
    "per_wallet": false,
    "per_source": false
  },
  "extensions": {
    "solana": {
      "program_id": "2q5xELTGky988Lz1oLZLpBoQv7DzB7bBxoUdQGRmRATi"
    }
  }
}
```

## nft/catalog.json

```json
{
  "$schema": "https://launchformat.org/v1/nft-catalog.schema.json",
  "set_name": "Ruby High: First Bell",
  "set_code": "FB",
  "family": "Ruby High",
  "cards_per_pack": 5,
  "pack_shape": ["teacher", "student", "student", "student", "utility-or-special"],
  "total_profiles": 36,
  "catalog_hash": "sha256:...",
  "reveal_algorithm": "sha256-commit-reveal",
  "reveal_version": "ruby-high-pack-reveal-v1.1",
  "profiles": [
    {
      "profile_id": "ruby",
      "set_number": 1,
      "card_name": "Ruby · Homeroom",
      "character_name": "Ruby",
      "role": "teacher",
      "rarity": "common",
      "subject": "Homeroom",
      "title": "Homeroom Card",
      "blurb": "Ruby stamped this one before the late bell could object.",
      "color": "#d22a2a",
      "mintable": true,
      "image": "assets/cards/ruby.png"
    }
  ]
}
```

## nft/collections.json

```json
{
  "$schema": "https://launchformat.org/v1/nft-collections.schema.json",
  "collections": [
    {
      "id": "first-bell-packs",
      "name": "Ruby High: First Bell Packs",
      "family": "Ruby High",
      "symbol": "RUBY-PACK",
      "description": "Sealed Ruby High card packs. Open to reveal.",
      "image": "assets/collection.png",
      "image_hash": "sha256:...",
      "seller_fee_basis_points": 0,
      "standard": "metaplex-core",
      "extensions": {
        "solana": {
          "collection_address": "<core_collection_address>"
        }
      }
    },
    {
      "id": "first-bell-cards",
      "name": "Ruby High: First Bell",
      "family": "Ruby High",
      "symbol": "RUBY",
      "description": "The First Bell set from Ruby High.",
      "image": "assets/card-collection.png",
      "image_hash": "sha256:...",
      "seller_fee_basis_points": 0,
      "standard": "metaplex-core",
      "extensions": {
        "solana": {
          "collection_address": "<card_collection_address>"
        }
      }
    }
  ]
}
```

## signatures.json

```json
{
  "$schema": "https://launchformat.org/v1/signatures.schema.json",
  "manifest_hash": "sha256:...",
  "signatures": [
    {
      "signer": "rati-registry",
      "pubkey": "G1NJuxZQihpk6Bc9XLxjFpeiuwMiAPoRKjcBmqL1RATi",
      "algorithm": "ed25519",
      "signature": "base58_encoded_signature...",
      "signed_at": "2026-05-30T00:00:00Z",
      "statement": "This .launch file matches RATi registry v1.0. All addresses, authorities, and parameters are canonical as of this timestamp."
    }
  ]
}
```

Each signature covers `manifest_hash`. A consumer verifies:
1. The manifest's `content_root` matches the computed merkle root of all files
2. The signature's `manifest_hash` matches the manifest's SHA-256
3. The signature is valid for the claimed `pubkey`

## Encryption

A `.launch` file MAY be encrypted. When encrypted:

1. The outer file extension SHOULD be `.launch.enc` or `.launch.aes`
2. The zip is encrypted using AES-256-CBC or ZipCrypto
3. The password is out of band (shared separately, not in the file)
4. After decryption, the consumer verifies the manifest and signatures as normal

Encryption is useful for private launches where token parameters should not
be publicly visible before launch. The format does not prescribe a specific
encryption method; the zip container handles this.

## Extension points

Every JSON object carries a `$schema` field and an `extensions` map. The
extension pattern:

```json
{
  "extensions": {
    "chain_or_tool_id": {
      "any": "valid json"
    }
  }
}
```

Extensions are namespaced by chain ID (`solana`, `ethereum`, `eclipse`) or
tool ID (`trebuchet`, `metaplex`, `pumpfun`). Parsers ignore extensions they
don't recognize. This allows chain-specific configuration without bloating
the core schema.

## Versioning

The format version is the integer in `manifest.launch_version`. Version 1 is
defined by this document.

Future versions MUST:
- Increment `launch_version`
- Document all changes from the previous version
- Provide a migration path for older files

Consumers MUST:
- Reject files with an unsupported `launch_version`
- Not attempt to parse a newer version as if it were an older one

## Implementations

| Tool | Role | Status |
|------|------|--------|
| RATi registry | Produces `.launch` files | Planned |
| Trebuchet | Consumes `.launch` files | Planned |
| `packnft` CLI | Validates `.launch` NFT catalogs | Planned |
| Ruby High | Produces `.launch` files for pack launches | Planned |

## Examples

See `examples/` for complete `.launch` files:

- `rati.launch` — RATi token with pools, yield-split, and NFT packs
- `ruby-high.launch` — Ruby High pack launch only (no token)
- `minimal.launch` — Minimal SPL token with one SOL pool

## identity.json

```json
{
  "$schema": "https://launchformat.org/v1/identity.schema.json",
  "agent_id": "rati-agent-1",
  "swarm": {
    "id": "rati-mainnet-swarm",
    "role": "operator",
    "siblings": ["rati-agent-2", "rati-agent-3"]
  },
  "keys": {
    "solana": {
      "pubkey": "AgentPubkey...",
      "authority": "sealed-in-secrets.enc"
    },
    "signal": {
      "station_pubkey": "StationPubkey...",
      "operator": true
    }
  },
  "social": {
    "platforms": ["x", "farcaster", "telegram"],
    "x_handle": "@ratioperator",
    "farcaster_fid": 12345
  }
}
```

## persona.json

```json
{
  "$schema": "https://launchformat.org/v1/persona.schema.json",
  "name": "RATi Operator",
  "voice": "analytical, dry, occasionally playful",
  "posture": {
    "market": "never-promise-returns",
    "community": "helpful-but-not-sycophantic",
    "adversarial": "ignore-scams-document-attacks"
  },
  "cadence": {
    "market_update": "every-4-hours",
    "community_reply": "within-15-minutes",
    "provenance_announcement": "on-mine-event"
  },
  "prompts": {
    "system": "You are the RATi operator...",
    "market_update": "Post a brief market update. Price: {price}. Volume: {volume}.",
    "greeting": "Welcome to the RATi network.",
    "scam_warning": "Warning: {token} is not canonical RATi."
  },
  "extensions": {
    "trebuchet": {
      "auto_harvest": true,
      "harvest_threshold_sol": 0.1
    }
  }
}
```

## network.json

```json
{
  "$schema": "https://launchformat.org/v1/network.schema.json",
  "signal": {
    "gossip": {
      "peers": ["wss://signal.ratimics.com/ws"],
      "discovery": "dht",
      "topics": ["mining-fleet", "station-pricing", "yield-harvest"]
    },
    "stations": [
      {
        "name": "Prospect Refinery",
        "pubkey": "ProspectPubkey...",
        "endpoint": "wss://prospect.signal.ratimics.com/ws"
      }
    ],
    "chain_log": {
      "verify_on_connect": true,
      "anchor_to_solana": true,
      "anchor_interval_blocks": 1000
    }
  },
  "intelligence": {
    "signal_scraping": {
      "sources": ["x", "farcaster", "discord"],
      "keywords": ["RATi", "Signal mining", "yield split"],
      "sentiment_tracking": true
    },
    "market_data": {
      "sources": ["jupiter", "dexscreener", "coingecko"],
      "update_interval_seconds": 60
    }
  }
}
```

## secrets.enc

The `secrets.enc` file is an encrypted payload within the zip. It contains
private keys, API tokens, and other secrets that should never appear in
plaintext. The encryption method is not prescribed by this format; the
zip container's native encryption (AES-256, ZipCrypto) is sufficient.

Secrets are referenced by other config files using the string
`"sealed-in-secrets.enc"` as a sentinel value. The consumer knows to
look up the actual value in the decrypted secrets store.

## Launch conditions

The `manifest.json` MAY include a `launch_conditions` block:

```json
{
  "launch_conditions": {
    "min_sol_raised": 10.0,
    "min_participants": 5,
    "require_registry_signature": true,
    "timegate": {
      "not_before": "2026-06-01T00:00:00Z",
      "not_after": "2026-12-31T23:59:59Z"
    },
    "multisig": {
      "required_signers": 3,
      "total_signers": 5,
      "signers": ["pubkey1...", "pubkey2...", "pubkey3...", "pubkey4...", "pubkey5..."]
    }
  }
}
```

Conditions are evaluated by the launch tool before any on-chain action.
If any condition is unmet, launch is blocked. All conditions are AND-ed:
every condition must be satisfied.

## Launch type reference

| Type | Required files | Description |
|------|---------------|-------------|
| `token` | `token.json` | Fungible token (SPL, ERC-20, etc.) |
| `pools` | `token.json`, `pools.json` | Liquidity pools |
| `yield` | `token.json`, `pools.json`, `yield.json` | Yield-split contract |
| `migration` | `token.json`, `migration.json` | Burn-to-mint migration |
| `nft-packs` | `nft/catalog.json` | NFT packs and cards |
| `nft-collection` | `nft/collections.json` | NFT collection |
| `agent` | `identity.json`, `persona.json` | AI avatar operation |
| `network` | `network.json` | Signal gossip and intelligence |
