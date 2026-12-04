<h1 align="center">Bioreactor Monitoring</h1>

<p align="center">
A model bioreactor landfill for our sophomore-year science fair project, plus the electronics and software that run it.
</p>

<p align="center">
<a href="docs/wiring.jpg"><img src="docs/wiring.jpg" alt="Full wiring of the bioreactor: ESP8266 and sensors on two breadboards, two relays, the air pump, the vent valve and the 12 V supply" width="100%"></a>
</p>

<p align="center">
<a href="https://github.com/kliddle29/Bioreactor-Monitoring/releases/download/v1.0.0/bioreactor.zip"><b>Download v1.0.0</b></a>
&nbsp;·&nbsp; <a href="#the-experiment">Experiment</a>
&nbsp;·&nbsp; <a href="#hardware">Hardware</a>
&nbsp;·&nbsp; <a href="#wiring">Wiring</a>
&nbsp;·&nbsp; <a href="#how-a-cycle-runs">Cycle</a>
&nbsp;·&nbsp; <a href="#the-desktop-app">App</a>
&nbsp;·&nbsp; <a href="#setup">Setup</a>
&nbsp;·&nbsp; <a href="#troubleshooting">Troubleshooting</a>
</p>

<br>

An ESP8266 cycles a one-gallon jar of food waste between fresh air and a sealed hour. A desktop app reads the sensors over USB and records how much gas the waste gives off each time the jar is sealed. We use it to test which mix of bacteria breaks garbage down fastest.

<br>

## The experiment

Landfills bury waste with so little air and water that food scraps can last for decades. A bioreactor landfill pumps air and liquid back through the waste to speed that up. We want to know if adding specific bacteria speeds it up more.

Each run starts with about 400 g of chopped food scraps, shredded paper and plastic in the jar, plus one bacteria combination. The jar sits on a heat pad, a gear motor stirs it twice a day, and a small pump recirculates the leachate. After three days we weigh what's left and test it for nitrogen, phosphorus, potassium and pH. Five combinations and one no-bacteria control make six runs.

The electronics cover the part we can't do by hand. They track how much CO₂ the microbes release, and how much warmer the waste runs than the room around it.

<br>

## Download

Grab `bioreactor.zip` from the [v1.0.0 release](https://github.com/kliddle29/Bioreactor-Monitoring/releases/tag/v1.0.0). Unzip it and you get this:

```
bioreactor/
├── firmware/BioreactorMonitor/
│   ├── BioreactorMonitor.ino    sketch for the ESP8266
│   └── config.h                 Wi-Fi, hotspot, time zone, relay polarity
└── app/
    ├── main.js                  Electron main process
    ├── core/                    monitor, CSV logging, USB serial link
    ├── renderer/                the dashboard (HTML, CSS, JavaScript)
    └── sim/                     simulated board and the localhost preview server
```

<br>

## Hardware

| Part | Job | Notes |
|:---|:---|:---|
| NodeMCU ESP8266 (ESP-12E, CP2102) | Runs the cycle and reads every sensor | Powered by the computer's USB port |
| 2 × DS18B20 waterproof probes | Waste temperature and room temperature | On adapter boards, or add a 4.7 kΩ pull-up from data to 3.3 V |
| MS5837-02BA | Jar pressure | Keep it on 3.3 V |
| DHT11 | Humidity and air temperature inside the jar | Reads up to 90 % |
| MQ-135 | Gas sensor, used to estimate CO₂ | Its heater needs 5 V and runs hot to the touch |
| 2 × HiLetgo 1-channel relay modules | Switch the air pump and the vent valve | Trigger jumper on **H** |
| USB aquarium air pump with check valve | Flushes the jar and pressurizes it | Runs off its own USB charger |
| 12 V solenoid valve, normally closed, 1/4" NPT | Vents the jar | Runs off a 12 V bench supply |
| 2 × 10 kΩ resistors | Divide the MQ-135 output down for A0 | |
| 2 × 400-point breadboards, jumper wires | | |

<br>

## Wiring

| ESP8266 pin | Goes to | Powered from |
|:---:|:---|:---|
| D1 | Waste probe data | 3.3 V |
| D2 | Room probe data | 3.3 V |
| D3 / D4 | MS5837 SCL / SDA | 3.3 V |
| D5 | DHT11 data | 3.3 V |
| D6 | Relay 1 IN, air pump | 5 V (VIN) |
| D7 | Relay 2 IN, vent valve | 5 V (VIN) |
| A0 | MQ-135 AO through the 10k + 10k divider | 5 V (VIN) |

D0, D8, RX and TX are free. All grounds connect. The drawing at the top of this page shows every jumper.

### Three power sources

1. **Computer USB:** the board, every sensor and both relay coils. VIN feeds the 5 V rail and 3V3 feeds the 3.3 V rail.
2. **USB phone charger:** the air pump. Relay 1 switches its red wire.
3. **12 V bench supply:** the vent valve. Relay 2 switches the positive side.

We learned to keep these apart the hard way. With the valve on the board's 5 V rail, the Mac shut off the USB port and the diode next to the reset button got too hot to touch. A 12 V valve also struggles to open at 5 V, and this one has to open every time because it doubles as the safety vent.

### Relay terminals

| Relay | COM | NO | NC |
|:---|:---|:---|:---|
| 1, air pump | Charger's red wire | Pump's red wire | Empty |
| 2, vent valve | 12 V supply + | Valve's red wire | Empty |

Twist the charger's black wire and the pump's black wire together and tape the joint. The valve's black wire goes straight to the supply's minus terminal. Leave NC empty on both relays, or the valve will sit open whenever its relay is off.

<br>

## How a cycle runs

The board runs this loop on its own, with or without the app open.

| Phase | Valve | Air pump | Ends when |
|:---|:---:|:---:|:---|
| Vent | Open | Off | 30 s pass, then the board zeroes the pressure reading to the room |
| Flush | Open | On | 17 min of fresh air, about three swaps of the jar's 2.5 L of headspace |
| Refill | Closed | On | Pressure reaches 0.30 psi, or 10 min pass and the board flags a possible leak |
| Hold | Closed | Off | 60 min pass. The gas rise during this hour is the measurement. |

In Auto mode, anything over 1.0 psi sends the board straight to Vent. In Manual mode the board opens the valve and stops the pump at 1.5 psi. If pressure falls 0.10 psi during a hold, the app marks that hold as a leak, so leave its gas number out of the results.

We use pressure to time the refill and catch leaks, and the MQ-135 to measure the gas. Aerobic bacteria use about one O₂ molecule for every CO₂ they release, so pressure in a sealed jar holds close to flat even when they're busy.

Manual mode pauses the loop so you can switch the pump and valve yourself from the app.

<br>

## The desktop app

An Electron app with a glass-style dashboard. It has five pages:

| Page | What you get |
|:---|:---|
| Overview | Cycle ring with time left, relay states, live readings with hour-long sparklines, heat above room, the current hold and the last one |
| Charts | Temperature, gas voltage, CO₂ estimate, pressure (holds shaded) and humidity, over 15 min to 12 h |
| Holds | CO₂ rise for each hold and a table of every hold |
| Log | Event log and hourly readings, with CSV export |
| Settings | Connection, installed sensors, cycle timing, alert limits, gas calibration, board Wi-Fi, theme |

A sensor that has never answered shows as **Not connected**. One that answered and then stopped shows as a fault. The Sensors tile only reads OK when all five are reporting.

### Connecting

The app talks to the board over its USB cable by default, so you don't need Wi-Fi. Settings > Connection also offers:

- **Wi-Fi:** `bioreactor.local`, or `192.168.4.1` on the board's own hotspot
- **Simulator:** a fake bioreactor for testing with no hardware

Over USB the board prints a `#S {json}` status line every 2 seconds and answers `#C <id> <path> <query>` commands with `#R <id> <code> <json>`. The paths match the Wi-Fi API below. Only one program can hold the serial port, so close the Arduino Serial Monitor before opening the app.

<br>

## Setup

### 1. Flash the board

1. In the Arduino IDE, open Settings and add this to Additional boards manager URLs:
   `https://arduino.esp8266.com/stable/package_esp8266com_index.json`
2. In Boards Manager, install **esp8266 by ESP8266 Community**.
3. In Library Manager, install **OneWire**, **DallasTemperature**, **DHT sensor library** (accept Adafruit Unified Sensor) and **BlueRobotics MS5837 Library**.
4. Open `firmware/BioreactorMonitor/BioreactorMonitor.ino`.
5. Pick **NodeMCU 1.0 (ESP-12E Module)** as the board and **4MB (FS:2MB OTA:~1019KB)** as the flash size.
6. Upload.

USB is enough to run everything. For Wi-Fi, put your network name and password in `config.h` (and keep the password out of commits), or join the board's **Bioreactor** hotspot (password `bioreactor123`) and send your network from Settings > Board Wi-Fi.

If the relays click the opposite way from the app, change `RELAY_ON` in `config.h` to `LOW`.

### 2. Run the app

You need [Node.js](https://nodejs.org) 20 or newer.

```bash
cd app
npm install
npm start
```

To build a Mac app in `app/dist/`:

```bash
npm run dist
```

The build isn't signed, so the first time you open it, right-click it and choose Open.

### 3. Try it without hardware

```bash
cd app
npm run web         # http://localhost:8080, simulator in real time
npm run web:fast    # an hour passes every minute
```

The browser preview runs the same dashboard against a simulated board. Edit anything in `app/renderer/` and refresh to see it. Settings > Simulator can fake a leaky lid, an unplugged probe, a dead pressure sensor or a gas sensor stuck at 0 V, which makes it easy to test the alerts.

Anyone on the same network can open `http://<your computer's IP>:8080`, which is handy for showing it on a phone at the fair.

<br>

## Calibrating the gas sensor

The MQ-135 reacts to CO₂, ammonia, alcohol and a few other gases, and a compost jar gives off all of them. Treat the ppm value as an estimate. When comparing holds, the voltage rise is the fairer number.

1. Leave the sensor powered for at least 30 minutes. A new sensor settles best after a full day.
2. Take it to fresh air: an open window, away from the jar and away from anyone breathing on it.
3. Wait until the reading holds within about 0.01 V for a couple of minutes.
4. Press Settings > Gas sensor > **Calibrate in Fresh Air**. The board saves that reading as 420 ppm.

<br>

## Logs

The app timestamps every row with the computer's clock and writes three CSV files to `Documents/Bioreactor Logs/`:

| File | One row for |
|:---|:---|
| `events.csv` | Each valve or pump change, phase change, crossed limit, finished hold and dropped connection |
| `hourly.csv` | Every sensor, once per clock hour, plus any reading you log by hand |
| `holds.csv` | Each hold: gas rise, CO₂ rise, heat above room, pressure, leak and stir flags |

Simulator data goes to `Bioreactor Logs (simulator)/` so it never mixes with real runs. The board also keeps its own `log.csv` (once a minute) and `holds.csv` in flash, which you can download from Settings.

Logging runs while the app is open. On a Mac, closing the window keeps it logging; quit with Cmd+Q to stop. **Keep computer awake** stops the laptop from sleeping mid-run.

<br>

## Limits

Every value here can be changed in Settings.

| Setting | Default | Reason |
|:---|:---|:---|
| Target pressure | 0.30 psi | Enough to spot a leak, gentle on the lid and the pump |
| Safety vent | 1.0 psi | The board vents on its own above this |
| Leak threshold | 0.10 psi drop in a hold | A sealed jar loses a few hundredths at most |
| Waste too hot | 60 °C warning, 70 °C critical | Most composting microbes slow past 60 °C and die off near 70 °C |
| Waste too cold | 15 °C | Microbe activity falls off below this |
| Humidity | Above 90 % or below 40 % | The DHT11 tops out at 90 %; under 40 % the mix is drying out |
| Gas sensor | Above 4.5 V | Near the top of what A0 can read through the divider |
| Connection lost | 2 min | Logged so gaps in the data are easy to find |

<br>

## Board API

The same commands work over Wi-Fi (HTTP on port 80) and over USB.

| Method | Path | Does |
|:---|:---|:---|
| GET | `/api/status` | Live readings, phase, relays, settings, alerts |
| GET | `/api/history` | Recent minute-by-minute readings |
| GET | `/log.csv`, `/holds.csv` | Board logs (Wi-Fi only) |
| POST | `/api/mode?auto=1` | Auto or Manual |
| POST | `/api/relay?aerator=1&valve=0` | Set relays (Manual only) |
| POST | `/api/vent`, `/api/skip` | Vent now, skip to the next phase |
| POST | `/api/stir` | Mark the current hold as stirred |
| POST | `/api/zero` | Zero the pressure reading |
| POST | `/api/settings?holdMin=60&...` | Change cycle settings |
| POST | `/api/calgas` | Calibrate the gas sensor (`clear=1` to reset) |
| POST | `/api/time?ms=` | Set the board clock |
| POST | `/api/wifi?ssid=&pass=` | Join a network and restart |
| POST | `/api/ack`, `/api/clear`, `/api/restart` | Dismiss alerts, erase board logs, restart |

<br>

## Troubleshooting

| What you see | Check |
|:---|:---|
| "No board found on USB" | Use a data cable, close the Arduino Serial Monitor, then Settings > Reconnect USB. If the Mac shut the port off, unplug and look for something drawing power from the 5 V rail. |
| A temperature probe says Not connected | Data on D1 or D2, power on 3.3 V, and the pull-up resistor. The board checks again for probes every few seconds. |
| Pressure shows no reading | SDA on D4, SCL on D3, and the MS5837 on 3.3 V. The board retries every 10 seconds. |
| Gas sensor shows No signal | The MQ-135's power LED, VCC on the 5 V rail, and AO reaching the divider |
| Air pump runs weak | It's running off the board. Move it to its own USB charger. |
| Valve won't open against pressure | Run it at 12 V |
| The small diode next to RST gets hot | Too much load on the 5 V rail. Unplug and move the pump or valve off it. |
| Relays switch backwards | Set the trigger jumper to H, or change `RELAY_ON` in `config.h` |

<br>

## Safety

- The relays only switch low voltage: 5 V from the USB charger and 12 V from the bench supply. Nothing here touches wall power.
- The valve is normally closed, so with the board unplugged the jar stays sealed. Don't leave it sealed and unpowered.
- The MQ-135 heater runs hot. Keep it clear of wires and plastic that can melt.
- Wear gloves and goggles when handling the waste and bacteria, and clean the jar and tubes with bleach between runs.

<br>

## Team

Kenzo and Ayaan, sophomore-year science fair, 2026-27.
