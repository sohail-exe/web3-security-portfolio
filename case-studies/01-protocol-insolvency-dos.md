# Case Study #1 — Protocol Insolvency Edge Case Leads to Permanent Denial of Service

> **Severity:** 🔴 Critical &nbsp;|&nbsp; **Category:** Vault Accounting / DoS &nbsp;|&nbsp; **Type:** Logic Flaw

---

## 📋 Overview

During analysis of a staking accounting system, I identified a critical design flaw in how the protocol handles extreme slashing events.

If reported losses exceed total tracked assets, the core accounting function reverts due to an underflow condition in Solidity 0.8+.

This results in a complete shutdown of all protocol interactions, including staking and withdrawals.

---

## 🐛 Vulnerability Summary

The issue exists in the internal asset calculation:

Total assets are computed as:

```
staked funds + rewards − claimed − slashing
```

- If slashing exceeds available assets, the system **underflows and reverts**

Because this function is used by all major protocol actions, it becomes impossible to:

- Stake new funds
- Withdraw existing funds
- Recover system balance

---

## 💥 Impact

This creates a **permanent denial-of-service condition**:

| Consequence | Details |
|---|---|
| Protocol unusable | Entire protocol shuts down after a severe slashing event |
| No user recovery | No user action can restore functionality |
| Rescue blocked | Even "rescue staking" is blocked due to failing calculations |

> **Result: irreversible protocol freeze**

---

## ⚔️ Attack / Failure Scenario

1. Users stake assets normally
2. A severe slashing event is reported (oracle fault / validator issue)
3. Reported slashing exceeds total tracked assets
4. Accounting function reverts due to underflow
5. All dependent functions fail:
   - `staking` → blocked
   - `withdrawal` → blocked
   - `recovery` → impossible

---

## 🔎 Root Cause

- Unsafe assumption that `totalAssets ≥ totalLiabilities`
- No insolvency-safe handling logic
- Reverting math used instead of bounded accounting

---

## ✅ Recommendation

Instead of reverting on insolvency, the protocol should:

- **Cap liabilities** at total assets
- **Allow share value** to drop to zero safely
- **Keep system functions active** for recovery or shutdown

**Example logic:**

```
if liabilities > assets → return 0 instead of reverting
```

---

## 🔍 How I Found It

While reviewing the staking and withdrawal flow, I tested extreme edge-case scenarios where protocol liabilities exceeded available assets.

This revealed that the system does not handle insolvency states safely and instead **fails completely**.

---
