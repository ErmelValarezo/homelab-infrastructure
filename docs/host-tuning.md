# Proxmox VE Bare-Metal Host Tuning

Notes on stabilizing a bare-metal Proxmox VE hypervisor deployed on mobile workstation hardware (dual-boot EFI environment).

## 1. Lid-Close Persistence (Headless Operation)
To prevent the hypervisor from suspending active VMs when the lid is closed, configure `systemd-logind`:

- File: `/etc/systemd/logind.conf`
- Settings applied:
  ```ini
  HandleLidSwitch=ignore
  HandleLidSwitchExternalPower=ignore
  HandleLidSwitchDocked=ignore