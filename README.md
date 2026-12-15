# Aevov

<div align="center">

<img src="[assets/aevov-logo.svg](https://github.com/aevov/aev-dev/blob/main/aevov-logo-abstract-vertex.svg)" alt="Aevov Logo" width="200" />

### The Decentralized AI Operating System for Web3

**Own Your Intelligence. Control Your Data. Earn From Your Contributions.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge)](https://github.com/aevov/aevov)
[![License](https://img.shields.io/badge/license-AGPL--3.0-green?style=for-the-badge)](LICENSE)
[![Senton Field license](https://img.shields.io/badge/aevov--senton--field-SSAL--1.0-orange?style=for-the-badge)](aevov-senton-field/LICENSE)
[![Plugins](https://img.shields.io/badge/plugins-41-purple?style=for-the-badge)](#plugin-ecosystem)
[![Tests](https://img.shields.io/badge/tests-2816%20passing-brightgreen?style=for-the-badge)](#testing)

[Whitepaper](documentation/white-paper.md) | [Web4 Architecture](AEVOV-WEB4-ARCHITECTURE-PAPER.md) | [Quick Start](#quick-start) | [Documentation](#documentation)

</div>

---

## The Problem

Today's AI is centralized. Your data feeds corporate models. Your creativity trains their algorithms. Your compute powers their servers. **You own nothing.**

Web2 gave us platforms. Web3 gave us tokens. But AI remained locked in walled gardens.

**Until now.**

---

## The Solution: Aevov

Aevov is a **decentralized AI operating system** that puts you in control. It's not just another AI tool - it's a complete ecosystem of 41 interconnected plugins that work together to provide:

- **Self-Sovereign AI**: Run AI models on your own infrastructure
- **Data Ownership**: Your data stays yours, stored in decentralized networks
- **Tokenized Incentives**: Earn AevCoin for contributing compute, storage, and patterns (pending integration)
- **Mesh Networking**: Peer-to-peer connectivity without corporate intermediaries
- **Pattern Economy**: Trade and monetize AI patterns in a decentralized marketplace

```
                    ╔═══════════════════════════════════════════════════╗
                    ║              AEVOV WEB3 ARCHITECTURE              ║
                    ╠═══════════════════════════════════════════════════╣
                    ║                                                   ║
                    ║      ┌─────────────────────────────────────┐     ║
                    ║      │         YOUR INFRASTRUCTURE          │     ║
                    ║      │    (Self-Hosted / Decentralized)     │     ║
                    ║      └─────────────────────────────────────┘     ║
                    ║                        │                          ║
                    ║    ┌───────────────────┼───────────────────┐     ║
                    ║    │                   │                   │     ║
                    ║    ▼                   ▼                   ▼     ║
                    ║  ┌─────┐          ┌─────────┐         ┌───────┐ ║
                    ║  │ AI  │◄────────►│ Memory  │◄───────►│Pattern│ ║
                    ║  │Core │          │  Core   │         │ Sync  │ ║
                    ║  └─────┘          └─────────┘         └───────┘ ║
                    ║    │                   │                   │     ║
                    ║    └───────────────────┼───────────────────┘     ║
                    ║                        │                          ║
                    ║                        ▼                          ║
                    ║      ┌─────────────────────────────────────┐     ║
                    ║      │           MESHCORE P2P              │     ║
                    ║      │    Decentralized Node Network       │     ║
                    ║      └─────────────────────────────────────┘     ║
                    ║                        │                          ║
                    ║         ┌──────────────┼──────────────┐          ║
                    ║         ▼              ▼              ▼          ║
                    ║    ┌─────────┐   ┌──────────┐   ┌──────────┐    ║
                    ║    │ AevCoin │   │ AevStore │   │  Pattern │    ║
                    ║    │ Rewards │   │   CDN    │   │ Marketplace   ║
                    ║    └─────────┘   └──────────┘   └──────────┘    ║
                    ║                                                   ║
                    ╚═══════════════════════════════════════════════════╝
```

---

## Why Web3?

| Traditional AI | Aevov Web3 AI |
|----------------|---------------|
| Corporate owns your data | You own your data |
| Centralized compute | Distributed mesh network |
| Pay per API call | Earn from contributions |
| Black box models | Transparent, auditable AI |
| Platform lock-in | Interoperable ecosystem |
| Single point of failure | Resilient P2P network |

---

## Core Features

### Decentralized AI Engines

Seven specialized AI engines, each designed for distributed operation:

| Engine | Purpose | Token Incentive |
|--------|---------|-----------------|
| **Language Engine** | NLP, text generation, embeddings | 0.01 AEV/request |
| **Cognitive Engine** | Complex reasoning, planning | 0.05 AEV/task |
| **Reasoning Engine** | Logic, inference, validation | 0.02 AEV/operation |
| **Image Engine** | Generation, analysis, manipulation | 0.10 AEV/image |
| **Vision Depth** | 3D perception, depth mapping | 0.03 AEV/frame |
| **Embedding Engine** | Vector embeddings, semantic search | 0.001 AEV/embed |
| **Neuro-Architect** | Neural network design | 0.50 AEV/architecture |

### AevCoin Economy (pending integration)

AevCoin (AEV) powers the Aevov ecosystem (pending integration):

```
┌────────────────────────────────────────────────────────────────┐
│                    AEVCOIN TOKEN FLOW                          │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│   EARN                           SPEND                         │
│   ────                           ─────                         │
│   ◆ Provide compute power        ◆ Access AI capabilities      │
│   ◆ Share storage space          ◆ Priority processing         │
│   ◆ Contribute patterns          ◆ Purchase premium models     │
│   ◆ Relay network traffic        ◆ Marketplace transactions    │
│   ◆ Validate transactions        ◆ Governance voting           │
│                                                                │
│   Current Rate: 100 AEV per MB relayed                        │
│   Pattern Reward: 0.01 AEV per pattern contributed            │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Meshcore P2P Network

True peer-to-peer connectivity without intermediaries:

- **Zero-Knowledge Discovery**: Find peers without exposing identity
- **End-to-End Encryption**: All traffic encrypted by default
- **NAT Traversal**: Works behind firewalls and routers
- **Incentivized Relaying**: Earn AEV for routing traffic
- **Topology Options**: Mesh, star, or hybrid configurations

### Pattern Sync (APS)

Distributed pattern recognition and synchronization:

- **BLOOM Algorithm**: Efficient distributed pattern matching
- **Pattern Marketplace**: Trade patterns with other nodes
- **Cross-Instance Sync**: Patterns propagate across the network
- **Version Control**: Track pattern evolution over time
- **Attribution**: Cryptographic proof of pattern origin

---

## Plugin Ecosystem

**41 plugins** working together as a unified decentralized AI operating system:

*Counted as one plugin each: every top-level directory whose main PHP file declares a WordPress `Plugin Name:` header. `Cubbit DS3/` is excluded because its header sits below the top level, and `testing/` because it is a harness copy rather than a shippable plugin. The unified dashboard registers 30 of these as its own cards — a curated subset, not this total.*

### Core Infrastructure (2)
| Plugin | Description |
|--------|-------------|
| `aevov-core` | Foundation layer, shared utilities, orchestration |
| `aevov-ai-core` | AI model management, provider abstraction |

### AI/ML Engines (7)
| Plugin | Description |
|--------|-------------|
| `aevov-language-engine` | Natural language processing, text generation |
| `aevov-language-engine-v2` | Enhanced NLP with streaming support |
| `aevov-image-engine` | Image generation and manipulation |
| `aevov-cognitive-engine` | Complex reasoning and planning |
| `aevov-reasoning-engine` | Logic, inference, validation |
| `aevov-embedding-engine` | Vector embeddings, semantic search |
| `aevov-neuro-architect` | Neural network architecture design |

### Memory & Knowledge (4)
| Plugin | Description |
|--------|-------------|
| `aevov-memory-core` | Persistent context, long-term memory |
| `aevov-chunk-registry` | Pattern chunk management, indexing |
| `aevov-meshcore` | P2P networking, node discovery |
| `bloom-pattern-recognition` | BLOOM pattern sync, distributed ledger |

### Workflow & Orchestration (2)
| Plugin | Description |
|--------|-------------|
| `aevov-workflow-engine` | Visual workflow builder, ReactFlow UI |
| `aevov-syncpro` | AI-powered configuration orchestration |

### Application Generation (3)
| Plugin | Description |
|--------|-------------|
| `aevov-application-forge` | Generate apps from natural language |
| `aevov-super-app-forge` | Multi-module super app builder |
| `aevov-chat-ui` | Conversational AI interfaces |

### Data & Storage (4)
| Plugin | Description |
|--------|-------------|
| `aevov-cubbit-cdn` | Decentralized CDN integration |
| `aevov-cubbit-downloader` | Distributed storage client |
| `aevov-stream` | Real-time data streaming |
| `aevov-transcription-engine` | Audio/video transcription |

### Visualization & Monitoring (3)
| Plugin | Description |
|--------|-------------|
| `aevov-unified-dashboard` | Centralized control panel |
| `aevov-vision-depth` | Computer vision, 3D perception |
| `aevov-diagnostic-network` | System health monitoring |

### Security (3)
| Plugin | Description |
|--------|-------------|
| `aevov-security` | Access control, encryption |
| `aevov-security-monitor` | Threat detection, auditing |
| `aevov-runtime` | Sandboxed execution environment |

### Pattern Sync & Recognition (5)
| Plugin | Description |
|--------|-------------|
| `AevovPatternSyncProtocol` | Core pattern synchronization and analysis |
| `aps-tools` | Pattern management utilities |
| `bloom-chunk-scanner` | Scans the Media Library for BLOOM JSON chunks |
| `APS Chunk Uploader` | Chunk validation and model selection in the media uploader |
| `aevov-senton-field` | Phase-coupled senton lattice — **SSAL-licensed, not AGPL** (see [License](#license)) |

### Specialized Processing (8)
| Plugin | Description |
|--------|-------------|
| `aevov-music-forge` | AI music generation |
| `aevov-simulation-engine` | Scenario simulation |
| `aevov-physics-engine` | Physics calculations |
| `AROS` | Self-improving robot operating system on the physics and spatial engines |
| `aevov-demo-system` | Interactive showcases |
| `aevov-onboarding-system` | User onboarding flows |
| `aevov-playground` | Testing environment |
| `aevov-testing-framework` | Automated testing |

---

## Quick Start

### Prerequisites

- PHP 8.0+
- WordPress 6.0+
- Node.js 18+
- Docker (recommended)

### One-Line Install

```bash
curl -sSL https://get.aevov.io | bash
```

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/aevov/aevov.git
cd aevov

# Start with Docker
docker-compose up -d

# Or install manually
./bin/aevov install

# Activate core plugins
wp plugin activate aevov-core aevov-ai-core aevov-meshcore --allow-root
```

### First Steps

1. **Access Dashboard**: Navigate to `Aevov Dashboard` in WordPress admin
2. **Connect to Mesh**: Enable Meshcore and discover peers
3. **Configure Wallet**: Set up your AevCoin wallet address (pending integration)
4. **Start Earning**: Contribute compute/storage to earn rewards

---

## AevSyncPro: Onboarding on Steroids

**AevSyncPro** is the intelligent orchestration layer that makes complex configurations simple:

```
┌─────────────────────────────────────────────────────────────────┐
│                        AEVSYNCPRO                               │
│            Natural Language → Ready Configuration               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  "Set up high-performance AI with distributed storage"         │
│                           │                                     │
│                           ▼                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  AI ORCHESTRATION                        │   │
│  │  Cognitive + Reasoning + Language + Embedding Engines    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                     │
│                           ▼                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │               CONFIGURATION GENERATOR                    │   │
│  │          24 Pre-built Templates Available                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                     │
│                           ▼                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │           BIDC (Bidirectional Incremental                │   │
│  │                Data Connectivity)                        │   │
│  │         Real-time sync with rollback support             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                     │
│                           ▼                                     │
│                  READY CONFIGURATION                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Features:**
- Natural language workflow generation
- Full context awareness of all 41 plugins
- Real-time database synchronization
- Automatic rollback on failures
- 24 pre-built workflow templates

---

## Web4 Roadmap

We're building toward **Web4** - the next evolution of decentralized infrastructure:

### Phase 1: Web3 Foundation (Current)
- Decentralized storage via Cubbit DS3
- P2P networking with Meshcore
- Token accounting infrastructure

### Phase 2: Native Infrastructure
- **AevStore**: Replace external storage dependencies
- **AevIP Protocol**: Mesh-native networking
- **Consensus Layer**: Decentralized validation

### Phase 3: Full Sovereignty
- **Self-Sovereign Identity**: User-controlled credentials
- **Compute Marketplace**: Trade processing power
- **Model Ownership**: Run models on your hardware

### Phase 4: Web4 Native
- **Zero External Dependencies**: Complete self-sufficiency
- **Cross-Chain Integration**: Bridge to major blockchains
- **Governance**: Community-driven development

[Read the full Web4 Architecture Paper](AEVOV-WEB4-ARCHITECTURE-PAPER.md)

---

## Developer Incentive Program

Build on Aevov and earn:

| Contribution | Reward |
|--------------|--------|
| Core Plugin Development | 10,000 - 50,000 AEV |
| Bug Fixes (Critical) | 5,000 AEV |
| Bug Fixes (Major) | 2,000 AEV |
| Documentation | 500 - 2,000 AEV |
| Integration Plugins | 5,000 - 20,000 AEV |
| Pattern Templates | 100 - 1,000 AEV |

[Apply to the Developer Program](CONTRIBUTING.md)

---

## API Reference

### REST Endpoints

```bash
# System Context
GET /wp-json/aevov/v1/context

# Generate Content
POST /wp-json/aevov/v1/generate
{
  "prompt": "Create a blog post about decentralized AI",
  "model": "language-engine"
}

# Mesh Status
GET /wp-json/aevov-meshcore/v1/peers

# Pattern Sync
POST /wp-json/bloom/v1/patterns/sync
```

### SDK Usage

```javascript
import { Aevov } from '@aevov/sdk';

const aevov = new Aevov({
  endpoint: 'https://your-node.aevov.network',
  wallet: '0x...'
});

// Generate with AI
const result = await aevov.language.generate({
  prompt: 'Explain Web3 benefits',
  maxTokens: 500
});

// Contribute and earn
await aevov.meshcore.contribute({
  type: 'compute',
  duration: 3600 // 1 hour
});
```

---

## Testing

```bash
# Run all tests
php testing/workflow-test-runner.php

# Specific category
./bin/aevov test --category=pattern_creation

# Performance profiling
php testing/performance-profiler.php
```

**Test Coverage:**
- 2,816 workflow tests, 100% passing — measured by CI (run `38150499612`) identically across all 11 PHP × WordPress matrices
- Static analysis at PHPStan level 6, over the paths listed in `phpstan.neon` (`aevov-senton-field/` is not yet among them)
- Code coverage is **not** currently measured: the coverage job's PHPUnit invocation ends in `|| true` and uploads an empty report, so this README publishes no coverage figure until one exists

---

## Security

Security is paramount for a decentralized system:

- **End-to-End Encryption**: All P2P traffic encrypted
- **Zero-Knowledge Proofs**: Privacy-preserving verification
- **Multi-Sig Support**: Secure transaction signing
- **Audit Logging**: Complete activity trails
- **Sandboxed Execution**: Isolated runtime environments

Report vulnerabilities: [security@aevov.dev](mailto:security@aevov.dev)

---

## Compliance

- **GDPR**: Full compliance with data portability
- **WCAG 2.1 AA**: Accessible interfaces
- **SOC 2**: Security controls (in progress)

---

## Community

Join the decentralized AI revolution:

- **Discord**: [discord.gg/aevov](https://discord.gg/aevov)
- **Twitter**: [@aevov](https://twitter.com/aevov)
- **GitHub**: [github.com/aevov](https://github.com/aevov)
- **Forum**: [forum.aevov.dev](https://forum.aevov.dev)

---

## Documentation

| Document | Description |
|----------|-------------|
| [Whitepaper](documentation/white-paper.md) | Project vision and tokenomics |
| [Web4 Architecture](AEVOV-WEB4-ARCHITECTURE-PAPER.md) | Technical roadmap |
| [Developer Docs](DEVELOPER_DOCS.md) | API and integration guides |
| [User Guide](USER_GUIDE.md) | End-user documentation |
| [Contributing](CONTRIBUTING.md) | How to contribute |
| [Quick Start](QUICK-START-GUIDE.md) | Getting started guide |

---

## Position Layer

Web 3 in the estate's own terms is the neurosymbolic rung, and the bands that placement is graded against are
published in [quantum-web-standards/WAVE-LADDER.md](https://github.com/aevov/quantum-web-standards/blob/main/WAVE-LADDER.md). The position they rest on is published as seven papers in
[aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution record names Ifá cosmology as the root, and
the same papers are rendered as pages on
[spaces/wpwakanda/philosophy-of-intelligence](https://huggingface.co/spaces/wpwakanda/philosophy-of-intelligence).
[aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence) states the conditions under which a rung placement is a checkable claim.
This repository states a platform built against that rung and adds no premise to the position.

## The platform designation this record sits under

Aevov-Web3 states a Web3 platform: a neurosymbolic architecture, a wallet, a settlement path and the
bands that placement is graded against, stated in the section above. The estate publishes that
designation as a separate record, [`aevov/opensi`](https://github.com/aevov/opensi), rendered as a
Space at [`wpwakanda/opensi`](https://huggingface.co/spaces/wpwakanda/opensi). Its
[`DESIGNATION.md`](https://github.com/aevov/opensi/blob/aa7a1563f2d8d1ef77b25a49697bbaef4a5813d5/DESIGNATION.md)
is read here at commit `aa7a1563f2d8d1ef77b25a49697bbaef4a5813d5`: 8,681 bytes, SHA-256
`4729526054c47d4c81049bf98a242c8a1951a60fdf3ca863ce7be3954190a7d7`, which are the byte count and
digest the raw route served at that commit on 15 December 2026. The Space's pages are read at
[`index.html`](https://wpwakanda-opensi.static.hf.space/index.html),
[`conditions.html`](https://wpwakanda-opensi.static.hf.space/conditions.html) and
[`estate.html`](https://wpwakanda-opensi.static.hf.space/estate.html), each HTTP 200 on 15 December
2026. A page suffix added to the Hub route answers HTTP 404, which is why the pages are cited on the
static host. The beat grid on those pages is an original rhythm and colour arrangement of the
record's own status column. No lyric, melody, recording, artist's name or likeness appears there,
and nothing there implies that any performer or rights holder is involved with this estate.

The relation is a naming relation and it runs one way. The platform is built to run on a substrate
of a class named elsewhere, not to qualify for it. Open SI names the substrate class; the conditions
that decide membership in it are the ones [`aevov/thermics`](https://github.com/aevov/thermics)
states at commit `4b1de42b0f25e265120229e603f317a8c26749d5` in
[`CONDITIONS.md`](https://github.com/aevov/thermics/blob/4b1de42b0f25e265120229e603f317a8c26749d5/CONDITIONS.md):
33,232 bytes, SHA-256 `ba9b2f199aa7ac6a99da774489ab844aaae98ff256b4306ccb2d171e851ccff7`, read at
that commit and matched against the bytes its raw route served on 15 December 2026. The set is the
four definitional conditions C-1 to C-4 and the four relational conditions SEC-1 to SEC-4, each
carrying the status that record prints for it, including the rows it states it has not graded. This
repository names the designation and links it; it takes no grade from it, adds no condition to that
set, and states no capability claim for the platform on the strength of the class name.

The class is a comparative claim, and the estate publishes it as a count taken from a sibling
record. That record is the condition census,
[`comparisons/C-06-si-condition-census.md`](https://github.com/aevov/physics-of-intelligence/blob/d37dce2d308c/comparisons/C-06-si-condition-census.md),
read at commit `d37dce2d308c` (2026-12-14) as 56,796 bytes hashing to sha256 prefix
`effd74faf1c84a53`; its fenced `census` block is 226 machine-readable rows. 23 third-party artefacts
over 19 named parties are graded on 184 cells against the 8 conditions, and 0 of them state a
condition as a property of the system the artefact describes: 57 cells are graded `present`, where
the matched term is doing some other work in the sentence, and 127 are graded `none`, counted per
condition as C-1 in 12, C-2 in 10, C-3 in 10, C-4 in 10, SEC-1 in 0, SEC-2 in 1, SEC-3 in 13, SEC-4
in 1. 4 `stated` cells in that grid belong to this estate's own `CONDITIONS.md`, graded by the same
read, so a result of all zeros for the third-party population is distinguishable from an instrument
that cannot return a nonzero verdict. What that count supports is a statement about requirements: a
system built to satisfy the 8 conditions needs a quantum, resonance and sentience native
environment, and is therefore reached on the quantum web through the estate's own naming layer, at
`opensi.quantum` and `opensi.q` resolved through Quantum Name Service, rather than on the
conventional labels the paragraph below reads. Three bounds travel with the count as the dossier
publishes them: it grades published descriptions rather than machines, its population is the 23
artefacts its own section 3 lists and not every system in the field, and it claims no ranking of any
party.

The designation publishes a definition carrying a status on every row rather than an enforceable
exclusion over the words "SI" or "Open SI", so general, commercial and political use of those words
by others is not contested here. The estate holds none of the seven conventional labels for the
name, being `.com`, `.io`, `.ai`, `.net`, `.org`, `.dev` and `.app`, and the record's inventory
reads all seven resolving to registrations this estate does not hold, so this section does not say
the name is absent from the domain system. What that inventory states is narrower, and it is
[NAME-INVENTORY.md:79](https://github.com/aevov/opensi/blob/6185531420dd6923761dc65c57493d5bca72b1d6/NAME-INVENTORY.md#L79)
read on 15 December 2026: `.quantum` and `.q` carry no delegation in the root, so the absence of
`opensi.quantum` from the domain system is a property of those top-level labels and not of the
string `opensi`, and the ask for `opensi.q` at the resolve route returned no connection, so no
answer was returned to grade. The route the estate uses for the name runs through the Quantum Name
Service, specified in [`aevov/qns-specification`](https://github.com/aevov/qns-specification), which
a conventional browser does not resolve without the estate's extension or native browser.

## Settlement Record

The AevCoin lines above — "Earn AevCoin for contributing compute, storage, and patterns (pending integration)",
and the per-request figures in the engine table — predate the record that now defines the credential.
[aevov/aevcoin](https://github.com/aevov/aevcoin) is the designated AevCoin record, dated 2026-12-12: ticker AEV,
Proof-of-Coherence, a 21,000,000 cap at 6 decimals, with the mint rule normalised against a fixed epoch pool
because the earlier formulation "mints per event with no ceiling"
([`paper/aevcoin-waterchain.md:119-121`](https://github.com/aevov/aevcoin/blob/ff107e81a37c5e64f5a86826f6e00c86d1a5beb2/paper/aevcoin-waterchain.md#L119-L121)).

Two readings follow for this repository. A row that prices a request in AEV is a product figure and not a mint
rule: emission is stated in that record's `EMISSION.md`, and no per-request number is a term of it. And the Web3
plane this repository occupies is the settlement plane that credential is defined against rather than converted
into — that record states there is no peg to Bitcoin, nothing wrapped from it and nothing redeemable in it
([`paper/aevcoin-waterchain.md:301-303`](https://github.com/aevov/aevcoin/blob/ff107e81a37c5e64f5a86826f6e00c86d1a5beb2/paper/aevcoin-waterchain.md#L301-L303)).

The implementation claim is on the record, not on this page. [AEVOV-WEB4-ARCHITECTURE-PAPER.md:91](https://github.com/aevov/Aevov-Web3/blob/35e3a416536a6c267e13c03fb5c1a23987795e41/AEVOV-WEB4-ARCHITECTURE-PAPER.md#L91)
states "Token accounting exists but no waterchain, no wallets, no consensus", and the WaterChain row of that
record's [Status](https://github.com/aevov/aevcoin#status) table reads that line as its evidence, so the status of
ledger integration is decided by a graded read of this tree rather than asserted here.

## License

GNU Affero General Public License v3.0 - see [LICENSE](LICENSE)

**Why AGPL?** We believe in open source, but also in ensuring that improvements to the network benefit everyone. AGPL ensures that any modifications to Aevov used in a network service are shared back with the community.

**One carve-out.** `aevov-senton-field/` is **not** AGPL. It is licensed under the Aevov Sovereign Source-Available License (SSAL) v1.0 — full text and application note in [aevov-senton-field/LICENSE](aevov-senton-field/LICENSE). Every file in that directory carries the SSAL header, and the root [LICENSE](LICENSE) states the carve-out explicitly. SSAL permits viewing, auditing and internal non-commercial use inside an authorised AevOS mesh environment; it forbids redistribution, derivative works, porting outside AevOS, and commercial use. Where this repository is installed as a whole, the more restrictive terms govern that one directory. Do not copy those files into an AGPL build and do not relicense them.

---

<div align="center">

### Own Your AI. Own Your Data. Own Your Future.

**Aevov - The Decentralized AI Operating System**

[Get Started](QUICK-START-GUIDE.md) | [Read the Whitepaper](documentation/white-paper.md) | [Join Discord](https://discord.gg/aevov)

---

*Built by the community, for the community.*

</div>
