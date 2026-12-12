# Security validation roadmap

## Scope
This is a reference application. Use disposable accounts, local infrastructure and synthetic data only. Do not expose it to untrusted traffic.

## Initial hardening
- Cryptographic random generation for six-digit OTPs.
- CORS policy placed ahead of authentication and authorization.

## Remaining acceptance criteria
- Configure and validate JWT issuer and audience consistently in issuance and validation. Reject expired, incorrectly signed or wrong-audience tokens.
- Scope OTPs to identity and purpose, enforce TTL, attempt limits and rate limits, and atomically consume on successful verification. Test concurrent verification and replay.
- Validate email ownership and password reset flows without revealing account existence.
- Inspect tracked configuration and runtime artifacts, remove sensitive material and rotate any exposed credentials; deleting a current file does not erase history.
- Run integration specifications against isolated PostgreSQL, Redis and test email infrastructure; verify CORS preflight and unauthorized access.

No claim of complete security remediation is made until these checks are executed.
