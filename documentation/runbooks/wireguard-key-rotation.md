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
   Run the following commands on the host/peer to generate a new private and public key with restricted permissions (`600`):
   - `umask 077`
   - `wg genkey | tee privatekey | wg pubkey > publickey`
2. **Securely Transfer Public Keys:**
   Copy the newly generated `publickey` value to the corresponding peer or server endpoint via an authenticated channel. Never share or commit `privatekey`.
3. **Update Server Configuration:**
   Replace the old `PrivateKey` (if rotating server keys) or update the peer's `PublicKey` entry inside `/etc/wireguard/wg0.conf`.
4. **Update Peer Configuration:**
   Update the client/peer profile with its new `PrivateKey` and the server's current `PublicKey`.
5. **Restart the WireGuard Interface:**
   Bring the interface down and back up to apply the updated configuration:
   - `sudo wg-quick down wg0`
   - `sudo wg-quick up wg0`
6. **Verify Tunnel & Handshake:**
   - Run `sudo wg show` on the server and confirm a recent `latest handshake` timestamp and active data transfer (`transfer: X received, Y sent`).
   - Test reachability to an internal lab IP across the tunnel.
7. **Clean Up Temporary Key Files:**
   Securely delete any temporary `privatekey` or `publickey` text files left on disk after pasting the keys into the configuration files.
