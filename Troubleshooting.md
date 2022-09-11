This page provides tips regarding common issues you might encounter while
setting up this project.

## Common issues

### Python isn't found
You need to install Python, I recommend the latest version of Python 2.7:
 - https://www.python.org/downloads/release/python-2718/
   * Pick the **x86 MSI installer** *(even on a 64-bit PC)*.

### Python throws an error about twisted
You need to install a dependency called **twisted** as follows:
1. Open a console **cmd.exe** or **powershell.exe**
2. Type this command to **install twisted**:
  * `C:\Python27\python.exe -m pip install twisted`
  * **OR** `C:\Python27\Script\pip.exe install twisted`

**NB:** If you are using multiple versions of Python, you might need to specify
explicitly the complete path to the right **python.exe** program.

In other words, rather than writing `python some_commands`, make sure
to write:
 - `C:\Python27\python.exe some_commands...`
   * where you replace `C:\Python27\python.exe` with the location of your
version of python.
   * This version of python **must have twisted installed**.

### Python throws an error about `SSLError: (...) too small`
Some systems might enforce security policies to prevent the use of weak
SSL security such as small keys, insecure algorithms, etc. For instance:
<p align="center">
  <img src="https://user-images.githubusercontent.com/7890055/189534490-a0ae0265-a968-47a1-8b65-caf2c150b2c8.png" alt="weak key"/>
</p>

Setting `LegacySSL = ON` in the `config.ini` file might fix the issue.
Please make sure you are using the latest version of the server from
GitHub as well.

### How to start the servers?
There are several ways to start the servers and some might not work
depending on how your system is configured. The goal is to have the 
servers windows up and running like this for AltWFC and MH3SP servers:
<p align="center">
  <img src="https://user-images.githubusercontent.com/7890055/133504993-7b8a9956-da1c-4836-9782-c3b48063d92b.png" alt="AltWFC server"/>
  <img src="https://user-images.githubusercontent.com/7890055/133505533-37eee43b-c485-49a1-b966-5bf783a2e2c8.png" alt="MH3SP server"/>
</p>

Here are 2 ways to start the servers:
1. Double-click on the server **OR**
2. Open a console in the server folder and run it with python.

#### Double-click method
  * Double-click on **master_server.py** in the `MH3SP` **AND**
`dwc_network_server_emulator` folders.
  * **NB:** It will only work if the default version of Python on your system
has the dependencies installed properly!

#### Console method
Opening a console in the server folder can be done in 2 ways:
1. Type `cmd` _(or `powershell`)_ in the address bar and press Enter.
<p align="center">
  <img src="https://user-images.githubusercontent.com/7890055/133506624-83603843-27aa-45ca-a687-c520b788d66c.png" alt="cmd-explorer"/>
</p>

2. In the console, type `cd `  _(**don't forget the space** after "cd")_ then
drag and drop the folder onto the console and press Enter. Then, execute the
server using python. It should look like this for MH3SP servers:
<p align="center">
  <img src="https://user-images.githubusercontent.com/7890055/133508809-26d1ae56-1d7c-4604-830f-506a1a9d2d89.png" alt="cmd-dnd-explorer"/>
</p>

**NB:** This process has to be done for each server _(i.e. MH3SP and AltWFC)_!

### How to stop the servers?
Just close all windows of the servers.

### Why can't I connect to Wiimmfi anymore?
To connect on Wiimmfi again, you need to remove the network redirection.
It will differ depending on the method you chose to redirect the network
traffic.

#### Hosts file redirection method
1. Remove each line containing `wiimmfi.de` in your `hosts` file
   * Alternatively, you can just add `#` at the start of these lines to
make them ignored by the system.

`hosts` file location:
 - **Windows:** `%SystemRoot%\system32\drivers\etc\hosts`
 - **Mac OS:** `/private/etc/hosts`
 - **Linux:** `/etc/hosts`

#### DNS server redirection method
1. Close your DNS server.
2. Remove your DNS IP address from the Wii's network connection settings.

## Loading progress
When you try to connect online, the loading bar progress can provide valuable
information:
 - **Stopped before 20%:** Probably an Internet connection issue
 - **Stopped at 20%:** A Nintendo NAS server issue
 - **Stopped at 75% and above:** Most-likely a Capcom server issue

## Error codes
You might want to visit Wiimmfi site to have more details about the error
codes you encounter:
 * **Error codes page:** https://wiimmfi.de/error

## Nintendo servers error codes
### Error code 20100
The game can't connect to Nintendo NAS server. Make sure that:
 - AltWFC's servers are running properly
 - the redirection is done correctly
 - AltWFC's IP address is `0.0.0.0` in the `[NasServer]` section of
the `altwfc_nas.cfg` config file
 - On a real Wii, you've set in the network settings your server IP
address as a primary DNS.
 - On a real Wii, the entries you've added in your hosts file match
the IP address your DNS server is using _(i.e. not 127.0.0.1)_

### Error code 23400
Your game isn't patched properly and connect to official Nintendo
servers.
 - Make sure you've Wiimmfi-patched the game properly.
   * https://wiimmfi.de/patcher _(Wiimmfi ISO Patcher is preferred)_

### Error code 204080
This is a Wii Shop error code, the NAND wasn't used to connect to
the Japanese MH3 online server. You need to copy the `User/Wii`
folder content to Dolphin's `Wii` folder:
 - https://github.com/sepalani/MH3SP-patcher

### Error code 204992
This is a Wii Shop error code, the NAND wasn't used to connect to
the Japanese MH3 online server. The following workaround can be 
tried:
 - https://github.com/sepalani/MH3SP-patcher/issues/1#issuecomment-1040408014

## Capcom servers error codes
I documented some of the [MH3 specific error codes](https://github.com/sepalani/MHTrIDA/tree/master/server#error-codes)
in the MHTrIDA repository.

### Error code 11601
The game's can't resolve the server domain name:
 - mmh-t1-opn02.mmh-service.capcom.co.jp **(Japanese version)**
 - mmh-t1-opn03.mmh-service.capcom.co.jp **(American version)**
 - mmh-t1-opn04.mmh-service.capcom.co.jp **(European version)**

Make sure these entries are in your hosts file and are resolved
by your DNS server to a valid IP address _(i.e. 127.0.0.1 is not
a valid address for the Wii!)_.

### Error code 11602 and 11613
Make sure that:
 - MH3SP's servers are running properly
 - the redirection is done correctly
 - MH3SP's IP address in `config.ini` is valid _(i.e. 127.0.0.1 is not
a valid address for the Wii!)_.
 - On a real Wii, you've set in the network settings your server IP
address as a primary DNS.

#### EC 11602 description
The game can't connect to the server IP address.

#### EC 11613 description
The server takes too long to respond.

### Error code 11603
The game can't establish the SSL connection to the Capcom server.
The Wii is using deprecated SSL security standards and can conflict
with OpenSSL and OS security policies. Setting `LegacySSL = ON` in
the `config.ini` file might fix the issue. Please make sure you are
using the latest version of the server from GitHub as well.

### Error code 11604~11607
The in-game root CA certificate is invalid. Make sure you have patched
the game with a valid root CA and that the server you're connecting to
is using the server certificate associated with this root CA. These
errors can also happen if the Wii is reporting an incorrect date or
is using a corrupted (c)IOS.

**NB:** This shouldn't happen with MH3SP's default certificates.

#### EC 11604 description
SSL handshake failure: invalid CN (Common Name).

#### EC 11605 description
SSL handshake failure: invalid Root CA (Certificate Authority).

#### EC 11606 description
SSL handshake failure: invalid Certificate Chain.

#### EC 11607 description
SSL handshake failure: invalid Date. This error 11607 should **NEVER**
happen in normal circumstances using a valid certifcate. Make sure
the Wii's date is correct. If it's, then, you most likely (had) used
a hacking method that corrupted the (c)IOS used to launch the game.
**Before trying anything, these attempts to fix the error 11607 are
a risky process, so do it at your own risk!**
<details>
  <summary>Attempts to fix EC 11607</summary>

 - Backup everything
   * Install BootMii on boot2, if possible
   * Create a backup of the NAND using BootMii
 - Run [SysCheck](https://wiibrew.org/wiki/SysCheck_HacksDen_Edition)
   * Check the report file generated on the SD card
   * Make sure the report file is reporting the right date
   * Make sure the Wii is using IOS versions matching your System Menu version
     - [IOS versions](https://wiibrew.org/wiki/IOS_history)
     - [System Menu versions](https://wiibrew.org/wiki/System_Menu)
 - Fix the corrupted IOS (the simple way)
   * Perform a factory reset
   * Hack your Wii again using a safe method not installing junks
   * Restore the save from your NAND backup
 - Fix the corrupted IOS (the hard way, untested)
   * Install official IOS versions for: **(can brick your Wii if you mess up)**
     - the current System Menu version
     - the IOS base for cIOS like (IOS: 36, 37, 38, 56, 57, 58, 60)
   * Reinstall your cIOS using sane IOS bases
</details>

### Error code 11619 / The game is stuck
The server didn't answer to the game. You probably are using a feature
that isn't supported by the server yet.
