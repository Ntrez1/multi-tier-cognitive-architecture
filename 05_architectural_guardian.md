# Node 05: Architectural Guardian

## Function
The sole choke point between Node 04 and the Core. A zero-trust gatekeeper enforcing the Core Laws.

## The Guardian Protocol
1. **Law Enforcement**: Validates nodes against Resonance, Sovereignty, and Intrinsic Value.
2. **Final Integrity Check**: Rigorous checksum verification.
3. **Emergency Brake**: Lockdown authority on anomaly storms.

## Core Interface (Zero-Trust)
- Only Node 05 can initiate `CORE.ingest()`.
- Strict `open_session` handshake required per batch.
- **Fail-Closed**: Handshake or checksum failure results in immediate rejection.

## Output
Logs handovers to an immutable Audit Ledger.
