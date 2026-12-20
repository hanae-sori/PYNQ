# PYNQ on KV260 (Ubuntu 22.04)

From a freshly written Ubuntu SD card to PYNQ in JupyterLab.

| Step | Content | Tested on the board |
|---|---|---|
| 1 | Ubuntu 22.04 SD card, first boot | Image boots and answers on the network |
| 2 | Login, system check, fan | Yes (Ubuntu 22.04.4, kernel 5.15.0-1027-xilinx-zynqmp, XRT 2.13.479) |
| 3 | Kria-PYNQ installation | Yes (commit `8b975f4`, 30 min 25 s) |
| 4 | JupyterLab | Yes (opened from a PC, notebooks run) |

The commands use the defaults of the image: account `ubuntu`, board name `kria.local`. The name works when board and PC are in the same
network (router with DHCP). When it is not found, use the address from step 1 instead.

<br>

## 1. SD card and first boot

1. Download the Ubuntu 22.04 LTS image for Kria from [ubuntu.com/download/amd](https://ubuntu.com/download/amd) and write it to
   a microSD card.
2. Check the boot firmware. Ubuntu 22.04 needs the 2022.1 boot firmware or later; the 2021.1 firmware of early boards does not
   boot it. The firmware is in the flash of the SOM, not on the SD card:
   [Kria SOM Boot Firmware Update](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/3020685316/Kria+SOM+Boot+Firmware+Update).
3. Connect Ethernet (the installation needs Internet access) and the USB UART (115200 8N1), then power the board.
4. Log in on the console, set a new password when asked, and note the address:

```
ip -brief addr
```

<br>

## 2. Login and system check

```
ssh ubuntu@kria.local
```

```
cat /etc/lsb-release
uname -r
df -h /
free -h
```

`install.sh` of Kria-PYNQ stops unless `DISTRIB_RELEASE` is `22.04`.

### Fan

The fan of the image is controlled by the service `fancontrol`. With the default settings it keeps starting and stopping: it starts
at 35 degC, which is about the idle temperature of the board, and below that the PWM value is 15 of 255. These settings let it turn
slowly all the time and speed up from 40 degC on (full speed at 60 degC):

```
sudo cp -n /etc/fancontrol /etc/fancontrol.orig
sudo sed -i -E 's/^(MINTEMP=.*=)[0-9]+$/\140/; s/^(MAXTEMP=.*=)[0-9]+$/\160/; s/^(MINSTART=.*=)[0-9]+$/\1100/; s/^(MINSTOP=.*=)[0-9]+$/\117/; s/^(MINPWM=.*=)[0-9]+$/\117/' /etc/fancontrol
sudo systemctl restart fancontrol
```

| Setting | Default | New |
|---|---|---|
| `MINTEMP` / `MAXTEMP` (degC) | 35 / 45 | 40 / 60 |
| `MINSTART` | 30 | 100 |
| `MINSTOP` / `MINPWM` | 15 / 15 | 17 / 17 |

`MINSTOP` and `MINPWM` set the idle speed (0 to 255). 17 was the lowest value at which the fan of the tested board kept turning (by
ear; the board reports no fan speed); raise both when yours stops. Check:

```
cat /sys/class/hwmon/hwmon1/pwm1          # PWM value
cat /sys/class/hwmon/hwmon0/temp1_input   # temperature, 1/1000 degC
```

<br>

## 3. Install Kria-PYNQ

```
git clone https://github.com/Xilinx/Kria-PYNQ.git
cd Kria-PYNQ
time sudo bash install.sh -b KV260 2>&1 | tee ~/kria-pynq-install.log
```

>```
>PYNQ Installation completed.
>real    30m24.789s
>```

Keep the power and the SSH connection until it has finished. It needs about 4 GB on the card. The script installs the Debian packages,
the Python environment `/usr/local/share/pynq-venv`, PYNQ 3.0.1, JupyterLab, and the overlays and notebooks for the KV260. It removes
the package `vitis-ai-runtime` when that is installed.

PYNQ in a terminal:

```
sudo -i
source /etc/profile.d/pynq_venv.sh
python3 -c "import pynq; print(pynq.__version__)"
```

>```
>3.0.1
>```

Installed versions (`pip list`):

| Package | Version |
|---|---|
| pynq | 3.0.1 |
| pynqmetadata / pynqutils | 0.1.2 / 0.1.1 |
| numpy | 1.26.4 |
| jupyterlab / ipywidgets | 3.4.4 / 7.7.1 |

<br>

## 4. JupyterLab

Open `http://kria.local:9090/lab`. The password after the installation is `xilinx`.

JupyterLab runs as root, and everyone who knows the password has root access to the board. Change the password, and do not make
the port reachable from outside the local network.
