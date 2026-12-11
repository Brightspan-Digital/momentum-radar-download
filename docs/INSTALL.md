# Installing Momentum Radar 1.0.1

About 5 minutes. No administrator rights, and nothing else to install: no Python, Git or other tools.

## Before you start

* Windows 10 or 11, 64-bit, about 400 MB free disk space.
* An Interactive Brokers account with US stock market-data subscriptions, and TWS or IB Gateway on the same computer.

## 1. Download

Download `MomentumRadar-1.0.1-Setup.exe` (41.4 MB) with **Download for Windows** on
[executioncockpit.pages.dev/radar](https://executioncockpit.pages.dev/radar), or from the
[release page](https://github.com/Brightspan-Digital/momentum-radar-download/releases/tag/v1.0.1). Do not run copies
from anywhere else.

## 2. Check the download (recommended)

Open PowerShell (Start menu → type *PowerShell*) and run:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\MomentumRadar-1.0.1-Setup.exe"
```

The `Hash` value must be exactly:

```
F232358942DBDB090416190E684AD6DB5D0B2119CA6293DA6EEE0D6F3C2722C9
```

(PowerShell shows it in capitals; the website and `SHA256SUMS.txt` show the same value in lower case.) If it differs,
do not run the file: download it again from the official page.

## 3. Run the installer

1. Double-click the installer.
2. Windows may show **"Windows protected your PC"** (SmartScreen), because the installer is not code-signed yet and
   its publisher shows as unknown. **If the checksum in step 2 matched**, click **More info → Run anyway**. Never do
   this for a file you have not checked.
3. The installer's pages: **Welcome** (close Momentum Radar first if it is running), **License terms** (tick to
   accept; the full [License Agreement](https://executioncockpit.pages.dev/license-agreement) is on the website),
   **Choose Components** (the program and a desktop shortcut), **Choose Install Location** (keep
   `%LOCALAPPDATA%\Programs\Momentum Radar`), **Completing** (*Start Momentum Radar*, *Open the User Guide*).

The Start menu then has a **Momentum Radar** folder with *Momentum Radar*, *User Guide* and *Uninstall Momentum
Radar*. Installing is for your Windows user only.

If your antivirus program blocks the installer, first check the SHA-256 (step 2). New programs without a code
signature are sometimes flagged by mistake. Please tell us ([Support](SUPPORT.md)) and do not turn off your antivirus.

## 4. Prepare TWS or IB Gateway (once)

In TWS: **File (or Edit) → Global Configuration → API → Settings**:

* tick **Enable ActiveX and Socket Clients**;
* **Socket port 7496** (Momentum Radar connects to 127.0.0.1:7496 with client ID 19). In IB Gateway, set its API
  port to 7496.

Momentum Radar only reads market data; *Read-Only API* may stay ticked.

## 5. First start

Start TWS (or IB Gateway) and log in, then start **Momentum Radar**. The License window opens the first time: start
the free trial or activate your key ([Licensing and activation](LICENSING.md)), then click **Continue**. Momentum
Radar connects by itself and starts scanning.

## Updating and uninstalling

To update, close Momentum Radar and run the new installer: your license and data are kept. To uninstall, use
*Settings → Apps* or *Start → Momentum Radar → Uninstall Momentum Radar*. Your data
(`%LOCALAPPDATA%\MomentumRadar\data`) and license (`%LOCALAPPDATA%\MomentumRadar\license`) are kept; delete those
folders by hand if you want them gone.
