# Jack Thomas Mann, Jr.

**National Security | JD Candidate | Radically Open Source**

[LinkedIn](https://www.linkedin.com/in/jack-mann-cissp-pmp-91368512a/)

Systems programming, low-level networking & assembly, reverse engineering, open-data infrastructure, and technology/IP law.

## Featured Work

| Project | Stack | Summary |
|---|---|---|
| [**RedeemedNet**](https://github.com/netmaster296/RedeemedNet) | Rust, x86_64 ASM | Clean-room 7-layer networking suite replacing L2 Ethernet/ARP/STP (`RNL2` Quad-DH + uRPF + Dijkstra ECMP DAG), L3 IP/BGP/NAT (`RNL3` chained Ed25519 SCION PCBs + $\mathbb{F}_{2^{127}-1}$ Hop Fields + geofencing), L5.5 DNS/WebPKI (`RNNM` blinded Kademlia DHT + 256-bit SMT + witness-quorum STHs + `rnet-dnsd` OS-level `.rnet` split-DNS), and L7 HTTP/Cookies (`RNAP` attenuable capabilities + incremental BLAKE3 Merkle streaming), linked end-to-end with `newnet` & `RedeemedAegis`. Dual-backend Win64/Linux SysV x86_64 ASM (`2.74 GB/s` M127 MAC, `3.37 GB/s` SSE4.2 CRC32C, `16.93 Mpkt/s` pure-safe lock-free SPSC ring) + `#![forbid(unsafe_code)]` fallback, standing 7-layer static-site (`rnet-site`), dynamic reverse-proxy (`rnet-proxy`), zero-RAM multi-GB BLAKE3 Range streaming (`rnet-stream`), and sovereign `.rnet` resolver (`rnet-dnsd`) daemons, **43/43 security gates**, **49/49 adversarial audit findings remediated**, and **92/92 dual-OS tests**. |
| [**RedeemedAegis**](https://github.com/netmaster296/RedeemedAegis) | Rust, x86_64 ASM | **Future-proof infrastructure** — open-source, assembler-accelerated, `newnet`-powered identity-first edge cloud running 100% locally at $0 spend: Maglev Anycast (`353M lookups/s`), AVX2 WAF (`26.1 GB/s`), AVX2 CRLF (`63.9 GB/s`), register-resident $\mathbb{F}_{2^{127}-1}$ Wegman–Carter MAC (`3.64 GB/s`), Ed25519 DNSSEC/DoH, gas-metered Workers VM (`464k ops/s`), `AKV2` AEAD KV snapshots, `AGP2` encrypted gossip, BBRv1 legacy TCP bridge, and a full Data-in-Transit & Data-at-Rest security audit (`12/13` remediated & test-proven). |
| [**project-redemption**](https://github.com/netmaster296/project-redemption) | Rust, WGSL | Standalone 30-crate engine implementation compatible with *Star Wars: Knights of the Old Republic II — The Sith Lords* data files (NWScript VM, pure-Rust Bink 1 decoder, wgpu renderer, walkmesh, rules, combat, dialogue, saves). |
| [**newnet**](https://github.com/netmaster296/newnet) | Rust, x86_64 ASM | Identity-first encrypted UDP session layer & gateway (`Noise_IK_25519_ChaChaPoly_SHA256`, stateless cookie, RFC 9002 loss/PTO, NewReno & BBRv1, QUIC-style connection migration, `newnet-gate` TCP/UDP/DNS proxy, Wireshark dissector, and x86_64 AVX2/SSE4.2/BSF inline assembly achieving 35.9× ACK-scan & 62.7× CRC32C speedups and 447 Mbps encrypted UDP loopback). |
| [**Algorithmic-Trading**](https://github.com/netmaster296/Algorithmic-Trading) | Rust, x86_64 ASM, Python | Zero-allocation Price-Time Priority Limit Order Book (`10.6M ops/s`, `50.1 ns` p50), lock-free SPSC ring buffer (`110.8M msgs/s`), binary OUCH (TCP) & ITCH (UDP + SSE4.2 CRC-32C) wire protocols, `tzcnt`/`lzcnt` 4,096-tick ASM bitmap scanner, and CPCV momentum strategy research. |
| [**Quantum-Connection-Protocol**](https://github.com/netmaster296/Quantum-Connection-Protocol) | Python, Rust, Qiskit | BB84 & E91 (CHSH Bell-inequality) QKD simulator with 25.8M pulses/s vectorized channel, Lim et al. (2014) finite-key decoy bounds, LDPC BP vs. CASCADE/Winnow reconciliation, $O(n \log n)$ FFT Toeplitz privacy amplification, and `QKD1` binary wire protocol with Wegman–Carter MAC (`655 MiB/s` Rust FFI) & live MITM defense. |
| [**courtlistener-workbench**](https://github.com/netmaster296/courtlistener-workbench) | Rust, x86_64 AVX2, Python, DuckDB | Reproducible CourtListener bulk-data warehouse with FK orphan quarantine, DuckDB/Parquet ETL, and native `citgraph-rs` AVX2 ASM graph engine (`871M edges/s` PageRank & Kleinberg HITS, iterative Tarjan SCC, precedent lineage). |
| [**variant-workbench**](https://github.com/netmaster296/variant-workbench) | Rust, x86_64 AVX2, Python, DuckDB | Reproducible GRCh38 genetic variant warehouse (~768 GB public sources -> 5.53 GiB SHA-256-verified tables) plus `varscan-rs` AVX2 ASM VCF 4.2/BGZF scanner (`451 MB/s`, `3.74M variants/s`) and $O(\log N + k)$ augmented interval tree (`3.42M queries/s`). |
| [**decomp-ai-reference-guide**](https://github.com/netmaster296/decomp-ai-reference-guide) | Legal Research | U.S., EU, and UK legal reference guide on game decompilation, DMCA § 1201, EULAs, clean-room reimplementations, and AI-assisted modding. |
| [**NOLakeIndex**](https://github.com/netmaster296/NOLakeIndex) & [**CascadiaFalling**](https://github.com/netmaster296/CascadiaFalling) | C#, HarmonyX, GIS, Unity | Spatial grid index (20×–80× `LakeAt` speedup across 200M+ verified test points), 400 km Puget Sound custom map, and BepInEx plugins ([`NOAIFlightFix`](https://github.com/netmaster296/NOAIFlightFix), [`NOGridLetters`](https://github.com/netmaster296/NOGridLetters), [`NOCloudDeck`](https://github.com/netmaster296/NOCloudDeck), [`NOAirbaseLightsFix`](https://github.com/netmaster296/NOAirbaseLightsFix)) — **14,100+ GitHub release downloads**. |

## Custom-Hosted Websites

All 4 of my live websites run end-to-end on my custom open-source networking and edge infrastructure ([**RedeemedAegis**](https://github.com/netmaster296/RedeemedAegis) + [**newnet**](https://github.com/netmaster296/newnet) + [**RedeemedNet**](https://github.com/netmaster296/RedeemedNet) — zero Cloudflare or hyperscaler edge):

- [**guerrillacite.com**](https://guerrillacite.com) (`www.guerrillacite.com`, `guerillacite.com`)
- [**billing.guerrillacite.com**](https://billing.guerrillacite.com)
- [**downloads.guerrillacite.com**](https://downloads.guerrillacite.com)
- [**guerrillalawfare.legal**](https://guerrillalawfare.legal) (`www.guerrillalawfare.legal`, `guerillalawfare.legal`)

## Upstream Open-Source Contributions

- **Legal, Civic & Policy Infrastructure:** Merged PRs in [Free Law Project (`juriscraper`)](https://github.com/freelawproject/juriscraper/pull/2494), [PolicyEngine (`policyengine-us`)](https://github.com/PolicyEngine/policyengine-us/pull/12586), and [Open States (`openstates-scrapers` #6155](https://github.com/openstates/openstates-scrapers/pull/6155), [#6156)](https://github.com/openstates/openstates-scrapers/pull/6156); open contributions across `eyecite`, `juriscraper`, `documentcloud`, and `zotero/translators`.
- **Game Modding Ecosystem:** Merged package releases in [NOMNOM](https://github.com/KopterBuzz/NOMNOM/pulls?q=is%3Apr+author%3Anetmaster296+is%3Amerged).
