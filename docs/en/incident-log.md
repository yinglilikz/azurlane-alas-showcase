[简体中文](../故障记录.md) | **English**

# Incident log

This log records the main incidents during the operation of ALAS from 7 to 16 December 2026. Related documents: [project home](../../README.en.md), [technical documentation](technical.md).

## 1. Incidents fixed by patches

| Date | Symptom | Cause | Solution |
|---|---|---|---|
| 7 Dec | The rerun event task is disabled after the co-op event starts | ALAS treats the two kinds of events as mutually exclusive and disables one when the other starts | Event check changed; both tasks can be enabled |
| 8 Dec | The Operation Siren map kept swiping for 33 minutes without an alarm | A second story dialogue appeared about 2 seconds after the first one had been handled, when the program had already started the map scan. The dialogue is translucent, so the map was still recognised and the program kept swiping in search of the border | The story icon is checked before every swipe; rules for lack of progress and number of swipes added to the monitor. At the second occurrence on the same day, the monitor raised an alarm within 2 minutes |
| 8 Dec | A restart left an unfinished archive zone | Initialisation leaves the current special zone automatically. Obscure and Abyssal zones cannot be entered again after leaving, and their coordinates and rewards are lost | Leaves only archive zones and Siren strongholds; in other cases the program stops and waits for the user |
| 11 Dec | Loop of almost 4 hours in an Abyssal zone without an alarm | The view stayed on a fleet at the entrance and the boss was not recognised. The original loop had no time limit, and the monitor counted the repeated step logs as progress | Switches the fleet view every 20 seconds, stops after 180 seconds and stays in the zone; step loop rule added to the monitor |
| 12 Dec | META support kept tapping “Start” | The selected beacon had expired, belonged to another period or was already defeated; the original process had no exit condition | Raises an exception after more than 8 taps or 60 seconds; the task is delayed by 30 to 60 minutes |

## 2. Incidents solved by configuration or manual operation

| Date | Symptom | Cause | Solution |
|---|---|---|---|
| 7 Dec | “Claim all” tapped continuously on the mission reward page | Oil was close to the limit of 25,000 and the reward could not be claimed | Oil collection paused and resumed after the stock had fallen |
| 8 Dec | 8 total defeats within two hours in level 5 zones of Operation Siren | About half of the ships in the fleet had no equipment; ALAS checks hitpoints only after each zone; enemy levels were 102–108 | Switched to the strongest fleet, added the missing equipment and created the equipment allocation table |
| From 8 Dec | Stopped at the low-morale message before a sortie | ALAS estimates 2 points of morale per battle and does not count the additional loss of sunk ships; the error accumulates | Sortie cancelled and the estimate reset to 0; the same ship is no longer placed in several automatic fleets |
| 12 Dec | Repeated disconnection messages on the research page, not resolved after about 3,000 taps | The connection between the game and the server had been reset | Game process stopped and restarted by ALAS; recovered after about 2 minutes |
| 16 Dec | Quick retirement stopped at the confirmation code | With the setting “keep none”, ALAS changes the in-game option to “do not keep” when no ship can be retired, which selected the only copy of an SR ship | Traced the call path and adjusted the retirement settings and the in-game protection options |
| — | The page is not recognised after a start | After manual operation, the game was on a page not supported by ALAS | Return to the main screen before starting; check the log for 1 minute after the start |
| — | Hard-mode event maps or SP stages request manual help | The fleets of each chapter are stored locally and are empty on a new device | Set the fleets in the game and restart |
| — | The SP event task looped for 7 hours | The stage is unlocked only after hard mode D3 reaches 100%, and the task was enabled too early | Unlock conditions are checked before a task is enabled, and the first run is reviewed |

## 3. False alarms of the monitor

| Date | Symptom | Cause | Solution |
|---|---|---|---|
| 10 Dec | A stall is reported while waiting for the next task | More log lines are written before waiting, and the original rule checked only the last 3 lines | Checks the latest waiting record and task start record and resets the timers while waiting |
| 13 Dec | Lack of progress is reported during automatic levelling | The task logs only the number of battles, not taps; in fact one battle was completed about every 40 seconds | Battles count as progress |
| 13 Dec | Critical errors in the log after an emulator restart | One screenshot method failed during the speed test; the test then finished normally and selected another method | Classified as a false alarm; the task continued |
