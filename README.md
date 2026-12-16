# Homelab

A low-budget home server I built to learn virtualization, Linux administration, and networking, and to use as a base for future cybersecurity projects.

## Hardware

| Component | Details |
|---|---|
| Server | Lenovo ThinkCentre M920q (mini PC) |
| Storage | 256 GB SSD |
| Budget | Under $250 total |

## Software

- **Hypervisor:** Proxmox VE 9.2
- **Containers:** Debian 13 LXC containers

## Setup

1. Installed Proxmox VE on the ThinkCentre and configured it as a single node.
2. Gave the host a static IP on the home network so the web management interface is always reachable at the same address.
3. Created a Debian 13 LXC container with its own static IP.
4. Deployed a Minecraft Java server in that container as a `systemd` service, running under a dedicated non-root user (least privilege), so it starts on boot and restarts if it crashes.
5. Added mod support with Fabric (chose it over Forge for being lighter-weight).

## Problems I Ran Into

### 1. USB installer blocked by Secure Boot
- **Problem:** The ThinkCentre refused to boot from my USB installer.
- **Cause:** Secure Boot was enabled in the BIOS, and virtualization was off, which Proxmox needs.
- **Fix:** Disabled Secure Boot, enabled virtualization, set UEFI boot, and booted the installer from the F12 boot menu.

### 2. Package updates failing
- **Problem:** `apt update` threw errors right after installing Proxmox.
- **Cause:** Proxmox defaults to the enterprise repository, which requires a paid subscription.
- **Fix:** Disabled the enterprise repo, added the no-subscription repo, then updated and rebooted.

### 3. systemd service wouldn't start
- **Problem:** The game server service failed to launch after I edited its unit file.
- **Cause:** While editing in `vi`, I accidentally mangled the `ExecStart` line.
- **Fix:** Read the error in `journalctl -u minecraft`, corrected the line, then ran `systemctl daemon-reload` and restarted the service.

### 4. Port conflict
- **Problem:** A helper service failed because port 8080 was already in use.
- **Cause:** A leftover background process from an earlier run was still holding the port.
- **Fix:** Found and killed the stale process, then restarted.

## What I Learned

- Installing and managing a Type 1 hypervisor
- Static IP addressing and basic home network configuration
- Creating and managing Linux containers
- Running services with `systemd` and dedicated service accounts

## Next Steps

- Add a USB Wi-Fi adapter that supports monitor mode for wireless security labs
- Build an isolated lab network for security tools and practice targets
- Set up backups and monitoring for the host
