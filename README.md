# CPDLC Labels

See on the callsign who is connected by CPDLC.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/CPDLC-Labels-Manual-EN.pdf)

![CPDLC Labels](images/cpdlc-labels.png)

## Install and use, in short

1. Download [`CPDLC-Labels-Setup.exe`](download/CPDLC-Labels-Setup.exe?raw=true), close EuroScope and open the installer. Choose the **Plugins** folder of the package of your vACC.
2. Open EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **CPDLC-Labels.dll**. In the same window, move your displays to the list **Allowed to draw on types**.
3. Load the plug-in. The boxes appear by themselves.

## Introduction

### What it is

**CPDLC Labels** puts a box around the callsign of the aircraft with a data link.

### What it is for

- Know to whom you can send CPDLC messages.
- Notice at once when an aircraft disconnects.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`CPDLC-Labels-Setup.exe`](download/CPDLC-Labels-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`CPDLC-Labels.zip`](download/CPDLC-Labels.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`CPDLC-Labels.dll`](download/CPDLC-Labels.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **CPDLC-Labels-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **CPDLC-Labels.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **CPDLC-Labels.dll**.
3. Click **CPDLC Labels** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **CPDLC-Labels.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **CPDLC Labels**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

## The window

### The box on the callsign

![The box on the callsign](images/cpdlc-labels-numbered.png)

| No. | What it is |
|---|---|
| **1** | Box on the callsign, in the radar label. |
| **2** | Another aircraft with CPDLC. |
| **3** | The same box in the Extended Label. |

### What the box means

| What you see | Meaning |
|---|---|
| Solid | Connected. |
| Dashed | It has CPDLC in the flight plan, but it is not connected. |
| Dashed and flashing | It is disconnecting (15 seconds). |
| Dashed in red, in the lists | It disconnected. |

## Step by step

### Using it

1. Load the plug-in. The boxes appear by themselves.
2. Send the messages as usual, in the CPDLC window of TopSky.

> [!NOTE]
> The plug-in only shows the state. It does not ask for your CPDLC code and does not keep it.

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/CPDLC-Labels/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh CPDLC-Labels
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
