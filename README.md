SmartEVSE v3
=========

Smart Electric Vehicle Charge Controller

 # zulufoxtrot fork changes

This fork implements a few modifications to fit my needs:

### New LCD layout

![new_lcd.png](pictures/new_lcd.png)

- Displays:
  - Solar power
  - home battery power (+/-)
  - home battery SoC
  - EV charging power
  - EV SoC
- Bigger font size
- Visible in all modes (Normal, Solar, Smart, Off)

### Home battery priority

In Solar mode, if this setting is enabled, the charger will wait for the home battery to reach a given threshold before charging the EV.

If the home battery dips below the threshold while the car is charging, charging is stopped.

As long as we are below the target SoC, the LCD displays an hourglass ⌛️ icon next to the mode.

This is very useful to prioritize power allocations in your home: Home first, then EV once the home has enough energy. 

The setting and threshold are controlled through MQTT:

- /Set/HomeBatterySoCThreshold: integer, 0 to 100
- /Set/HomeBatteryThresholdEnabled: integer, 1 = on, 0 or unset = off

### Additional MQTT fields

These fields are required for the new LCD data.

- /Set/HomeBatterySoc: current home battery SoC. integer, 0 to 100
- /Set/EVSoC: current EV SoC. integer, 0 to 100
- /Set/SolarPower: current PV power. watts, integer

### Water heater view

![water_heater_lcd.png](pictures/water_heater_lcd.png)

The `>` button switches between the power view and the water heater view. It
shows:

- current water temperature and setpoint
- the mode: Auto / Engaged / On / Off
- the measured power, plus the requested power when the mode is On

The values are read directly from the Xlyric PV router dimmer's topics:

- `Xlyric/dimmer-74E0/sensors/temperature/state` (current temperature)
- `Xlyric/dimmer-74E0/sensors/maxtemp/state` (setpoint)
- `Xlyric/dimmer-74E0/sensors/watt/state` (measured power)
- `Xlyric/dimmer-74E0/sensors/powdimmer/state` (requested power)
- `Xlyric/dimmer-74E0/status` (availability)

From this view, `o` selects the mode line (it is drawn inverted), `>` cycles it
and `<` leaves the selection. The mode is shared on the retained MQTT topic
`water-heater/mode` (payload: `Auto`, `Engaged`, `On` or `Off`): the SmartEVSE
subscribes to it and publishes its changes there, and Home Assistant mirrors its
`input_select.water_heater_mode` helper both ways.

### Navigating the status views

| button | view | item selected |
|---|---|---|
| `>` (right) | next view | next option |
| `o` (middle) | select the item | leave the item |
| `<` (left) | previous view | leave the item |

A long press keeps the original actions: `<` 2 s stops charging, `>` 2 s starts
it, `o` 2 s opens the configuration menu. The "Hold 2 sec" splash screen is
gone; the menu opens as soon as the 2 s elapse.


# What is it?

It's an open source EVSE (Electric Vehicle Supply Equipment). It supports 1-3 phase charging, fixed charging cable or charging socket. Locking actuator support (5 different types). And it can directly drive a mains contactor for supplying power to the EV. It features a display from which all module parameters can be configured.<br>
Up to 8 modules can be connected together to charge up to eight EV's from one mains connection without overloading it.<br>
The mains connection can be monitored by the (optional) sensorbox or a modbus kWh meter. This allows smart charging.
Communication between the SmartEVSE(s) / Sensorbox or kWh meters is done over RS485(modbus).


# Features

- Works with all EV's or plugin hybrids.
- Measures the current consumption of other appliances, and automatically lowers or increases the charging current to the EV. (sensorbox required)
- The power sharing feature let's you connect up to 8 SmartEVSE's to one mains supply.
- Two switched 230VAC outputs, for contactors. Switch between 1 or 3 phase charging.
- Powered RS485 communication bus for sensorbox / Modbus kWh Meters.
- Can be used with fixed cable, or socket and charging cable.
- Automatically selects current capacity of the connected cable (13/16/32A)
- Locking actuator support, locks the charging cable in the socket.
- RFID reader support, restrict the use of the charging station to max 100 RFID cards.
- An optional modbus or networked kWh meter will measure power and energy, and display this on the LCD.
- Built-in temperature sensor.
- RGB led output for status information while charging.
- All module parameters can be configured using the display and buttons.
- WiFi status page.
- Firmware upgradable through USB-C port or through the built in webserver.
- MQTT API for communication with external software (e.g. HomeAssistant)
- REST API
- Remote control with Smartphone App 
- Rudimentary support for home batteries
- Supports delayed charging
- OCPP 1.6j support
- Operating voltage: 110-240 Vac
- Dimensions (W x D x H):  52 x 91 x 58 mm (width: 3 DIN modules)

# Privacy first

- SmartEVSE will work perfectly fine without a internet connection.
- The controller does not collect or store usage statistics. Your data remains yours.
- No vendor lock-in. History has shown this can result in non-functional EV chargers.
- Open Source Firmware. Fork it, modify it, contribute to make it even better.

# Connecting the SmartEVSE to WiFi

For connecting your device to your WiFi, follow the detailed instructions
on the [Configuration page](docs/configuration.md#wifi) page, WIFI section.

# Updating Firmware

Connect the SmartEVSE controller to your WiFi network (using the menu of the SmartEVSE), and then browse to http://IPaddress/update where IPaddress is the IP which is shown on the display.
You can also use http://smartevse-xxxx.local/update where xxxx is the serial nr of your controller.<br>
Here you can select the firmware.bin and press update to update the firmware.<br>
After updating the firmware, you can access the status page again using the normal url: http://smartevse-xxxx.local  (replace xxxx with the serial nr of your controller)<br>

# Documentation

[Hardware installation](docs/installation.md)<br>
[Configuration](docs/configuration.md)<br>
[Operation](docs/operation.md)<br>
[Building and Flashing the firmware](docs/building_flashing.md)<br>

# SmartEVSE App

The SmartEVSE-app can be found [here](https://github.com/SmartEVSE/SmartEVSE-app) or on Google Play
