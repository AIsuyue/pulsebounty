# PulseBounty — Trustless On-Chain Bounty Escrow & Builder Reputation on Gno.land

**PulseBounty** is a native Gno 0.9 (`v1.8.1`) on-chain bounty escrow and composable builder reputation protocol deployed live on **Gno.land Onyx Testnet (`onyx-1`)**.

Sponsors lock `ugnot` directly in the realm escrow, community members can co-fund open bounties (`TopUpBounty`), builders submit verifiable proof links (`SubmitWork`), sponsors release escrowed payouts atomically (`AwardBounty`), and expired unfulfilled bounties refund safely (`CancelExpiredBounty`) — all rendered natively through `gnoweb` Markdown with zero centralized backend.

- **Live `gnoweb` Dashboard:** https://latest.testnets.gno.land/r/g15zvyg5pumcg7wy63q7mcdjgav030qhmaqu556z/pulsebounty
- **Live Leaderboard:** https://latest.testnets.gno.land/r/g15zvyg5pumcg7wy63q7mcdjgav030qhmaqu556z/pulsebounty:leaderboard
- **Live CLI Guide:** https://latest.testnets.gno.land/r/g15zvyg5pumcg7wy63q7mcdjgav030qhmaqu556z/pulsebounty:guide
- **Live Showcase & Demo Video:** https://aisuyue.github.io/pulsebounty/ ([Direct MP4](https://aisuyue.github.io/pulsebounty/pulsebounty-demo.mp4))

---

## Architecture

PulseBounty is intentionally split into two composable Gno modules:

1. **Pure Package (`p/scoring`)** — `gno.land/p/g15zvyg5pumcg7wy63q7mcdjgav030qhmaqu556z/pulsebounty/scoring`
   - Stateless, deterministic, zero-external-dependency library reusable by any Gno realm.
   - `ReputationScore(wins, submissions, totalEarnedUGNOT)` — combines win points (+100/win), capped participation points, earned `GNOT` volume points, and a +40 precision bonus (`>= 2 wins` & `>= 50%` acceptance rate).
   - `RankTier(score)` — maps scores to `Newcomer`, `Apprentice`, `Builder`, `Veteran`, `Grandmaster`, `Mythic`.
   - `FormatUGNOT(amount)` — exact integer-to-decimal `GNOT` formatter without floating-point drift.
   - `ValidateTitle` / `ValidateProofURL` — reusable input sanitizers.

2. **Escrow Realm (`r/pulsebounty`)** — `gno.land/r/g15zvyg5pumcg7wy63q7mcdjgav030qhmaqu556z/pulsebounty`
   - **Gno 0.9 Security Model:**
     - Uses threaded `cur realm` (`cur.Previous().Address()`) for all caller authorization — never stack-walking `PreviousRealm()`.
     - Protects `CreateBounty` and `TopUpBounty` against `OriginSend` phishing/TOCTOU by requiring both `runtime.AssertOriginCall()` and `cur.Previous().IsUserCall()`.
     - Mints `banker.NewBanker(banker.BankerTypeRealmSend, cur)` ephemerally inside payout functions (never persisted in realm state) and enforces Checks-Effects-Interactions before `SendCoins`.
     - Emits structured on-chain events (`BountyCreated`, `BountyToppedUp`, `SubmissionCreated`, `BountyAwarded`, `BountyCancelled`) via `chain.Emit`.
   - **Multi-Route `gnoweb` UI (`Render(path)`):**
     - `""` — Live protocol snapshot (Active Escrow Locked, Total Paid Out, Open/Awarded counts) + Bounty Board table.
     - `"bounty/<id>"` — Full specification, submissions table, winner badge, and ready-to-run `gnokey` command.
     - `"leaderboard"` — Sorted builder reputation leaderboard powered by `p/scoring`.
     - `"guide"` — Turnkey CLI commands for sponsors, co-funders, and builders.

---

## Live Onyx Testnet (`onyx-1`) Deployment & Verified Transactions

| Action | Height | TX Hash | Details |
| --- | --- | --- | --- |
| Deploy `p/scoring` | `1614092` | `7fUsQLCWW3SFgYwLB/fvM7xFM70jDwKJLVk59H8q5P4=` | Pure reputation & formatting package |
| Deploy `r/pulsebounty` | `1614106` | `fU9P7v/j3kahFdUddU92gndSAJNCPPag5ec9XjSpJLM=` | Core escrow realm (`g1cc297a5t4k9lu25zsrqkqcx6as8e5xzqxhr5x0`) |
| `CreateBounty` (#1) | `1614128` | `TDUj+9qyp+ls0BLwOzge9Pi69hgowLw/eSyfaMJpGv4=` | Escrowed `2 GNOT` (`package`) |
| `TopUpBounty` (#1) | `1614130` | `dTsh4VhR9qx8UizrXRnAfAThMo09MsMi8JoxuUXoi2s=` | Co-funded `+0.5 GNOT` -> `2.5 GNOT` |
| `SubmitWork` (#1) | `1614132` | `OlTaFOuPsjuKFwqtY/k+Tm1TnL62C47tTqPzy99ojeU=` | Proof submitted by `g1djyax9...5kz0` |
| `AwardBounty` (#1) | `1614158` | `7d0YyQfZliwVtsY+ftMkNvuVsLK6apUKiCnHgiK2jic=` | Released `2.5 GNOT` from escrow -> `Builder` tier |
| `CreateBounty` (#2) | `1614150` | `fuVttrMtsOFSXgA6HvnNasjTpW0hhR1onjE4o2G7Ijg=` | Escrowed `3 GNOT` (`realm`, OPEN) |
| `SubmitWork` (#2) | `1614151` | `gHjDkYrgoJhvxiBqcE1imaYQ+AgTDk/6RZaQKXIZCF4=` | Active submission on Bounty #2 |

---

## Run Tests & Lint Locally

```bash
# Requires Gno v1.8.1 (gno, gnokey)
gno test -v ./...
gno lint ./...
```

All **8/8 unit & security tests** pass across `p/scoring` and `r/pulsebounty`:
- `TestReputationScoreAndTiers`
- `TestFormatUGNOT`
- `TestValidators`
- `TestFullBountyEscrowLifecycle` (create -> top-up -> multi-submit -> award -> payout -> leaderboard -> 4 Render routes)
- `TestCancelExpiredBountyRefundsSponsor`
- `TestUnauthorizedAwardPanics`
- `TestSponsorCannotSubmitOwnBounty`
- `TestEarlyCancelPanics`

## License

MIT
