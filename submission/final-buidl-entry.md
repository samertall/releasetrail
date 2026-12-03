# ReleaseTrail — Gnome Tavern DoraHacks BUIDL entry

> **Prepared on December 3, 2026. DRAFT, NOT SUBMITTED.** Do not mark complete until a genuine Gno contract-call demonstration is recorded and linked. Public on-chain deployment is verified; the registry is currently empty. Do not invent Publish or Review transaction hashes.

## BUIDL name
ReleaseTrail

## Tagline
Ship with evidence. Verify with your wallet.

## Short description
ReleaseTrail is a live Gno.land release registry that records wallet-authenticated product milestones, external evidence, signed verify/flag decisions, and non-destructive retractions—all publicly inspectable on-chain.

## Project overview
Software releases are often announced in mutable changelogs, chat threads, and dashboards. It is difficult to see which wallet published a milestone, what evidence it linked, and who publicly supported or challenged the claim. ReleaseTrail provides a transparent on-chain provenance trail for product delivery.

Running as a stateful Gno realm on the Onyx testnet, ReleaseTrail lets a publishing wallet record a project name, version, release notes and an HTTPS evidence link. The contract derives the author from the authenticated caller rather than trusting a user-entered address, then records the block height. Another wallet may submit one immutable `verify` or `flag` decision per release. A publisher can later retract a claim without deleting the original or earlier reviews.

The app pairs Gno.land's native `Render(path)` public pages with a responsive Vercel frontend for browsing the current registry and requesting transaction signatures using Adena. There is no proprietary user-account database. The Gno realm remains the canonical source of truth. Source code and native Gno tests are public.

**Important limitation:** A signed review represents a wallet's opinion, not proof that an external audit or claim is accurate. The contract checks per-address uniqueness but does not establish unique real-world identity or guarantee evidence integrity.

## Public URLs
- Product site (live): https://releasetrail.vercel.app/
- Canonical Gno realm (live): https://onyx.testnets.gno.land/r/g1z4kaltz0g3qj5ey8jefjwfkeqah428vv4syy85/releasetrail
- Public GitHub source and README: https://github.com/samertall/releasetrail
- Contract source: https://github.com/samertall/releasetrail/blob/main/realm/releasetrail.gno
- Native Gno source tests: https://github.com/samertall/releasetrail/actions/runs/47055934202
- Onyx package transaction: https://rpc.onyx.testnets.gno.land:443/tx?hash=0x5d3b2211a5f01d01ad25e31844708d79eb900a108365271bc85d0e30586dacc5

## On-chain deployment proof
- Network: Onyx, `onyx-1`
- Package: `gno.land/r/g1z4kaltz0g3qj5ey8jefjwfkeqah428vv4syy85/releasetrail`
- Add-package transaction: `5d3b2211a5f01d01ad25e31844708d79eb900a108365271bc85d0e30586dacc5`
- Block: `1,351,554`
- Receipt: `msg:0,success:true`
- On December 3, 2026, the public chain reported `status: live` and the `Render` and `qfuncs` RPC queries succeeded.
- Current visible registry: `0 releases, 0 verifications, 0 flags` as checked December 3, 2026.

## Gno functions
`Publish(project,version,summary,evidenceURL)`, `Review(releaseID,outcome)`, `Retract(releaseID)`, `Count()`, `Detail(releaseID)`, and `Render(path)`.

## What makes it different
- Authenticated on-chain release authorship and block-height provenance.
- Evidence links and a tamper-resistant review trail in the same stateful realm.
- Built-in gnoweb rendering plus an independent, accessible Adena frontend.
- Non-destructive retraction with permanent historical context.
- Bounded, sanitized public input and explicit disclosure of trust limitations.

## Technologies
Gno; Gno.land realm and chain runtime; gnoweb Markdown rendering; Adena Wallet; vanilla HTML/CSS/JavaScript; Vercel; GitHub Actions; Onyx `onyx-1` RPC.

## Demo video — REQUIRED BEFORE FINAL SUBMISSION
[ADD VERIFIED PUBLIC VIDEO URL AFTER RECORDING A REAL ON-CHAIN DEMO]

Demonstrate:
1. Current ReleaseTrail homepage and canonical live realm.
2. Adena publisher wallet signing `Publish` and its successful transaction receipt.
3. Public release record with authentic author, block height and evidence URL.
4. A different wallet signing `Review`; display updated counts and review provenance.
5. Show Gno source and native tests. Retraction is optional and should use a disposable demo record.

Do not claim any successful call that has not been submitted and verified.

## Remaining real transaction receipts
- Publish tx: **pending wallet approval**
- Review tx: **pending distinct wallet**
- Retract tx: **optional and pending**

## Submission checklist
- [x] Live Onyx Gno realm and real on-chain package transaction
- [x] Public repository and production frontend
- [x] README and native Gno tests
- [ ] First signed Publish transaction and visible record
- [ ] Separate wallet's signed Review and visible record
- [ ] Genuine demo recording of functional realm and public video URL
- [ ] DoraHacks BUIDL saved and final submission URL verified

**Hackathon submission deadline:** 2026-12-18 01:00 UTC.

**Builder:** Samer Tallauze — Product Design & Engineering.
