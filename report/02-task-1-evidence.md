# Task 1: Evidence and Attack Reconstruction
## 1.1 Attack-Sequence Diagram

![Attack-sequence diagram](../diagrams/binance-attack-sequence.png)

**Figure 1.** Reported attack sequence and earlier workstation exposure, June–30 October 2026.

### Attack Timeline and Trust-Boundary Analysis

The sources describe an earlier workstation security event in June and a reported attack chain beginning with Engineer B's workstation in September. They do not establish that the June event was part of, or enabled, the October attack.

**June 2026 – Earlier workstation exposure:** Engineer A installed a tampered Homebrew package while attempting to obtain an AI coding tool. Binance detected suspicious activity, replaced the device, and rotated related credentials. This event is relevant background, but its connection to the later attack has not been established [1], [3].

1. **September 2026 – Engineer B's workstation:** Engineer B was approached through a recruitment platform and ran a malicious take-home assignment setup on a work computer. A development tool component, `pyenv`, was replaced and communicated with an attacker-controlled server.
2. **20 October 2026 – Internal environment:** The attacker used Engineer B's compromised computer and an internal AI tool to gain control of the computers belonging to Engineers A and C. The attacker also discovered a container deployment token on Engineer A's computer.
3. **29 October 2026 – Production deployment:** The attacker used Engineer C's computer and Engineer A's credentials to deploy a container and execute a script that reached the internal wallet signing service.
4. **29 October 2026 – Hot-wallet transactions:** On-chain outflows began at approximately 20:05 UTC across ten blockchain networks, with most occurring within about 20 minutes.
5. **30 October 2026 – Ethereum delegation cleared:** Binance cleared the Ethereum delegation at approximately 00:10 UTC. This was a response to the unauthorized delegation that could have allowed the attacker to sweep new deposits.

### Trust Boundaries Crossed

The attack crossed several important security boundaries:

- **TB1 – Internet to Engineer B's workstation:** The malicious recruitment assignment setup introduced the first reported access in the described September-to-October attack chain.
- **TB2 – Employee workstations to internal systems:** The attacker used Engineer B's compromised workstation and internal tooling to gain access to other engineers' computers.
- **TB3 – Workstation to deployment platform:** The attacker used Engineer A's credentials and the deployment token to access the container deployment environment.
- **TB4 – Deployment platform to production signing service:** The deployed container provided a path to the internal signing service.
- **TB5 – Signing service to hot-wallet transactions:** The signing service produced valid signatures for transactions outside the normal withdrawal process.

### Compromised Assets

The assets involved included employee workstations, engineer credentials, internal AI tooling, the container deployment token, the deployment platform, the production signing service, and hot-wallet funds.

### Initial Attack Vector Analysis

The available evidence supports one reported initial access route in the described September-to-October attack chain, and a separate earlier workstation exposure in June whose relationship to that chain is unconfirmed.

In June 2026, Engineer A installed a tampered Homebrew package, after which Binance detected suspicious activity, replaced the device, and rotated related credentials. The public accounts reviewed do not establish that this event provided access used in October.

The reported September route began when Engineer B was targeted through recruitment-based social engineering involving a malicious take-home assignment setup. The described chain then continued through compromised workstations, internal tools, and deployment credentials toward the production signing infrastructure.

Therefore, this report does not count the June event as a confirmed second initial attack vector for the October incident. The later movement between workstations and production systems represents subsequent stages of the reported September-to-October chain, not additional initial attack vectors.

## 1.2 Financial Evidence and Comparison

![Financial evidence comparison infographic](../diagrams/binance-financial-evidence-dashboard.png)

**Figure 2.** Comparison of reported losses, frozen funds, and Binance's replenishment estimates.

### Comparison of Financial Estimates

The reported loss estimates range from **$5.91 billion to $6.43 billion**:

- **Chainalysis:** approximately $5.91 billion.
- **Binance:** approximately $6.34 billion.
- **TRM Labs:** approximately $6.36 billion.
- **Elliptic:** approximately $6.43 billion.

The estimates differ because the organizations may use different valuation times, asset prices, blockchain coverage, and calculation methodologies. These differences do not necessarily mean that one estimate is incorrect.

### Frozen Funds

The incident reports contain different estimates of frozen funds:

- Binance reported approximately **$2.54 billion** frozen at one point.
- A later Binance update reported approximately **$3 billion**.
- Elliptic reported approximately **$2.85 billion**.
- An additional reported estimate was approximately **$2.7 billion**; its exact source and reporting time are not clearly identified in the assignment material.

These figures should be interpreted in the context of when they were reported and the methods used to calculate them. They should not be presented as if they were all measured at the same time.

### Binance's Replenishment

Binance's reported replenishment estimate increased from **90% to 98%** across subsequent updates. Replenishment refers to Binance's reported replacement of the value of affected assets. It is different from freezing the attacker's funds or recovering stolen assets.

### Selected Financial Figure for This Report

For consistency, this report adopts Binance's reported loss estimate of **$6.34 billion** as its primary reference figure. The estimates from Chainalysis, TRM Labs, and Elliptic are retained for comparison.

This is a consistent reporting choice, not a claim that Binance's estimate is the only correct figure.

## 1.3 Evidence Classification and Limitations

The following classifications distinguish reported incident information from analysis:

- **Reported:** The June workstation event and response, and the September-to-October attack sequence, are described in the cited incident accounts. A causal link between the June event and the October attack is not established.
- **Reported:** The financial estimates are attributed to the organizations identified above, subject to the source and timing limitations described.
- **Reported:** TRM Labs' on-chain analysis identified outflows beginning at approximately 20:05 UTC on 29 October across ten chains.
- **Inference:** The attacker used the compromised workstations, credentials, and deployment access as a path toward the production signing service.
- **Inference:** The June event illustrates the importance of investigating workstation exposure broadly, but the available evidence does not establish that it increased the October attack's access or impact.
- **Assumption:** No additional technical details about the internal AI tool's abuse mechanism, deployment-token permissions, or signing-service policy configuration are assumed because the assignment does not disclose them.

The financial estimates are not perfectly comparable because their reporting times and calculation methods may differ. The selected $6.34 billion figure is therefore used as the report's consistent baseline, while the other estimates remain part of the evidence comparison.