# AppArmor & Sandbox Troubleshooting

## Symptoms
- Browser won’t launch
- Application blocked
- Permission denied errors

---

# 1. Check AppArmor Status
aa-status

---

# 2. Check Denials
journalctl -k | grep DENIED

---

# 3. Put Profile in Complain Mode
aa-complain /etc/apparmor.d/usr.bin.firefox

---

# 4. Fix Profile
Edit:
/etc/apparmor.d/usr.bin.firefox

---

# 5. Reload Profiles
systemctl reload apparmor

---

# 6. Return to Enforce Mode
aa-enforce /etc/apparmor.d/usr.bin.firefox
