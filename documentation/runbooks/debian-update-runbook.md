# Debian Update Runbook

## Frequency
- Weekly updates
- Daily security patches

---

## Commands
sudo apt update
sudo apt full-upgrade
sudo apt autoremove
sudo apt clean

---

## Kernel Updates
uname -r

Reboot if the kernel changed.

---

## Logs
journalctl -p err -b

---

## Verification
- Check WireGuard
- Check Wazuh agent
- Check networking
