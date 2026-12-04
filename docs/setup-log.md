# Setup log

The order I built this in. Placeholders are used for anything private (`<user>`, `100.x.x.x`).

## 1. Prep
- Flashed the Debian netinst ISO to a USB stick with balenaEtcher
- Created a Tailscale account
- Changed the BIOS storage mode from Intel RST/RAID to AHCI so the installer could see the NVMe drive

## 2. Install Debian
- Guided install, entire disk, encrypted LVM (LUKS), all files in one partition
- Software selection: SSH server and standard system utilities only, no desktop
- Created a regular user and set a separate disk encryption passphrase

## 3. Base setup
```
su -
apt install sudo
usermod -aG sudo <user>
```
Logged out and back in, then:
```
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y htop ufw curl unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```
- Set `HandleLidSwitch=ignore` in `/etc/systemd/logind.conf` so it runs with the lid closed
- Capped battery charge at 80% with a small systemd service (`system/battery-limit.service`)

## 3.5 Wi-Fi
- Found the interface name with `ip -br addr`
- Set the SSID and password in `/etc/network/interfaces`, then `chmod 600` the file

## 4. Tailscale
```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
- Disabled key expiry for the server in the admin console
- Installed Tailscale on my PC and confirmed SSH worked over the Tailscale address

## 5. Lock it down
- Generated an ed25519 key on my PC and added the public key to `~/.ssh/authorized_keys`
- Tested key login in a second terminal, then set `PasswordAuthentication no`
- Firewall:
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0
sudo ufw enable
```
- Tested from the LAN with Tailscale off to confirm SSH, DNS and the web UI were unreachable

## 6. Docker and Pi-hole
- Installed Docker Engine and the Compose plugin from Docker's official Debian repo
- Added my user to the `docker` group (needs a fresh login)
- Pi-hole via Docker Compose, with its ports bound to the Tailscale IP (see `pihole/docker-compose.yml`)
- Added a systemd override so Docker waits for Tailscale at boot (`system/docker-tailscale-wait.conf`)

## 7. Point devices at Pi-hole
- Tailscale admin console, DNS page: added the server's Tailscale IP as a custom nameserver and turned on **Override DNS servers**
- Verified with `nslookup` and the Pi-hole Query Log
- Upstream DNS: Cloudflare 1.1.1.2 and 1.0.0.2
- Added one general blocklist and one malware/phishing list, then ran Update Gravity

## Operating notes
- After any reboot, type the disk passphrase at the laptop
- The server must be on and online for devices using the DNS override to resolve names
- To disable Pi-hole: remove the Tailscale DNS setting first, then stop the container
