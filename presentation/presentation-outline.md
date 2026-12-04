# Presentation Outline
**Course:** SEng7431 – Fundamental of Software Security  
**Project:** Security Analysis of the October 2026 Binance Hot-Wallet Incident

## Slide 1: Title Slide
- Compromise of Binance's Hot-Wallet Signing Infrastructure
- Fundamental of Software Security
- Individual Assignment
- Student name, ID, and submission date

## Slide 2: Introduction and Background
- Brief overview of the October 2026 incident.
- What is a cryptocurrency hot wallet?
- What is Multi-Party Computation (MPC)?
- Why is wallet-signing infrastructure security important?

## Slide 3: Attack Reconstruction
- June 2026: Compromised development package.
- September 2026: Malicious recruitment assignment.
- October 20: Internal access and lateral movement.
- October 29: Deployment and signing-service compromise.
- October 29–30: Unauthorized transactions and response.

**Visual:** Attack-sequence diagram.

## Slide 4: Evidence and Financial Impact
- Reported value of affected assets (not necessarily realized or unrecovered losses).
- Funds reportedly frozen or intercepted.
- Binance's reported replenishment (distinct from recovery of stolen funds).
- Binance's reported response.
- Difference between company reports and independent on-chain evidence.

**Visual:** Table separating affected-asset estimates, frozen or intercepted funds, and replenishment.

## Slide 5: Technical Causes and Vulnerabilities
- Compromised engineering workstations.
- Stolen credentials and deployment tokens.
- Weak separation between development and production.
- Insufficient transaction-level authorization.
- Why MPC alone could not prevent unauthorized signing.

## Slide 6: Root Cause and Security Impact
- Human error versus security-design weaknesses.
- Confidentiality.
- Integrity.
- Availability.
- Accountability.

**Key message:** A protected private key does not automatically guarantee legitimate transactions.

## Slide 7: Data Flow and Threat Modeling
- Normal customer withdrawal process.
- Engineer workstation and deployment path.
- Internal AI assistant and its potential security implications.
- STRIDE threat analysis.

**Visual:** Data-flow diagram and trust boundaries.

## Slide 8: Risk Assessment
Present the highest-priority risks:
- Compromised employee workstations.
- Stolen deployment credentials.
- Unauthorized signing requests.
- Malicious container deployment.
- Recruitment-based social engineering.

Explain likelihood, impact, and risk ranking.

## Slide 9: Recommended Security Controls
- Least privilege.
- Separation of privilege.
- Complete mediation.
- Defense in depth.
- Transaction-level authorization.
- Credential expiration and scope restrictions.
- Continuous monitoring and audit logging.

## Slide 10: Security Testing and Verification
- Local mock signing API.
- Synthetic credentials and transactions.
- Tests for unauthorized signing.
- Expired and incorrectly scoped credentials.
- Untrusted container deployment.
- Abnormal activity detection.
- Audit-log verification.

**Visual:** Security Test Matrix.

## Slide 11: Lessons Learned and Conclusion
- Device replacement alone is insufficient.
- Credential rotation must be supported by broader security investigation.
- Production deployment requires strict authorization.
- Signing services must independently validate transaction legitimacy.
- Security must protect the entire system, not just cryptographic keys.

## Slide 12: References and Questions
- Key references: Binance, TRM Labs, MITRE CAPEC, NIST SP 800-30, and EIP-7702.
- Thank you.
- Questions and discussion.