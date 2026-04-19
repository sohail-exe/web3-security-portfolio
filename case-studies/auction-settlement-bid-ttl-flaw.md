# Case Study #4 — Auction Anti-Sniping Mechanism Bypassed Due to Incorrect Time Reference

> **Severity:** 🔴 Critical &nbsp;|&nbsp; **Category:** Auction Mechanism / Time Logic &nbsp;|&nbsp; **Type:** Incorrect State Reference

---

## 📋 Overview

During analysis of auction settlement logic, I identified a critical design flaw in the enforcement of the bidding cooldown period (`BID_TTL`).

The system intends to prevent rapid settlement after a recent bid. However, the implementation incorrectly measures time from **coin creation** instead of the **last bid event**, making the anti-sniping mechanism ineffective.

---

## 🐛 Vulnerability Summary

The auction system stores the timestamp of the last bid, but **does not use it** for settlement validation.

Instead, settlement logic relies on:

- **Coin age** (time since auction creation)

This leads to a mismatch between intended and actual behavior:

| | Behavior |
|---|---|
| **Intended** | Enforce delay after last bid |
| **Actual** | Enforce delay after auction start |

> As a result, `BID_TTL` does **not** protect active bidding periods.

---

## 💥 Impact

This flaw **breaks a core fairness guarantee** in the auction system:

1. Attacker can wait until auction coin is sufficiently old
2. Place a minimal valid bid
3. Immediately settle the auction in the next block
4. Prevent any competitive response from other bidders

| Consequence | Details |
|---|---|
| Unfair captures | Auctions can be captured at minimum price |
| Protection bypassed | Anti-sniping protection is effectively bypassed |
| Integrity broken | Bid competition integrity is broken |

---

## ⚔️ Exploit Scenario

1. Auction is created and remains active for some time
2. No recent bids are placed for a period longer than `BID_TTL`
3. Attacker waits until **coin age exceeds** `BID_TTL`
4. Attacker places a **minimal valid bid**
5. Attacker immediately calls settlement function
6. Time check **passes** (based on coin age)
7. Auction is settled instantly
8. Competitors have **no opportunity to react**

---

## 🔎 Root Cause

- Misinterpretation of time-based security requirement
- Using **coin creation time** instead of **last bid timestamp**
- Unused state variable (`LAST_BID.timestamp`)
- Incorrect use of `ASSERT_SECONDS_RELATIVE`

---

## ✅ Recommendation

Replace **coin-age-based timing** with **bid-based timing**.

- Use `ASSERT_SECONDS_ABSOLUTE`
- Anchor delay to `LAST_BID.timestamp`

> **Core fix principle:** Security checks must reference the actual event being protected (last bid), not contract creation time.

---

## 🔍 How I Found It

While reviewing auction settlement logic, I noticed that a timestamp was stored for the last bid but **never used** in timing validation.

This led to testing whether settlement delay was truly bid-based, revealing that the system instead relies on **coin age**, allowing premature settlement after simple waiting.

---