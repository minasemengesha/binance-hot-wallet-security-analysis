# Task 1: Evidence and attack reconstruction
## Attack-sequence diagram

![Attack-sequence diagram](../diagrams/binance-attack-sequence.png)

## Initial Attack Vector Analysis

The incident involved two distinct initial attack vectors.

The first occurred in June 2026, when Engineer A installed a tampered Homebrew package while attempting to obtain an AI coding tool. The second occurred in September 2026, when Engineer B was targeted through a recruitment process involving a malicious take-home assignment setup.

These attacks used different entry methods: a tampered software package and recruitment-based social engineering. The attacker subsequently used compromised workstations, internal tools and deployment credentials to reach Binance's production signing infrastructure.

Therefore, the incident involved multiple initial attack vectors rather than a single initial entry point.

## Financial Evidence and Comparison
### Revised evidence comparison

![Attack-sequence diagram](../diagrams/binance-financial-vidence-dashboard.png)

The Binance frozen-fund timestamps and later Elliptic estimate are reported in the incident comparison material; the Binance replenishment updates are also published in its official announcements. 
Binance Support+3


Additional reported frozen estimate: approximately $2.7B. The assignment includes this figure, but its exact source and reporting time need confirmation before we attribute it to a particular organization.

### Comparison and Reconciliation of Financial Estimates

The reported loss estimates range from $5.91 billion to $6.43 billion. Binance reported approximately $6.34 billion, while Chainalysis estimated $5.91 billion, TRM Labs $6.36 billion, and Elliptic $6.43 billion.

These differences may result from different valuation times, asset prices, blockchain coverage, and calculation methodologies.

Frozen-fund estimates also changed over time. Binance reported approximately $2.54 billion frozen at one point and later reported approximately $3 billion. Elliptic independently verified approximately $2.85 billion. These figures should not be treated as contradictory without considering their reporting times and measurement methods.

Binance's replenishment figure increased from 90% on 31 October to 98% in its subsequent November update. Replenishment means Binance replaced the value of affected assets using its own resources and other designated funds. It is different from recovering or freezing the attacker's funds.

For consistency, this report adopts Binance's reported loss estimate of **$6.34 billion** as its primary reference figure. The other estimates are retained for comparison rather than treated as incorrect.