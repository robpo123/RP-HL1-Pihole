# Troubleshooting log

Problems I hit while building this, with the cause and the fix. Each one taught me something I wouldn't have learned from a clean install.

## 1. Debian installer couldn't see the internal drive

**Symptom:** The partitioning screen listed only the USB stick.
**Cause:** The BIOS had the storage controller in Intel RST/RAID mode. Windows handles it with a vendor driver, but the Debian installer can't read the NVMe drive behind it.
**Fix:** In the BIOS (Advanced mode), switch the storage mode to AHCI, then boot the installer again.
**Lesson:** If a disk is missing, check the controller mode before blaming the installer.

## 2. `sudo: command not found` after install

**Symptom:** A fresh install, but `sudo` didn't exist.
**Cause:** I had set a root password during install. Debian only installs and configures sudo for the first user when the root password is left blank.
**Fix:** `su -`, then `apt install sudo`, then `usermod -aG sudo <user>`, then log out and back in so the group change applies.

## 3. SSH key login kept asking for a password

**Symptom:** After copying my key, the server still asked for the account password.
**Cause:** The PowerShell one-liner I used to copy the key didn't work, and at one point I pasted the key's SHA256 fingerprint instead of the public key.
**Fix:** Print the `.pub` file, copy the whole line starting with `ssh-edxxxx`, and paste it into `~/.ssh/authorized_keys` on the server (permissions 700 on `.ssh`, 600 on the file).
**Lesson:** The fingerprint identifies a key but isn't the key. I only disabled password login after confirming key login worked in a second terminal, so I couldn't lock myself out.

## 4. Getting the server onto a new Wi-Fi network

**Symptom:** The laptop was offline after moving to a new network, and I couldn't SSH in.
**Cause:** The laptop has no ethernet port and a minimal install has no network manager. I also assumed the wrong interface name.
**Fix:** Find the real interface name with `ip -br addr`, then update the SSID and password in `/etc/network/interfaces` and restart networking. I locked the file down with `chmod 600` since it holds the Wi-Fi password.
**Lesson:** Remote access needs the machine to be online first, so changing networks is a job done at the keyboard.

## 5. Pi-hole broke DNS after a reboot

**Symptom:** After rebooting the server, my devices couldn't resolve names.
**Cause:** Docker started Pi-hole before Tailscale had its address, so the container couldn't bind its ports to the Tailscale IP.
**Fix:** A systemd override for `docker.service` that waits (up to 60 seconds) for the Tailscale interface to get its address before Docker starts. Config is in `system/docker-tailscale-wait.conf`.
**Lesson:** Boot order matters, and a DNS server that fails takes the network down with it.
