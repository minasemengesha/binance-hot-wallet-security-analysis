# Task 3: Secure Design and Risk Analysis

## 3.1 Data-Flow Diagram and STRIDE Threat Analysis

### 3.1.1 Data-Flow Diagram

To understand the security weaknesses in the incident, I used the simplified architecture provided in the assignment. It shows the normal customer withdrawal process, the engineering and deployment path, and the internal AI assistant. The diagram also identifies the trust boundaries between these components.

![System Data-Flow Diagram and Trust Boundaries](../diagrams/system-data-flow-and-trust-boundaries.png)

**Figure 3.1: System Data-Flow Diagram and Trust Boundaries**

The model contains three main paths:

- **Path 1 – Customer withdrawal:** A customer submits a withdrawal request through the Withdrawal API. The Risk Engine checks the request before it reaches the Signing Service. The Signing Service coordinates the MPC nodes to produce a valid signature, and the signed transaction is sent to the blockchain.
- **Path 2 – Engineering and deployment:** An engineer uses a workstation and Single Sign-On (SSO) to access internal systems. A deployment token authorizes software deployment through the Container Platform. The deployed workload may reach the production network hosting the Signing Service.
- **Path 3 – Internal AI assistant:** The internal AI assistant can carry out tasks on engineers' workstations. If an attacker compromises an engineer's environment or abuses the assistant's capabilities, it may become a route to other workstations and internal resources.

I consider the trust boundaries important because data and permissions cross from one security zone into another. The most sensitive boundaries are the transition from engineer workstations to the deployment platform and the transition from the deployment platform into the production signing environment.

**Important limitation:** This is the teaching model specified in the assignment. It is not a claim that Binance uses exactly this architecture or these internal component configurations.

### 3.1.2 STRIDE Analysis

I used STRIDE to identify six categories of security threats: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.

![STRIDE Threat Analysis](../diagrams/stride-threat-analysis.png)

**Figure 3.2: STRIDE Threat Analysis of the Signing Service and Deployment Path**

### 3.1.3 Two Most Serious Threats

**Threat 1: Unauthorized transaction signing through the deployment path**

I consider this the most serious threat because it can directly lead to financial loss. In the reported incident, the attacker used compromised engineer environments and deployment credentials to deploy a container and reach the internal signing service. Transactions were then initiated outside the normal withdrawal process [1], [3].

The main security concern is that access to the production signing environment may have been obtained through a deployment route without sufficiently enforcing the normal transaction authorization requirements. This is my inference from the reported attack sequence, not a confirmed description of Binance's undisclosed configuration.

**Threat 2: Recruitment-based social engineering and compromise of engineer workstations**

I also consider this threat critical because an engineer's workstation can provide access to internal systems, credentials, and deployment tools. In September, the attacker reportedly approached an engineer through a recruitment process and used a malicious take-home assignment setup to compromise the engineer's development environment [1], [3].

The FBI's earlier warning about North Korean cyber activity targeting cryptocurrency assets demonstrates that this type of threat should be treated as a serious organizational risk [8]. The FBI warning does not independently prove the exact recruitment method used in this incident, but it provides relevant background for assessing the threat.

These two threats are closely connected: social engineering can compromise an engineering environment, while insufficient deployment or signing authorization could allow that compromise to affect production assets. The exact control failure in this incident is not publicly established.

## 3.2 Risk Register

### 3.2.1 Risk Rating Method

For my risk register, I used a qualitative approach consistent with the risk assessment concepts in NIST SP 800-30.

I rated likelihood and impact on a scale from 1 to 5.

![Qualitative Risk Rating Scale](../diagrams/risk-rating-scale.png)

**Figure 3.3: Qualitative Risk Rating Scale**

**Risk score = Likelihood × Impact**

I used the resulting score to prioritize the risks. It is a qualitative prioritization tool, not a precise mathematical prediction of loss.

### 3.2.2 Risk Register

Based on the reported attack sequence and the simplified system model, I identified the following risks and assigned their ratings.

![Security Risk Register](../diagrams/security-risk-register.png)

**Figure 3.4: Security Risk Register and Priorities**

### 3.2.3 Justification of Risk Ratings

**R1 – Recruitment-based social engineering**

I rated likelihood as High (4) because the case describes an attacker using a recruitment process and a malicious take-home assignment to compromise an engineer's workstation. This demonstrates that recruitment-related social engineering was a realistic attack route in this case [1], [3]. The FBI's earlier warning about North Korean cryptocurrency-targeting activity further supports treating the broader threat as credible [8]. I rated impact as Very High (5) because a compromised engineer workstation may expose internal access and credentials that can contribute to a production compromise.

**R2 – Potential misuse of internal AI tooling**

I rated likelihood as High (4) because incident accounts report that the attacker used an internal AI tool during activity involving compromised engineer workstations [1], [3]. The assignment's simplified model describes the assistant as capable of carrying out tasks on workstations; that model capability is not confirmation of the real tool's permissions. I rated impact as Very High (5) based on the potential consequences if such a tool had broad workstation access. The exact mechanism, permissions, and contribution of the AI tool have not been disclosed, so this is a scenario-based risk rating rather than a finding about the tool's actual configuration.

**R3 – Theft and misuse of deployment credentials**

I rated likelihood as High (4) because the case reports that the attacker found a deployment token on an engineer's workstation and later used deployment access to introduce a container [1], [3]. I rated impact as Very High (5) because deployment access that reaches production infrastructure can create a route toward sensitive services.

**R4 – Out-of-normal-flow transaction signing**

I rated likelihood as Moderate (3). The incident demonstrates that transactions outside the normal withdrawal flow were initiated, but the precise signing-service authorization configuration is undisclosed [1], [3]. I rated impact as Very High (5) because unauthorized signing can result in irreversible blockchain transfers and major financial loss.

**R5 – Weak detection and audit attribution**

I rated likelihood as Moderate (3) because the case describes activity across multiple engineer environments and the use of legitimate credentials. This creates a risk that malicious actions may appear to originate from authorized users. I rated impact as High (4) because delayed detection can increase the time available for an attacker to continue operating and make investigation more difficult.

### 3.2.4 Risk Ranking

R1, R2, and R3 are my highest priorities, each with a score of 20. They represent the compromise of engineering environments, internal tooling, and deployment access. I would address these risks first because they can provide a path into production infrastructure.

R4 follows with a score of 15. It is particularly important because the Signing Service must independently verify that every signing request is authorized, regardless of how the request reaches it.

R5 has a score of 12. I also consider monitoring and audit improvements necessary because prevention controls can fail, and the organization must be able to detect and investigate suspicious actions.

## 3.3 Security Controls and Secure Design Principles

### 3.3.1 Proposed Controls

I propose the following controls at the stages where they could interrupt the reported attack sequence. These are my security recommendations, not claims about controls Binance currently uses.

![Proposed Security Controls by Attack Stage](../diagrams/security-controls-by-attack-stage.png)

**Figure 3.5: Proposed Security Controls and Their Attack Interruption Points**

### 3.3.2 Application of Secure Design Principles

**1. Least Privilege**

Least privilege means that each user, service, and tool receives only the permissions required to perform its assigned function.

For example, I recommend that an engineer's workstation should not hold a broadly privileged production deployment token. Deployment credentials should have limited permissions, short lifetimes, and access only to the required environment. The internal AI assistant should also have limited permissions and should not automatically access sensitive credentials or execute high-risk production operations.

**Trade-off:** Strict permission limits may make engineering work slower. Engineers may need additional approval to perform deployments or access restricted resources. However, this inconvenience reduces the damage that can result from a compromised account or workstation.

**2. Separation of Privilege**

Separation of privilege requires sensitive operations to depend on more than one independent authorization condition.

For example, I recommend that production deployment should require an authenticated engineer and an independent approval or trusted deployment pipeline. Similarly, a signing request should require evidence that the withdrawal process approved the transaction, rather than relying only on the identity of the system submitting it.

This principle is important because possession of a deployment token or engineer credential should not automatically grant authority to initiate financial transactions.

**Trade-off:** Additional approval steps can increase deployment and withdrawal processing time. The organization must design approval workflows that remain practical for urgent maintenance and legitimate transactions.

**3. Complete Mediation**

Complete mediation means that every access to a protected resource must be checked, not only the first access.

I recommend that the Signing Service independently validate every transaction request. It should check that the request is associated with an approved withdrawal and that the destination, amount, and other relevant transaction details match the approved request. It should reject requests that arrive through an unexpected path or lack valid authorization evidence.

The same principle should apply to production deployment: each deployment action should be checked against current authorization and policy.

**Trade-off:** Repeated authorization checks can increase system complexity and processing overhead. Efficient policy checks and reliable internal authorization services can reduce this impact.

**4. Defence in Depth**

Defence in depth means using multiple independent security controls so that failure of one control does not expose the entire system.

For this case, I recommend combining endpoint protection, secure recruitment procedures, restricted AI tooling, short-lived deployment credentials, container verification, network segmentation, transaction-level authorization, and continuous monitoring.

For example, even if an attacker compromises an engineer's workstation, the attacker should still face restricted deployment permissions and independent transaction authorization at the Signing Service.

**Trade-off:** Multiple controls increase implementation and maintenance costs. They also require coordination between security, engineering, and operations teams. However, relying on a single control is insufficient for protecting a production signing environment.

### 3.3.3 Most Important Control: Transaction-Level Authorization

I consider transaction-level authorization directly inside the Signing Service the most important control.

The service should not sign a transaction simply because a request comes from an internal network, a valid deployment, or a legitimate engineer credential. It should verify that the transaction is linked to an approved withdrawal request and that the transaction details match the approved request.

This control addresses the critical weakness suggested by the reported incident: the attacker reportedly reached the Signing Service and initiated transactions outside the normal withdrawal process [1], [3].

MPC protects the private key by distributing key shares, but it does not independently establish whether a requested transaction is legitimate. Therefore, transaction authorization must be enforced before the MPC signing operation.

## 3.4 Assumptions and Residual Risk

### 3.4.1 Key Assumptions

Some technical details of the incident have not been publicly disclosed. To complete my security analysis, I made the following assumptions:

1. **Signing Service authorization:** The exact authorization configuration is unknown. The reported outcome was that the service initiated transactions outside the normal withdrawal process. I infer that transaction authorization may not have been sufficient, but the specific policy or control failure is not confirmed.
2. **Deployment token permissions:** A deployment token was reportedly found on Engineer A's computer, but its exact scope, lifetime, restrictions, and role in the later deployment are not disclosed. The reports separately state that Engineer A's credentials were used to deploy a container. I do not assume that the discovered token itself was used.
3. **Internal AI assistant:** Incident accounts report use of an internal AI tool while the attacker accessed other engineers' computers, but do not disclose the tool's permissions or exact technical role. The assignment's simplified model says the assistant can carry out workstation tasks; this is a model assumption, not a confirmed configuration of Binance's tool.
4. **Production network access:** The exact network segmentation and service-to-service access rules are not publicly established. I therefore recommend restricting communication between deployment workloads and the Signing Service.
5. **MPC implementation:** I assume the MPC system protected the private key through distributed key shares. I do not assume that MPC alone provided business-level authorization for every transaction.

### 3.4.2 Residual Risk

Even after implementing my proposed controls, some risks would remain.

- **Human and social-engineering risk:** Employees may still be deceived by sophisticated recruitment or other social-engineering attacks.
- **Credential compromise:** An attacker may steal valid credentials through malware, session theft, or another compromised endpoint.
- **Insider and privileged-access risk:** Authorized personnel or compromised privileged accounts may misuse legitimate permissions.
- **Zero-day and software-supply-chain risk:** Endpoint protection, container verification, and other controls may not detect every malicious component.
- **Authorization implementation errors:** A defect in transaction policy or authorization logic could still permit an invalid request.
- **Operational mistakes:** Emergency deployments or configuration changes may accidentally weaken security controls.

For these reasons, I recommend regularly testing authorization policies, reviewing privileged access, monitoring production activity, and conducting incident-response exercises. Security controls should be treated as a continuous process rather than a one-time installation.

## 3.5 Task 3 Conclusion

From my analysis, I conclude that protecting a cryptocurrency signing environment requires more than protecting private keys. The engineering environment, internal tools, deployment credentials, production network, and transaction authorization process must also be secured.

I identified recruitment-based workstation compromise, abuse of internal tooling, and misuse of deployment credentials as the most serious risks. My proposed design combines least privilege, separation of privilege, complete mediation, and defence in depth.

Most importantly, I recommend that the Signing Service independently verify the authorization of every transaction before allowing MPC signing. This ensures that access to the service does not automatically become authority to move funds.

---

**References used in Task 3**

[1] Binance, “29 October Binance security incident: Initial findings and response update,” Binance Blog, 3 Nov. 2026.

[3] StepSecurity, “Binance's $6.34 billion hack: Developer machines, AI tooling, and wallet signing,” 30 Oct. 2026, updated 3 Nov. 2026.

[8] Federal Bureau of Investigation, “North Korea responsible for $1.5 billion Bybit hack,” Public Service Announcement I-022625-PSA, 26 Feb. 2025.