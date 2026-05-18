---
title: PC / NAS Home Assistant Monitor
date-published: 2026-04-18
type: misc
standard: global
board: esp32
---

This is a DIY ESP32 project that monitors a PC or NAS (Network Attached Storage) and integrates it
with Home Assistant. It uses the ESPHome `ping` binary sensor to detect whether the machine is
online, a `wake_on_lan` button to remotely power it on, and optional HTTP sensors to query status
endpoints exposed by the NAS software (e.g. Synology DSM, TrueNAS, OpenMediaVault).

No dedicated hardware is required beyond any generic ESP32 development board. Flash the config below
onto the board, add the required secrets, and the NAS will appear as a device in Home Assistant
with online/offline status and a Wake-on-LAN button.

## Using Google Compute Engine as a Network Drive for Home Assistant

A Google Compute Engine (GCE) VM can serve as a network drive for Home Assistant, offloading
backups, media, and other storage from your local device. Home Assistant supports SMB (Samba) and
NFS network shares natively via **Settings → System → Storage → Add Network Storage**.

### 1. Create / prepare the GCE VM

Create a VM (e.g. `e2-micro` is free-tier eligible) running Ubuntu 22.04. Note its **External IP**
from the GCP console.

### 2. Install and configure Samba on the VM

SSH into the VM and run:

```bash
sudo apt update && sudo apt install -y samba
sudo mkdir -p /srv/homeassistant
sudo chown nobody:nogroup /srv/homeassistant
sudo chmod 0775 /srv/homeassistant
```

Append the following to `/etc/samba/smb.conf`:

```ini
[homeassistant]
   path = /srv/homeassistant
   browseable = yes
   read only = no
   guest ok = yes
   create mask = 0664
   directory mask = 0775
```

Restart Samba:

```bash
sudo systemctl restart smbd nmbd
```

If you want password-protected access (recommended), create a Samba user instead of using
`guest ok = yes`:

```bash
sudo adduser hauser --no-create-home --disabled-password --shell /usr/sbin/nologin
sudo smbpasswd -a hauser     # set a password
```

Then replace `guest ok = yes` in `smb.conf` with `valid users = hauser`.

### 3. Open the firewall in GCP

In the GCP Console go to **VPC network → Firewall** and create an ingress rule:

| Field | Value |
| ----- | ----- |
| Targets | All instances in the network (or your specific VM tag) |
| Source IP ranges | Your Home Assistant external IP (or `0.0.0.0/0` if dynamic) |
| Protocols / ports | TCP 445 |

> Restrict the source IP as tightly as possible. Exposing SMB port 445 broadly is a security risk.

For a more secure setup, use a **WireGuard or OpenVPN tunnel** between Home Assistant and GCE, then
use the private/tunnel IP address instead of the external IP. This avoids exposing SMB to the
internet entirely.

### 4. Mount the share in Home Assistant

1. Go to **Settings → System → Storage**.
2. Click **Add network storage**.
3. Fill in the form:
   - **Name**: `GCE NAS` (or any label)
   - **Usage**: `Backup`, `Media`, or `Share` depending on your need
   - **Server**: your GCE VM external IP (e.g. `34.x.x.x`)
   - **Protocol**: `SMB`
   - **Share name**: `homeassistant`
   - **Username / Password**: leave blank for guest, or enter `hauser` credentials
4. Click **Connect**.

Home Assistant will mount the share and show the available space. You can then point backups and
media to this location under **Settings → System → Backups** and the **Media** panel.

### 5. Monitor GCE with the ESP32 config below

Use the ESPHome configuration on this page to monitor whether the GCE VM is reachable. Set
`nas_ip` in `secrets.yaml` to the GCE external IP. The `NAS Online` binary sensor in Home
Assistant will alert you if the VM goes down.

## Required Secrets

Add the following entries to your `secrets.yaml`:

```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
api_encryption_key: "your_32_byte_base64_key"
ota_password: "your_ota_password"
nas_ip: "192.168.1.100"        # Local IP of your NAS/PC
nas_mac_address: "AA:BB:CC:DD:EE:FF"  # MAC address for Wake-on-LAN
```

## Basic Configuration

```yaml
esphome:
  name: nas-monitor
  friendly_name: NAS Monitor

esp32:
  board: esp32dev
  framework:
    type: arduino

logger:

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: "NAS Monitor"

captive_portal:

binary_sensor:
  - platform: ping
    host: !secret nas_ip
    name: "NAS Online"
    count: 3
    timeout: 2s
    device_class: connectivity

button:
  - platform: wake_on_lan
    name: "Wake NAS"
    target_mac_address: !secret nas_mac_address
    icon: mdi:lan-connect
```

## Configuration with HTTP Status Sensor

This extended configuration also polls a status endpoint on the NAS (e.g. a simple HTTP health
check) and exposes uptime and availability as sensors in Home Assistant.

```yaml
esphome:
  name: nas-monitor
  friendly_name: NAS Monitor

esp32:
  board: esp32dev
  framework:
    type: arduino

logger:

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - platform: esphome
    password: !secret ota_password

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: "NAS Monitor"

captive_portal:

binary_sensor:
  - platform: ping
    host: !secret nas_ip
    name: "NAS Online"
    count: 3
    timeout: 2s
    device_class: connectivity
    on_press:
      - logger.log: "NAS came online"
    on_release:
      - logger.log: "NAS went offline"

button:
  - platform: wake_on_lan
    name: "Wake NAS"
    target_mac_address: !secret nas_mac_address
    icon: mdi:lan-connect

http_request:
  useragent: esphome/nas-monitor
  timeout: 5s

sensor:
  - platform: uptime
    name: "Monitor Uptime"

text_sensor:
  - platform: wifi_info
    ip_address:
      name: "Monitor IP Address"
    ssid:
      name: "Monitor SSID"
```
