> [!CAUTION]
> **If you want to join the open beta which supports multiplayer, please check [#open-beta-instructions](https://discord.gg/4sBmXC55V6) on Discord.**  
>  
> **This guide is only for people wanting to host a server on a local infrastructure (multiplayer unsupported).**

Several steps must be followed to setup this server project properly.

**NB:** _This guide also works with InusualZ's [MHTriServer](https://github.com/InusualZ/MHTriServer),
you just need to follow MHTriServer requirements instead of the `Setup MH3SP` section._

_The `Patching the game` and `Troubleshooting` sections of this guide still apply._


## Prerequisites

### Python 2.7
Download and install the latest version of Python 2.7:
 - **Windows:** I'd recommend the [x86 MSI installer](https://www.python.org/downloads/release/python-2718/) even for 64-bit machines
 - **Linux:** On a Debian's terminal run: `sudo apt install python2.7`

### Twisted for Python 2.7
On Windows run on a terminal (cmd.exe or powershell.exe):
 - `C:\Python27\python.exe -m pip install twisted`
 - **OR** `C:\Python27\Scripts\pip.exe install twisted`

<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/133155849-529a2996-edc4-4c13-82e2-676a622ab747.png"/>
</p>

The command is similar on Linux systems:
 - `python2.7 -m pip install twisted`
 - `pip2.7 install twisted`

## Setup AltWFC

### Download AltWFC
 - https://github.com/polaris-/dwc_network_server_emulator
 - Click on Code > Download ZIP

### Configure the server
Since we don't need all servers, we don't need to install Apache and can
just use the alternative config file:
 - In AltWFC's `altwfc.cfg`, set `AlternativeConfig` to `ON`
<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/134822455-89e09f10-6550-412e-8370-703fbd14d52a.png"/>
</p>

### Start the server
On Linux you can start the server with this command:
 - `sudo python2.7 master_server.py`
   - **NB:** _`sudo` is needed to bind on port 80 unless you set on the
executable the `cap_net_bind_service` Linux capability._

On Windows, if you have only *one* version of python can double click on
`master_server.py` to start it. Otherwise, you will have to run it from a
terminal:
 - `SHIFT + Right-click > Open a terminal here`
<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/133158101-62dade27-3dce-474a-a3fe-52a13726d221.png"/>
</p>

 - **OR** Type `cmd`in the address bar and press Enter:
<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/134822569-a46c3408-7688-457d-b442-8250b0f1e9a0.png"/>
</p>

 - Then, run `C:\Python27\python.exe master_server.py`
<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/133158506-25d386fb-4b3b-49fc-85fb-c0d617c2e256.png"/>
</p>

If there aren't any SSL/socket error, the server is running correctly like the
screenshot above.

## Redirect the network traffic
### For Dolphin emulator
If you plan to play on Dolphin, you can use your `hosts` file to redirect the
network traffic.

`hosts` file location:
 - **Windows:** `%SystemRoot%\system32\drivers\etc\hosts`
 - **Mac OS:** `/private/etc/hosts`
 - **Linux:** `/etc/hosts`

Example of `hosts` file:
```
# Nintendo WFC
127.0.0.1 gpcm.gs.nintendowifi.net
127.0.0.1 gpsp.gs.nintendowifi.net
127.0.0.1 naswii.nintendowifi.net
127.0.0.1 nas.nintendowifi.net
127.0.0.1 gamestats.gs.nintendowifi.net
127.0.0.1 gamestats2.gs.nintendowifi.net
127.0.0.1 wiinat.available.gs.nintendowifi.net
127.0.0.1 wiinat.natneg1.gs.nintendowifi.net
127.0.0.1 wiinat.natneg2.gs.nintendowifi.net
127.0.0.1 wiinat.natneg3.gs.nintendowifi.net
# Monster Hunter 3 (JAP)
127.0.0.1 monhunter3wii.gamestats.gs.nintendowifi.net
127.0.0.1 monhunter3wii.gamestats2.gs.nintendowifi.net
127.0.0.1 monhunter3wii.available.gs.nintendowifi.net
127.0.0.1 monhunter3wii.natneg1.gs.nintendowifi.net
127.0.0.1 monhunter3wii.natneg2.gs.nintendowifi.net
127.0.0.1 monhunter3wii.natneg3.gs.nintendowifi.net
127.0.0.1 monhunter3wii.master.gs.nintendowifi.net
127.0.0.1 monhunter3wii.ms16.gs.nintendowifi.net
# Monster Hunter 3 (EU/US)
127.0.0.1 mh3uswii.available.gs.nintendowifi.net
127.0.0.1 mh3uswii.natneg1.gs.nintendowifi.net
127.0.0.1 mh3uswii.natneg2.gs.nintendowifi.net
127.0.0.1 mh3uswii.natneg3.gs.nintendowifi.net
127.0.0.1 mh3uswii.master.gs.nintendowifi.net
127.0.0.1 mh3uswii.gamestats.gs.nintendowifi.net
127.0.0.1 mh3uswii.gamestats2.gs.nintendowifi.net
127.0.0.1 mh3uswii.ms1.gs.nintendowifi.net
# Wiimmfi
127.0.0.1 gpcm.gs.wiimmfi.de
127.0.0.1 gpsp.gs.wiimmfi.de
127.0.0.1 naswii.wiimmfi.de
127.0.0.1 nas.wiimmfi.de
127.0.0.1 gamestats.gs.wiimmfi.de
127.0.0.1 gamestats2.gs.wiimmfi.de
127.0.0.1 wiinat.available.gs.wiimmfi.de
127.0.0.1 wiinat.natneg1.gs.wiimmfi.de
127.0.0.1 wiinat.natneg2.gs.wiimmfi.de
127.0.0.1 wiinat.natneg3.gs.wiimmfi.de
# Monster Hunter 3 (JAP)
127.0.0.1 monhunter3wii.gamestats.gs.wiimmfi.de
127.0.0.1 monhunter3wii.gamestats2.gs.wiimmfi.de
127.0.0.1 monhunter3wii.available.gs.wiimmfi.de
127.0.0.1 monhunter3wii.natneg1.gs.wiimmfi.de
127.0.0.1 monhunter3wii.natneg2.gs.wiimmfi.de
127.0.0.1 monhunter3wii.natneg3.gs.wiimmfi.de
127.0.0.1 monhunter3wii.master.gs.wiimmfi.de
127.0.0.1 monhunter3wii.ms16.gs.wiimmfi.de
# Monster Hunter 3 (EU/US)
127.0.0.1 mh3uswii.available.gs.wiimmfi.de
127.0.0.1 mh3uswii.natneg1.gs.wiimmfi.de
127.0.0.1 mh3uswii.natneg2.gs.wiimmfi.de
127.0.0.1 mh3uswii.natneg3.gs.wiimmfi.de
127.0.0.1 mh3uswii.master.gs.wiimmfi.de
127.0.0.1 mh3uswii.gamestats.gs.wiimmfi.de
127.0.0.1 mh3uswii.gamestats2.gs.wiimmfi.de
127.0.0.1 mh3uswii.ms1.gs.wiimmfi.de
# Capcom server
127.0.0.1 mh.capcom.co.jp
127.0.0.1 mmh-t1-opn01.mmh-service.capcom.co.jp
127.0.0.1 mmh-t1-opn02.mmh-service.capcom.co.jp
127.0.0.1 mmh-t1-opn03.mmh-service.capcom.co.jp
127.0.0.1 mmh-t1-opn04.mmh-service.capcom.co.jp
```

### For a real Wii
You need to hosts a DNS server and redirect the network traffic to your
local machine. This project provides a dummy DNS server that might work on
simple network configuration.

You can run it via the following command:
 - **On Windows:** `C:\Python27\python.exe dns_server.py`
 - **On Linux:** `sudo python2.7 dns_server.py`
   - **NB:** _`sudo` is needed to bind on port 53 unless you set on the
executable the `cap_net_bind_service` Linux capability._

Then, enter the IP address displayed on the `dns_server.py` window as
primary DNS in a working Internet connection from your Wii connection
settings.
<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/134822880-0c636ecf-699c-4068-88fb-46ea921ed796.png"/>
</p>

The redirection is working if:
1. The Wii connection test succeeded
2. **AND** you see on the `dns_server.py` window the sites that the Wii
connected to.
<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/134821770-2dcfe3e3-a706-4b3d-81b6-6aca0531d5a9.png"/>
</p>

## Setup MH3SP
You should be all set as it can run under Python2.7 (like AltWFC) and Python3.

### Download MH3SP
 - https://github.com/sepalani/MH3SP
 - Click on Code > Download ZIP

### Configure the server
If you want to enable the sandstorm or the Japanese version support:
 - Follow this guide: https://github.com/sepalani/MH3SP/wiki/Configuration

### Start the server
You should be able to start the server by double-clicking on the
`master_server.py` file.

If not, as usual run:
 - **On Windows:** `C:\Python27\python.exe master_server.py`
 - **On Linux:** `python2.7 master_server.py`

It should spawn 4 new log windows and the main window should look like this:
<p align="center">
<img src="https://user-images.githubusercontent.com/7890055/134821800-bb4e88c9-6d3e-4906-a8f9-483e39543f58.png"/>
</p>

## Patching the game
To connect properly to the AltWFC and MH3SP servers, the network traffic must
be redirected and the game must be patched:
 - https://github.com/sepalani/MH3SP/wiki/Patching-the-game

## Troubleshooting
Some common issues and their solutions:
 - https://github.com/sepalani/MH3SP/wiki/Troubleshooting