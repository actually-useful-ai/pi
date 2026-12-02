---
name: pi
description: "Raspberry Pi development companion. Hardware setup, GPIO, sensors, protocols, system configuration, fleet management, MicroPython, Docker, and camera. Covers Pi 4, Pi 5, Pico, Pico W, and Zero 2W."
allowed-tools: Read, Grep, Glob, Bash, Agent, WebSearch, WebFetch
---

# Raspberry Pi

Your development companion for Raspberry Pi hardware, from bare-metal Pico to full Linux on Pi 5.

## When to Activate

Trigger on any mention of: Raspberry Pi, GPIO, `raspi-config`, `pinout`, Pico, MicroPython, HAT, I2C on Pi, SPI on Pi, DS18B20, picamera, `gpiozero`, `lgpio`, `RPi.GPIO`, `config.txt`, `cmdline.txt`, Raspberry Pi OS, `dtoverlay`, PIO state machines, CSI camera, Pi fleet, Ansible + Pi.

## Core Knowledge

### Raspberry Pi Model Reference

| Model | SoC | CPU | RAM | Storage | Key Differentiators |
|-------|-----|-----|-----|---------|-------------------|
| **Pi 5** | BCM2712 | 4x A76 @ 2.4GHz | 4/8GB LPDDR4X | microSD + NVMe via HAT | PCIe 2.0 x1, RP1 southbridge, dual 4Kp60 HDMI, RTC-ready, 2x CSI/DSI |
| **Pi 4 Model B** | BCM2711 | 4x A72 @ 1.5GHz | 1/2/4/8GB LPDDR4 | microSD | USB 3.0, Gigabit Ethernet, dual micro-HDMI |
| **Pi Zero 2 W** | RP3A0 | 4x A53 @ 1GHz | 512MB LPDDR2 | microSD | WiFi/BT 4.2, mini-HDMI, micro-USB OTG, tiny form factor |
| **Pico** | RP2040 | 2x M0+ @ 133MHz | 264KB SRAM | 2MB flash | No OS, PIO state machines, 26 GPIO, 3 ADC |
| **Pico W** | RP2040 | 2x M0+ @ 133MHz | 264KB SRAM | 2MB flash | CYW43439 WiFi 4 + BLE 5.2, same PIO |
| **Pico 2** | RP2350 | 2x M33 @ 150MHz | 520KB SRAM | 4MB flash | Switchable ARM/RISC-V cores, security OTP, more RAM |

### Power Requirements

| Model | Connector | Minimum Supply | Recommended | Typical Draw (idle) |
|-------|-----------|---------------|-------------|-------------------|
| Pi 5 | USB-C PD | 5V/3A | 5V/5A (27W PD) | 2.7W idle, peaks to 12W |
| Pi 4B | USB-C | 5V/3A | 5V/3A (15W) | 2.7W idle, peaks to 7.6W |
| Zero 2W | micro-USB | 5V/1.2A | 5V/2.5A | 0.4W idle |
| Pico | micro-USB or VSYS | 1.8-5.5V | 5V via USB | 25mA typical |

**UPS / battery backup options:**
- **PiJuice HAT**: 1820mAh onboard, I2C interface for battery monitoring, scheduled wake
- **Waveshare UPS HAT (C)**: dual 18650, 5V/3A output, I2C fuel gauge
- **PiSugar S**: clips to back of Pi Zero, tiny form factor, RTC included
- **Safe shutdown script**: monitor a GPIO pin or I2C register for power loss, call `shutdown -h now`

```python
# Safe shutdown on GPIO trigger (e.g., UPS "power lost" signal on GPIO 17)
from gpiozero import Button
import subprocess

def shutdown():
    subprocess.call(['sudo', 'shutdown', '-h', 'now'])

btn = Button(17, hold_time=2)
btn.when_held = shutdown
```

---

## GPIO — 40-Pin Header (Pi 4, Pi 5, Zero 2W)

### Pin Map

```
         3V3  (1)  (2)  5V
  I2C SDA/GPIO2  (3)  (4)  5V
  I2C SCL/GPIO3  (5)  (6)  GND
         GPIO4  (7)  (8)  GPIO14/UART TX
          GND  (9) (10)  GPIO15/UART RX
        GPIO17 (11) (12)  GPIO18/PCM CLK/PWM0
        GPIO27 (13) (14)  GND
        GPIO22 (15) (16)  GPIO23
          3V3 (17) (18)  GPIO24
SPI MOSI/GPIO10 (19) (20)  GND
 SPI MISO/GPIO9 (21) (22)  GPIO25
SPI SCLK/GPIO11 (23) (24)  GPIO8/SPI CE0
          GND (25) (26)  GPIO7/SPI CE1
   EEPROM SDA (27) (28)  EEPROM SCL
         GPIO5 (29) (30)  GND
         GPIO6 (31) (32)  GPIO12/PWM0
    PWM1/GPIO13 (33) (34)  GND
 PCM FS/GPIO19 (35) (36)  GPIO16
        GPIO26 (37) (38)  GPIO20/PCM DIN
          GND (39) (40)  GPIO21/PCM DOUT
```

### Critical Electrical Rules

1. **All GPIO is 3.3V logic.** Connecting 5V directly to any GPIO pin will permanently damage the SoC. No exceptions.
2. **Maximum 16mA per GPIO pin.** Use a transistor (2N2222) or MOSFET (IRLZ44N) to switch anything drawing more.
3. **Total GPIO current budget: ~50mA across all pins.** Don't drive 20 LEDs directly.
4. **Internal pull-ups/pull-downs available** (50-65k ohm). Configure in software, but use external resistors for critical inputs.
5. **GPIO 2 and 3 have fixed 1.8k pull-ups** for I2C. Don't use them as general-purpose if you need pull-down.

### Python GPIO Libraries (choose one)

| Library | Python | Pi 5 | Pi 4 | When to Use |
|---------|--------|------|------|-------------|
| `gpiozero` | 3 | Yes (via lgpio) | Yes | **Default choice.** High-level, clean API, handles cleanup |
| `lgpio` / `rgpio` | 3 | Yes | Yes | Low-level Pi 5 backend. Use when gpiozero is too abstract |
| `RPi.GPIO` | 2/3 | **No** | Yes | Legacy only. Does not work on Pi 5 |
| `pigpio` | 2/3 | **No** (daemon issues) | Yes | Remote GPIO, precise timing. Being replaced by lgpio |

**Pi 5 migration note:** If existing code uses `RPi.GPIO`, switch to `gpiozero` which auto-detects the correct backend (`lgpio` on Pi 5, `RPi.GPIO` on Pi 4).

```python
# gpiozero — works on both Pi 4 and Pi 5
from gpiozero import LED, Button, MotionSensor, DistanceSensor
from signal import pause

led = LED(17)
button = Button(27, bounce_time=0.05)  # 50ms debounce

button.when_pressed = led.on
button.when_released = led.off
pause()
```

---

## Communication Protocols

### I2C

**Enable:** `sudo raspi-config` > Interface Options > I2C, or add `dtparam=i2c_arm=on` to `/boot/firmware/config.txt`

**Scan for devices:**
```bash
sudo apt install i2c-tools
i2cdetect -y 1    # Bus 1 (pins 3/5)
```

**Common I2C addresses:**
| Address | Device |
|---------|--------|
| 0x29 | TSL2591 (light), VL53L0X (ToF) |
| 0x3C/0x3D | SSD1306 OLED (128x64) |
| 0x40 | INA219 (current/power), HTU21D (temp/humidity) |
| 0x48 | ADS1115 (ADC), TMP102 (temp) |
| 0x50 | AT24C32 (EEPROM, often on DS3231 RTC module) |
| 0x57 | MAX30102 (pulse oximeter) |
| 0x58 | SGP30 (air quality) |
| 0x68 | MPU6050 (IMU), DS3231 (RTC) |
| 0x76/0x77 | BME280/BMP280/BMP390 (env sensor) |

**Multiple devices on same bus:** Each must have a unique address. Some sensors have an address pin (SDO/AD0) to toggle between two addresses. For more, use an I2C multiplexer (TCA9548A at 0x70-0x77, 8 channels).

```python
# BME280 over I2C with smbus2
import smbus2
import bme280

port = 1
address = 0x76
bus = smbus2.SMBus(port)

calibration = bme280.load_calibration_params(bus, address)
data = bme280.sample(bus, address, calibration)
print(f"Temp: {data.temperature:.1f}C  Humidity: {data.humidity:.1f}%  Pressure: {data.pressure:.1f}hPa")
```

### SPI

**Enable:** `sudo raspi-config` > Interface Options > SPI, or add `dtparam=spi=on` to `/boot/firmware/config.txt`

Two chip-enable lines by default: CE0 (GPIO 8, pin 24) and CE1 (GPIO 7, pin 26).

```python
# MCP3008 ADC (10-bit, 8-channel) over SPI
from gpiozero import MCP3008
pot = MCP3008(channel=0)    # CH0 on MCP3008
print(f"Voltage: {pot.value * 3.3:.2f}V")
```

### UART / Serial

**Enable:** Add `enable_uart=1` to `/boot/firmware/config.txt`

**Pi 4 note:** UART0 (`/dev/ttyAMA0`) is used by Bluetooth by default. To reclaim it:
```
# In /boot/firmware/config.txt
dtoverlay=disable-bt
```
Then use `/dev/ttyAMA0`. Otherwise use `/dev/ttyS0` (mini UART, less reliable).

**Pi 5:** Has additional UARTs available via device tree overlays (`uart0-pi5`, `uart1-pi5`, etc.).

```python
import serial
ser = serial.Serial('/dev/ttyAMA0', baudrate=9600, timeout=1)
data = ser.readline().decode('utf-8').strip()
```

### 1-Wire (DS18B20 Temperature Sensors)

**Enable:** Add `dtoverlay=w1-gpio` to `/boot/firmware/config.txt` (defaults to GPIO 4).

**Wiring:** Data pin to GPIO 4, 4.7k ohm pull-up resistor between data and 3.3V. Multiple sensors can share the same data wire (each has a unique 64-bit ROM address).

```python
from w1thermsensor import W1ThermSensor, Unit

# Single sensor
sensor = W1ThermSensor()
temp_c = sensor.get_temperature()
temp_f = sensor.get_temperature(Unit.DEGREES_F)

# Multiple sensors on same bus
for sensor in W1ThermSensor.get_available_sensors():
    print(f"{sensor.id}: {sensor.get_temperature():.1f}C")
```

### MQTT

For IoT messaging between Pis or Pi-to-server.

```bash
# Install broker on one Pi
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable mosquitto

# Test
mosquitto_pub -h localhost -t "sensors/temp" -m "22.5"
mosquitto_sub -h localhost -t "sensors/#"
```

```python
# Python client (paho-mqtt)
import paho.mqtt.client as mqtt
import json

client = mqtt.Client()
client.connect("broker-pi.local", 1883, 60)

# Publish sensor reading
payload = json.dumps({"temp": 22.5, "humidity": 45.2})
client.publish("home/livingroom/env", payload)

# Subscribe
def on_message(client, userdata, msg):
    data = json.loads(msg.payload)
    print(f"{msg.topic}: {data}")

client.on_message = on_message
client.subscribe("home/#")
client.loop_forever()
```

---

## Common Sensor Recipes

### DS18B20 (Temperature) — 1-Wire
```python
# Wiring: VCC->3.3V, GND->GND, Data->GPIO4, 4.7k pull-up Data->3.3V
from w1thermsensor import W1ThermSensor
sensor = W1ThermSensor()
print(f"{sensor.get_temperature():.1f}C")
```

### BME280 (Temperature + Humidity + Pressure) — I2C
```python
# Wiring: VIN->3.3V, GND->GND, SDA->GPIO2, SCL->GPIO3
import smbus2, bme280
bus = smbus2.SMBus(1)
cal = bme280.load_calibration_params(bus, 0x76)
data = bme280.sample(bus, 0x76, cal)
print(f"T:{data.temperature:.1f}C H:{data.humidity:.0f}% P:{data.pressure:.0f}hPa")
```

### MPU6050 (Accelerometer + Gyroscope) — I2C
```python
# Wiring: VCC->3.3V, GND->GND, SDA->GPIO2, SCL->GPIO3
from mpu6050 import mpu6050
sensor = mpu6050(0x68)
accel = sensor.get_accel_data()
gyro = sensor.get_gyro_data()
temp = sensor.get_temp()
print(f"Accel: x={accel['x']:.2f} y={accel['y']:.2f} z={accel['z']:.2f}")
```

### HC-SR04 (Ultrasonic Distance) — GPIO
```python
# Wiring: VCC->5V, GND->GND, Trig->GPIO23, Echo->GPIO24
# IMPORTANT: Echo pin outputs 5V! Use voltage divider (1k + 2k) to bring to 3.3V
from gpiozero import DistanceSensor
sensor = DistanceSensor(echo=24, trigger=23, max_distance=4)
print(f"Distance: {sensor.distance * 100:.1f}cm")
```

### SGP30 (Air Quality) — I2C
```python
import adafruit_sgp30, board, busio
i2c = busio.I2C(board.SCL, board.SDA)
sgp = adafruit_sgp30.Adafruit_SGP30(i2c)
sgp.iaq_init()
print(f"eCO2: {sgp.eCO2}ppm  TVOC: {sgp.TVOC}ppb")
```

---

## System Configuration

### /boot/firmware/config.txt (Pi OS Bookworm+)

The primary hardware configuration file. On older Pi OS (Bullseye), this is `/boot/config.txt`.

```ini
# Common overlays and parameters
dtparam=i2c_arm=on           # Enable I2C bus 1
dtparam=spi=on               # Enable SPI
dtoverlay=w1-gpio            # 1-Wire on GPIO4
enable_uart=1                # Enable UART

# Pi 5 specific
dtoverlay=uart0-pi5          # Additional UART
dtoverlay=pciex1-compat-pi5,no-mip  # NVMe HAT compatibility

# Performance
arm_boost=1                  # Pi 4: boost to 1.8GHz (default on Pi OS)
over_voltage=2               # Slight overvolt for stability under load (Pi 4)
gpu_mem=128                  # GPU memory split (MB). 16 for headless.

# Fan control (Pi 5 active cooler)
dtparam=fan_temp0=50000      # Fan on at 50C (millidegrees)
dtparam=fan_temp0_hyst=5000  # Hysteresis
dtparam=fan_temp0_speed=75   # Speed 0-255

# Disable unused interfaces (saves power/resources on headless)
dtoverlay=disable-bt          # Free up UART0
dtoverlay=disable-wifi        # If using Ethernet only
```

### Headless Setup (No Monitor/Keyboard)

Before first boot, create these files on the SD card boot partition:

```bash
# Enable SSH
touch /boot/firmware/ssh

# Configure WiFi (wpa_supplicant is deprecated on Bookworm — use this instead)
cat > /boot/firmware/custom.toml << 'EOF'
[system]
hostname = "pi-sensor-01"

[user]
name = "pi"
password = "$HASHED_PASSWORD"   # Generate with: echo 'mypassword' | openssl passwd -6 -stdin

[wifi]
ssid = "YourNetwork"
password = "YourPassword"
country = "US"
EOF
```

### SSH Hardening

```bash
# Generate key pair on your workstation
ssh-keygen -t ed25519 -C "pi-fleet" -f ~/.ssh/pi_fleet

# Copy to Pi
ssh-copy-id -i ~/.ssh/pi_fleet.pub pi@pi-sensor-01.local

# Harden sshd
sudo tee /etc/ssh/sshd_config.d/hardened.conf << 'EOF'
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3
AllowUsers pi
EOF
sudo systemctl restart ssh
```

### Hostname / Network

```bash
# Set hostname
sudo hostnamectl set-hostname pi-sensor-01

# Static IP (nmcli — Bookworm uses NetworkManager)
sudo nmcli con mod "Wired connection 1" \
    ipv4.addresses 192.168.1.50/24 \
    ipv4.gateway 192.168.1.1 \
    ipv4.dns "1.1.1.1 8.8.8.8" \
    ipv4.method manual

# mDNS — access via pi-sensor-01.local (avahi installed by default)
```

---

## systemd Services for Python Scripts

Run sensor scripts, web servers, or data collectors as persistent services.

```bash
# /etc/systemd/system/sensor-logger.service
[Unit]
Description=Sensor data logger
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=pi
Group=gpio
WorkingDirectory=/home/pi/sensors
ExecStart=/home/pi/sensors/venv/bin/python logger.py
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

# Resource limits (prevent runaway scripts from crashing the Pi)
MemoryMax=128M
CPUQuota=50%

# Environment
Environment=PYTHONUNBUFFERED=1
EnvironmentFile=/home/pi/sensors/.env

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable sensor-logger
sudo systemctl start sensor-logger
journalctl -u sensor-logger -f    # Follow logs
```

**Watchdog pattern** — restart if the script stops responding:
```ini
[Service]
Type=notify
WatchdogSec=60
```
Define `do_work()` for the workload before using this Python pattern:
```python
import sdnotify
n = sdnotify.SystemdNotifier()
n.notify("READY=1")
while True:
    do_work()
    n.notify("WATCHDOG=1")  # Pet the watchdog
```

---

## Fleet Management — Multiple Pis

### SSH Config for Fleet

```
# ~/.ssh/config
Host pi-*
    User pi
    IdentityFile ~/.ssh/pi_fleet
    StrictHostKeyChecking accept-new

Host pi-sensor-01
    HostName 192.168.1.50

Host pi-sensor-02
    HostName 192.168.1.51

Host pi-gateway
    HostName 192.168.1.10
```

### Ansible for Fleet Provisioning

```yaml
# inventory.yml
all:
  children:
    sensors:
      hosts:
        pi-sensor-01:
          ansible_host: 192.168.1.50
          sensor_type: bme280
        pi-sensor-02:
          ansible_host: 192.168.1.51
          sensor_type: ds18b20
    gateways:
      hosts:
        pi-gateway:
          ansible_host: 192.168.1.10
  vars:
    ansible_user: pi
    ansible_ssh_private_key_file: ~/.ssh/pi_fleet
```

```yaml
# playbooks/update-all.yml
---
- name: Update all Pis
  hosts: all
  become: yes
  tasks:
    - name: Update apt cache and upgrade
      apt:
        update_cache: yes
        upgrade: dist

    - name: Ensure Python packages
      pip:
        name:
          - gpiozero
          - smbus2
          - paho-mqtt
          - w1thermsensor
        virtualenv: /home/pi/sensors/venv
        virtualenv_command: python3 -m venv

    - name: Deploy sensor script
      copy:
        src: "files/{{ sensor_type }}_logger.py"
        dest: /home/pi/sensors/logger.py
        owner: pi
        mode: '0755'
      notify: restart sensor-logger

  handlers:
    - name: restart sensor-logger
      systemd:
        name: sensor-logger
        state: restarted
```

```bash
# Run against fleet
ansible-playbook -i inventory.yml playbooks/update-all.yml

# Ad-hoc commands
ansible sensors -i inventory.yml -a "vcgencmd measure_temp"
ansible all -i inventory.yml -a "df -h /"
ansible all -i inventory.yml -m reboot -b --forks 5
```

### Centralized Logging

```python
# On each Pi — ship logs via MQTT
import paho.mqtt.client as mqtt
import json, socket, time

hostname = socket.gethostname()
client = mqtt.Client()
client.connect("pi-gateway.local", 1883)

def log_reading(sensor_data):
    payload = {
        "host": hostname,
        "timestamp": time.time(),
        "data": sensor_data
    }
    client.publish(f"fleet/{hostname}/sensors", json.dumps(payload))
```

---

## MicroPython on Pico / Pico W

### Setup

1. Download MicroPython UF2 from [micropython.org/download/RPI_PICO](https://micropython.org/download/RPI_PICO) (or RPI_PICO_W / RPI_PICO2)
2. Hold BOOTSEL button, plug USB, release — mounts as USB drive
3. Drag UF2 onto drive — Pico reboots into MicroPython
4. Connect via Thonny IDE or `mpremote` CLI

### Pin Mapping (Pico / Pico 2)

| Function | Pico GPIO | Notes |
|----------|-----------|-------|
| General I/O | GP0-GP28 | 3.3V logic |
| I2C0 | GP0 (SDA), GP1 (SCL) | Also GP4/5, GP8/9, GP12/13, GP16/17, GP20/21 |
| I2C1 | GP2 (SDA), GP3 (SCL) | Also GP6/7, GP10/11, GP14/15, GP18/19, GP26/27 |
| SPI0 | GP16-GP19 | MISO=GP16, CS=GP17, SCK=GP18, MOSI=GP19 |
| SPI1 | GP8-GP11 | MISO=GP8, CS=GP9, SCK=GP10, MOSI=GP11 |
| UART0 | GP0 (TX), GP1 (RX) | Also GP12/13, GP16/17 |
| UART1 | GP4 (TX), GP5 (RX) | Also GP8/9 |
| ADC | GP26 (ADC0), GP27 (ADC1), GP28 (ADC2) | 12-bit, 0-3.3V |
| PWM | All GPIO pins | 16 PWM channels (8 slices x 2 outputs) |
| Onboard LED | GP25 (Pico), via CYW43 (Pico W) | Different access pattern! |

### MicroPython Examples

```python
# Blink — Pico (not Pico W)
from machine import Pin
import time

led = Pin(25, Pin.OUT)
while True:
    led.toggle()
    time.sleep(0.5)
```

```python
# Blink — Pico W (LED is on the WiFi chip)
import machine
import network
import time

wlan = network.WLAN(network.STA_IF)
wlan.active(True)  # Must activate WLAN to access LED

# Use the onboard LED through the network module
led = machine.Pin("LED", machine.Pin.OUT)
while True:
    led.toggle()
    time.sleep(0.5)
```

```python
# ADC reading (e.g., potentiometer on GP26)
from machine import ADC, Pin
import time

adc = ADC(Pin(26))
while True:
    raw = adc.read_u16()           # 0-65535
    voltage = raw * 3.3 / 65535
    print(f"Voltage: {voltage:.2f}V")
    time.sleep(1)
```

```python
# I2C scan
from machine import I2C, Pin

i2c = I2C(0, sda=Pin(0), scl=Pin(1), freq=400_000)
devices = i2c.scan()
print(f"Found {len(devices)} device(s): {[hex(d) for d in devices]}")
```

```python
# WiFi connect (Pico W)
import network
import time

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect("SSID", "password")

while not wlan.isconnected():
    time.sleep(1)
print(f"Connected: {wlan.ifconfig()}")
```

```python
# Simple HTTP server (Pico W)
import socket
import network

def serve():
    addr = socket.getaddrinfo('0.0.0.0', 80)[0][-1]
    s = socket.socket()
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(addr)
    s.listen(1)

    while True:
        cl, addr = s.accept()
        request = cl.recv(1024)
        response = "HTTP/1.0 200 OK\r\nContent-Type: text/plain\r\n\r\nHello from Pico W"
        cl.send(response)
        cl.close()
```

### PIO State Machines (RP2040/RP2350)

Programmable I/O — bit-bang any protocol at precise timing without CPU involvement.

```python
# NeoPixel (WS2812) via PIO
import array, time
from machine import Pin
import rp2

@rp2.asm_pio(sideset_init=rp2.PIO.OUT_LOW, out_shiftdir=rp2.PIO.SHIFT_LEFT, autopull=True, pull_thresh=24)
def ws2812():
    T1 = 2; T2 = 5; T3 = 3
    wrap_target()
    label("bitloop")
    out(x, 1)               .side(0)    [T3 - 1]
    jmp(not_x, "do_zero")   .side(1)    [T1 - 1]
    jmp("bitloop")           .side(1)    [T2 - 1]
    label("do_zero")
    nop()                    .side(0)    [T2 - 1]
    wrap()

sm = rp2.StateMachine(0, ws2812, freq=8_000_000, sideset_base=Pin(16))
sm.active(1)
```

---

## Camera Module

### picamera2 (Pi 4/5, Pi OS Bookworm)

`picamera2` is the current library, built on libcamera. The legacy `picamera` library does not work on Pi 5 or Bookworm.

```bash
# Usually pre-installed. If not:
sudo apt install python3-picamera2

# Test camera from command line
rpicam-still -o test.jpg
rpicam-vid -t 5000 -o test.h264
```

```python
from picamera2 import Picamera2
import time

picam2 = Picamera2()

# Still capture
config = picam2.create_still_configuration(main={"size": (4056, 3040)})
picam2.configure(config)
picam2.start()
time.sleep(2)  # Auto-exposure settle
picam2.capture_file("photo.jpg")
picam2.stop()
```

```python
# Video recording
from picamera2 import Picamera2
from picamera2.encoders import H264Encoder
import time

picam2 = Picamera2()
config = picam2.create_video_configuration(main={"size": (1920, 1080)})
picam2.configure(config)
encoder = H264Encoder(10000000)  # 10Mbps bitrate
picam2.start_recording(encoder, "video.h264")
time.sleep(10)
picam2.stop_recording()
```

```python
# Timelapse
from picamera2 import Picamera2
import time

picam2 = Picamera2()
picam2.configure(picam2.create_still_configuration())
picam2.start()
time.sleep(2)

for i in range(100):
    picam2.capture_file(f"timelapse_{i:04d}.jpg")
    time.sleep(60)  # One frame per minute
```

**Pi 5 dual camera:** Pi 5 has two CSI ports (CAM0, CAM1). Both can operate simultaneously with `picamera2`.

---

## Docker on Raspberry Pi

Pi 4 and Pi 5 run Docker natively (arm64). Pi Zero 2W works but is slow (armhf/arm64 depending on OS).

```bash
# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker pi

# Verify
docker run --rm hello-world
```

### Key arm64 Considerations

- Use `arm64v8/` or multi-arch images (most official images support arm64)
- Alpine images are smaller but some Python packages need compilation
- Build on-device or use `docker buildx` with `--platform linux/arm64` from x86
- Limit memory: `docker run --memory=256m` (important on 1-2GB Pi)

```dockerfile
# Example: sensor logger container
FROM python:3.11-slim-bookworm

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY logger.py .

# GPIO access requires privileged mode or device mapping
CMD ["python", "-u", "logger.py"]
```

```bash
# Run with GPIO access
docker run -d \
    --name sensor-logger \
    --restart unless-stopped \
    --device /dev/gpiomem \
    --device /dev/i2c-1 \
    -v /sys:/sys \
    sensor-logger:latest
```

### Docker Compose for Multi-Service Pi

```yaml
# docker-compose.yml
version: '3.8'

services:
  mosquitto:
    image: eclipse-mosquitto:2
    ports:
      - "1883:1883"
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - mosquitto-data:/mosquitto/data

  sensor-logger:
    build: ./sensor-logger
    restart: unless-stopped
    devices:
      - /dev/i2c-1:/dev/i2c-1
    depends_on:
      - mosquitto
    environment:
      - MQTT_BROKER=mosquitto

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  mosquitto-data:
  grafana-data:
```

---

## Troubleshooting

### Diagnostic Commands

```bash
# System info
cat /proc/cpuinfo | grep Model          # Board model
vcgencmd measure_temp                    # CPU temperature
vcgencmd get_throttled                   # Throttling status (0x0 = OK)
free -h                                  # Memory usage
df -h /                                  # SD card usage
pinout                                   # Interactive pinout diagram

# GPIO state
gpioinfo                                # All GPIO states (Pi 5 / libgpiod)
cat /sys/kernel/debug/gpio              # GPIO debug (older method)

# I2C
i2cdetect -y 1                          # Scan bus 1
dmesg | grep i2c                        # Kernel I2C messages

# Kernel overlays
dtoverlay -l                            # Loaded overlays
vcdbg log msg                           # Boot config parsing errors

# Network
ip addr show                            # All interfaces
iwconfig wlan0                          # WiFi details
ping -c 3 pi-sensor-02.local            # mDNS test
```

### Common Problems

| Symptom | Cause | Fix |
|---------|-------|-----|
| Lightning bolt icon on screen | Under-voltage (bad power supply) | Use official PSU. Check cable (thin cables drop voltage) |
| `vcgencmd get_throttled` != 0x0 | Thermal or under-voltage throttling | Improve cooling. Use heatsink + fan. Check PSU |
| I2C device not detected | Interface not enabled, wiring, wrong bus | Check `config.txt`, verify wiring, try `i2cdetect -y 0` |
| `RPi.GPIO` fails on Pi 5 | Not supported | Switch to `gpiozero` or `lgpio` |
| SD card corruption | Power loss during write | Use UPS HAT. Set `rootfs` to read-only. Use tmpfs for logs |
| WiFi drops frequently | Power management | `sudo iw wlan0 set power_save off` |
| `ModuleNotFoundError` | Wrong Python or no venv | Activate venv: `source venv/bin/activate` |
| Camera not detected | Ribbon cable, interface disabled | Reseat cable. Enable in `raspi-config`. Check `libcamera-hello` |

### SD Card Longevity

SD cards have limited write cycles. For always-on Pis:

```bash
# Reduce writes
# 1. Use tmpfs for transient data
echo "tmpfs /tmp tmpfs defaults,noatime,nosuid,size=100m 0 0" | sudo tee -a /etc/fstab
echo "tmpfs /var/log tmpfs defaults,noatime,nosuid,size=50m 0 0" | sudo tee -a /etc/fstab

# 2. Disable swap
sudo dphys-swapfile swapoff
sudo systemctl disable dphys-swapfile

# 3. Boot from USB/NVMe (Pi 4/5)
sudo raspi-config   # Advanced > Boot Order > USB/NVMe
```

---

## Network Configuration

### WireGuard VPN (Pi-to-Pi or remote access)

```bash
# Install
sudo apt install wireguard

# Generate keys
wg genkey | tee privatekey | wg pubkey > publickey

# Server config (/etc/wireguard/wg0.conf)
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <server-private-key>

[Peer]
PublicKey = <client-public-key>
AllowedIPs = 10.0.0.2/32

# Enable
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

### Tailscale (simpler alternative)

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
# Now accessible as pi-sensor-01.tailnet-name.ts.net from any Tailscale device
```

---

## Quick Decision Guide

| Question | Answer |
|----------|--------|
| Pi 4 or Pi 5? | Pi 5 unless you need legacy GPIO libraries or lower cost |
| Pi vs Pico? | Pi = needs Linux/networking/camera. Pico = simple sensors/actuators, battery, real-time |
| gpiozero or lgpio? | gpiozero (higher level, works everywhere). lgpio only if you need raw register access |
| SD card or NVMe? | NVMe for reliability on always-on Pi 4/5. SD is fine for Pico or light-duty |
| Docker or bare metal? | Docker if multi-service or you want reproducibility. Bare metal for single-purpose sensor nodes |
| WiFi or Ethernet? | Ethernet for reliability. WiFi for mobility/convenience. Never WiFi for critical data paths |
| MQTT or HTTP? | MQTT for sensor networks (pub/sub, lightweight). HTTP for request/response APIs |
| systemd or cron? | systemd for long-running services. cron for periodic tasks (daily reports, backups) |
