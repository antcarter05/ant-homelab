# WireGuard Troubleshooting Playbook

## Symptoms
- No handshake
- No internet through tunnel
- DNS fails
- Peers unreachable

---

# 1. Check Interface Status
wg show
ip a

---

# 2. Validate Keys
- Private key never shared
- Public key matches peer config
- No trailing spaces

---

# 3. Validate AllowedIPs
Common mistake:
AllowedIPs=0.0.0.0/0, ::0

or for peer‑to‑peer:
AllowedIPs= <peer LAN>/24

---

# 4. Check Firewall
Debian:
sudo nft list ruleset

Windows:
- Ensure WireGuard allowed in firewall

---

# 5. Check DNS
If tunnel works but DNS fails:
nslookup google.com

Fix by adding:
DNS=1.1.1.1

---

# 6. Restart Interface
wg-quick down wg0
wg-quick up wg0

---

# 7. Check MTU
If pages half‑load:
MTU=1280

---

# 8. Logs
journalctl -u wg-quick@wg0


