# Network Debugging Playbook

## Tools
- ping
- traceroute
- dig / nslookup
- ip a
- ip r
- nftables
- tcpdump

---

# 1. Check Connectivity
ping 1.1.1.1

---

# 2. Check DNS
dig google.comn

---

# 3. Check Routing
ip r

---

# 4. Check Firewall
sudo nft list rulelist

---

# 5. Capture Traffic
sudo tcpdump -i wlan0

---

# 6. Check DHCP
journalctl -u NetworkManager

---

# 7. Reset Network
sudo systemctl restart NetworkManager
