# WireGuard Key Rotation Runbook

## Frequency
- Every 90 days

---

## Steps
1. Generate new keypair:
wg genkey|tee privatekey|wg pubkey > publickey

2. Update server config
3. Update peer config
4. Restart interface:
wg-quick down wg0
wg-quick up wg0

5. Verify handshake
