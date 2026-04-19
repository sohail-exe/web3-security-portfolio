# Case Study #2 — Strategy Failure Causes Full Vault Withdrawal Denial of Service

> **Severity:** 🔴 Critical &nbsp;|&nbsp; **Category:** Vault Architecture / DoS &nbsp;|&nbsp; **Type:** Missing Error Isolation

---

## 📋 Overview

During analysis of a multi-strategy vault system, I identified a critical design flaw in how withdrawal logic handles external strategy failures.

If a single integrated strategy reverts during withdrawal, the entire vault withdrawal process fails — even when sufficient idle liquidity is available.

This results in a **system-wide denial of user funds access**.

---

## 🐛 Vulnerability Summary

The vault processes withdrawals in a sequential order:

1. First uses **idle liquidity**
2. Then pulls from **external strategies** one by one

The issue occurs because:

- Each strategy call **must succeed**
- If any strategy reverts → **entire withdrawal transaction reverts**
- No fallback mechanism exists

---

## 💥 Impact

This creates a **severe usability and safety issue**:

| Consequence | Details |
|---|---|
| Funds inaccessible | Users cannot withdraw even if vault has sufficient total liquidity |
| Single point of failure | A single broken or paused strategy blocks all withdrawals |
| System unusable | Entire vault becomes effectively unusable during partial failure |

> **Result: full withdrawal denial-of-service**

---

## ⚔️ Failure Scenario

1. Users deposit funds into vault
2. Funds are distributed across multiple strategies + idle balance
3. One strategy:
   - becomes paused, **OR**
   - reverts due to external protocol issue, **OR**
   - is malicious
4. User attempts withdrawal
5. Vault tries to withdraw sequentially
6. Call to broken strategy reverts
7. Entire withdrawal transaction fails
8. Even **idle funds become inaccessible**

---

## 🔎 Root Cause

- No error handling around external strategy calls
- Strict sequential execution model
- No isolation between strategy failures
- Missing **"fail-soft"** architecture

---

## ✅ Recommendation

Vault should not depend on all strategies being healthy.

Instead:

- **Wrap strategy calls** in safe execution (`try/catch` style)
- **Skip failing strategies**
- **Continue withdrawal** from remaining sources
- **Emit failure event** for monitoring

> **Core principle:** One failed integration should not block system liquidity

---

## 🔍 How I Found It

While reviewing the vault withdrawal flow, I tested scenarios where one integrated strategy becomes non-functional.

This revealed that the system **assumes all strategies are always available**, which is unrealistic in real DeFi environments where:

- protocols pause
- strategies fail
- external dependencies break

---