Several steps have to be followed to setup this server project properly.

## Prerequisites

### Python 2.7
Download and install the latest version of Python 2.7:
 - **Windows:** I'd recommend the [x86 MSI installer](https://www.python.org/downloads/release/python-2718/) even for 64-bit machines
 - **Linux:** On a Debian's terminal run: `sudo apt install python2.7`

### Twisted for Python 2.7
On Windows run on a terminal (cmd.exe or powershell.exe):
 - `C:\Python27\python.exe -m pip install twisted`
 - **OR** `C:\Python27\Scripts\pip.exe install twisted`

![image](https://user-images.githubusercontent.com/7890055/133155849-529a2996-edc4-4c13-82e2-676a622ab747.png)

The command is similar on Linux systems:
 - `python2.7 -m pip install twisted`
 - `pip2.7 install twisted`

## Setup AltWFC

### Download AltWFC
 - https://github.com/polaris-/dwc_network_server_emulator
 - Click on Code > Download ZIP

### Configure the server
Since we don't need all servers, we don't need to install Apache and can just use the alternative config file:
 - In AltWFC's `altwfc.cfg`, set `AlternativeConfig` to `ON`

### Start the server
On Linux you can start the server with this command:
 - `python2.7 master_server.py`

On Windows, if you have only *one* version of python can double click on `master_server.py` to start it.
Otherwise, you will have to run it from a terminal:
 - `SHIFT + Right-click > Open a terminal here`

![image](https://user-images.githubusercontent.com/7890055/133158101-62dade27-3dce-474a-a3fe-52a13726d221.png)

 - Then, run `C:\Python27\python.exe master_server.py`

![image](https://user-images.githubusercontent.com/7890055/133158506-25d386fb-4b3b-49fc-85fb-c0d617c2e256.png)

If there aren't any SSL/socket error, the server is running correctly like the screenshot above.


## Nintendo server patching (SSL stripping)
The game has to be patched to use Nintendo server alternatives. [Wiimmfi Patcher](https://wiimmfi.de/patcher/) can be used (even if you plan to use AltWFC servers). I'd recommend to use `Wiimmfi ISO Patcher` if you plan to play on Dolphin emulator.

## Capcom server patching (SSL pinning bypass)
### MHTriCertPatcher.py
To bypass the SSL pinning mechanism, you will have to:
1. Use a tool like `WiiScrubber`/`WIT` to extract the game's `main.dol` file.
2. Use OpenSSL to create your Root CA and server certificates (see [MHTrIDA/server](https://github.com/sepalani/MHTrIDA/tree/master/server/cert)).
3. Use [cert/MHTriCertPatcher.py](https://github.com/sepalani/MH3SP/tree/master/cert) to patch the game with your Root CA certificate.
4. Re-inject the patched `main.dol` into the game.

### Alternative with Dolphin (not recommended)
_(This won't work for the Japanese version as it needs another patch provided by `MHTriCertPatcher.py --patch-ec` to circumvent the Wii Shop shutdown)_  
This method isn't recommended as it disables security features, **use it at your own risk!**
 - In `Dolphin Settings > Interface`, enable `Show Debugging UI`
 - In `Dolphin menu > View`, enable `Network`
 - In the `Network tab` under the `Security options` group, disable `Verify certificates`

## Redirect the game's network traffic
To redirect the traffic you might want to setup a DNS server or modify your hosts file _(Dolphin users only)_.

`hosts` file location:
 - **Windows:** `%SystemRoot%\system32\drivers\etc\hosts`
 - **Mac OS:** `/private/etc/hosts`
 - **Linux:** `/etc/hosts`

Example of `hosts` file:
```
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

## Setup MH3SP
You should be all set as it can run under Python2.7 (like AltWFC) and Python3:
 - Finally, run the `master_server.py` file from AltWFC and MH3SP.