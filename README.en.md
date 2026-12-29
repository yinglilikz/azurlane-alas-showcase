[简体中文](README.md) | **English**

![Azur Lane automation](docs/en/img/banner.svg)

This project runs [AzurLaneAutoScript](https://github.com/LmeSzinc/AzurLaneAutoScript) (ALAS) on an Apple silicon Mac to automate daily play in the Chinese version of *Azur Lane*. It adds local patches, runtime monitoring, dock and storage scanning, equipment allocation and strategy notes.

| 5 | 99 | 899 | 14 |
|:---:|:---:|:---:|:---:|
| Local patches | Managed task settings | Equipment names in the library | Strategy notes |

This repository describes the features, technical design, development process and incident log of the project and includes code excerpts. The complete source code is not public.

## Documents

| Document | Content |
|---|---|
| [Technical documentation](docs/en/technical.md) | Environment, configuration management, local patches, runtime monitoring, text recognition, dock scanning, equipment allocation and operation safeguards |
| [Incident log](docs/en/incident-log.md) | Symptoms, causes and solutions of 16 kinds of incidents from 7 to 16 December 2026 |

## Features

| Feature | Description |
|---|---|
| Deployment on Mac | Runs the x86_64 Python 3.7 environment required by ALAS through Rosetta 2, with an installation script and a start entry |
| Configuration management | 99 settings for 30 tasks, each with a stated reason; by default only differences are listed, and changes are written after confirmation |
| Local patches | Fix 5 kinds of errors in events and Operation Siren; reapplied automatically after ALAS updates |
| Runtime monitoring | Checks the log every 90 seconds for errors, stalls, repeated taps, step loops and map swipe loops |
| Dock and storage scanning | Reads equipment, enhancement level, rarity and skills ship by ship; results are corrected with the name library and written to data tables |
| Equipment allocation | Builds an allocation table for the whole fleet from ship tier lists, loadout recommendations and equipment charts; carried out after manual review |
| Operation safeguards | Checks the page title before a tap and whether a shop or payment page has opened after it |
| Strategy notes | Cover ship development, fleets, equipment, research, Operation Siren and events; every conclusion states its source and date |

## Technology

| Category | Technology | Use |
|---|---|---|
| Automation framework | ALAS (GPL-3.0) | Daily tasks, events and Operation Siren |
| Programming languages | Python 3.7, Bash | Recognition, scanning, allocation, monitoring and patch management |
| Instruction translation | Rosetta 2 | Runs the x86_64 environment on arm64 |
| Environment management | Miniforge (conda-forge) | Separate Python 3.7.6 environment |
| Text recognition | cnocr, mxnet 1.6.0 | Ships, equipment and page titles |
| Image processing | NumPy, SciPy, Pillow | Binarisation, connected components and colour classification |
| Device connection | ADB, DroidCast, MaaTouch | Screenshots and taps |
| Emulator | BlueStacks Air (Android 13, 1280×720) | Runs the game client |
| Version control | Git | Patch generation, checking and automatic backup |

## System structure

![System structure: ALAS runs the daily tasks, supported by monitoring, scanning, equipment allocation and strategy notes](docs/en/img/system.svg)

## Environment

![Environment: an Apple silicon Mac runs Python 3.7.6 and ALAS through Rosetta 2 and connects to BlueStacks Air over ADB](docs/en/img/stack.svg)

ALAS depends on Python 3.7 and mxnet 1.6.0, neither of which has a prebuilt version for macOS arm64. This project runs an x86_64 environment through Rosetta 2 and uses only prebuilt dependencies, so no virtual machine or additional device is required.

## Runtime monitoring

![Runtime monitoring: nine rules and three kinds of exceptions](docs/en/img/monitor.svg)

The thresholds for step loops and swipe loops are derived from past logs. In normal operation, the same step occurs at most 22 times in a row, and the alarm threshold is 40; there are at most 8 swipes between two taps, and the alarm threshold is 30.

## Data scanning and recognition

![Data scanning: screenshot, region cropping, text recognition, name matching, data table and equipment allocation](docs/en/img/scan.svg)

Equipment names in the game are often truncated or overlap the background. Each recognised text is compared with 899 standard names to find the closest name and a confidence value. The names are those of the Chinese version:

| Recognised text | Matched name | Confidence |
|---|---|:---:|
| 双联装113mm高射炮 | 双联装113mm高射炮 | 1.00 |
| 3mm高平两用炮Mark N! | 单装113mm高平两用炮Mark IV | 0.81 |
| t作型155mm亘连装炮 | 试作型155mm三连装炮改 | 0.82 |

## Local patches

| Situation | Cause | Solution |
|---|---|---|
| A co-op event and an optional rerun event are open at the same time | ALAS treats the two kinds of events as mutually exclusive | They no longer disable each other; both tasks can be enabled |
| The Operation Siren map keeps swiping | A second story dialogue appears during the map scan | Story dialogues are checked and handled before every swipe |
| A restart leaves an Obscure or Abyssal zone | Initialisation leaves every special zone automatically | Only zones that can be entered again are left; in other cases the program stops and waits for the user |
| Endless retries in an Abyssal zone | No time limit when the boss is not recognised | Switches the view between the 4 fleets in turn, stops after 180 seconds and stays in the zone |
| A META beacon cannot be entered | The beacon has expired, belongs to another period or is already defeated | Skipped after more than 8 taps or 60 seconds, retried after 30 to 60 minutes |

## Timeline

| Date | Work |
|---|---|
| 5 Dec | ALAS in operation |
| 6 Dec | Script for task settings; settings chosen according to strategy guides |
| 7 Dec | Runtime monitoring; patch for mutually exclusive events |
| 8 Dec | Dock and storage scanning, equipment name library; patch for map swiping |
| 9 Dec | Patch for special zones; automatic checking and restoring of patches |
| 10 Dec | Fixed false alarms of the monitor while waiting for tasks |
| 11 Dec | Patch for Abyssal zones; step loop rule; equipment allocation ordered by equipment charts |
| 12 Dec | Patch for META beacons; strategy notes divided into 14 topics; automatic backup |
| 13 Dec | Fixed false alarms of the monitor during the automatic levelling task |
| 16 Dec | Found the cause of the stalled quick retirement; settings for the new event |

## Known limitations

- ALAS estimates ship morale with fixed values and does not count the additional loss when ships are sunk; the error accumulates during continuous sorties.
- The recognition of skill levels and stars is not accurate enough; the results are checked manually before they are written to the tables.
- The fleets for hard-mode event maps, SP stages and META are stored locally and have to be set again on a new device.
- ALAS stops while the system is asleep.

## Sources and licence

- ALAS is licensed under GPL-3.0. The local patches are based on its source code, and the patch excerpts in the documents are under the same licence.
- Strategy data refers to the tier list collection and loadout recommendations of the [Azur Lane Wiki (Chinese)](https://wiki.biligame.com/blhx/); the original images and pages are not included in this repository.
- The name and assets of *Azur Lane* belong to their respective owners.
