# Mini AQ Station – Firmware

Firmware for the **Mini AQ Station**, a compact desktop air-quality monitor built around the **LILYGO TTGO T-Display ESP32**.

This project uses **ESPHome**, which means you do not need to write code to install it. You only need to open the configuration file, enter your Wi-Fi details, connect the board by USB, and click install.

---

## What this firmware does

The firmware turns the TTGO T-Display ESP32 into an air-quality monitor with an on-screen dashboard.

It supports:

- **PMS7003** particulate matter sensor
- **SCD40 / SCD41** CO₂ sensor
- **SHT40 / SHT4x** temperature and humidity sensor
- **SGP40 / SGP4x** VOC sensor
- **BME680 / BME688** pressure and gas-resistance sensor
- Built-in TTGO T-Display screen
- Wi-Fi connection
- Local web page
- Home Assistant support
- Over-the-air updates after the first install

The display shows:

- room temperature
- air-quality score
- CO₂
- PM2.5
- VOC index
- humidity
- pressure

---

## Important safety note

Please check the wiring before powering the board.

The sensors do **not** all use the same voltage.

Use this power mapping:

| Part | Power |
|---|---|
| TTGO T-Display | USB / 5V |
| PMS7003 | 5V |
| SCD40 / SCD41 | 5V |
| SHT40 / SHT4x | 3V3 |
| SGP40 / SGP4x | 3V3 |
| BME680 / BME688 | 3V3 |

The ESP32 pins are **not 5V tolerant**. Do not connect 5V directly to ESP32 signal pins.

If your sensor module is different from the one shown in the project photos, check its pin labels before connecting it.

---

## Required parts

You will need:

- LILYGO TTGO T-Display ESP32
- PMS7003 sensor
- SCD40 or SCD41 sensor module
- SHT40 / SHT4x sensor module
- SGP40 / SGP4x sensor module
- BME680 / BME688 sensor module
- USB cable
- 24–26 AWG wire
- Soldering tools or suitable connectors
- A computer with Google Chrome, Microsoft Edge, or another browser that supports USB serial

Optional:

- Home Assistant
- ESPHome Device Builder
- JST-style connectors
- Sensor carrier board or small internal mounting board

---

## Wiring summary

The firmware expects the following pin connections.

### I²C sensors

The SCD40, SHT40, SGP40, and BME680 all share the same I²C wires.

| TTGO T-Display | Sensor pin |
|---|---|
| GPIO21 | SDA |
| GPIO22 | SCL |
| GND | GND |

Power is different for each sensor:

| Sensor | Power pin |
|---|---|
| SCD40 / SCD41 | 5V |
| SHT40 / SHT4x | 3V3 |
| SGP40 / SGP4x | 3V3 |
| BME680 / BME688 | 3V3 |

### PMS7003

| TTGO T-Display | PMS7003 |
|---|---|
| 5V | VCC |
| GND | GND |
| GPIO26 | TX |
| GPIO27 | RX |

The PMS7003 uses **5V power**.

GPIO26 on the TTGO receives data from the PMS7003 TX pin.

GPIO27 is used for PMS7003 control. If you do not connect the PMS7003 RX wire, the particle sensor may not sleep/wake exactly as expected.

---

## Recommended wiring method

You can wire every sensor directly back to the TTGO board, but the cleaner method is to **daisy-chain the I²C sensors**.

That means:

```text
TTGO GPIO21 / SDA → Sensor 1 SDA → Sensor 2 SDA → Sensor 3 SDA → Sensor 4 SDA
TTGO GPIO22 / SCL → Sensor 1 SCL → Sensor 2 SCL → Sensor 3 SCL → Sensor 4 SCL
TTGO GND          → Sensor 1 GND → Sensor 2 GND → Sensor 3 GND → Sensor 4 GND
```

Then connect power to each sensor:

```text
SCD40  → 5V
SHT40  → 3V3
SGP40  → 3V3
BME680 → 3V3
```

Recommended wire size: **24–26 AWG**.

Keep wires as short and tidy as practical. Any extra wire can be tucked under the internal sensor board inside the enclosure.

---

## Files in this repository

The repo should contain at least:

```text
README.md
air-quality-bench.yaml
secrets.example.yaml
```

The important file is:

```text
air-quality-bench.yaml
```

This is the ESPHome firmware configuration.

---

## Before you install

Before flashing the firmware:

1. Finish the wiring.
2. Check that 5V and 3V3 are not mixed up.
3. Check that all GND pins are connected together.
4. Check that SDA goes to GPIO21.
5. Check that SCL goes to GPIO22.
6. Check that PMS7003 TX goes to GPIO26.
7. Check that PMS7003 RX goes to GPIO27.
8. Connect the TTGO T-Display to your computer using USB.

If the board does not appear on your computer, try a different USB cable. Some USB cables are charge-only and do not carry data.

---

## Installation option 1: Home Assistant + ESPHome Device Builder

This is the easiest method if you already use Home Assistant.

### 1. Install ESPHome Device Builder

In Home Assistant:

1. Open **Settings**
2. Open **Add-ons**
3. Find **ESPHome Device Builder**
4. Install it
5. Start it
6. Open the ESPHome web interface

### 2. Add the firmware file

Create a new device in ESPHome Device Builder.

When asked for the device configuration, use the contents of:

```text
air-quality-bench.yaml
```

You can either paste the file contents into the editor or copy the file into your ESPHome configuration folder.

### 3. Create your secrets file

ESPHome uses a separate file called:

```text
secrets.yaml
```

This keeps your Wi-Fi password and private keys out of the main firmware file.

Create `secrets.yaml` and add:

```yaml
wifi_ssid: "Your Wi-Fi Name"
wifi_password: "Your Wi-Fi Password"

api_encryption_key: "replace-this-with-your-api-key"
ota_password: "replace-this-with-a-password"

web_username: "admin"
web_password: "replace-this-with-a-password"
```

### 4. Generate an API encryption key

The `api_encryption_key` is a private key used by Home Assistant.

If you created the device through ESPHome Device Builder, it may generate this key for you.

If not, you can temporarily use the ESPHome wizard to create a new device and copy the generated key from that example.

Do not publish your real `secrets.yaml` file.

### 5. Install by USB

In ESPHome Device Builder:

1. Open the device
2. Click **Install**
3. Choose **Plug into this computer** or the USB option shown
4. Select the connected TTGO T-Display
5. Wait for the firmware to compile and upload

The first install usually takes several minutes.

Do not unplug the board while it is installing.

### 6. First boot

After flashing, the board should restart.

The screen should turn on and show the dashboard.

At first, some readings may show as missing or blank. That is normal. The sensors need a little time to start reporting values.

---

## Installation option 2: ESPHome from the command line

Use this method only if you are comfortable opening a terminal.

### 1. Install ESPHome

Follow the official ESPHome installation guide for your operating system.

### 2. Put the files in one folder

Create a folder and place these files inside it:

```text
air-quality-bench.yaml
secrets.yaml
```

### 3. Edit `secrets.yaml`

Add your Wi-Fi name and password:

```yaml
wifi_ssid: "Your Wi-Fi Name"
wifi_password: "Your Wi-Fi Password"

api_encryption_key: "replace-this-with-your-api-key"
ota_password: "replace-this-with-a-password"

web_username: "admin"
web_password: "replace-this-with-a-password"
```

### 4. Connect the board

Plug the TTGO T-Display into your computer using USB.

### 5. Install the firmware

Run:

```bash
esphome run air-quality-bench.yaml
```

ESPHome will compile the firmware and ask where to upload it.

Choose the USB serial port for the TTGO board.

---

## After installation

When the device is running, it will try to connect to your Wi-Fi.

If Wi-Fi works, you can access it in several ways.

### On the display

The TTGO screen should show the air-quality dashboard.

### In Home Assistant

If Home Assistant is available, it should detect the ESPHome device.

If it does not appear automatically:

1. Open Home Assistant
2. Go to **Settings**
3. Go to **Devices & services**
4. Add an ESPHome device manually
5. Use the device name:

```text
air-quality-bench.local
```

### In a web browser

You can also try opening:

```text
http://air-quality-bench.local
```

If that does not work, check your router for the device IP address and open that IP address in a browser.

---

## What the readings mean

### CO₂

CO₂ is measured by the SCD40 / SCD41.

Higher CO₂ usually means the room needs more fresh air.

### PM2.5

PM2.5 is measured by the PMS7003.

Higher PM2.5 means more fine particles are in the air. This can come from smoke, cooking, dust, candles, outdoor pollution, or other sources.

### VOC index

VOC index is measured by the SGP40 / SGP4x.

It is not a direct “toxic gas” measurement. It is a relative air-quality signal that can react to cooking, cleaning products, alcohol, solvents, perfumes, and other indoor sources.

### Temperature and humidity

Temperature and humidity come from the SHT40 / SHT4x.

Try to keep the temperature/humidity sensor away from the ESP32 board and other warm components.

### Pressure

Pressure comes from the BME680 / BME688.

The firmware also uses pressure to help compensate the CO₂ sensor.

---

## Normal startup behaviour

When the device first turns on:

- Wi-Fi may take a short time to connect
- CO₂ may take a little time to appear
- VOC may need time to settle
- PM readings may show as blank until the PMS7003 reports its first valid reading
- the first few readings may not be stable

This is normal.

Leave the device running for a few minutes before judging the readings.

---

## Troubleshooting

### The screen is blank

Check:

- USB power is connected
- the firmware installed successfully
- the TTGO board is the supported T-Display model
- the board is not stuck in bootloader mode
- the backlight pin is connected and working

### The device keeps rebooting

This firmware disables the normal ESPHome Wi-Fi/API reboot timeout, so it should not reboot just because Home Assistant is offline.

If it still reboots:

- check the USB power supply
- check for shorts
- check the 5V and 3V3 wiring
- disconnect sensors one by one and test again

### No sensor values appear

Check:

- SDA is connected to GPIO21
- SCL is connected to GPIO22
- all sensors share GND
- SCD40 is powered from 5V
- SHT40, SGP40, and BME680 are powered from 3V3
- the sensor pins are not reversed

### PMS7003 does not report PM values

Check:

- PMS7003 VCC is connected to 5V
- PMS7003 GND is connected to GND
- PMS7003 TX is connected to GPIO26
- PMS7003 RX is connected to GPIO27 if using sleep/wake control
- the PMS7003 cable is fully seated

It is normal for PM values to show as blank during startup.

### CO₂ looks wrong

Check:

- SCD40 is exposed to room air
- the sensor is not sealed inside the case
- the sensor is not directly next to a heat source
- the device has been running for a few minutes

### Temperature reads too high

The ESP32 and display produce heat.

If temperature reads too high:

- move the SHT40 away from the TTGO board
- avoid placing it directly above the ESP32
- improve ventilation inside the enclosure

### Browser page does not open

Try:

```text
http://air-quality-bench.local
```

If that does not work, find the device IP address in your router and open that IP address directly.

---

## Updating the firmware later

After the first USB install, you can usually update over Wi-Fi.

In ESPHome Device Builder:

1. Open the device
2. Click **Install**
3. Choose the wireless / OTA option
4. Wait for the update to finish

Do not unplug the device during an update.

---

## Changing the device name

The device name is set near the top of the YAML file:

```yaml
substitutions:
  device_name: air-quality-bench
  friendly_name: Air Quality Bench
```

For most users, leave this unchanged.

If you change `device_name`, the local address will also change.

For example:

```text
air-quality-bench.local
```

would become:

```text
your-new-name.local
```

---

## Privacy and passwords

Do not publish your real `secrets.yaml` file.

Your `secrets.yaml` contains:

- Wi-Fi password
- OTA password
- web page password
- API encryption key

The repo should include `secrets.example.yaml`, but not your real `secrets.yaml`.

---

## Supported hardware notes

This firmware is designed for the listed TTGO T-Display board and the sensor modules used in the Mini AQ Station build.

Different seller modules may have different pin order, size, connector direction, or voltage support.

Before powering the device, always check the labels printed on your actual sensor boards.

---

## Disclaimer

This is a DIY electronics project, not a certified air-quality instrument.

Readings depend on sensor quality, airflow, enclosure layout, calibration, temperature, humidity, and firmware configuration.

Use it as a practical indoor-air monitor and learning project, not as a safety-certified measurement device.
