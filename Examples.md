# Examples

This document demonstrates how AI Asset Eligibility Engine evaluates different cryptocurrency assets before they are passed to any AI trading model.

---

# Example 1 — Mature Large-Cap Asset

## Scenario

A highly liquid cryptocurrency with years of trading history and stable market behavior.

### Input

- Symbol: BTCUSDT
- Long Trading History
- High Daily Volume
- Deep Liquidity
- Stable Order Book

### Output

```json
{
  "symbol":"BTCUSDT",
  "asset_eligibility_score":96,
  "market_maturity":"Mature",
  "liquidity_quality":"Strong",
  "manipulation_risk":"Low",
  "structural_reliability":"Strong",
  "recommendation":"Eligible",
  "confidence":"98%"
}
```

### Explanation

The asset demonstrates stable market behavior, deep liquidity, and low structural manipulation risk, making it suitable for systematic AI trading.

---

# Example 2 — Newly Listed Token

## Scenario

A recently listed cryptocurrency with limited historical data.

### Input

- Symbol: NEWUSDT
- Trading History: 5 Days
- Moderate Volume
- Limited Market History

### Output

```json
{
  "symbol":"NEWUSDT",
  "asset_eligibility_score":43,
  "market_maturity":"Immature",
  "liquidity_quality":"Moderate",
  "manipulation_risk":"Medium",
  "structural_reliability":"Weak",
  "recommendation":"Limited Eligibility",
  "confidence":"76%"
}
```

### Explanation

Historical information is insufficient to confidently model long-term behavior.

---

# Example 3 — Meme Coin

## Scenario

A highly speculative token experiencing extreme volatility.

### Output

```json
{
  "symbol":"MEMEUSDT",
  "asset_eligibility_score":21,
  "market_maturity":"Immature",
  "liquidity_quality":"Poor",
  "manipulation_risk":"High",
  "structural_reliability":"Weak",
  "recommendation":"Not Eligible",
  "confidence":"91%"
}
```

### Explanation

The asset exhibits characteristics commonly associated with speculative markets, making systematic AI trading unreliable.

---

# Example 4 — Illiquid Asset

## Scenario

Low trading volume and unstable liquidity.

### Output

```json
{
  "symbol":"ABCUSDT",
  "asset_eligibility_score":32,
  "market_maturity":"Developing",
  "liquidity_quality":"Poor",
  "manipulation_risk":"Medium",
  "structural_reliability":"Weak",
  "recommendation":"Not Eligible",
  "confidence":"89%"
}
```

### Explanation

Limited liquidity significantly increases execution risk and reduces model reliability.

---

# Example 5 — Strong Mid-Cap Asset

## Scenario

Established project with healthy trading activity but lower liquidity than major assets.

### Output

```json
{
  "symbol":"LINKUSDT",
  "asset_eligibility_score":84,
  "market_maturity":"Mature",
  "liquidity_quality":"Strong",
  "manipulation_risk":"Low",
  "structural_reliability":"Strong",
  "recommendation":"Eligible",
  "confidence":"95%"
}
```

### Explanation

The asset provides sufficient liquidity and historical consistency for systematic AI trading.

---

# Eligibility Scale

| Score | Recommendation |
|-------:|----------------|
| 80–100 | Eligible |
| 60–79 | Mostly Eligible |
| 40–59 | Limited Eligibility |
| 20–39 | High Risk |
| 0–19 | Not Eligible |

---

# Typical Workflow

```
Asset Selected
      │
      ▼
Collect Market Data
      │
      ▼
AI Asset Eligibility Engine
      │
      ▼
Generate Eligibility Score
      │
      ▼
Eligible?
 ├── Yes → Continue to Trading Models
 └── No  → Reject Asset
```

---

# Notes

AI Asset Eligibility Engine evaluates whether a cryptocurrency is structurally suitable for systematic AI trading.

It does **not** predict future prices or generate buy/sell signals.

Its purpose is to improve downstream AI trading systems by filtering assets before advanced analysis begins.
