# Case Study #5 — Oracle Sanity Check Can Be Bypassed Leading to Unlimited Reward Inflation

> **Severity:** 🔴 Critical &nbsp;|&nbsp; **Category:** Oracle Security / Reward System &nbsp;|&nbsp; **Type:** Fail-Open Configuration

---

## 📋 Overview

During analysis of the oracle reward aggregation system, I identified a critical configuration flaw where **missing initialization** of a sanity validation component causes the system to operate in an **unsafe default state**.

If the validator sanity checker is not explicitly configured, oracle outputs are accepted without validation, allowing extreme reward values to be recorded.

This leads to **unbounded reward inflation** and potential protocol insolvency.

---

## 🐛 Vulnerability Summary

The system includes an optional sanity validation module intended to verify oracle-reported values.

However:

| Condition | Result |
|---|---|
| Sanity checker not set (default = zero address) | Validation step is completely skipped |
| Oracle values | Accepted without bounds or checks |

> This creates a **fail-open security design flaw**

---

## 💥 Impact

This issue enables **catastrophic protocol-level failure**:

1. A single oracle (or compromised oracle key) can report extreme reward values
2. These values are **accepted without validation**
3. Reward inflation directly affects **exchange rate calculations**
4. Staked token valuation becomes **artificially inflated**

| Consequence | Details |
|---|---|
| Inflated redemptions | Users can redeem inflated value |
| Protocol insolvency | Protocol becomes financially insolvent |
| Reward system failure | Entire reward system is compromised |

---

## ⚔️ Exploit Scenario

1. System is deployed **without configuring** sanity checker
2. Oracle submits reward data
3. Sanity validation is **skipped** due to missing configuration
4. Oracle reports **extremely large reward values**
5. System accepts values **without validation**
6. Reward state is updated with invalid magnitude
7. Token valuation is **inflated**
8. Users can redeem **disproportionate value** from protocol

---

## 🔎 Root Cause

- Optional security dependency not enforced
- Missing **fail-closed** validation design
- Default zero-address treated as valid configuration state
- No internal bounds checking on oracle input values

---

## ✅ Recommendation

The system should **never operate without validation safeguards**.

Recommended fixes:

- **Enforce sanity checker** to be mandatory during initialization, **OR**
- **Revert** if sanity checker is not configured
- **Add internal bounds validation** for oracle outputs

> **Core principle:** Security-critical systems must fail closed, not fail open

---

## 🔍 How I Found It

While reviewing oracle aggregation logic, I noticed that sanity validation was **conditionally executed** based on an optional contract address.

Testing the default deployment state revealed that if this address is not configured, **all validation logic is bypassed**, allowing unrestricted oracle influence over reward calculations.

---