# .launch — Autonomous Agent Bootstrap Format

A `.launch` file is the complete blueprint for an autonomous token economy. It
describes the token, its liquidity, its NFTs, its AI avatars, and its operator
network — everything needed for the RATi Operating System to operate it across
social media, on-chain markets, and distributed intelligence networks.

**Format spec:** [SPEC.md](SPEC.md)
**License:** MIT-0 (no attribution required)

## System architecture

```mermaid
graph TB
    subgraph LAUNCH[".launch File (zip archive)"]
        TOKEN["token.json<br/>SPL/ERC-20 def"]
        POOLS["pools.json<br/>CLMM pairs, ladders"]
        YIELD["yield.json<br/>Yield-split tiers"]
        MIGRATION["migration.json<br/>Burn-to-mint"]
        CATALOG["nft/catalog.json<br/>Card profiles"]
        COLLECTIONS["nft/collections.json<br/>Collection defs"]
        IDENTITY["identity.json<br/>Agent keys, swarm"]
        PERSONA["persona.json<br/>Voice, posture, cadence"]
        NETWORK["network.json<br/>Signal gossip, peers"]
        SECRETS["secrets.enc<br/>Encrypted keys"]
        SIGNATURES["signatures.json<br/>Registry proofs"]
    end

    subgraph DEPLOY["Deployment Layer"]
        TREBUCHET["Trebuchet<br/>Token + pool launch"]
        PACKNFT["packnft CLI<br/>NFT mint + reveal"]
    end

    subgraph OPERATE["RATi Operating System"]
        SOCIAL["Social Media<br/>X / Farcaster / Telegram"]
        MARKET["On-Chain Markets<br/>Pool monitoring, yield"]
        INTEL["Signal Intelligence<br/>Gossip, mining fleet"]
    end

    subgraph WORLD["Signal Game World"]
        MINING["Mining + Smelting"]
        STATIONS["Stations + Chain Logs"]
        PROVENANCE["Provenance DAG"]
    end

    LAUNCH --> TREBUCHET
    LAUNCH --> PACKNFT
    TREBUCHET --> MARKET
    PACKNFT --> MARKET
    IDENTITY --> SOCIAL
    PERSONA --> SOCIAL
    NETWORK --> INTEL
    INTEL --> MINING
    INTEL --> STATIONS
    MINING --> PROVENANCE
    STATIONS --> PROVENANCE
    PROVENANCE --> MIGRATION
    MARKET --> YIELD
```

## The pipeline: blueprint → autonomous economy

```mermaid
sequenceDiagram
    participant REG as RATi Registry
    participant FILE as .launch File
    participant TRB as Trebuchet
    participant CHAIN as Solana
    participant OS as RATi OS
    participant SIG as Signal Network
    participant SOCIAL as Social Media

    REG->>FILE: Sign canonical addresses
    FILE->>TRB: Open project
    TRB->>CHAIN: Deploy token + pools
    TRB->>CHAIN: Lock liquidity (Burn & Earn)
    TRB->>CHAIN: Initialize yield-split
    CHAIN-->>TRB: Launch report

    FILE->>OS: Read identity + persona
    OS->>SOCIAL: Deploy AI avatar
    OS->>CHAIN: Monitor pools, harvest yield
    OS->>SIG: Join operator gossip

    SIG->>SIG: Mine asteroids
    SIG->>CHAIN: Anchor chain-tip hashes
    CHAIN-->>OS: Yield accrued
    OS->>SOCIAL: Post market update
    OS->>CHAIN: Distribute yield to ingots
```

## Module map

```mermaid
graph LR
    subgraph LIQUIDITY["Liquidity Modules"]
        T["token.json<br/>Supply, decimals, metadata"]
        P["pools.json<br/>CLMM pairs, ladders, bootstraps"]
        Y["yield.json<br/>Yield-split tiers, stations"]
        M["migration.json<br/>Burn-to-mint sources, curves"]
    end

    subgraph ASSETS["Asset Modules"]
        CAT["nft/catalog.json<br/>Card profiles, pack shape"]
        COL["nft/collections.json<br/>Collection metadata"]
    end

    subgraph AGENT["Agent Modules"]
        ID["identity.json<br/>Keys, swarm, social accounts"]
        PER["persona.json<br/>Voice, posture, prompts"]
        NET["network.json<br/>Signal gossip, peers, intel"]
        SEC["secrets.enc<br/>Encrypted private keys"]
    end

    subgraph PROOF["Proof Modules"]
        SIG["signatures.json<br/>Registry signatures"]
        MAN["manifest.json<br/>Content root, conditions"]
    end

    MAN --> T & P & Y & M & CAT & COL & ID & PER & NET
    SIG --> MAN
    SEC -.-> ID
    PER -.-> NET
    Y --> P
```

## Launch conditions

```mermaid
flowchart TD
    FILE[.launch File Opened] --> VERIFY{Signatures valid?}
    VERIFY -->|No| REJECT[Block launch]
    VERIFY -->|Yes| CONTENT{Content root matches?}
    CONTENT -->|No| REJECT
    CONTENT -->|Yes| TIMEGATE{Within time window?}
    TIMEGATE -->|No| REJECT
    TIMEGATE -->|Yes| MULTISIG{Multisig threshold met?}
    MULTISIG -->|No| REJECT
    MULTISIG -->|Yes| SOL{Min SOL raised?}
    SOL -->|No| REJECT
    SOL -->|Yes| LAUNCH[Execute launch]
    LAUNCH --> TOKEN[Mint token]
    LAUNCH --> POOLS[Deploy pools]
    LAUNCH --> YIELD[Init yield-split]
    LAUNCH --> NFTS[Mint NFT packs]
```

## Signal intelligence flow

```mermaid
flowchart LR
    subgraph GOSSIP["Signal Gossip Network"]
        OP1[Operator 1<br/>Station A]
        OP2[Operator 2<br/>Station B]
        OP3[Operator 3<br/>Station C]
    end

    subgraph GATHER["Intelligence Gathering"]
        PRICE[Pool prices]
        VOLUME[Trade volume]
        MINED[Ore mined]
        SENTIMENT[Social sentiment]
    end

    subgraph ACT["Autonomous Action"]
        HARVEST[Harvest yield]
        POST[Post update]
        MINE[Coordinate fleet]
        ARB[Cross-station arbitrage]
    end

    OP1 <-->|gossip| OP2
    OP2 <-->|gossip| OP3
    OP3 <-->|gossip| OP1

    GOSSIP --> GATHER
    GATHER --> ACT
    ACT --> GOSSIP
```

## Why a file format

A file is simpler than an API. It can be shared by email, hosted on a static
site, committed to a repo, or sent over Signal. It can be encrypted for
private launches. It can be verified offline. It doesn't require the identity
provider to maintain a live service.

The format is MIT-0 licensed. Anyone can implement it. No attribution
required.

## Design principles

| # | Principle | Meaning |
|---|-----------|---------|
| 1 | **Self-contained** | Every asset, key, and parameter is in the file |
| 2 | **Verifiable** | Content hashes + registry signatures = offline audit |
| 3 | **Encryptable** | Secrets encrypted in zip; public config is plaintext |
| 4 | **Extensible** | Namespaced `extensions` for chain/tool/agent config |
| 5 | **Autonomous** | Describes not just what to launch, but how to operate it |
| 6 | **Minimal core** | Small stable format; complexity lives in extensions |

## Related projects

| Project | Role |
|---------|------|
| [Trebuchet](https://github.com/AnOversizedMooseWithSocks/Trebuchet) | Token launcher — deploys what .launch describes |
| [RATi](https://github.com/cenetex/rati) | Token registry — produces .launch files |
| [Signal](https://github.com/cenetex/signal) | Game + operator network — mines, gossips |
| [Ruby High](https://github.com/cenetex/app-ruby-high) | School — produces pack .launch files |
| [packnft](https://github.com/cenetex/signal/tree/main/tools/packnft) | C library — validates and builds NFT transactions |
