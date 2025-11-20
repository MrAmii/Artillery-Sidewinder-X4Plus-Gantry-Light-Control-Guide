# Artillery-Sidewinder-X4Plus-Gantry-Light-Control-Guide
Get control of your gantry light so you can toggle it from Fluidd/Mainsail and executable from your terminal. Also eliminate a pesky script that is a left over from a physical button, its mostly commented out but runs sync every second.

This document describes the exact working configuration used to control the gantry LED light on the Artillery X4 Plus using GPIO79, Klipper, and small helper scripts.

This configuration:

- Uses the Linux GPIO sysfs interface  
- Provides fast ON/OFF control  
- Requires no password via sudo  
- Eliminates vendor background scripts that caused system lag  
- Works with Fluidd/Mainsail as a toggle button  

---

## 1. Install gpiod (if not already installed)

Check if `gpioset` exists:

```bash
which gpioset
```

If nothing is returned:

```bash
sudo apt update
sudo apt install gpiod
```

---

## 2. Create a sudoers rule for passwordless GPIO access

Open a sudoers fragment:

```bash
sudo visudo -f /etc/sudoers.d/gantry_light
```

Paste **exactly**:

```text
mks ALL=(ALL) NOPASSWD: /usr/bin/gpioset, /usr/bin/tee, /usr/local/bin/gantry_on.sh, /usr/local/bin/gantry_off.sh
```

Save (Ctrl+O), exit (Ctrl+X), then apply correct permissions:

```bash
sudo chmod 440 /etc/sudoers.d/gantry_light
```

Verify:

```bash
sudo -l
```

You should see:

```text
(ALL) NOPASSWD: /usr/bin/gpioset, /usr/bin/tee, /usr/local/bin/gantry_on.sh, /usr/local/bin/gantry_off.sh
```

---

## 3. Create helper scripts

These scripts export GPIO79 if needed and switch it ON or OFF.

### 3.1 `/usr/local/bin/gantry_on.sh`

```bash
sudo nano /usr/local/bin/gantry_on.sh
```

Paste:

```sh
#!/bin/sh
GPIO=79
GPIO_PATH="/sys/class/gpio/gpio$GPIO"

if [ ! -d "$GPIO_PATH" ]; then
  echo "$GPIO" > /sys/class/gpio/export
fi

echo out > "$GPIO_PATH/direction"
echo 1 > "$GPIO_PATH/value"
```

---

### 3.2 `/usr/local/bin/gantry_off.sh`

```bash
sudo nano /usr/local/bin/gantry_off.sh
```

Paste:

```sh
#!/bin/sh
GPIO=79
GPIO_PATH="/sys/class/gpio/gpio$GPIO"

if [ ! -d "$GPIO_PATH" ]; then
  echo "$GPIO" > /sys/class/gpio/export
fi

echo out > "$GPIO_PATH/direction"
echo 0 > "$GPIO_PATH/value"
```

Make both executable:

```bash
sudo chmod +x /usr/local/bin/gantry_on.sh
sudo chmod +x /usr/local/bin/gantry_off.sh
```

---

## 4. Create or update `gantry_light.cfg`

```bash
sudo nano /home/mks/printer_data/config/gantry_light.cfg
```

Paste:

```ini
[gcode_shell_command GL_LIGHT_ON]
command: sudo -n /usr/local/bin/gantry_on.sh
timeout: 1.0
verbose: False

[gcode_shell_command GL_LIGHT_OFF]
command: sudo -n /usr/local/bin/gantry_off.sh
timeout: 1.0
verbose: False

[gcode_macro GANTRY_LIGHT]
description: Toggle gantry light using helper scripts
variable_is_on: 0
gcode:
  {% if printer["gcode_macro GANTRY_LIGHT"].is_on|int %}
    RUN_SHELL_COMMAND CMD=GL_LIGHT_OFF
    SET_GCODE_VARIABLE MACRO=GANTRY_LIGHT VARIABLE=is_on VALUE=0
  {% else %}
    RUN_SHELL_COMMAND CMD=GL_LIGHT_ON
    SET_GCODE_VARIABLE MACRO=GANTRY_LIGHT VARIABLE=is_on VALUE=1
  {% endif %}
```

Restart Klipper:

```bash
sudo systemctl restart klipper
```

---

## 5. Disable vendor script that causes system lag

Artillery includes a script that runs `sync` every second, killing camera FPS.

Disable it:

```bash
sudo mv /root/gpio-monitor.sh /root/gpio-monitor.sh.disabled
```

No further action required.

---

## 6. Usage

In Fluidd:

- Add the `GANTRY_LIGHT` macro as a control button.  
- Clicking it toggles the LED ON or OFF.  

Through console:

```gcode
GANTRY_LIGHT
```

Sysfs automatically exports GPIO79 on first use.

---

## Done

This is the fully working gantry light implementation for the Artillery X4 Plus.
