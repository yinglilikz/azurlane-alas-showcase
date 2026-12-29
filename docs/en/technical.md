[简体中文](../技术文档.md) | **English**

# Technical documentation

This document describes the components, implementation and main parameters of the system as of 17 December 2026. Related documents: [project home](../../README.en.md), [incident log](incident-log.md). Script names refer to the project source code; the complete source code is not public.

| [1 · Environment](#1-environment) | [2 · Configuration management](#2-configuration-management) | [3 · Local patches](#3-local-patches) | [4 · Automatic patch recovery](#4-automatic-patch-recovery) |
|:---|:---|:---|:---|
| [5 · Runtime monitoring](#5-runtime-monitoring) | [6 · Text recognition](#6-text-recognition) | [7 · Dock and storage scanning](#7-dock-and-storage-scanning) | [8 · Equipment allocation](#8-equipment-allocation) |
| [9 · Operation safeguards](#9-operation-safeguards) | [10 · Strategy notes](#10-strategy-notes) | [11 · Data files](#11-data-files) | [12 · Known limitations](#12-known-limitations) |

![System structure: ALAS runs the daily tasks, supported by monitoring, scanning, equipment allocation and strategy notes](img/system.svg)

## 1. Environment

![Environment: an Apple silicon Mac runs Python 3.7.6 and ALAS through Rosetta 2 and connects to BlueStacks Air over ADB](img/stack.svg)

| Component | Version and settings | Remarks |
|---|---|---|
| Operating system | macOS, Apple silicon (arm64) | |
| Instruction translation | Rosetta 2 | Runs x86_64 programs |
| Environment management | Miniforge (arm64) | Creates an `osx-64` environment |
| Python | 3.7.6 (x86_64) | Fixed by the dependencies of ALAS |
| Main dependencies | mxnet 1.6.0, NumPy 1.16.6, av 10.0.0 | All prebuilt |
| Emulator | BlueStacks Air, Android 13, 1280×720 landscape | ADB address `127.0.0.1:5555` |
| Screenshots and taps | DroidCast, MaaTouch | Selected by the ALAS benchmark |

The installation script has six steps. It can be run repeatedly and skips completed steps:

1. Install Rosetta 2.
2. Install Miniforge.
3. Fetch the ALAS source code.
4. Create an x86_64 environment with Python 3.7.6.
5. Install the dependencies and verify that mxnet, cnocr, OpenCV, uiautomator2 and av can be imported.
6. Generate the ALAS deployment configuration with the paths of Git, Python and ADB.

Two compatibility problems were solved during installation:

- The command line tools contain no x86_64 part, so C extensions cannot be compiled in the Rosetta environment. `pip install --prefer-binary` selects prebuilt versions.
- `av 10.0.0` is available on PyPI only as source code. A prebuilt version is installed from conda-forge instead; pip recognises it and does not install it again.

## 2. Configuration management

All settings chosen according to strategy guides are kept in one script: 99 items covering 30 tasks, each with a reason and a date.

- **Comparison only by default**: the script lists the items whose current value in ALAS differs from the script and changes nothing. The user may have adjusted settings in the web interface, so differences are confirmed before they are written.
- **Time of writing**: ALAS rewrites the whole configuration file while running tasks, so changes are written only while ALAS is stopped.

```python
for (task, group, key), wanted in want.items():
    current = config[task][group][key]
    if current != wanted:
        diff.append((task, group, key, current, wanted))
        if APPLY:
            config[task][group][key] = wanted
```

Principles for the main tasks:

| Task | Setting | Reason |
|---|---|---|
| Research | Coins are spent only on 0.5-hour projects | Limits coin consumption |
| Tactical academy | The highest-grade textbooks are kept | Reserved for newly obtained ships |
| Shipyard | One ship each for gold and rainbow blueprints, using the free attempts every day | Uses no additional resources |
| Shops | A separate purchase list for every shop | Cubes and cognitive units come first |
| Operation Siren | Daily missions, exploration, Obscure and Abyssal zones, Siren strongholds and the monthly boss are enabled | Covers the main sources of rewards |
| Main campaign | Stops when oil falls below a set value | Keeps the oil needed for events |
| Events | End dates and unlock conditions are checked before a task is enabled | Avoids tasks looping without effect |

## 3. Local patches

### 3.1 Mutually exclusive events

- **Symptom**: the rerun event task is disabled after the co-op event starts.
- **Cause**: ALAS treats the two kinds of events as mutually exclusive and disables one when the other starts, although both can be open at the same time.
- **Solution**: the mutual disabling is removed, and the scheduler arranges both tasks by priority.

### 3.2 Map swipe loop

- **Symptom**: the Operation Siren map keeps swiping. Log lines are written continuously without taps or progress.
- **Cause**: after the first story dialogue has been handled, the map is stable for about 2 seconds and the program starts the map scan. A second dialogue then appears, and the scan does not handle stories. The dialogue is translucent, so the map is still recognised and the program keeps swiping in search of the border.
- **Solution**: the story icon is checked before every swipe, and a story is completed first if there is one.

### 3.3 Protection of special zones

- **Symptom**: after a restart, ALAS leaves the current special zone automatically.
- **Cause**: the initialisation leaves every kind of special zone. Obscure and Abyssal zones cannot be entered again after leaving.
- **Solution**: the zone name is read three times in a row. Leaving is allowed only if the name contains “档案” (archive) or “要塞” (stronghold); in other cases, and when the name cannot be read, the program stops and waits for the user.

### 3.4 Time limit in Abyssal zones

- **Symptom**: in an Abyssal zone, the step of looking for the boss was repeated for almost 4 hours.
- **Cause**: the view may stay on another fleet at the entrance, with neither a question mark nor the boss within radar range. The original loop had no time limit.
- **Solution**: the fleet view is switched every 20 seconds, trying the 4 fleets in turn. After 180 seconds the program stops and stays in the zone.

```python
stuck_timer = Timer(180).start()
switch_timer = Timer(20).start()
try_fleet = 0
while 1:
    ...
    if stuck_timer.reached():
        logger.critical('Abyssal: no question mark or boss found for 180s, stay in zone, need human')
        raise RequestHumanTakeover
    if switch_timer.reached():
        try_fleet = try_fleet % 4 + 1
        self.fleet_selector.open()
        self.fleet_selector.click(try_fleet)
        self.wait_until_camera_stable()
        switch_timer.reset()
```

### 3.5 Time limit for META beacons

- **Symptom**: the META support task keeps tapping “Start”; no log lines are written after the list has refreshed to “not found”.
- **Cause**: the selected beacon has expired, belongs to another period or is already defeated, and the process has no exit condition.
- **Solution**: an exception is raised after more than 8 taps or 60 seconds of preparation. The support task catches it and is delayed by 30 to 60 minutes; for the user's own beacon, the existing restart process of ALAS is used. A normal battle needs only 1 or 2 taps.

## 4. Automatic patch recovery

ALAS runs `git reset --hard` when it updates, which reverts local changes. All patches are stored in `git diff` format, and the monitor calls the checking script every 90 seconds.

| State | Condition | Action |
|---|---|---|
| Applied | `git apply --check -R` succeeds | No output |
| Reverted | `git apply --check` succeeds | Reapplied with an alarm; takes effect after ALAS restarts |
| Conflict | Both checks fail | The conflict is reported and merged manually |

```bash
for p in "$DIR"/*.patch; do
  if git apply --check -R "$p" >/dev/null 2>&1; then
    continue
  elif git apply --check "$p" >/dev/null 2>&1; then
    git apply "$p" && echo "REAPPLIED $(basename "$p")"
  else
    echo "CONFLICT $(basename "$p")"
  fi
done
```

## 5. Runtime monitoring

![Runtime monitoring: nine rules and three kinds of exceptions](img/monitor.svg)

Every 90 seconds, the monitor reads the log lines added since it started. When a rule is triggered, it prints diagnostic information and the latest task records and exits.

| Rule | Condition | Basis |
|---|---|---|
| Error | ERROR, CRITICAL, Traceback or a request for human help | |
| Unknown warning | A WARNING that is not on the whitelist | The whitelist contains warnings confirmed to be harmless |
| Stall | No new log lines for 15 minutes | |
| No progress | No tap, change of stage or battle record for 15 minutes | The stall rule cannot detect this while log lines are still being written |
| Repeated taps | The same button 20 times among the last 40 taps | |
| Step loop | The same step 40 times in a row | At most 22 in normal operation |
| Swipe loop | 30 swipes between two taps | At most 8 in normal operation |
| Fleet losses | 3 ships sunk in Operation Siren | A single loss is repaired by ALAS in port |
| Unknown state | The state of a switch cannot be recognised more than 30 times | |

No alarm is raised in the following cases:

- **Waiting for a task**: no new task has started since the latest waiting record, and the waiting time has not expired. The timers for stalls and lack of progress are reset while waiting.
- **System sleep**: if more than 5 minutes pass between two checks, the system is considered to have just woken up and the timers restart.
- **Manual stop**: if the number of ALAS processes falls from 4 to 3 without errors in the log, monitoring pauses until ALAS runs again.

The monitor only reports problems. It does not restart the emulator or ALAS.

## 6. Text recognition

The recognition models are those included in ALAS: `cnocr` for Chinese text and `azur_lane` for digits.

### 6.1 Regions and preprocessing

Fixed coordinates are used on the ship detail page. Seven text regions are read: the ship name, 5 equipment slots and the augment slot. The text is white; strokes are extracted by their distance from white and binarised.

### 6.2 Name matching

Long names are truncated in the game, and some characters are easily confused in this font. Common misreadings are replaced first (for example “巨” by “三” and “睽” by “联”), and the text is then compared with every entry of the name library:

```python
def score(name):
    m = difflib.SequenceMatcher(None, text, name)
    hit = sum(b.size for b in m.get_matching_blocks()) / len(text)          # share of the recognised text that matches
    prefix = max(similar(text, name[:len(text)]), similar(text, name[1:len(text) + 1]))
    return 0.6 * hit + 0.25 * m.ratio() + 0.15 * prefix
```

The matching share has the highest weight because names are often truncated. Results with a confidence below 0.8 are checked manually.

| Ship | Slot | Recognised text | Matched name | Rarity | Enhancement | Confidence |
|---|---|---|---|:---:|:---:|:---:|
| 特拉法尔加 | Anti-air gun | 双联装113mm高射炮 | 双联装113mm高射炮 | Gold | +10 | 1.00 |
| 特拉法尔加 | Main gun | 3mm高平两用炮Mark N! | 单装113mm高平两用炮Mark IV | Gold | +10 | 0.81 |
| 普利茅斯 | Main gun | t作型155mm亘连装炮 | 试作型155mm三连装炮改 | Gold | +13 | 0.82 |

The ships are Trafalgar and Plymouth.

### 6.3 Enhancement level and rarity

- **Enhancement level**: the digits are small, and general recognition models are unreliable. The program first locates the “+” and then splits the pixels to its right into single glyphs at empty columns. One-digit values are read with the digit model. In two-digit values the first digit is always 1, and the second is determined from the shape of the strokes: 1 if it is narrow, 0 if the left stroke is continuous, 2 if the stroke in the lower half is on the left, and 3 if it is on the right.
- **Rarity**: the background colour at a fixed position above the icon is read, and purple, gold and rainbow are distinguished by the relation between the red, green and blue components. If the icon is covered by a skin, the rarity is marked as unknown.

## 7. Dock and storage scanning

![Data scanning: screenshot, region cropping, text recognition, name matching, data table and equipment allocation](img/scan.svg)

| Script | Content | Output |
|---|---|---|
| `scan_fleet.py` | Starts at the equipment page of the first ship in the dock and pages through all ships; reads name, type, rarity and enhancement level of 5 equipment slots | Equipment table of 89 ships |
| `scan_status.py` | Filters by ship type and reads level, stars, 3 skills and the augment of every ship | Status table of 51 ships |
| `scan_storage.py` | Reads unequipped equipment of purple rarity or higher in the storage | 119 items of unused equipment |

- All screenshots are kept during a scan. After the recognition rules have been changed, the tables can be generated again from the existing screenshots without operating the game.
- The tables also contain the recognised text and the confidence for checking.
- The automatic recognition of skill levels and stars is not accurate enough; these values are entered after a manual check against combined screenshots.

## 8. Equipment allocation

The program builds an allocation table for the whole fleet from the equipment actually available in the dock and the storage.

**Input**

- Ship tier lists: the tiers of 57 ships in three lists (Operation Siren, main campaign progress and main campaign levelling); ships are ordered by their highest tier.
- Loadout recommendations: the recommended equipment for every slot of each ship.
- Equipment charts: tiers of equipment of the same type, derived from the coordinate data of the chart images.
- Available equipment: the equipment table of the ships and the table of unused equipment in the storage.

**Rules**

1. Equipment is selected for the ships in order of strength.
2. Candidates for weapon slots are the recommended items and the items of the same type in the equipment charts, ordered by chart tier first. Secondary gun and auxiliary slots follow the recommendations.
3. Among items of the same tier, the currently installed one is kept to reduce the number of changes.
4. Among several items of the same rarity, the source decides: the current slot, other slots of the same ship, the storage and unlisted ships, and finally other listed ships, starting with the lowest-ranked one to avoid chains of changes.
5. Unique equipment is installed at most once per ship; items that do not fit the slot type are not allocated.

**Output**: the target equipment of every ship with its source and its position in the recommendation, and a shorter list with real improvements only. The table is carried out after manual review.

## 9. Operation safeguards

- **Before a tap**: the title in the upper left corner is read, and the operation is cancelled if it differs from the expected page.
- **After a tap**: the program checks whether a shop or payment page has opened and stops if it has.
- **Changing equipment**: the equipment name in the confirmation dialogue is read and confirmed only if it matches the target.
- **Limit break**: the colour of the material slots shows whether the materials are sufficient; the operation is cancelled if a dialogue for high-grade materials appears.
- **Before a restart**: the game must be on the main screen and not in a special zone of Operation Siren.

## 10. Strategy notes

| Category | Topics |
|---|---|
| Planning | Overview of resources, event deadlines and priorities, daily manual checklist |
| Development | Ship development, fleets, equipment, research, commander cat talents |
| Gameplay | Operation Siren, shops and commissions |
| Operation | ALAS configuration and incidents, tools and manual operation |
| Basis | Current state of the account, sources and validity of strategies |

Maintenance rules:

- Every conclusion states its source and date; unverified content is marked separately.
- Every conclusion is stored in only one note; other places link to it.
- Account data and general rules are kept separately.
- The page date does not change when a tier list image is updated, so its validity is judged by the modification time of the image file.

## 11. Data files

| Data | Size | Update |
|---|---|---|
| Equipment name library | 899 names | From the equipment categories of the wiki |
| Equipment type table | Corresponds to the name library | From the categories of the wiki |
| Loadout recommendations | 37 ships | Extracted from the ship pages |
| Ship tier lists | 57 ships, 3 lists | When a new issue of the lists is published |
| Ship equipment table | 89 ships | New scan |
| Ship status table | 51 ships | New scan and manual check |
| Unused equipment in storage | 119 items | New scan |
| Operation record | One entry per manual operation | Appended after the operation |

## 12. Known limitations

- ALAS estimates 2 points of morale per battle and does not count the additional loss when ships are sunk; the error accumulates during continuous sorties.
- The allocation may confuse ships with the same name or contain unreasonable replacements and must be checked before it is carried out.
- The fixed coordinates apply to a resolution of 1280×720 and must be calibrated again after changes to the interface.
- ALAS stops while the system is asleep.
