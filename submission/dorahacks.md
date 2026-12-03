# DoraHacks submission — ReleaseTrail

> **Submission draft updated 2026-12-03:** The Gno.land realm is now **live and publicly readable** and native tests have passed. The core user journeys still require confirmed signed Publish and independent Review transactions; a genuine demo video is not yet recorded. The DoraHacks entry is **not submitted**.

## Project name
ReleaseTrail

## Short description
ReleaseTrail is a Gno.land-native product release registry that records authenticated caller-authored milestones, external evidence links, independent verification or flag decisions, and non-destructive retractions. Anyone can inspect the public review trail directly on-chain using gnoweb; no backend or account system is required.

## Detailed description
Release notes are often editable, fragmented, and difficult to verify. ReleaseTrail turns each milestone into a public on-chain claim, with the authenticated calling address, block height, version, summary and evidence link recorded immutably. Other wallets can verify or flag a milestone, while the original publisher may retract it without erasing historical provenance. A native `Render(path)` function provides a browsable Gno.land interface, including signed reviewer addresses and block heights.

The project's strength is deliberate simplicity and transparency: the registry only establishes provenance and wallet-signed opinions, not the accuracy of linked claims or the identity of reviewers. Gno's native realm architecture keeps the logic, state and public UI on the same chain.

## Category
Realm / decentralized application

## Technology
Gno, Gno.land realm, gnoweb Markdown renderer, `chain/runtime` and `strconv`/`strings`; shell deployment helper; optional Adena wallet and gnokey.

## GitHub repository
https://github.com/samertall/releasetrail

## Live testnet URL
**Live and publicly readable (verified 2026-12-03).** The contract's public page renders, though no releases have been published yet.

Canonical Gno.land realm: https://onyx.testnets.gno.land/r/g1z4kaltz0g3qj5ey8jefjwfkeqah428vv4syy85/releasetrail

Public frontend: https://releasetrail.vercel.app/

## On-chain contract path
`gno.land/r/g1z4kaltz0g3qj5ey8jefjwfkeqah428vv4syy85/releasetrail` — active and publicly browsable

## Transaction proof
- Add package: `5d3b2211a5f01d01ad25e31844708d79eb900a108365271bc85d0e30586dacc5` — executed with `msg:0,success:true` at Onyx block 1,351,554. [Receipt](https://rpc.onyx.testnets.gno.land:443/tx?hash=0x5d3b2211a5f01d01ad25e31844708d79eb900a108365271bc85d0e30586dacc5). This is **package submission, not activation**.
- Publish release: [ACTUAL_TX_HASH]
- Review by separate wallet: [ACTUAL_TX_HASH]
- Retract a demo release (optional): [ACTUAL_TX_HASH]

## Demo video
**Pending signed usage.** Record a real functional demonstration once Publish and Review transactions succeed. Do not substitute a simulation or generated fake transactions.

## Builder
Samer Tallauze — Product Design & Engineering; Amman, Jordan. [https://samertall.com](https://samertall.com)

## Main innovation
An auditable, non-destructive software-delivery record with independent wallet signatures, accessible directly through a stateful Gno realm's built-in public UI. Unlike a static changelog, its review trail cannot be silently rewritten by the release publisher.

## What to show judges
Show actual Publish, an independent Review, a failed self-review, release detail with signed review, a Retract, and source/test files. Demonstrate everything on the same public testnet realm with a working link.

## Important rule checks
- Do not name the project with the banned `Gno` prefix.
- Do not submit code-only or concept-only work.
- Do not invent deployment addresses, outcomes, demo links, or hashes.
- Submit only once for this distinct project.
- Deadline: **December 18, 2026 at 01:00 UTC** (Jordan time 04:00).
