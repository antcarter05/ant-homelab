# Windows Bootloader Troubleshooting

## Symptoms
- Windows won’t boot
- “Bootmgr missing”
- EFI entry missing

---

# 1. Boot Into Windows Recovery
Shift + Restart → Troubleshoot → Command Prompt

---

# 2. Rebuild BCD
bootrec /fixmbr
bootrec /fixboot
bootrec /scanos
bootrec /rebuildbcd

---

# 3. Repair EFI
bcdboot C:\Windows /I en-us /s Z: /f Uefi

---

# 4. Disable Fast Startup
powercfg -h off

---

# 5. Prevent Future Overwrites
- Disable Fast Startup
- Disable Windows auto‑repair
