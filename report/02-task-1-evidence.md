# Task 1: Evidence and Attack Reconstruction
## 1.1 Attack Timeline and Trust-Boundary Analysis

### Attack Timeline and Trust-Boundary Analysis

The sources describe an earlier workstation security event in June and a reported attack chain beginning with Engineer B's workstation in September. They do not establish that the June event was part of, or enabled, the October attack.

**June 2026 – Earlier workstation exposure:** Engineer A installed a tampered Homebrew package while attempting to obtain an AI coding tool. Binance detected suspicious activity, replaced the device, and rotated related credentials. This event is relevant background, but its connection to the later attack has not been established [1], [3].

1. **September 2026 – Engineer B's workstation:** Engineer B was approached through a recruitment platform and ran a malicious take-home assignment setup on a work computer. A development tool component, `pyenv`, was replaced and communicated with an attacker-controlled server.
2. **20 October 2026 – Internal environment:** Incident accounts report that the attacker used Engineer B's compromised computer and an internal AI tool while gaining access to the computers belonging to Engineers A and C. The tool's precise role and technical mechanism are undisclosed. The attacker also discovered a container deployment token on Engineer A's computer [1], [3].
3. **29 October 2026 – Production deployment:** The attacker used Engineer C's computer and Engineer A's credentials to deploy a container and execute a script that reached the internal wallet signing service. The sources do not establish the deployment token's exact scope or its precise role in this deployment [1], [3].
4. **29 October 2026 – Hot-wallet transactions:** On-chain outflows began at approximately 20:05 UTC across ten blockchain networks, with most occurring within about 20 minutes.
5. **30 October 2026 – Ethereum delegation cleared:** Binance cleared the Ethereum delegation at approximately 00:10 UTC. This was a response to the unauthorized delegation that could have allowed the attacker to sweep new deposits.

### Trust Boundaries Crossed

The attack crossed several important security boundaries:

- **TB1 – Internet to Engineer B's workstation:** The malicious recruitment assignment setup introduced the first reported access in the described September-to-October attack chain.
- **TB2 – Employee workstations to internal systems:** Incident accounts report use of Engineer B's compromised workstation and an internal AI tool during access to other engineers' computers. The tool's technical role and permissions are unknown [1], [3].
- **TB3 – Workstation to deployment platform:** The attacker used Engineer A's credentials in a container deployment and had found a deployment token on Engineer A's computer. The token's exact scope and whether it was directly used are not disclosed [1], [3].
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

### Reported Estimates for Affected-Asset Value

The sources cited in this report give affected-asset estimates of approximately **$6.34 billion to $6.36 billion**. These figures should not be read as a single independently verified measure of realized loss:

- **Binance:** approximately $6.34 billion in impacted assets [1], [3].
- **TRM Labs:** approximately $6.36 billion [2].

The estimates differ because the organizations may use different valuation times, asset prices, blockchain coverage, and calculation methodologies. These differences do not necessarily mean that one estimate is incorrect.

### Frozen or Intercepted Funds

Reported frozen or intercepted amounts are separate from the affected-asset estimates above, and can vary by source and reporting time. Binance's later update reported approximately **$2.85 billion** frozen or intercepted, subject to reconciliation and market prices [1], [3]. Earlier updates reported figures of approximately **$2.54 billion** and **$3 billion** [1], [3]. These are time-specific estimates, not amounts that should be added together.

### Binance's Reported Replenishment

Binance reported that replenishment increased from **90% to 98%** across subsequent updates, with the 98% figure reported as of October 31 [1], [3]. Replenishment means Binance replaced the value of affected token assets; it does not mean that the attacker's funds were recovered or frozen.

### Selected Affected-Asset Figure for This Report

For consistency, this report uses Binance's reported **$6.34 billion in impacted assets** as its primary reference figure [1], [3]. The other estimates are retained for comparison, not as confirmation of an exact realized loss.

This is a consistent reporting choice, not a claim that Binance's estimate is the only correct figure or that the full amount was ultimately unrecovered.

## 1.3 Evidence Classification and Limitations

The following classifications distinguish reported incident information from analysis:

- **Reported:** The June workstation event and response, and the September-to-October attack sequence, are described in the cited incident accounts. A causal link between the June event and the October attack is not established.
- **Reported:** The financial estimates are attributed to the organizations identified above, subject to the source and timing limitations described.
- **Reported:** TRM Labs' on-chain analysis identified outflows beginning at approximately 20:05 UTC on 29 October across ten chains.
- **Inference:** The attacker used the compromised workstations, credentials, and deployment access as a path toward the production signing service.
- **Inference:** The June event illustrates the importance of investigating workstation exposure broadly, but the available evidence does not establish that it increased the October attack's access or impact.
- **Assumption:** No additional technical details about the internal AI tool's abuse mechanism, deployment-token permissions, or signing-service policy configuration are assumed because the assignment does not disclose them.

The affected-asset estimates are not perfectly comparable because their reporting times and calculation methods may differ. The selected $6.34 billion figure is therefore used as the report's consistent baseline, while the other estimates remain part of the evidence comparison. Frozen or intercepted amounts and Binance's replenishment estimate are reported separately because they describe different outcomes.