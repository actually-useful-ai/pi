# raspberry-pi

Claude Code plugin for Raspberry Pi development. One command (`/raspberry-pi`), one specialist agent (`@cadence`), and a comprehensive skill covering hardware, protocols, sensors, and fleet management.

## Structure

```
.claude-plugin/          Plugin metadata
agents/
  cadence.md             Hardware specialist (color: yellow)
skills/raspberry-pi/
  SKILL.md               Full Pi reference (GPIO, sensors, protocols, fleet, MicroPython, Docker)
commands/
  raspberry-pi.md        /raspberry-pi entry point
```

## What It Covers

- **Models**: Pi 4, Pi 5, Pico, Pico W, Pico 2, Zero 2W
- **GPIO**: 40-pin header mapping, electrical rules, library selection
- **Protocols**: I2C, SPI, UART, 1-Wire, MQTT
- **Sensors**: DS18B20, BME280, MPU6050, HC-SR04, SGP30, and more
- **System**: config.txt, headless setup, SSH hardening, systemd services
- **Fleet**: Ansible provisioning, SSH config, centralized MQTT logging
- **MicroPython**: Pico pin mapping, WiFi, ADC, PIO state machines
- **Camera**: picamera2, video, timelapse, dual camera on Pi 5
- **Docker**: arm64 images, GPIO passthrough, compose stacks
- **Network**: WireGuard, Tailscale, static IP, mDNS

## Development

Pure-markdown plugin. No build step, no dependencies. Edit the `.md` files directly.
