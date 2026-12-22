# OpenWrt on Jio AirFiber JIDU6101 (JioRouter AX6000)

Network-only method — **no case opening, no UART, no soldering.**

Unlocks root SSH on the stock firmware via a DoS-setter (icmpControl) payload injection, then writes an OpenWrt initramfs into the idle UBI slot and switches the U-Boot boot target.

> **Status:** verified end-to-end on one unit, firmware `ARCNJIO_JIDU6101_R3.2` (build 06-02-2026). Single-run verification — treat as a field report, not a guarantee.

---

## Verified run

| Field | Value |
|---|---|
| Model | JIDU6101 (JioRouter AX6000, Arcadyan / MediaTek MT7986a) |
| Firmware | `ARCNJIO_JIDU6101_R3.2` |
| Serial | `RARHGEKS0087839` |
| Host | Windows 11, native PowerShell (admin) |
| Stock URL | `https://192.168.31.1` |
| Post-flash URL | `http://192.168.1.1` |
| Unlock route | `Method 2/2` (icmpControl DoS setter) |
| Target slot | `/dev/mtd6` (idle UBI, 90 MiB) |
| Images | `openwrt-25.12.6-…-jidu6101-initramfs-factory.ubi` + `…-squashfs-sysupgrade.bin` (sha256 verified by script) |
| Result | success — permanent OpenWrt on `overlayfs:/overlay`, reboot-survived |

`check` reported `YES` via **both** `changeUserPassword` and `setDosPreventions`, but `changeUserPassword` (Method 1/2) returned *not available* at runtime. Only the DoS route worked. Do not assume Method 1.

---

## How it works

1. `check` fingerprints the device and enumerates registered unlock vectors.
2. `unlock` takes over the single admin session, sends an oversized `icmpControl` payload through `setDosPreventions`. The shell injection writes an SSH authorized key and a persistent init script.
3. `backup` dumps every MTD partition over root SSH.
4. `fwflash.ps1` uploads the factory UBI to `/tmp`, runs `ubiformat` against the **idle** UBI slot (mtd6 — the running slot is untouched), repoints `bootcmd` + `dual_boot.current_slot`, and reboots.
5. Initramfs boots on `192.168.1.1`, gets validated against the captured device identity, then streams the sysupgrade (`sysupgrade -n`).

Because the flash target is the *idle* slot, the stock system survives the write. Brick risk is concentrated in step 4–5, not step 3.

---

## Warnings

- Warranty void. Jio service terms likely breached. Cloud/TR-069 management and the Jio app stop working.
- **No factory image from Jio exists.** Your `backup` output is the only rollback path. No backup → no recovery on the network layer.
- Community build: OpenWrt does not officially target this device and ships no Jio profile.
- Manual boot-env mistakes can leave the unit non-booting.
- MediaTek Filogic boards are sensitive to power loss mid-`ubiformat`.

---

## Requirements

**Hardware**
- Laptop with Ethernet port, LAN cable.
- JIDU6101, firmware **≤ R3.2.6**. Newer → downgrade first.
- Stable mains power. Not a UPS-dependent moment.

**Software**
- Windows 10/11, PowerShell **as Administrator** (ports 80/443 bind).
- Git, Python 3.
- **Native Windows — not WSL2.** WSL2's default NAT cannot reliably receive the router's callback to the host IP.

**Host prep**
- Disable third-party firewall/AV for the duration.
- Turn laptop Wi-Fi **off**. LAN only. The unit reboots mid-flash and Wi-Fi drops.
- Take the stock router's admin password from setup. Password history is involved in Method 1, so a fresh password is better than a reused one.

---

## Step 0 — Basics

Cable into a **yellow LAN** port. Open `https://192.168.31.1`, log in as `admin`, note the firmware version.

- `≤ R3.2.6` → continue.
- Newer → downgrade, then return here.

Log out of the web UI afterwards — only one admin session is allowed, and the exploit needs it.

---

## Step 1 — Shell prep

```powershell
Set-ExecutionPolicy -Scope Process Bypass
New-Item -ItemType Directory -Path C:\jio -Force
```

Verify: `ssh -V`. Missing → Settings → Optional Features → OpenSSH Client.

---

## Step 2 — SSH key

```powershell
ssh-keygen -t rsa -b 4096 -f $HOME\.ssh\idu_rsa
```

Three Enters (passphrase optional). The unlock writes the `.pub` onto the router; the private half stays local and is passed as `--key` / `-Key` everywhere after this.

---

## Step 3 — Clone

```powershell
cd C:\jio
git clone https://github.com/wpfyorg/idu-unlock
cd idu-unlock
```

**Do this from `C:\jio`, not from `C:\Windows\System32`.** A failed `cd` does not stop the chain — `git clone` happily creates the repo inside System32, and the `.venv` there breaks pip.

---

## Step 4 — Virtualenv

The script bootstraps its own venv. If pip dies with `To modify pip, please run the following command` / `[-] pip failed`, the venv is in a bad location or a stale global pip is interfering. Fix manually:

```powershell
Remove-Item -Recurse -Force .venv -ErrorAction SilentlyContinue
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -q --upgrade pip
.\.venv\Scripts\python.exe -m pip install -q requests
```

Both pip lines should exit silent. Still failing → check `Get-ChildItem Env:PIP_*`, and confirm `py -3 --version` resolves to a single install. Multiple Python installs on `PATH` are the most common cause.

---

## Step 5 — Probe (read-only)

```powershell
.\flash.ps1 check --router https://192.168.31.1 --key $HOME\.ssh\idu_rsa
```

Password prompt: the stock admin password. Allow Python through the firewall when asked.

Expected output:

```
[+] Device: JIDU6101 (Arcadyan / MTK)
[+] Family: mediatek
[+] unlockable: YES  via changeUserPassword (password-history hash), setDosPreventions (icmpControl, R3.x)
    - release <= R3.2.0 on mediatek boards: changeUserPassword is injectable
    - getDosPreventions present -> DoS setters registered
```

| Output | Meaning | Next |
|---|---|---|
| `YES` | vector registered | `unlock` |
| `TEST` | unconfirmed on this build | `unlock` probes and reports |
| `NO` | both vectors closed | UART path |

---

## Step 6 — Unlock

**PowerShell reserves `<`.** `--password <admin-password>` fails with *"The '<' operator is reserved for future use."* Pass the real value, single-quoted, so `@ ! $ &` stay literal:

```powershell
.\flash.ps1 unlock --password 'YourAdminPassword' --key $HOME\.ssh\idu_rsa
```

No `--password` → interactive prompt.

Expected tail:

```
    Method 1/2: not available
    48-char icmpControl payload sent
    Method 2/2: success
[+] Root SSH enabled
[+] SSH persistence enabled
```

Method 1 failing is normal on R3.2.

---

## Step 7 — Verify root before touching anything

```powershell
ssh -i $HOME\.ssh\idu_rsa -o StrictHostKeyChecking=no root@192.168.31.1 "cat /proc/version; mount | head"
```

`REMOTE HOST IDENTIFICATION HAS CHANGED` here is expected if you ever connected before — the key is new, it is not a MITM. Clear it:

```powershell
ssh-keygen -R 192.168.31.1
```

A root shell is the gate. No shell → **do not flash.**

---

## Step 8 — Backup

```powershell
.\flash.ps1 backup --password 'YourAdminPassword' --key $HOME\.ssh\idu_rsa
```

Writes `JIDU6101-<SERIAL>\` under the repo. Reference output:

```
[*] Backing up 9 partitions...
    spi0.1 skipped (pass --full-chip to include)
    BL2  1.0 MB | u-boot-env 512 KB | Factory 2.0 MB | FIP 2.0 MB
    ubi  140.0 MB | ubi2 90.0 MB | MFG 2.0 MB | Jio-Reserved 2.0 MB
```

Two notes:

- **`spi0.1 skipped`** — pass `--full-chip` for a full dump, useful for guaranteed restore.
- **`MFG` is a positional table, not `KEY=VALUE`.** The tool names only what it can identify. On restore, treat MFG as a raw block device — never field-wise.

Copy the folder to a USB stick **and** somewhere outside `C:\jio`. Verify no file is 0 bytes. This is the only rollback.

---

## Step 9 — Flash

```powershell
.\firmware\fwflash.ps1 6101 -Key $HOME\.ssh\idu_rsa
```

**Argument is `6101`, not `6j01`.** The script downloads both images, sha256-verifies them, re-checks root SSH, re-fingerprints the hardware, then asks you to **type `6101`**. After that it runs `ubiformat` on mtd6 and reboots.

Hands off cable and power. The `ubiformat` progress chatter is unremarkable — let it finish.

`ubus call system sysupgrade … (Connection failed)` at the end **is also normal**: sysupgrade closes all shell sessions, so ubus cannot answer. The next line is `[+] done` — that's the real status.

---

## Step 10 — Post-flash

Wipe stale host keys, then set a root password — OpenWrt boots with **none**:

```powershell
ssh-keygen -R 192.168.1.1
ssh -i $HOME\.ssh\idu_rsa root@192.168.1.1 passwd
```

Accept the new ED25519 fingerprint.

**`sysupgrade -n` wiped `/etc/dropbear/authorized_keys`**, so key auth is gone and every command now prompts for the password. Restore it:

```powershell
$pub = Get-Content $HOME\.ssh\idu_rsa.pub
ssh root@192.168.1.1 "mkdir -p /etc/dropbear; echo '$pub' >> /etc/dropbear/authorized_keys; chmod 600 /etc/dropbear/authorized_keys; /etc/init.d/dropbear restart"
```

Then always use `-i $HOME\.ssh\idu_rsa -o IdentitiesOnly=yes`.

---

## Step 11 — Reboot verification (do not skip)

Confirms sysupgrade actually landed on NAND instead of running from RAM.

```powershell
ssh -i $HOME\.ssh\idu_rsa root@192.168.1.1 reboot
```

Wait 90 s:

```powershell
ssh -i $HOME\.ssh\idu_rsa root@192.168.1.1 "mount | grep overlay; df -h /"
```

**Pass:**

```
/dev/ubi0_3 on /overlay type ubifs (rw,noatime,…)
overlayfs:/overlay on / type overlay (rw,noatime,…,upperdir=/overlay/upper,…)
```

**Fail:** tmpfs on `/`, or no overlay → still in initramfs; sysupgrade did not write. Re-run Step 9 and read the full output before closing.

---

## Step 12 — Harden

- Set Wi-Fi WPA2-PSK immediately. Default SSID `OpenWrt` is **open**.
- Keep the root password. LuCI is reachable at `http://192.168.1.1`.
- Copy the backup folder off-box (Step 8).

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `<` reserved-operator error | PowerShell treats `<` as redirection | real password, single-quoted |
| `cd : Cannot find path 'C:\jio'` | folder missing, `git clone` falls through into System32 | `New-Item -ItemType Directory C:\jio -Force`, move repo, rebuild venv |
| `[-] pip failed` | venv in a bad path / stale global pip | Step 4 |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | new host key after switch | `ssh-keygen -R <ip>` |
| `check` times out | wrong IP | `https://192.168.31.1` — not `.1.1` until after flash |
| `another admin session is open` | web UI still logged in | expected; the tool takes over |
| `Method 1/2: not available` | R3.2 patched password-history vector | normal, Method 2 carries |
| `ubus … Connection failed` | sysupgrade drops the session | normal, read the next line |
| Password prompt on every command post-flash | `-n` wiped authorized_keys | Step 10 |
| `/` is tmpfs after reboot | initramfs, not permanent | re-run Step 9 |

---

## Restore / rollback

*Not executed during this run — procedure sketched from the partition set.*

Root SSH from initramfs, then write the dumped partitions back to their MTD nodes in the same order they were taken, `u-boot-env` and `FIP` last. MFG goes back as a raw block device.

Keep `dual_boot.current_slot` consistent with whichever slot you restore into, or U-Boot will keep selecting the OpenWrt slot.

---

## Out of scope

- **5G WAN bring-up.** Stock OpenWrt will not pass traffic over the internal modem — Jio's profile is IPv6-only + 464XLAT and trips NAT64 stall, an odhcpd allmulticast flap, a duplicate `464-wan6_4`, and an odhcp6c bug. `the-diy-daddy/Jio-Airfiber-5G-WAN-For-OpenWrt` addresses these with `kmod-nat46`.
- **USB tethering WAN.** Needs `kmod-usb-net-rndis` / `kmod-usb-net-cdc-ether`, plus a confirmed USB host controller (`xhci-mtk`). Check `dmesg | grep -i usb` first — not every unit exposes host mode.

---

## Credits

- [`wpfyorg/idu-unlock`](https://github.com/wpfyorg/idu-unlock) — tooling, device profiles, image pipeline.
- [`the-diy-daddy/6j01_6j11`](https://github.com/the-diy-daddy/6j01_6j11) — commands, compatibility chart, UART pinout.
- [`the-diy-daddy/Jio-Airfiber-5G-WAN-For-OpenWrt`](https://github.com/the-diy-daddy/Jio-Airfiber-5G-WAN-For-OpenWrt) — 5G WAN toolkit.
- OpenWrt 25.12.6 official `jiorouter_ax6000-jidu6101` images.

## License

MIT — do what you like, report corrections.
