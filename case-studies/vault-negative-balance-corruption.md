# Case Study #3 — Negative Balance State Corruption Allows Vault Accounting Exploitation

> **Severity:** 🔴 Critical &nbsp;|&nbsp; **Category:** Savings Vault / Arithmetic &nbsp;|&nbsp; **Type:** State Corruption

---

## 📋 Overview

During analysis of a savings vault accounting system, I identified a critical arithmetic flaw where under specific withdrawal and interest conditions, the system can generate a **negative internal balance state**.

This corrupted state is permanently stored and reused in future calculations, leading to ongoing interest miscalculations and treasury over-allocation risk.

---

## 🐛 Vulnerability Summary

The vault tracks user deposits using a **discounted balance model**, which is updated on each withdrawal.

The issue occurs when:

- A user performs a **full withdrawal**
- Simultaneously claims **interest from treasury**
- The combined arithmetic results in a **negative discounted balance**

This negative value is:

- ❌ Not validated
- ❌ Stored in the vault state
- ❌ Reused in future interest calculations

---

## 💥 Impact

This leads to a **serious accounting corruption issue**:

| Consequence | Details |
|---|---|
| Corrupted vault state | State becomes permanently invalid |
| Incorrect interest | Future interest calculations produce wrong results |
| Corrupted math | Future withdrawals are based on corrupted state |
| Treasury drain risk | Potential for excess treasury extraction over time |

> **Result: systemic financial inconsistency and potential treasury drain**

---

## ⚔️ Exploit Scenario

1. User has accumulated principal + interest over time
2. User performs full withdrawal
3. User also triggers interest payment from treasury
4. Combined arithmetic produces **negative discounted balance**
5. Negative value is **stored in vault state**
6. Future interest calculations use corrupted balance
7. System begins generating **incorrect payouts**
8. Treasury exposure increases over time

---

## 🔎 Root Cause

- No validation on internal accounting state after update
- Assumption that balance always remains non-negative
- Negative values allowed to propagate into core state
- Arithmetic integrity not enforced at boundary layer

---

## ✅ Recommendation

Before committing updated state:

- **Enforce strict non-negative constraint** on discounted balance
- **Reject or revert** state updates if `balance < 0`
- **Treat invalid arithmetic outcomes** as unsafe state transitions

> **Core fix principle:** State must always remain mathematically valid before persistence

---

## 🔍 How I Found It

While analyzing the savings vault withdrawal + interest flow, I tested extreme edge cases where:

- Full principal withdrawal occurs
- Maximum interest payout is applied simultaneously

This revealed that the system **does not validate final computed state**, allowing invalid negative balances to be stored and reused.

---