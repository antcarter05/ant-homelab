# WireGuard Key Rotation Runbook

## Deployment Status
- **Status:** **Planned / Future Roadmap** (Not currently deployed in active homelab environment)
- **Purpose:** Standard operating procedure for rotating WireGuard VPN cryptographic keys once remote-access VPN infrastructure is implemented.

## Frequency
- **Rotation Schedule:** Every 90 days (or immediately if a private key or client device is suspected of compromise)

## Pre-Rotation Preparation
1. Back up the current WireGuard configuration files (`/etc/wireguard/wg0.conf` on the server and corresponding peer profiles) to a secure, encrypted location before making changes.
2. Confirm out-of-band or local console access to the host so you are not locked out if the tunnel drops during restart.

## Key Rotation Steps
1. **Restrict File Permissions & Generate New Keypair:**
   ```bash
   umask 077
   wg genkey | tee privatekey | wg pubkey > publickey
