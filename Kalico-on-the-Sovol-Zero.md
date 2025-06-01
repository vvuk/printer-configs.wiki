A quick guide about how to install stock Kalico on the [Sovol Zero](https://www.sovol3d.com/products/sovol-zero-3d-printer) and [eddy-ng](https://github.com/vvuk/eddy-ng). With this combination, no functionality is lost.

## Hardware overview

### Mainboard

* MCU: `stm32h750` MCU
* connected via (internal) USB to the integrated CB1; uses the Klipper USB-CAN bridge mode to act as a CAN bridge
* comes with Katapult pre-installed; upstream Katapult does not support the `h750` (trivial to add, but also no reason to replace Katapult at this time)
* config:
  * `STM32H750`
  * 128KiB bootloader offset
  * Clock Reference: `25 MHz crystal`
  * `USB to CAN bus bridge (USB on PA11/PA12)`
  * `CAN bus on PB8/PB9`
  * GPIO pins to set at micro-controller startup: `!PE11,!PB0`
    * These are the aux and exhaust fans. If this isn't set, both of these will come on full blast at boot until Kalico takes control of the board

### Toolboard

* MCU: `stm32f103`
* connected via CAN
* comes with Katapult pre-installed
* config:
  * `STM32F103`
  * 8KiB bootloader offset
  * Clock Reference: `8 MHz crystal`
  * `CAN bus on PB8/PB9`
  * `Firmware Extras`: ensure `eddy-ng` is enabled (after installing) to retain use of the eddy probe

### Sovol Klipper Changes

There are a few changes Sovol has made that are not yet in upstream Kalico/Klipper/Katapult:

1. Katapult on H750; 128kb bootloader offset option for H750
2. More robust I2C error handling on stm32f103

## Kalico Installation

For now, a specific branch of Kalico is required that includes the above changes. These instructions will move the stock Klipper installation out of the way and will set up Kalico in its place. You'll be able to swap back and forth (but you will need to flash both boards to do so).

### Cloning and environment setup

1. Start by ssh'ing to your printer.
2. Stop the klipper service:
```
sudo service klipper stop
```
3. Move Klipper and its environment out of the way:
```
mkdir orig-klipper
mv klipper klippy-env orig-klipper
```
4. Clone Kalico from sovol-zero branch (note: this will clone into a directory named `klipper`, so that the services continue to work):
```
git clone -b sovol-zero https://github.com/vvuk/kalico klipper
```
5. Create a new python environment and install the required packages:
```
python3 -m venv klippy-env
./klippy-env/bin/pip install -r klipper/scripts/klippy-requirements.txt
```

6. Clone and install `eddy-ng`:

```
git clone https://github.com/vvuk/eddy-ng
cd eddy-ng
./install.sh
```

### Building firmware

The branch includes `toolboard.mcu` and `main.mcu` configured for the Zero already. Before starting, figure out and save your stock toolboard and mainboard CANBUS UUIDs. Look in `~/printer_data/config/printer.cfg` for the two `mcu` entries:

```
[mcu]
canbus_uuid: 0d1445047cdd

[mcu extruder_mcu]
canbus_uuid: 61755fe321ac
```

The first one is your mainboard ID, the second is your extruder. (Note: it's likely they will be identical to these numbers as Sovol seems to force these. These numbers _will change_ once you flash new firmware, so be aware.)

1. Configure the toolboard firmware:
```
cd ~/klipper
make KCONFIG_CONFIG=toolboard.mcu menuconfig
```
Make sure that the settings match the toolboard settings described at the top. Expand out `Firmware Extras` and make sure `eddy-ng` is present as an option and is enabled.
2. Build the toolboard firmware:
```
cd ~/klipper
make KCONFIG_CONFIG=toolboard.mcu -j2
```
3. Query the CAN bus to make sure you can see both devices:
```
~/klippy-env/bin/python3 ~/klipper/scripts/canbus_query.py
```
the output should look similar to:
```
[can0] Found canbus_uuid=0d1445047cdd, Application: Klipper, Assigned: 04
[can0] Found canbus_uuid=61755fe321ac, Application: Klipper, Assigned: 05
Total 2 uuids found
```
and the two UUIDs should match the ones in the config file.
4. Flash the toolboard via CAN. _Make sure you use your toolboard (extruder) UUID below_.
```
cd ~/klipper
make KCONFIG_CONFIG=toolboard.mcu FLASH_DEVICE=61755fe321ac flash
```
> If this doesn't work, try running `flash_can` directly:
> ```
> abc
> ```


~/klippy-env/bin/python3 scripts/