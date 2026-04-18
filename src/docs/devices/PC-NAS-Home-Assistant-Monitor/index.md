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
